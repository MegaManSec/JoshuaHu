---
layout: post
title: "Someone is typosquatting GnuTLS' domain (and others)"
tags: [security, dns]
description: "Four GnuTLS CVEs listed http://gnutls.com as a reference. That domain, and other typos like gupg.org, seem to exist only to receive email."
---

Accidentally while going through some CVE data related to GnuTLS, I came across four advisories published in October that listed `http://gnutls.com` as a reference (and two also listed `https://evil.com`, lol!). The real GnuTLS domain is `gnutls.org`. `gnutls.com` was registered in February, has Cloudflare's email routing set up, and no website. [One of the CVEs](https://www.cve.org/CVERecord?id=CVE-2026-95210) still links to it, as do the copies on Red Hat, Ubuntu, GitHub, Snyk, and friends.

Reporting vulnerabilities to GnuTLS is typically performed by sending an email to `bugs@gnutls.org`. The typosquatted domain, which has apparently been associated with a GnuTLS vulnerability report before (i.e. perhaps it was originally sent to the wrong address), gleefully accepts anything that gets sent to it via email.

So, if somebody types `gnutls.com` instead of `gnutls.org`, their 0day goes to a stranger. Who's reading these? No idea (some might even be researchers measuring exactly this).

And just for fun, I decided to look into some more typosquatting:

- `gupg.org` (GnuPG): registered in June, with email forwarding and an empty webpage.
- `pyython.org`: registered in September, with Cloudflare's email routing and a placeholder `192.0.2.1` IP address.
- `frebsd.org` and `apahce.org`: owned by the same domain parker, with catch-all email. FreeBSD's [2020 Q2 status report](https://www.freebsd.org/status/report-2020-04-2020-06.html) lists `quarterly@FreBSD.org` as a contact, and [Apache's wiki](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=349637040) lists `wankai@apahce.org`.
