---
layout: post
title: "It sure does seem like Hostelworld has been hacked"
tags: [security, hostelworld]
description: "Hostelworld guests all over the world are getting WhatsApp messages with their real booking details. Too many, too far apart, all at once, for this to be a hundred separate hostels getting hacked."
---

**Update (December the 16th):** indeed, Hostelworld really did get hacked. They've now confirmed it in an email to their properties: [Yep, Hostelworld was hacked (and no, it wasn't the hostels)](https://joshua.hu/hostelworld-confirms-hacked-data-breach).

If you've booked accommodation through Hostelworld recently and have started to get WhatsApp messages about it, asking you to pay some fee or risk your reservation being cancelled, you're not alone. Since December the 12th, people have been getting these messages with their real name, the real hostel they booked, and the exact dates of their stay, asking them to "confirm" their booking by entering their card details on some website. Obviously, this is a scam.

| <img src="/files/hw-whatsapp-message.jpg" alt="The scam WhatsApp message: 'One more step: we need to confirm your booking', listing the property, arrival and departure dates and booking reference, with a link to reservation.hostelwords-updatsinfo.com (redacted)" width="600"> |
|:--:|
| *The WhatsApp message itself.* |

| <img src="/files/hw-phish-card.png" alt="The fake Hostelworld 'Reservation Manager' card-payment page the scam links to, styled like a Stripe checkout, on the lookalike domain hostelworld-webdetails.com" width="600"> |
|:--:|
| *The page victims are sent to.* |

This type of scam isn't new -- it's a standard phishing playbook: some accommodation place gets its systems hacked, and the attackers send semi-targeted messages trying to steal card details. What's particularly interesting about this one, though, is how widespread it is: it seems to be hitting guests all around the world, potentially across every hostel on Hostelworld.

This post is mostly speculation, and my observations, so far.

It looks to me like this a data breach from Hostelworld itself, not from individual hostels' systems being compromised. Going by in-real-life reports (hello!), Reddit ([1](https://www.reddit.com/r/solotravel/comments/1yjwt5a/possible_data_breach_from_hostelworld/), [2](https://www.reddit.com/r/hostels/comments/1yjqz3d/just_got_a_message_on_whatsapp_saying_i_need_to/), [3](https://www.reddit.com/r/hostels/comments/1yk2n0f/hostelworld_data_breach/), [4](https://www.reddit.com/r/travel/comments/1yk9yyb/scam_please_read/), [5](https://www.reddit.com/r/backpacking/comments/1yk9y9j/scam_please_read/), etc), and Twitter, people are getting a message for every Hostelworld booking they have, including stays months away, all at once. To me, a(n alleged) security expert, there are simply too many people reporting the same issue at the same time, from all around the world, simultaneously, for this to be a coincidence, or for all of their local systems to be hacked.

The easy story -- and the one Hostelworld seems to be telling guests who email in -- is that individual hostels got phished, and the scammers pulled the bookings from there. A few things don't add up:

- Victims have booked unrelated hostels, in different countries, weeks or months apart. The one thing they have in common is Hostelworld.
- Most hostels also take bookings through Booking.com, Expedia, or directly, but as far as I've seen, only Hostelworld guests are getting these messages (although that isn't a given: the hostels' accounts on those other sites may just not have been hacked, or that may simply happen later).
- Hostelworld forces two-factor authentication for properties to log in to the website and view customer data, so "a hostel's login got phished" is not impossible, but less likely.
- The next theory is shared hostel software like a channel manager or Property Management System (PMS) leaking everyone at once. But I know for a fact that multiple of these properties are not transferring this information to any external resource like a PMS. Different hostels, different software (some with none at all!) all leaking the same thing.

The good news of all of this is that since the messages are being used to get your card, it means the (alleged) hackers don't have customers' cards already. If guests just ignore or delete the message, they've lost nothing (other than their personal data, but does anybody really have that to lose anymore?). If people did put their card in the website, call the bank, get it cancelled.

In terms of the WhatsApp vector, I wouldn't read too much into it; it's cheaper to send scam WhatsApp messages than email these days, and after all, who ... reads their email these days, anyways? And the victims' email addresses are right there on the page they're sent to -- along with their name and phone number, all pre-filled from the booking:

| <img src="/files/hw-phish-info.png" alt="The scam's 'Enter your information' step, with the victim's email, name and phone already filled in from their real Hostelworld booking (redacted)" width="600"> |
|:--:|
| *Before it ever asks for a card, the page already has your name, email and phone, pre-filled from the stolen booking.* |

I tried to contact the security people at Hostelworld; their security team looks fairly new (going by LinkedIn, a few of them are about six months in), and while I got hold of an AppSec person, I've heard nothing back beyond the initial "please send an email to security@hostelworld.com".

---

Thinking more about this whole thing, the phone number is the bit that really bugs me. Hostelworld makes it extremely difficult to even give them your number: your profile has no phone field, and there's no box for it at checkout. AFAICT there's exactly one place you ever hand it over -- a "help the hostel contact you" prompt that pops up once, after you've booked, and if you dismiss it, it's gone (and you have no way to edit it later).

| <img src="/files/phone-form.png" alt="The Hostelworld app's 'Help the hostel contact you by adding some more info' sheet, showing a phone number field and an arrival-time dropdown" width="350"> |
|:--:|
| *The one and only place to hand Hostelworld your phone number: after booking, easily missed, and entirely optional.* |

So the number the scammers are texting people on is something you can barely even find on Hostelworld's own screens yourself. Whoever's got it reached somewhere a normal user just can't.

Anyways, I won't pretend to know the full extent of what was leaked, or how -- we're just watching this from the outside, same as everyone. But the usual modus operandi of something like this isn't some clever hack of the core database; it's just that some customer-support account with broad access gets compromised or bribed, and someone quietly siphons the records out. [Coinbase disclosed almost exactly that in 2025](https://www.theregister.com/2025/05/21/coinbase_confirms_insider_breach_affects/), where overseas support agents were paid to hand over customer data; it happens quite often, in reality.

To be fair, there is one version of "the hostels got hacked" I can't rule out. [Sekoia](https://www.sekoia.com/blog/phishing-campaigns-i-paid-twice-targeting-booking-com-hotels-and-customers) and [Microsoft](https://www.microsoft.com/en-us/security/blog/2025/03/13/phishing-campaign-impersonates-booking-com-delivers-a-suite-of-credential-stealing-malware/) have both written about groups that phish hotel staff to get malware onto front-desk computers (which gets around 2FA, since the browser is already logged in), and Sekoia says those logins then get sold on cybercrime forums. So hostels could have been compromised one by one over months, with one group buying up the access and sending everything out on the same day.

The problem is scale: people are getting a message for every Hostelworld booking they have, which under that theory means every one of those hostels was compromised separately. Possible, but only Hostelworld's logs can say, and until then I still think it's Hostelworld itself.

(An aside, for scale: Hostelworld is a listed company, and its [H1 2026 results](https://www.hostelworldgroup.com/~/media/Files/H/Hostelworld-v2/reports-and-presentations/2026-interim-results-announcement.pdf) report €52.2m of revenue -- on a profit for the period of €0.5m. That's a net margin of about 0.96%.)

And if you're reading this as a hostel owner: please don't contact me, I can't help! I'm only watching this unfold as you are too. The main thing to know is that it's very likely not your front desk -- so reassure your guests, tell them to ignore the messages, and push Hostelworld to check their logs.

---

For the technical people:

The WhatsApp messages people have reported came from business accounts named "VIVA 1A IPS" (also reported as "VICA A1 IPS"), "Oftalmodiagnose", "Bliss Medical Center", "B Life" and "Cooperativa Guadalupana", on Brazilian (+55), Colombian (+57), Mexican and Guatemalan numbers. VIVA 1A IPS and Cooperativa Guadalupana are the names of a real Colombian healthcare provider and a real Guatemalan credit cooperative, so those accounts are probably hijacked, or just borrowing the names.

The Hostelworld-lookalike domains are all `.com`, all registered through Key-Systems between December the 12th and 16th (often several in the same second), and all but one are behind Cloudflare; the links usually point to a `reservation.` subdomain. These are the ones known so far, with the time each was registered (in UTC):

```
2026-12-12 10:33:21  hosteworld-secureds[.]com
2026-12-12 10:33:21  hostlworld-guestdetails[.]com
2026-12-12 10:33:21  wordhost-infos[.]com
2026-12-12 13:43:43  updates-hostelwords[.]com
2026-12-12 13:43:43  hostelsworksecured[.]com
2026-12-12 13:43:44  hostelsword-secured[.]com
2026-12-12 13:43:44  renet-hostersworld[.]com
2026-12-12 13:44:20  hostelworlds-staysinfo[.]com
2026-12-13 07:57:01  secureds-hostelsword[.]com
2026-12-13 07:57:02  hostelword-websites[.]com
2026-12-13 07:57:02  hostewords-openbooked[.]com
2026-12-13 09:10:15  hostelworld-sitesguest[.]com
2026-12-13 09:10:20  hostelworld-pagesd[.]com
2026-12-13 09:10:21  hostelworlds-info[.]com
2026-12-13 09:23:04  hotselworld-guestvinf[.]com
2026-12-13 09:23:05  hostelworld-webdetails[.]com
2026-12-13 09:23:05  hostelsword-infos[.]com
2026-12-13 09:23:05  hostelsworls-conflrms[.]com
2026-12-13 09:23:56  hostelwords-detailsguest[.]com
2026-12-13 12:41:11  hostelword-guestaprus[.]com
2026-12-13 12:41:11  hostelsword-verifu[.]com
2026-12-13 12:41:12  hostelword-confirms[.]com
2026-12-13 12:41:12  hostelwords-updatsinfo[.]com
2026-12-13 13:04:25  hostelworld-infopage[.]com *
2026-12-13 13:04:25  hosteldworldprotectos[.]com *
2026-12-13 13:04:26  hosteldworld-infoguest[.]com *
2026-12-13 13:04:26  hosteldworlds-protects[.]com *
2026-12-13 13:04:52  hostelsworld-preguest[.]com *
2026-12-14 09:30:28  secreds-hostelsworld[.]com
2026-12-14 09:30:29  hostelworlds-reservations[.]com *
2026-12-14 09:30:29  hostelworldl-confirms[.]com *
2026-12-14 09:30:29  hostelsworld-reservs[.]com *
2026-12-14 10:12:07  hostelsworlds-preconfirms[.]com
2026-12-14 10:12:07  guest-hostelworld[.]com
2026-12-14 10:12:08  hostelsworld-protect[.]com
2026-12-14 10:12:08  hostelsworld-siteid[.]com
2026-12-14 10:12:08  prechekin-hostelworlds[.]com
2026-12-14 13:55:51  hostelswolrds-reservsd[.]com *
2026-12-14 13:55:52  info-hostelsworld[.]com *
2026-12-14 13:56:29  secureds-hosteworlds[.]com
2026-12-14 13:56:29  hostelworlds-confirmsrs[.]com *
2026-12-14 13:56:33  hostelworlds-states[.]com
2026-12-14 19:22:23  updates-hostelworlde[.]com
2026-12-14 19:22:23  hostelsworlds-webstate[.]com
2026-12-14 19:22:24  hostelsworlds-profilsinfos[.]com
2026-12-15 09:28:30  hostelsworlds-paymetsn[.]com
2026-12-15 09:28:31  hostelworld-preapruvs[.]com
2026-12-15 09:28:31  hostelworld-protectos[.]com
2026-12-15 09:28:31  hostelworlds-guestr[.]com
2026-12-15 12:55:34  updats-hostelworlds[.]com
2026-12-15 12:56:08  hostelworld-informations[.]com
2026-12-15 12:56:08  verifus-hostelsworlsd[.]com
2026-12-15 12:56:09  upgrads-hostelsworld[.]com
2026-12-16 08:49:55  hostelworlds-guestrs[.]com
2026-12-16 08:49:55  hostelworwld-arriavals[.]com
2026-12-16 08:49:56  hostelworlds-cheksin[.]com
2026-12-16 11:32:42  hostelworlde-aprusv[.]com
2026-12-16 11:32:42  hostelworlds-protecs[.]com
2026-12-16 11:32:42  hostleworld-confirms[.]com
2026-12-16 14:35:21  hostelworlds-pyments[.]com
2026-12-16 14:35:43  hostelword-webupdtas[.]com
```

The eleven marked with a `*` show scanners a "please disable your VPN" page instead of the kit.

Each victim gets their own link at `/<10-digit-token>/`; the tokens are random, so you can't find other victims' pages by enumerating them. The page is a kit branded "Reservation Manager", with a fake "Powered by Stripe" card form and a fake "support" chat that walks you through approving a "verification" in your banking app -- in other words, real-time OTP / 3-D Secure interception. The name, email, phone number and card details get POSTed to `/api/request/log/` on the same host, `/api/request/notify/` tells the operator which screen you're on, and the "support" chat (which also takes image uploads) goes to `/api/request/page/`, which the page polls every three seconds for the operator's replies; there's no real payment processor anywhere in the flow. The kit isn't new, either: the same "Reservation Manager" page has been running on about 95 other domains since at least October the 11th, against guests of hotels and holiday rentals all over the world.

The same kit also runs on generic-looking domains, registered from late November onwards and also flagged by Cloudflare as phishing. Those were used against guests of other hotels and hostels as well, so not all of them are necessarily about Hostelworld bookings (times are in UTC again):

```
2026-11-23 13:07:39  guest-home-tw[.]com
2026-12-01 10:54:47  upinfo-guest-arrival[.]com
2026-12-03 14:47:47  infosec-arrival-stay[.]com
2026-12-04 08:12:18  guest-dash[.]com
2026-12-07 19:08:59  prearrival-guest-app[.]com
2026-12-08 13:22:44  guest-arrival-access[.]com
2026-12-09 12:04:24  arrival-guest-desk[.]com
2026-12-09 15:12:38  verifusrooms[.]com
2026-12-09 15:12:38  roomupsites[.]com
2026-12-09 15:12:41  guestconfirmr[.]com
2026-12-09 19:02:15  info-apruvsconirm[.]com
2026-12-09 19:02:16  confirmspaysoners[.]com
2026-12-09 19:02:16  updguest-visions[.]com
2026-12-10 11:37:53  preconfirm-stays[.]com
2026-12-10 11:37:53  rooms-confirmsid[.]com
2026-12-10 11:38:00  repayusconfrimars[.]com
2026-12-10 11:38:00  updatesguestsecurd[.]com
2026-12-10 11:39:05  staysguestapruvs[.]com
2026-12-10 15:05:48  guest-portal-digital[.]com
2026-12-10 15:05:49  portal-guest-arrival[.]com
2026-12-10 15:05:50  gueststay-arrival[.]com
2026-12-10 15:05:51  arrival-upres-guest[.]com
2026-12-10 15:56:18  prearrival-guest-guide[.]com
2026-12-10 19:25:40  sites-updatesguest[.]com
2026-12-10 19:25:41  finalcheksin[.]com
2026-12-10 19:25:41  stays-preconfirms[.]com
2026-12-10 19:25:41  webstayspusy[.]com
2026-12-11 17:02:16  rents-payustays[.]com
2026-12-11 17:02:16  visionpaysid[.]com
2026-12-11 18:29:57  guestwestays[.]com
2026-12-11 18:29:57  web-guestapruvs[.]com
2026-12-11 18:29:57  opentickets-confirms[.]com
2026-12-11 18:29:57  stays-cheksins[.]com
2026-12-11 18:29:58  securedsguest[.]com
2026-12-12 08:47:05  update-guestline[.]com
2026-12-12 08:47:13  verify-guestsdetails[.]com
2026-12-12 08:47:13  stays-secrdspays[.]com
2026-12-12 09:01:21  guest-infostart[.]com
2026-12-12 09:01:22  joinspaysoutsinfs[.]com
2026-12-12 09:01:23  verifys-paysd[.]com
2026-12-12 09:01:23  webstaysapruv[.]com
2026-12-12 09:01:23  confirmat-datsline[.]com
2026-12-12 10:10:06  prearrival-checkin-guest[.]com
2026-12-13 07:03:22  travelexplore-tw[.]com
```

When I reported the domains, Cloudflare named the upstream host as AS214351 (`abuse@as214351.com`) -- a network tracked as abuse-tolerant, "bulletproof" hosting, [registered to "DEAVAU / Artur Vovk"](https://bgp.tools/as/214351) (and, until a rename last month, "FEMO IT Solutions" / Defhost). [Silent Push](https://www.silentpush.com/blog/google-impersonation-domains-iofa/) currently has that same ASN running a 100-domain Google-impersonation cluster, and [PhishEye](https://phisheye.com/blog/stayhook-hotel-booking-phishing-cluster) ties it to a wider "hotel-booking" phishing cluster they call "StayHook": fake Booking.com checkout pages, pre-filled with real reservation data, delivered over WhatsApp (as Sekoia also reported). So, different kit, same infrastructure, same playbook-ish.

---

Update (December the 15th): So far, Hostelworld has denied any breach, and keeps implying that the data leaked from individual properties -- hundreds of them, all at the same time. Yeah, right.

They did, however, edit their help article "[How can I stay safe online when I travel?](https://hwhelp.hostelworldgroup.com/hc/en-us/articles/7506930088348-How-can-I-stay-safe-online-when-I-travel)" today. It used to warn about "unsolicited emails from people posing as Hostelworld"; now it's "unsolicited emails or WhatsApps from people posing as Hostelworld, or the hostel".

| <img src="/files/hw-help-page-diff.jpg" alt="Side-by-side comparison of Hostelworld's 'How can I stay safe online when I travel?' help article: the current version warns about 'emails or WhatsApps' from people posing as Hostelworld or the hostel, while the October 2025 version only mentions emails" width="800"> |
|:--:|
| *The help article in October 2025 (right) and today (left).* |

Also today, Hostelworld's CEO of eight years, Gary Morrison, [stepped down with immediate effect](https://www.irishtimes.com/business/2026/12/15/hostelworld-ceo-steps-down-with-immediate-effect-after-eight-years/). What excellent timing! The announcement gives no reason, and doesn't mention any of this.
