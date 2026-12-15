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

The Hostelworld-lookalike domains are all `.com`, all registered through Key-Systems between December the 12th and 15th (often several in the same second), and all but one are behind Cloudflare; the links usually point to a `reservation.` subdomain. These are the ones I've found so far:

```
hosteworld-secureds[.]com
hostlworld-guestdetails[.]com
updates-hostelwords[.]com
hostelsworksecured[.]com
hostelsword-secured[.]com
renet-hostersworld[.]com
hostelworlds-staysinfo[.]com
secureds-hostelsword[.]com
hostelword-websites[.]com
hostewords-openbooked[.]com
hostelworld-sitesguest[.]com
hostelworld-pagesd[.]com
hostelworlds-info[.]com
hostelworld-webdetails[.]com
hostelsword-infos[.]com
hostelword-guestaprus[.]com
hostelword-confirms[.]com
hostelwords-updatsinfo[.]com
hostelworlds-reservations[.]com
hostelsworlds-preconfirms[.]com
guest-hostelworld[.]com
hostelsworld-protect[.]com
secureds-hosteworlds[.]com
updates-hostelworlde[.]com
hostelsworlds-paymetsn[.]com
hostelworld-preapruvs[.]com
hostelworld-protectos[.]com
updats-hostelworlds[.]com
hostelworld-informations[.]com

hostelworld-infopage[.]com
hosteldworldprotectos[.]com
hosteldworld-infoguest[.]com
hosteldworlds-protects[.]com
hostelworldl-confirms[.]com
hostelswolrds-reservsd[.]com
info-hostelsworld[.]com
```

The last seven show scanners a "please disable your VPN" page instead of the kit.

Each victim gets their own link at `/<10-digit-token>/`; the tokens are random, so you can't find other victims' pages by enumerating them. The page is a kit branded "Reservation Manager", with a fake "Powered by Stripe" card form and a fake "support" chat that walks you through approving a "verification" in your banking app -- in other words, real-time OTP / 3-D Secure interception. The name, email, phone number and card details get POSTed to `/api/request/log/` on the same host, `/api/request/notify/` tells the operator which screen you're on, and the "support" chat (which also takes image uploads) goes to `/api/request/page/`, which the page polls every three seconds for the operator's replies; there's no real payment processor anywhere in the flow. The kit isn't new, either: the same "Reservation Manager" page has been running on about 95 other domains since at least October the 11th, against guests of hotels and holiday rentals all over the world.

The same kit also runs on generic-looking domains, registered from late November onwards and also flagged by Cloudflare as phishing. Those were used against guests of other hotels and hostels as well, so not all of them are necessarily about Hostelworld bookings:

```
guest-home-tw[.]com
upinfo-guest-arrival[.]com
infosec-arrival-stay[.]com
guest-dash[.]com
prearrival-guest-app[.]com
guest-arrival-access[.]com
verifusrooms[.]com
confirmspaysoners[.]com
updguest-visions[.]com
preconfirm-stays[.]com
rooms-confirmsid[.]com
repayusconfrimars[.]com
staysguestapruvs[.]com
portal-guest-arrival[.]com
sites-updatesguest[.]com
finalcheksin[.]com
stays-preconfirms[.]com
verify-guestsdetails[.]com
travelexplore-tw[.]com
guestwestays[.]com
verifys-paysd[.]com
```

When I reported the domains, Cloudflare named the upstream host as AS214351 (`abuse@as214351.com`) -- a network tracked as abuse-tolerant, "bulletproof" hosting, [registered to "DEAVAU / Artur Vovk"](https://bgp.tools/as/214351) (and, until a rename last month, "FEMO IT Solutions" / Defhost). [Silent Push](https://www.silentpush.com/blog/google-impersonation-domains-iofa/) currently has that same ASN running a 100-domain Google-impersonation cluster, and [PhishEye](https://phisheye.com/blog/stayhook-hotel-booking-phishing-cluster) ties it to a wider "hotel-booking" phishing cluster they call "StayHook": fake Booking.com checkout pages, pre-filled with real reservation data, delivered over WhatsApp (as Sekoia also reported). So, different kit, same infrastructure, same playbook-ish.

---

Update (December the 15th): So far, Hostelworld has denied any breach, and keeps implying that the data leaked from individual properties -- hundreds of them, all at the same time. Yeah, right.

They did, however, edit their help article "[How can I stay safe online when I travel?](https://hwhelp.hostelworldgroup.com/hc/en-us/articles/7506930088348-How-can-I-stay-safe-online-when-I-travel)" today. It used to warn about "unsolicited emails from people posing as Hostelworld"; now it's "unsolicited emails or WhatsApps from people posing as Hostelworld, or the hostel".

| <img src="/files/hw-help-page-diff.jpg" alt="Side-by-side comparison of Hostelworld's 'How can I stay safe online when I travel?' help article: the current version warns about 'emails or WhatsApps' from people posing as Hostelworld or the hostel, while the October 2025 version only mentions emails" width="800"> |
|:--:|
| *The help article in October 2025 (right) and today (left).* |

Also today, Hostelworld's CEO of eight years, Gary Morrison, [stepped down with immediate effect](https://www.irishtimes.com/business/2026/12/15/hostelworld-ceo-steps-down-with-immediate-effect-after-eight-years/). What excellent timing! The announcement gives no reason, and doesn't mention any of this.
