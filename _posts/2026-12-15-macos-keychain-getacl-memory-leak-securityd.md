---
layout: post
title: "Before macOS 26.4, the keychain leaked memory every time it read an ACL"
tags: [macos, security]
description: "Until macOS 26.4, Security.framework never freed securityd's replies to getAcl and getOwner, so every keychain call that fetched an item's ACL leaked memory. Magic Switch reached 1.2 GB after 11 days."
---

Somebody reported that [Magic Switch](https://github.com/MegaManSec/magic-switch) was using 1.2 GB after 11 days of uptime ([#213](https://github.com/MegaManSec/magic-switch/issues/213)). That... isn't supposed to happen :-).

869 MB of the memory was anonymous `VM_ALLOCATE` memory, and the pages they traced were mapped in by `ClientSession::getAcl` inside Security.framework and, for whatever reason, never freed. That isn't memory we're allocating, so what's the deal?

Magic Switch reads its pairing key from the file-based ("legacy") keychain with `SecItemCopyMatching`. On the way, Security.framework checks the item's integrity, which asks `securityd` for the item's ACL over Mach IPC. The reply is out-of-line memory: the kernel maps it into the app, and the app is meant to `vm_deallocate` it when done.

Apple's [source](https://github.com/apple-oss-distributions/Security/blob/a2474cd2097dc1a474c2fb29661ac8e9afbe7b2c/OSX/libsecurityd/lib/transition.cpp#L787-L827) shows that `ClientSession::getAcl` and `ClientSession::getOwner` decode the reply into a fresh copy, free that copy, and never deallocate the original (the `info` and `proto` variables), nor pass it to the app. Most other calls in the same file hand their replies to helpers (`CopyOut` and `DataOutput`) that free them; these two don't. On macOS 15.8.1, the reporter's reproducer calling `SecKeychainItemCopyAccess`, which fetches both, leaked about 32 KiB per call.

A quick reproducer showed when it leaked (or didn't for newer versions of macOS):

```swift
import Foundation
import Security

var keychain: SecKeychain?
precondition(SecKeychainCreate(CommandLine.arguments[1], 4, "test", false, nil, &keychain) == 0)
defer { SecKeychainDelete(keychain) }
SecItemAdd([kSecClass: kSecClassGenericPassword, kSecAttrService: "leak-test",
            kSecValueData: Data(count: 32), kSecUseKeychain: keychain!] as CFDictionary, nil)
let query = [kSecClass: kSecClassGenericPassword, kSecAttrService: "leak-test",
             kSecReturnRef: true, kSecMatchSearchList: [keychain!]] as CFDictionary

func readACL() {
  var item: CFTypeRef?
  var access: SecAccess?
  SecItemCopyMatching(query, &item)
  SecKeychainItemCopyAccess(item as! SecKeychainItem, &access)
}

func footprint() -> Int {
  var info = task_vm_info_data_t()
  var count = mach_msg_type_number_t(MemoryLayout.size(ofValue: info) / MemoryLayout<natural_t>.size)
  _ = withUnsafeMutablePointer(to: &info) {
    $0.withMemoryRebound(to: integer_t.self, capacity: Int(count)) {
      task_info(mach_task_self_, task_flavor_t(TASK_VM_INFO), $0, &count)
    }
  }
  return Int(info.phys_footprint)
}

for _ in 0..<20 { readACL() }
let before = footprint()
for i in 1...2000 {
  readACL()
  if i % 500 == 0 { print("\(i) calls: +\((footprint() - before) / 1024) KiB") }
}
```

On macOS 26.7.3, which has the fix, it barely moves:

```
500 calls: +64 KiB
1000 calls: +96 KiB
1500 calls: +96 KiB
2000 calls: +112 KiB
```

The problem was exacerbated because Magic Switch read the key on every connection, at least once every 30 seconds, so on macOS 15 (or 26.0 to 26.3) the memory leaks really quickly.

We can't free memory we never got a pointer to, so the only fix I could work out was to simply... stop calling the bugged function. I made it so that it reads the key once and keeps it in memory, re-reading only when pairing, unpairing, or opening Settings ([#214](https://github.com/MegaManSec/magic-switch/pull/214)) -- meaning only a handful of reads ever leak.

Also, AFAICT, Apple [fixed it](https://github.com/apple-oss-distributions/Security/blob/ee063883aec528dbcb3a5b4aea538c02c663e62e/OSX/libsecurityd/lib/transition.cpp#L787-L839) in macOS 26.4 by adding `MachPlusPlus::deallocate(info, infoLength); // Free the MIG-allocated memory`.
