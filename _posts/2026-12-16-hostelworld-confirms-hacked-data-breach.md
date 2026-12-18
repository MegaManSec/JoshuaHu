---
layout: post
title: "Yep, Hostelworld was hacked (and no, it wasn't the hostels)"
tags: [security, hostelworld]
description: "Hostelworld has told its properties that somebody exploited a weakness in Hostelworld's own systems on December the 10th and got guests' booking details. On the morning of the 15th, their customer service was still pointing at the hostels."
---

I was right: Hostelworld was hacked.

Yesterday morning, at 11:17 AM, Hostelworld told me that their investigation "has not identified Hostelworld's systems as the source". Now I'm reading an email that they've sent to their properties, which says that somebody "exploited a Hostelworld IT security weakness". Lol.

For context: yesterday, [I wrote about](https://joshua.hu/hostelworld-data-breach-hacked-whatsapp-scam) the WhatsApp scam messages that Hostelworld guests all over the world have been getting since Thursday, with their real name, the real hostel they booked, and the exact dates of their stay. My guess was that the data came from Hostelworld itself, and not from hundreds of completely unrelated hostels which all happened to get hacked at the same time. Hostelworld, on the other hand, kept implying that it was the hostels.

Anyway, here's the email:

```
Dear Partner,

We are writing to make you aware of a recent data security incident that
impacted guest bookings at your property.

What happened?
On Thursday 10th December an unauthorised third party exploited a
Hostelworld IT security weakness connected to guest bookings.
Following technical assessment of our logs by our IT security team, once the
issue was identified the security weakness was resolved within hours.

What information was affected?
For affected guests, the information accessed was limited to:
Their name, email address and phone number.
The date of their booking and the property booked.
Importantly, no passwords, profile photographs, activity data or additional
profile information were compromised. To be clear, no payment or banking
details were involved.
```

"A *Hostelworld* IT security weakness". Not some hostel's front desk, not a channel manager, and not a receptionist who opened the wrong attachment. Hostelworld. Surprise!

The data matches, too: name, email address and phone number are exactly what the scammers' fake payment page came pre-filled with, and the property is right there in their WhatsApp messages. Those messages also have the exact arrival *and* departure dates, though, which Hostelworld's email boils down to "the date of their booking".

It goes on:

```
What does this mean for your hostel?
The principal risk arising from this incident is that guests may receive
unsolicited or fraudulent emails or text messages purporting to be from
Hostelworld or from your hostel.
Guests may contact you about this.
```

Guests *may* receive messages? They've been receiving them since Thursday! And guests *may* contact the hostels about it? By Sunday, hostels were already telling me about it.

And the rest of it:

```
As a precaution, we would ask you to remind your team that:
Hostelworld and property partners never request urgent payment details via
WhatsApp or email messages.
If a guest tells you they have received a suspicious message, please advise
them not to click on any links, open attachments or provide personal
information, and to contact the Hostelworld Help Centre.
If a guest has clicked an unsolicited link, please advise them to check
their bank and card statements for anything they don't recognise, and to
tell their bank straight away.
Please be cautious of any message claiming to be from Hostelworld that asks
you to verify your account or change bank details. Do not click on links or
reply. Contact your account manager to verify.

What action has been taken?
In compliance with our statutory obligation, we have notified impacted
guests directly.
We have also advised the Irish Data Protection Authority of the incident and
provided detail of the security measures implemented to mitigate future
risk.

Hostelworld has implemented additional security measures, enhanced
monitoring and further safeguards to help prevent similar incidents
happening again.

We take the protection of personal information seriously and sincerely
regret that this incident has occurred. Should you have any questions or
concerns, please contact your account manager.

Thank you for your understanding and we regret any inconvenience this has
caused.
```

Yes, do tell your guests to contact Hostelworld's support. We'll get to what they've been saying in a moment.

Guests have now started getting an email, too, from `noreply@email.hostelworld.com`. It's pretty much the same thing:

```
We are writing to make you aware of a recent data security incident that
impacted your booking.

What happened
On Thursday 10th December an unauthorised third party exploited a
Hostelworld IT security weakness connected to your booking.
Following technical assessment of our logs by our IT security team, once the
issue was identified the security weakness was resolved within hours.

What information was affected?
The information accessed was limited to:
• Your name, email addresses and phone number.
• The date of your booking and the property booked.
Importantly, no passwords, profile photographs, activity data or additional
profile information were compromised. To be clear, no payment or banking
details were involved.

What does this mean for you?
The principal risk arising from this incident is the possibility of you
receiving unsolicited or fraudulent emails or text messages purporting to be
from Hostelworld or the hostel property you booked.
As a precaution, we would encourage you to remain vigilant and remind you
that:
• Hostelworld and property partners never request urgent payment details via
  WhatsApp or email messages.
• If you receive a message that appears suspicious, please do not click on
  any links, open attachments or provide personal information.
• If you have clicked an unsolicited link, check your bank and card
  statements for anything you don’t recognise, and tell your bank straight
  away if you spot something.
If you are unsure about the authenticity of a communication, please check
our guides on staying safe online: What should I do if a hostel contacts me
on WhatsApp? – Hostelworld Help Centre and How can I stay safe online when I
travel? – Hostelworld Help Centre.

What action has been taken?
Hostelworld acted swiftly to identify and resolve the issue and has since
implemented additional security measures, enhanced monitoring and further
safeguards to help prevent similar incidents happening again.
We have advised the Irish Data Protection Authority of the incident and
provided detail of the security measures implemented to mitigate future
risk.
We take the protection of your personal information seriously and sincerely
regret that this incident has occurred. Should you have any questions or
concerns regarding your personal data, report anything suspicious to us
directly here: Submit a request – Hostelworld Help Centre.
Thank you for your understanding and we regret any inconvenience this has
caused.

The Hostelworld Team
```

Same "within hours", and still not a word about *when*. But now they also "acted swiftly to identify and resolve the issue". Swiftly? The scam messages started on Thursday, one of their own security engineers had no idea about it on Sunday night, and on Tuesday morning their customer service was still telling me that it wasn't them (more on both of those below).

And again, there's only a "possibility" of getting a scam message. There's nothing about the fact that people have already been getting them for days, which is something I'd want to know if I'd just been asked to "confirm" my booking.

"The principal risk" is a funny one, too. Somebody out there has people's names, phone numbers and email addresses, along with where they'll be staying, and on which days. I can think of plenty of other scams to run with that, and a few things worse than scams.

---

So, reading that, you'd think that their security team caught this on Thursday the 10th and had it fixed within a few hours, right? That's how I read it the first time, too.

Read it again, though. It was *exploited* on the 10th, and it was fixed "within hours" of being *identified*. When was it identified? They don't say. Within hours of .. what, exactly?

Because here's what I saw. On Sunday the 13th, at 9:28 PM (all times CET), *three days* after the hack, I messaged one of Hostelworld's security engineers on LinkedIn, saying that I was looking into a leak of information from Hostelworld. The reply:

> Hey Joshua, mind giving me a bit of context?

So I gave them the context: completely separate properties, all around the world, whose guests are getting targeted scam messages with the fine details of their Hostelworld bookings. I sent over a bunch of Reddit threads about it too, and suggested that "it might be worth initiating an incident". At 11:10 PM, they told me to send everything I had to security@hostelworld.com, and:

> I'll start an investigation on our side

*Start* an investigation. On Sunday night. Into something which happened on Thursday. They clearly had no clue what I was talking about (which isn't necessarily their fault; if somebody else there did know, they hadn't bothered to tell their own security engineer).

So, on Monday, December the 14th, at 1:48 AM, I emailed the whole thing to their security team: what the messages look like, what data the attackers must have, the phishing domains, the Reddit threads, and why all of it points to Hostelworld and not to individual hostels. The response? Nothing.

So either Hostelworld already knew, and didn't tell the people whose job it is to deal with it, or nobody had noticed a thing until people started complaining. My money is on the second one. And it's not just me being pedantic: under the GDPR, a company has 72 hours to report a breach to the regulator, counting from when it becomes aware of it. That makes the date they left out a fairly important one.

---

This is the bit that really annoys me, though. This is from Hostelworld's customer service, *yesterday morning* (Tuesday the 15th), at 11:17 AM:

| <img src="/files/hw-customer-service-email.png" alt="Email from Hostelworld Customer Service, dated December 15, 2026, 10:17 GMT, saying booking information can potentially be obtained from an accommodation's own systems or third-party channel managers, and that 'our investigation has not identified Hostelworld's systems as the source' (agent's name redacted)" width="800"> |
|:--:|
| *It's not us, it's the hostels. Probably. Who knows!* |

> Booking information can potentially be obtained through channels outside Hostelworld, including an accommodation's own systems or third-party channel managers used by properties to manage reservations. Hotels and hostels themselves are also frequently targeted by phishing attempts designed to obtain staff credentials or reservation information.
>
> We cannot therefore confirm how the sender obtained the information they used, but our investigation has not identified Hostelworld's systems as the source.

That's five days after they got hacked, and more than a day after I'd sent their security team everything on a silver platter. And they were *still* telling people that it could be the hostels: small businesses, who did nothing wrong here, and who are the ones that have to deal with the angry guests. Guests blame the hostels, while the hostels frantically look for a leak from their side -- literally chasing wild geese, because they're being blamed not only by guests, but also by Hostelworld.

And it wasn't just me. Properties which had emailed Hostelworld about this got the same thing: they'd investigated, they'd found nothing, and they implied that it was the property's own fault. Some of those replies even came from the "Data Protection Officer". Sounds serious, right? Nope: it was the same person who answers the normal customer service emails. `dataprotectionofficer@hostelworld.com`, which is the address that Hostelworld's own [data protection notice](https://www.hostelworld.com/legal/security-privacy/) tells you to contact, just opens a Zendesk ticket, which then gets answered by .. normal customer service.

So, either the investigation really hadn't found anything by yesterday morning, or it had, and customer service was sending this out anyway. I honestly don't know which one is worse. I don't blame the person who replied to me, who was presumably just told what to say; I'd love to know who told them to say it, though.

**Update (December the 17th):** customer service wrote back again:

| <img src="/files/hw-customer-service-followup.png" alt="Email from Hostelworld Customer Service, dated December 17, 2026, 10:06 GMT, saying that when they last wrote, their logs showed no evidence of unauthorised access on Hostelworld's own systems, and that their investigation has since identified a security incident on Hostelworld systems (agent's name redacted)" width="800"> |
|:--:|
| *It was us. Definitely. Now we know!* |

> When I last wrote to you, our logs showed no evidence of unauthorised access on Hostelworld's own systems, and our understanding at the time was that there was a possibility the activity could be linked to data breaches affecting several channel managers [...]

So the investigation really hadn't found anything by Tuesday morning, five days after the hack. If they then fixed it "within hours" of finding it, the hole was presumably open until Tuesday.

---

And then there's the rest of yesterday, because apparently all of that wasn't enough.

They edited their help article, "[How can I stay safe online when I travel?](https://hwhelp.hostelworldgroup.com/hc/en-us/articles/7506930088348-How-can-I-stay-safe-online-when-I-travel)", which now warns about WhatsApp messages, and about people posing as "the hostel". It doesn't mention why they'd suddenly need to add that, of course.

| <img src="/files/hw-help-page-diff.jpg" alt="Side-by-side comparison of Hostelworld's 'How can I stay safe online when I travel?' help article: the current version warns about 'emails or WhatsApps' from people posing as Hostelworld or the hostel, while the October 2025 version only mentions emails" width="800"> |
|:--:|
| *The help article in October 2025 (right) and now (left).* |

Then, the CEO quit. lol. lmao, even. Gary Morrison, after eight years, [stepped down with immediate effect](https://www.irishtimes.com/business/2026/12/15/hostelworld-ceo-steps-down-with-immediate-effect-after-eight-years/) yesterday morning: "I believe that now is the right time for me to step aside". Is it related? No idea. The Irish Times talks about the falling share price and an earnings warning from October, and doesn't mention a breach at all. But of all the days to pick!

And to top it all off, the security engineer un-added me on LinkedIn yesterday evening. WTF!? I was trying to help!

---

So, all of that in order (times are CET):

- **Thursday, December the 10th:** somebody exploits the "weakness", according to Hostelworld.
- **Thursday the 10th, evening:** the first known WhatsApp message reaches a guest.
- **Friday the 11th, 2:40 AM:** that guest reports it to Hostelworld's customer service, who reply that afternoon that they'll be "investigating the message you received fully".
- **Saturday the 12th:** the first Hostelworld-lookalike domains get registered.
- **Sunday the 13th, 9:28 PM:** I message one of Hostelworld's security engineers on LinkedIn, who asks for "a bit of context".
- **Sunday the 13th, 11:10 PM:** "I'll start an investigation on our side".
- **Monday the 14th, 1:48 AM:** I email everything I have to their security team. Nothing.
- **Monday the 14th, 10:12 AM:** customer service tells that guest that "the Hostelworld platform and systems have not been compromised", and that they've had the hostel change its passwords.
- **Tuesday the 15th, 1:24 AM:** I publish [the first post](https://joshua.hu/hostelworld-data-breach-hacked-whatsapp-scam).
- **Tuesday the 15th, morning:** the CEO steps down, with immediate effect.
- **Tuesday the 15th, 11:17 AM:** customer service tells me that their investigation "has not identified Hostelworld's systems as the source".
- **Tuesday the 15th, evening:** the security engineer un-adds me on LinkedIn, and I get to read the email which says that it was Hostelworld after all.
- **By Wednesday the 16th:** guests have started getting emails from Hostelworld about it, too.
- **Thursday the 17th, 11:06 AM:** customer service writes again: it was "a vulnerability" on Hostelworld's systems after all.

---

So, what we still don't know:

- When did they actually find out?
- How many guests were affected, and how far back do the bookings go?
- What was the "weakness"?

I also (probably) got something wrong: in the first post, I guessed that some customer-support account had been compromised or bribed, because that's how these things usually go. "Exploited a Hostelworld IT security weakness" sounds more like a plain old vulnerability, and customer service now calls it exactly that. But what would I know, I'm just an alleged security expert :-).

If you're a guest: ignore the messages, and if you did put your card details in, call your bank and get the card cancelled. Your name, email address and phone number are out there now, so expect more of these, and not just on WhatsApp.

If you're a hostel, well.. I don't know. Get ready for guests to show up in the future saying "I already paid?!", and have to explain to them that Hostelworld leaked their information, and they got scammed.

Anyway, the email from customer service, the one telling me that it wasn't them, is signed off with Hostelworld's slogan: "All day, all night, all over the world."

Indeed.
