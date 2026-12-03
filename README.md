# Missed call text back AI: what counts as a missed call, whose number the text comes from, and where CloseBot fits (plans and per-message costs inside)

Missed call text back AI gets sold as one product, but it's two jobs. The first is sending an SMS to someone who just called and got no answer. The second is handling the conversation when they reply. The first job is cheap and often already switched on inside the phone system you pay for. The second is where the monthly fees live. Ringzy puts both in its Pro plan at $99 a month. Aroha prices in New Zealand dollars: plans from NZ$79.99 a month, NZ$5 a month for a real number, NZ$0.59 a minute for calls.

Four things decide whether any of it works, and feature pages rarely spell them out: what the product counts as a missed call, how long it waits before sending, whose number the text appears from, and whether those texts burn through the SMS allowance you already pay for. CloseBot sits in one specific spot in that picture, and it's worth knowing which spot before you enter a card.

> **Quick pick.** If you already run GoHighLevel or HubSpot and want an AI agent handling the *reply*, start CloseBot on the Free plan: $0, 100 AI message responses a month included, $0.08 per message after that. If all you want is the first text to go out, CloseBot doesn't send it. Your CRM's own missed-call text back does that part.
> 👉 [See CloseBot's plans and per-message rates](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, and what each one actually buys

CloseBot sells conversation AI, not phone service. Its three plans differ mainly in who's paying the message bill and whether you're reselling.

| Plan | What you get | Message cost | Who it's for | Link |
| --- | --- | --- | --- | --- |
| **Free** | A custom AI agent, 100 message responses a month included | $0 up to 100; $0.08 per message beyond that | One-person businesses testing whether the AI can hold a text conversation | [Start on the CloseBot Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | Built for businesses running their own agents; message costs sit inside the subscription | No per-message charge; wallet-based overage protection if you pass your limit | Steady reply volume where metering every message is annoying | [See the Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | White-label client portal, re-billable costs, wallet top-ups funded by your clients | $0.012 per message, which you mark up and bill onward | Agencies selling done-for-you AI agents | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

The Free plan figure is published. Business and Agency are paid monthly subscriptions, and the public plans page doesn't display that monthly number, so read it on the subscription screen before you commit. Two costs sit outside the plan price either way: AI provider token usage, which CloseBot V2 doesn't cover and which you pay through your own API keys, and Agent Node billing, where unlocking the unlimited-tools mode moves you from "one message equals one segment" to token costs, so a single reply can consume several segments.

## What counts as a "missed call"? Three products, three answers

This is the first thing to check, because it decides who gets a text at all. "Nobody answered" sounds unambiguous until you look at voicemail.

| Product | Does a caller who leaves a voicemail get the text? | Edge cases worth knowing |
| --- | --- | --- |
| **Seglo** | No, not by default. You have to switch on **After voicemail** for each number | A hang-up within 3 seconds is treated as a misdial and skipped; a caller who hangs up during your greeting still gets the text |
| **Suede AI (Agent Studio)** | Yes. A call ending in voicemail still counts as missed | Busy lines and hang-ups while ringing count too; a call a Voice AI agent handled does not |
| **Interdatum** | The text goes out in the background at the same moment as the voicemail greeting, so the caller hears your greeting and gets the SMS | A call counts as missed after about 20 seconds of ringing, when a forwarded call isn't accepted with "1", or when it lands outside your forwarding hours |

Take a one-person plumbing outfit where every unanswered call rolls to voicemail. On Seglo's default settings, that caller gets nothing. Flip After voicemail on and they get the same text on the same schedule. Suede AI texts them without being asked. Interdatum does both at once.

All three agree on one exclusion: if a receptionist or Voice AI agent actually answered, it wasn't a missed call.

## When the text lands, and why the fastest send isn't always the best

Suede AI sends within seconds of the phone company reporting an unanswered call. Ringzy sends within seconds too. Seglo deliberately doesn't: it sends within 10 minutes, at a different moment each time, and never straight after the call.

That delay comes with a rule attached. If you call the person back and they answer, from any of your numbers or apps, the text is cancelled. If they call again and someone picks up, cancelled too. If they texted you in the meantime, or called again and left a voicemail, the text still goes.

Which design suits you depends on whether you can realistically pick up the phone in the next five minutes. A salon mid-colour can't, so seconds matter more there. A two-person clinic that returns calls between patients gets first crack at the lead, and a text arriving after you've already spoken is noise.

## Whose number does the text come from?

Four of the five products covered here send from your own business number, and the caller's reply lands in the same conversation your team already watches. Ringzy works differently. Its texts come from Ringzy's verified texting number and always open with "On behalf of [your business]". When the caller replies, Ringzy emails you the message and files it with the call in the dashboard, and you follow up from your own phone.

The difference is bigger than branding. A text from an unfamiliar number with a borrowed name on it reads like a notification. A text from the number the caller just dialled reads like the business. It also changes where opt-outs live: with your own number, a STOP reply attaches to your business, and every later send from that number has to respect it.

Ringzy's text-back is also a fallback rather than the main event. Its AI receptionist answers calls in under two seconds; the text only fires when a caller hangs up before the AI engages or the call falls outside your handling rules.

👉 [Open CloseBot's free plan and test the reply flow on your own CRM number](https://closebot.com/plans?fpr=li87)

## The cost nobody puts on the feature page

A text-back is an SMS. It gets billed and capped like one. Interdatum states it plainly: text-backs go out from your business number and count toward your included texts and your daily texting limit, exactly the same as messages your team types. Hit that daily cap and outgoing texts pause, including the ones you send by hand.

Aroha has a different gate. Texting unlocks only after your account has paid NZ$20 in total on pay-as-you-go, or immediately on any plan. That NZ$20 threshold exists so a brand-new number can't be used for bulk blasts on day one. Its numbers cost NZ$5 a month, calls are NZ$0.59 a minute on pay-as-you-go, and plans start at NZ$79.99 a month. Those are NZD, so don't line them up against Ringzy's $99 without converting.

CloseBot's billing is per message too, which is the number to watch if you expect long conversations. On Free, every AI response past the first 100 costs $0.08. A four-message exchange with one caller is four responses.

👉 [Check CloseBot's current per-message rates and free-plan ceiling](https://closebot.com/plans?fpr=li87)

## When it won't work at all

Some of these you can fix before you buy. Some you can't.

- **Landlines.** A caller phoning from a landline can't receive a text. Every product here skips them. Nothing solves this.
- **A number that can't text.** Seglo won't even let you flip the switch; it shows "Needs a number that can text." If your only business line is a landline, sort the number out first.
- **Hang-ups within 3 seconds.** Usually a misdial, and Seglo treats it that way.
- **Withheld numbers.** Interdatum skips blocked or unknown caller IDs; Suede AI skips hidden numbers and logs the reason.
- **Anyone who replied STOP.** Permanent across every product listed.
- **The switch is off.** Interdatum and Aroha both ship with text-back disabled. You have to turn it on yourself. Plenty of accounts sit there thinking they're covered.
- **US numbers without A2P 10DLC.** Registration is a prerequisite for sending, not an optional extra. Suede AI routes US texts through your registration; GoHighLevel sub-accounts need at least one registered or verified sending number or the text silently fails.

## How the five compare on the things that decide it

| Product | Send timing | Voicemail triggers a text? | Sending number | Repeat-caller cap | Published price |
| --- | --- | --- | --- | --- | --- |
| **Ringzy** | Within seconds | Not specified | Ringzy's verified number, "On behalf of" prefix | Not specified | Pro $99/mo; Enterprise not published; 7-day trial |
| **Aroha** | A moment after the call drops | Not specified | Your business number, or Aroha's texting number signed with your name where local numbers can't text | Two calls in a few minutes get one text | Plans from NZ$79.99/mo, NZ$5/mo number, NZ$0.59/min |
| **Interdatum** | At the same time as the voicemail greeting | Yes, that's the definition | Your business number | One per caller per 24 hours | Not published |
| **Seglo** | Within 10 minutes, randomised | Only with After voicemail on | Your business number | One per caller per day | Not published |
| **Suede AI** | Within seconds | Yes | Your business number | One per caller per 30 minutes | Not published |

Three different cap designs sit in that column, and they aren't equivalent. One text per 24 hours, one per calendar day, and one per 30 minutes produce different outcomes on a busy Saturday.

## Where CloseBot fits, and where it doesn't

CloseBot is the reply layer. Its documentation covers AI agents, message responses, knowledge libraries and CRM sources, with native integration into HubSpot and HighLevel. There's no phone number product in it and no call-handling feature. So the missed-call trigger and the first outbound SMS come from the CRM it's connected to: GoHighLevel's built-in Missed Call Text Back, or a Call Status workflow filtered to incoming calls with a status of No Answer or Voicemail. A webhook then hands the conversation to CloseBot from the caller's first reply.

Run CloseBot against the four dimensions above and it inherits all of them. Timing is whatever your CRM's setting does. Whether voicemail callers get a text depends on which statuses you filter on, and both No Answer and Voicemail are selectable. The sending number is yours, inside the sub-account, which has to be A2P-registered. The repeat-caller cap is your workflow's job; the native missed-call setting fires on every missed call, so a client who calls three times gets three texts unless you build the workflow version with a wait step.

One consequence follows. If the caller never replies, there is nothing for the AI to answer, and CloseBot can't rescue that lead. It turns a one-line apology into a booking conversation; it doesn't make the apology happen.

## Which setup to pick

**You only want the text to go out.** CloseBot isn't the tool for this. Use the missed-call text back built into your CRM or phone system, and check two things first: whether voicemail callers are included by default, and what the repeat-caller cap is. A one-line business with a mobile number and no CRM gets most of the value from the cheapest option that sends from its own number.

**You're on GoHighLevel or HubSpot and the reply is the problem.** Start CloseBot on Free. A hundred AI responses a month covers roughly 25 to 30 conversations, which is more than most single-location service businesses miss. Move to Business when you pass that and don't want to watch a meter.

**You're an agency building this for clients.** The Agency plan's $0.012 per message is designed to be marked up and re-billed through the client portal, with client wallets funding the usage.

**You're budget-sensitive and in New Zealand or Australia.** Aroha's NZ$20 lifetime threshold is a low bar to clear before texting unlocks, and its browser test calls cost nothing.

Three things to confirm before you pay anyone: that the number you'll send from can actually send SMS, that US numbers are A2P 10DLC registered, and that the text-back switch is genuinely on rather than sitting at its default. Two of the products here ship with it off.

👉 [Compare CloseBot's Free, Business and Agency plans before you pick one](https://closebot.com/plans?fpr=li87)
