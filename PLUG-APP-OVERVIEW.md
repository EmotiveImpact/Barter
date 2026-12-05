# Plug: application overview and handover

> **Purpose of this file.** A self-contained brief of the Plug app for another AI agent (or developer) that is merging Plug with a different application. It covers what Plug is, who uses it, its vocabulary, flows, screens, data model, business rules, design system, decisions already taken, ideas already rejected, and what is still open.
>
> **Status as of 4 December 2026:** concept and high-fidelity clickable mockups only. **There is no production code, database or API yet.** Everything under "Data model" and "Integration notes" is a proposed design derived from the mockups and decisions, not an existing implementation.
>
> **Language:** British English. Currency GBP (£). Launch market: United Kingdom (sample area Peckham, London SE15).

---

## 1. Plug in one paragraph

Plug is a local, community-driven exchange app (a "hood Gumtree") where neighbours declare what they have to hand (space, a vehicle, free time, a skill, tools, some cash) and team up in small, short-lived **crews** to complete paid or swapped jobs called **asks**. Its core belief is that most people undervalue what they are sitting on: being home all day, owning a big garage or being able to walk away from a bad deal is worth money to someone nearby. Plug's job is to (1) show you where you fit, (2) put the right open slot in front of you, and (3) make the deal safe enough to say yes to someone three streets away. It settles in cash or in Plug credits, builds reputation through vouches, and launches with a seasonal campaign called **25 Days to Breadmas**.

Positioning line: *"What are you sitting on?"* Find your place, link up locally, get paid in cash or in kind.

---

## 2. Background and positioning

- **Origin.** The founder's idea: ahead of Christmas, ask people to comment what they have access to (storage, a van, a big garden, a trade card) and combine those into small businesses or deals. Canonical example: someone with 5,000 plastic chairs plus someone with a van plus an engraver becomes a wedding chair hire business.
- **Year-round, not seasonal.** Plug is a way to make money all year. Christmas is just the first, most urgent moment. Seasonal campaigns ride money moments: Breadmas (December), "Skint January", spring clear-outs, summer weddings and festivals.
- **Three layers of value** (agreed framing):
  1. **The quiz ("Find your place") is the hook.** Shareable, cheap, viral.
  2. **The board / Home feed is the marketplace.** A local market for things people do not usually list: time, space, presence, a van, access.
  3. **Crews are the real prize.** When Plug assembles a lasting micro-business (the chair hire example) it acts like a venture studio for the area and could take a small agreed stake.
- **What Plug is not:** not a personality test, not a generic classifieds board, not a gig-economy app with one worker per job. The unit of work is a multi-person crew.

---

## 3. Users

### 3.1 Launch segments

| Segment | What they have | What they want |
| --- | --- | --- |
| **Stretched locals** (parents at home, shift workers, students, people between jobs) | Time, presence, a spare room or garden, local knowledge | £50 to £500 extra before the 25th without a second job |
| **Sitters on stuff** (garage full of stock, idle van, old tools) | Assets that cost space and earn nothing | Turn dead stock into cash or a little business |
| **Hustlers and builders** (side-project people, small traders, creatives) | Ideas, skills, ambition | Partners and resources they cannot afford outright |

The magic happens when all three meet: the hustler spots that the chair hoarder and the van driver are a wedding hire business.

### 3.2 Platform roles (system level)

| System role | Description |
| --- | --- |
| **Visitor** | Not signed up. Can see live asks on Welcome before any sign-up ("show demand before asking for anything"). |
| **Member (unverified)** | Signed up, may have done Find your place. Can browse, cannot join or start a crew. |
| **Member (ID checked)** | Passed KYC. Can take slots, start asks, pay and get paid. Shows an "ID checked" badge. |
| **Ask starter** | Any verified member who creates an ask (in the mockups: Grace). Declares contents and funds the ask. |
| **Crew member** | A verified member who has filled a slot on an ask. |
| **Admin / moderator** | Plug staff. Removes listings, handles reports and disputes, pauses money. Not yet designed in the mockups. |
| **Sponsor** | A business that pays for Breadmas boosts and campaign visibility. Shown as [SPONSOR]. |

Users must be **18+**.

---

## 4. Vocabulary (use these terms consistently)

| Term | Meaning |
| --- | --- |
| **Plug** | The product. UK slang for the person who can get you something. |
| **Ask** | A request for a job, posted by an ask starter, with a set of role slots, a time window, a price (cash or credits) and declared contents. Example: "Store 40 boxes for the St Giles toy drive, Tue 1 to Sun 20 Dec, £60 or 80 credits." |
| **Slot** | One role an ask needs filled (for example Holder, Mover). Each slot is open, filled by a named member, or "fits you". |
| **Crew** | The 2 to 5 members who fill an ask's slots. Short-lived: forms around one ask, does it, gets paid, disbands. |
| **Crew room** | The shared space for a crew: timeline, messages, voice notes, task list, and the decision bar that locks the deal. |
| **Role** | Where a member fits in the local ecosystem. Five roles (below). A member has a lead role plus a mix. |
| **Find your place** | The onboarding step (formerly the "Find Your Power quiz") where you tap what you have and it names your role. |
| **Your place card** | The shareable card showing your role, area and what you are good for. Never shows your address. |
| **Holdings / "what you've got"** | The assets and availability a member declares (garage, In by day, Evenings, Ladder and drill). Each can be shown to crews or hidden. |
| **Deal** | The agreed terms for an ask: cash or credits, the payment schedule, cancellation terms. Locked when all crew members agree. |
| **Handover** | The physical exchange (drop-off or collection). Verified by a four-digit code and contents photos. |
| **Handover code** | A four-digit code both parties see; the arriving person reads theirs out first to prove identity. |
| **Declared contents** | What the ask starter says is in the boxes or goods, chosen from a fixed list. Mandatory before posting. |
| **Contents check** | At handover, the receiver opens some boxes, photographs inside and ticks that it matches the declaration. |
| **Vouch** | A tag one crew member gives another after a job: On time, Careful with stuff, Easy to deal with, Would crew again. Replaces written reviews. |
| **Trust ledger** | A member's record: vouches, crews done, handovers on time, people who asked them back, disputes. |
| **Credits (Plug credits, "cr")** | An in-app unit earned by doing jobs and spent on other asks. Intended to be earn-only and non-cashable. |
| **Plug fee** | Plug's cut on paid asks. Currently drawn as 3% on card, waived for bank transfer (see money rules, under review). |
| **Boost** | Pins an ask to the top of Home for 48 hours. Free during Breadmas (paid for by a sponsor), paid later. |
| **Briefing sentence** | The signature UI pattern: one plain sentence about your street with live facts in dark text and joining words in grey. |
| **Breadmas / 25 Days to Breadmas** | The Christmas launch campaign, an advent calendar for side money, opening Monday 30 November 2026. |
| **Tally** | A campaign scoreboard: "The community has made £X so far". Self-reported, never presented as audited. |

### 4.1 The five roles

| Role | What it means | Typical holdings | Example job |
| --- | --- | --- | --- |
| **Holder** | Has space and/or presence; keeps things safe, lets people in | Garage, loft, spare room, home by day, tools | Store 40 boxes; take in parcels for six flats |
| **Mover** | Has wheels and/or muscle | Car, van, bike, strong arms, evenings | Van run with the boxes; flat move |
| **Maker** | Has a skill or makes things | Fixing, cooking, building, engraving | Build 12 market stalls |
| **Connector** | Knows people, organises | Group chats, community ties, coordination | Organises the toy drive; parcel scheme for a block |
| **Backer** | Has some cash to put behind a crew | Spare money | Funds stock for a venture |

Earlier archetype names from the quiz concept (The Anchor, The Stockist, The Wheels, The Walker, The Wrangler, The Plug) were folded into these five roles. The underlying idea, reframing a perceived negative as an asset, survives in copy (for example "you're the one a crew can't start without").

---

## 5. Core loop

```
Find your place ──> Spot an ask that needs your role ──> Take a slot ──> Crew forms
      ^                                                                    │
      │                                                                    v
  Reputation <── Vouch <── Paid / credited <── Handover (code + photos) <── Lock the deal
      │
      └── more vouches make strangers' offers worth accepting (feeds back into "spot")
```

Concept-doc version, five steps: **Declare** what you have, **Get spotted**, **Combine** into a crew, **Deal** (cash, swap or profit split), **Vouch**. Plug's own job is steps 2 and 3: spotting value people cannot see in themselves and introducing the right people.

Four product rules that fall out of the loop:
1. **Show demand before asking for anything.** Welcome shows real asks before sign-up.
2. **Match on role, not category.** Home shows asks with a slot your role fills.
3. **Money is never sent person to person.** It is held and released on handover (by a regulated payments provider, see section 9).
4. **Every crew ends with a vouch**, so reputation builds without anyone writing reviews.

---

## 6. Key user journeys

Sample cast used throughout the mockups (all fictional): **Edem** (the viewer, Holder, Peckham), **Grace Okafor** (Connector, runs the St Giles toy drive, ask starter), **Kemi Adeyemi** (Mover, has a van), **Tom R.** (Maker, market stalls), **Amara D.** (Connector, parcels scheme).

### 6.1 Join
1. **Welcome.** See "14 neighbours need a van, some space or spare hands this week" and a live ask card before signing up. Toggle "This week" / "Breadmas".
2. **Find your place.** Tap tiles for what you have (Space, Wheels, In by day, Evenings, Strong arms, A skill, Tools, Some cash). Role mix bars update live; the lead role is named in the centre.
3. **Your place.** A card names your role ("Edem, you're a Holder"), with your secondary mix (Holder · Connector · Mover), a share link (plug.app/edem), and on its back what that role does in a crew. Shows "6 crews within a mile are missing a Holder right now".
4. **ID check.** Photo ID, five-second video selfie, confirm your street. Each step one tap. Finishing adds the "ID checked" badge. "Later" is allowed: you can browse unverified but not join a crew.

### 6.2 Take a slot (supply side)
5. **Home.** Briefing sentence ("3 crews near you are missing a Holder. Your garage could make £175 before Breadmas."), your earnings strip, then a focus stack of asks that need your role. Take the slot or skip to the next card.
6. **Ask detail.** Photo header, declared contents chip ("Toys inside, photo-checked"), the ask starter's trust line, who is in and who is missing, cash or credits option, and how the held money is released.
7. **Crew room.** Opens once slots fill. Timeline of key dates (formed, drop-off, collection), messages and voice notes, a "before Tuesday" task list, and a decision bar: "Ready to lock it in? Grace puts £100 into Plug. Nobody's charged until all three agree."

### 6.3 Start an ask (demand side)
8. **Start an ask.** Fill in one sentence with tappable blanks: "I need [some space] for [40 boxes] and [a van] from [Tue 1 Dec], and I can pay [£60]." The slots the ask needs appear as you fill it. Optional Breadmas boost.
9. **Review and pay.** Declare what is in the boxes (Toys, Clothes, Books, Kitchen stuff, Furniture, Sealed food; mandatory), choose bank transfer, card or credits, see the fee and the total. "Nothing's charged until someone joins."

### 6.4 Deal and deliver
10. **Deal.** Pick cash or credits and see the payment schedule and cancellation terms. Example cash schedule: Grace puts £100 in today; Holder gets £20 at drop-off (Tue 1 Dec) and £40 at collection (Sun 20 Dec); Kemi gets £40 for the van at drop-off. Free to cancel until Mon 30 Nov 6pm; no handover means held money goes back.
11. **Book handover.** Day chips and a time picker against the other person's availability ("Kemi is free on 4 of these"). The booked slot reads as day, start, end (job length about 20 minutes). Reminder an hour before.
12. **Handover.** Live tracker (On the way, Arrived, Checked, Done). Four-digit handover code; the other person reads theirs first. Open three boxes, photograph inside, tick "Matches what Grace declared". If something undeclared or banned is inside: do not take it, tap the warning, and the money is paused. Completion summary shows codes matched, photos sent and payments released.
13. **Paid and vouch.** "£20 is on its way. £40 more when the boxes leave on 20 Dec." Payout date and bank account shown. Then tap vouch tags for each crew mate.
14. **You (profile).** Record sentence ("Since October you've done 4 crews, earned £145 and 18 credits, and 12 neighbours vouch for you"), stats (handovers on time, asked back, disputes), vouch counts by tag, past crews, holdings with show or hide toggles, and a money ledger (cash paid out, credits balance, line items).

---

## 7. Screens (current design: version C, 14 screens)

Live clickable mockup: [Plug: the app](https://claude.ai/artifact/Xurf5PMf6pN8L4vyuH7WkY) (Design canvas, 390 × 844 phone artboards). Walkthrough video: `/mnt/project-files/plug-app/plug-walkthrough.mp4` (85 s, portrait, taps through all 14 screens).

| # | Screen (file) | Purpose | Key elements and interactions |
| --- | --- | --- | --- |
| 1 | Welcome (`Main`) | Show street demand before sign-up | Area pill; illustrated street; live dot "14 asks live near you"; This week / Breadmas toggle; briefing headline; one ask card; "Find your place" CTA; "I already have an account" |
| 2 | Find your place (`Place`) | Declare holdings, derive role | 8 tiles orbiting your avatar; tap toggles; live "Leaning: Holder"; role mix bars for all five roles; CTA "See where I fit · 3 picked"; Skip |
| 3 | Your place (`Card`) | Name your role, prompt sharing | Flippable card (front: role sentence, mix, share link; back: what a Holder does); crews waiting for your role; CTA "Next, a quick ID check" |
| 4 | ID check (`Verify`) | KYC | Three steps (Photo ID, Video selfie, Your street) each Start then Done; success state with ID checked badge; "Checked securely by [ID PARTNER]"; Later |
| 5 | Home (`Home`) | Match you to open slots | Deep-cobalt top with greeting and briefing sentence; earnings strip (£145 earned, 4 crews, 12 vouches); focus stack of asks with ghost cards behind; slot row; "Take the Holder slot" / skip; floating nav |
| 6 | Ask (`Ask`) | Decide whether to join | Photo header; contents chip; ask starter trust line; description; slot list with "Fits you"; cash £60 / 80 cr toggle; held-money line; "Take the slot" then "Open the crew" |
| 7 | Crew room (`Crew`) | Coordinate and agree | Avatars; dated timeline; messages; voice note player; tickable tasks with owners; message composer; decision bar "Review the deal" |
| 8 | Start an ask (`Post`) | Create demand | Fill-in sentence with tappable blanks cycling options; auto-generated slot list; reach estimate; Breadmas boost card; CTA to Review and pay |
| 9 | Review and pay (`Pay`) | Declare contents, pick payment | Summary; contents chips (mandatory); payment methods (Bank free, Card +3%, Credits with balance check); breakdown and total |
| 10 | Deal (`Deal`) | Lock terms | Cash vs credits options ("Worth more" badge on credits); "How the money moves" schedule; cancellation terms; "Agree and lock in" |
| 11 | Book handover (`Book`) | Schedule the exchange | Counterparty card; day chips (free/unavailable); time slots 16:00 to 19:30; joined day/start/end bubbles; Confirm, then Change |
| 12 | Handover (`Handover`) | Verify identity and contents | Four-stage tracker; ETA card; handover code 4 8 1 7; counterparty trust card; three box photo slots; match tick; "Something else inside?" warning; completion summary |
| 13 | Paid and vouch (`Done`) | Close the loop | Big released amount; next payment; payout date and reference (PLG-2817); vouch tags per crew mate; "Send N vouches" |
| 14 | You (`You`) | Reputation and money | Tabs Record / My stuff / Money; record sentence; stats; vouch tag counts; crews list; holdings with visibility toggles; cash and credits balances; ledger |

**Navigation:** a floating white pill with Home, Crews and You, plus a separate cobalt "+" button to start an ask. Explore was folded into Home (an earlier five-tab version had Home, Explore, Post +, Crews, You).

Screens not yet designed but implied: sign-up and login, notifications, crew list (Crews tab), search/explore within Home, settings, report and dispute flow, admin tools, cash-out / payout setup, banned items list.

---

## 8. Proposed data model

Proposed, derived from the mockups. Names are suggestions; adapt to the host application's conventions. Every entity should carry `id`, `created_at`, `updated_at`.

### 8.1 Entities

**User**
- `first_name`, `last_name` (only first name and initial shown to neighbours)
- `area_label` (for example "Peckham"), `postcode_district` (for example "SE15"); full address private
- `kyc_status`: `not_started | pending | verified | failed` (+ provider reference)
- `lead_role`: Role; `role_scores`: map Role to integer (from Find your place)
- `avatar_colour` (each person gets one bold colour; the viewer's own is always green)
- `joined_at`, `is_18_plus` confirmation
- payout account reference (held by the payments provider, never raw bank details)

**Role** (enum): `Holder | Mover | Maker | Connector | Backer`

**Holding** (what a user has to hand)
- `user_id`, `type` (enum: `space | wheels | daytime | evenings | arms | skill | tools | cash`, extensible)
- `label`, `detail` (for example "Choumert Road · fits about 40 boxes", "Monday to Friday, 9 to 5")
- `role_weights` (map Role to integer; drives role scoring)
- `visible_to_crews`: boolean

Find your place scoring as built: Space → Holder 3; Wheels → Mover 3; In by day → Holder 2, Connector 1; Evenings → Connector 2, Mover 1; Strong arms → Mover 2, Maker 1; A skill → Maker 3; Tools → Holder 2, Maker 1; Some cash → Backer 3. Lead role is the highest score. This is a placeholder heuristic.

**Ask**
- `starter_id` (User), `title`, `description`
- `thing` (what it is for, for example "40 boxes"), `need` (for example "some space")
- `area`, `distance` computed per viewer
- `window_start`, `window_end` (for example 1 to 20 Dec)
- `constraints` (free text tags, for example "dry and lockable", "needs a plug socket")
- `price_cash_pence` (nullable), `price_credits` (nullable), `is_swap` boolean
- `declared_contents`: list of ContentCategory (mandatory for goods)
- `campaign_id` (nullable, for example Breadmas), `boosted_until` (nullable), `boost_sponsor_id`
- `status`: `draft | open | crew_complete | deal_locked | in_progress | completed | cancelled | disputed`

**ContentCategory** (enum, initial list): `toys | clothes | books | kitchen | furniture | sealed_food`. Plus a **banned list** (draft: weapons, drugs, cash, stolen goods, anything alive, anything perishable).

**Slot**
- `ask_id`, `role` (Role), `filled_by` (User, nullable), `status`: `open | filled`
- per-slot pay share (for example Holder £60, Mover £40)

**Crew**
- `ask_id` (one crew per ask), `members` (via filled Slots), `formed_at`
- Crew room content: Messages, Tasks, timeline Events

**Message**: `crew_id`, `author_id`, `type`: `text | voice | system`, `body` or `audio_url`, `duration_s`, `read_by`

**Task**: `crew_id`, `label`, `meta` (for example "About 20 minutes"), `owner_id`, `done` boolean, `due_before` (event)

**Deal**
- `ask_id`, `settlement`: `cash | credits | swap`
- `total_funded` (for example £100 from the starter), `fee_amount`, `payment_method`: `bank | card | credits`
- `schedule`: list of PaymentRelease
- `cancel_free_until` (datetime)
- `agreements`: per member agreed boolean; deal locks when all agree
- `status`: `proposed | locked | cancelled | settled`

**PaymentRelease**: `deal_id`, `recipient_id`, `amount` (cash pence or credits), `trigger`: `drop_off | collection | completion`, `status`: `held | released | paused | refunded`, `released_at`, `payout_reference` (for example PLG-2817), `expected_arrival`

**Handover**
- `ask_id`, `type`: `drop_off | collection`, `scheduled_start`, `scheduled_end`
- `from_user`, `to_user`, `location_hint` (no full address on public views)
- `code` (4 digits, per party), `codes_matched_at`
- `status`: `booked | on_the_way | arrived | checked | done | flagged`
- `contents_photos`: list of Photo (min three), `contents_match` boolean, `flag_reason`

**Vouch**: `from_user`, `to_user`, `crew_id`, `tag`: `on_time | careful | easy | would_crew_again`

**CreditLedgerEntry**: `user_id`, `delta` (+/- integer), `reason` (earned on ask, spent on ask), `ask_id`, `counterparty_id`

**Campaign**: `name` (Breadmas), `start` (30 Nov 2026), `end` (25 Dec 2026), `sponsor_id`, `tally_amount` (self-reported), daily `doors`

**Sponsor**: `name`, `logo`, what they back (boosts, tally, Deal of the Day)

**Report** (needed for the Online Safety Act, not yet designed): `reporter_id`, target (user, ask, message, handover), `reason`, `status`

### 8.2 Relationships

- User 1..n Holding; User 1..n Ask (as starter); User n..n Ask (through Slot)
- Ask 1..n Slot; Ask 1..1 Crew; Ask 0..1 Deal; Ask 0..n Handover
- Crew 1..n Message, Task; Deal 1..n PaymentRelease
- User n..n User through Vouch (scoped to a Crew)
- Derived "trust ledger" per user: count of vouches by tag, crews completed, handovers on time / total, asked back count, disputes

### 8.3 Status lifecycle of an ask

```
draft ─(contents declared, payment chosen)─> open ─(all slots filled)─> crew_complete
  ─(all members agree)─> deal_locked ─(first handover)─> in_progress ─(final handover)─> completed ─> vouching
Any state before deal_locked ─> cancelled (no charge)
deal_locked / in_progress ─(free-cancel window passed, no handover)─> cancelled (held money refunded)
in_progress ─(contents mismatch flagged)─> disputed (money paused, Plug reviews)
```

---

## 9. Business rules

### 9.1 Access and identity
- 18+ only.
- Anyone can browse; joining or starting a crew requires KYC (photo ID, video selfie, address/area check) via an ID partner (candidates: Onfido, Yoti; or the payments provider's own onboarding).
- Neighbours see first name, role, area and trust stats. Never ID documents or home address.
- Holdings are private by default per item; the user chooses which show to crews.

### 9.2 Asks and crews
- An ask cannot be posted until contents are declared (for goods) and a payment method chosen.
- Nobody is charged until someone joins; nothing is held before.
- A crew is 2 to 5 people, one per slot. Slots are matched by role.
- The deal locks only when every crew member agrees. Before that, terms (cash vs credits) can change.
- Free cancellation until a stated cut-off; no handover means held money returns to the ask starter.

### 9.3 Handover and safety
- Each handover uses a four-digit code; the arriving person reads theirs first.
- The receiver photographs inside at least three boxes and confirms they match the declaration. Photos go to the crew and stay on record.
- Undeclared or banned contents: do not accept, flag it, and money is paused for review.
- Launch safety rules from the concept work: parcels only for neighbours and named retailers, never forward unopened parcels to a third address; public meetups first; no home addresses on public views; no paid childcare listings at launch (Ofsted rules); drivers confirm hire-and-reward insurance before paid driving; trade/warehouse card use flagged as the cardholder's risk; prohibited items list with takedown.

### 9.4 Money (important: under review)
As currently drawn:
- Payment methods: **bank transfer (free)**, **card (Plug fee of 3% on top, so £60 becomes £61.80)**, or **Plug credits**.
- The fee sits on top of crew pay, never inside it. The crew always receives the full agreed amount.
- The ask starter funds the whole job up front (for example £100); releases happen per milestone (drop-off, collection).
- Credits: earned by doing jobs, spent on asks. Example rate in mockups: £60 ≈ 80 credits (credits deliberately "worth more" to keep value local). Not a fixed exchange rate; treat as placeholder.

Known problems and the pending decision:
- Screens say money is **"held by Plug"**. Holding customer funds in the UK likely needs FCA authorisation, so it must not ship that way.
- A card-only surcharge is not allowed in the UK, so the fee must be framed as a Plug service fee.
- **Decision pending with the founder** (asked 29 Nov 2026, not yet answered). Options:
  1. **Cash via a payments provider plus earn-only credits (recommended).** Stripe Connect (Express accounts) holds and pays out; Plug never touches money. "Held by Plug" becomes "held securely by [payments partner]". Provider onboarding doubles as KYC. The fee becomes a flat Plug service fee on every paid ask. Supports **Instant Payouts** (minutes, about 1% fee, eligibility after some account history; first payout may take about 7 days, standard payouts about 2 working days). Target use case: log in at 10am, do a job at 3pm, cash out at 6pm. In-app wallet balance updates immediately; "Cash out now" button requests an instant payout.
  2. **Credits only at launch.** Remove cash, card fee and bank payout. Fastest to launch; no one earns cash; Plug earns only from boosts and sponsors. Credits must stay non-purchasable and non-cashable to avoid e-money rules.
  3. **People pay each other directly.** Plug only tracks the job. No regulation, no protection, no fee.
- PayPal was considered; Stripe Connect preferred (in-app onboarding, marketplace-native, UK bank payouts). PayPal and Apple Pay can still be offered as checkout methods through Stripe.
- Get a solicitor and the payments provider to confirm before launch.

### 9.5 Tax and benefits
Swaps count as income. The £1,000 trading allowance covers small amounts; platforms must report sellers above set thresholds to HMRC; extra income can affect Universal Credit. Plan a plain-English money page linking HMRC and benefits advice.

### 9.6 Compliance checklist
Online Safety Act (report button, takedown process, written risk assessment); UK GDPR (collect the minimum, explain why, register with the ICO; Find your place asks personal questions); payments regulation (above); trademark check on "Plug".

---

## 10. Monetisation

| Model | How it works | When |
| --- | --- | --- |
| Sponsors | A business backs the Breadmas tally, boosts or Deal of the Day | Now (Breadmas is free for users; launch does not wait for a sponsor) |
| Paid power report | Free role card, then a £3 to £5 deeper personal plan | January 2027 onwards |
| Boosts | Pay to pin an ask in your area (48 hours). Free during Breadmas | With the app |
| Deal / service fee | Small fee on cash deals through the payments provider | With payments |
| Crew stake | Small agreed share in bigger ventures Plug helps assemble | Case by case; the long-term "venture studio" play |

---

## 11. Launch plan: 25 Days to Breadmas

- **Dates:** opens Monday 30 November 2026 (25 days to Christmas), runs to 25 December.
- **Mechanic:** an advent calendar for side money. Each day opens a "door": one category of hidden value (Day 25 "Got a van?", Day 24 "Empty garage?", Day 23 "Home all day?"). People comment using a template: *I've got / I need / I'm in [area]*. The best combo from yesterday's comments is played out publicly as **Deal of the Day**.
- **Weekly arc:** 30 Nov to 6 Dec "What are you sitting on?" (quiz live, collect declarations); 7 to 13 Dec "Link up" (Deal of the Day, first crews brokered by hand); 14 to 20 Dec "Make it bread" (parcels, wrapping, delivery runs, party kit hire); 21 to 25 Dec "The Breadmas tally" (community total, awards, tease the January app).
- **MVP for launch (not the full app):** social comments as the week-one marketplace; a quiz web page with a downloadable card; a simple board web page fed by a form (name, area, I've got, I need, contact preference); manual matching by DM; a house rules and safety page; a tally counter. Suggested stack: Next.js on Vercel with Supabase.
- **Deferred to January 2027:** native app, in-app chat, payments, automatic matching, profiles, ratings and ID verification, expansion beyond the first area.
- **After Breadmas:** further seasonal campaigns (Skint January, spring clear-outs, summer weddings and festivals).
- **First test:** whether people fill a crew slot straight from the Home stack without chatting first. If not, add a lighter "I'm interested" step on the Ask screen.

Whether the MVP actually launched on 30 November is not recorded in this project.

---

## 12. Design system (version C)

**Brand idea:** the briefing sentence. The app reads like a neighbour telling you what is going on.

### 12.1 Colour

| Token | Hex | Use |
| --- | --- | --- |
| Cobalt | `#2F54EB` | Main buttons, selected states, the +, progress |
| Deep cobalt | `#2342D6` | Welcome, tops of Home and You, decision bars, info cards |
| Cobalt tint | `#E6EBFF` | Soft fills behind cobalt icons, current step |
| Green | `#0F7A55` | You (your avatar), done states, ID checked badge, money in |
| Raspberry | `#D42A64` | A neighbour's avatar |
| Violet | `#7B4CF0` | A neighbour's avatar |
| Tangerine | `#F26A1B` | Live dots, Breadmas, dotted underline on live figures. Never a button, never body text |
| Ink | `#111110` | Text |
| Stone | `#EDECE8` | Ground of every light screen |
| Card | `#FFFFFF` | Focus cards and sheets |
| Panel | `#F5F4F1` | Panels inside cards |
| Hairline | `#DEDCD6` | Dividers, dashed edge of open slots |
| Grey text | `#67665F` | Secondary text (4.5:1 on stone) |
| Grey display | `#85847E` | Grey half of large headlines (3:1 at 24px+) |

Each person gets one bold avatar colour so a crew reads from its faces.

### 12.2 Type
Inter (variable, display optical size at headline sizes, alternates cv01 and ss03). Weights 400 (read), 510 (headlines, labels), 590 (titles, buttons); no bold. Headlines tracked −0.022em. Sentence-case labels. Money and times in tabular figures. Geist Mono only for the handover code.

| Style | Size / line | Weight | Where |
| --- | --- | --- | --- |
| Display | 64 / 62 | 510 | Place card, paid amount |
| Headline | 26 to 35 / 32 to 40 | 510 | Briefing sentence |
| Title | 15 to 22 / 20 to 26 | 590 | Card titles, names, buttons |
| Body | 15 to 16 / 21 to 22 | 400 | Everything people read |
| Label | 12 to 13 / 17 to 18 | 510 | Section labels, meta, chips |
| Code | 40, Geist Mono | 510 | Handover code only |

### 12.3 Shape and components
4-point grid, 20px gutters. Focus cards 28px radius, rows 22 to 24px. Squircle icon tiles. Full-pill buttons and chips. Tap targets at least 44px.
- **Briefing sentence:** facts in ink, joining words in grey, inline avatars and icon chips.
- **Focus stack:** one white card, two ghosts fanned behind; skip slides it away.
- **Slot row:** joined bubbles per role ("flex bubbles" with narrow necks); filled shows a face, open is dashed, the slot that fits you has a green ring.
- **Sheet:** deep cobalt top with a stone sheet and handle overlapping.
- **Buttons:** one cobalt pill per screen with a soft glow; white pill secondary; grey text tertiary.
- **Fill-in sentence:** the briefing sentence turned into an input.
- **Joined bubbles:** ask tags; booked slot as day, start, end.
- **Calendar blocks:** faint week-view blocks behind cobalt tops.
- **Motion:** card moves 320ms ease-out; press scale 0.97 for 120ms; slot fill pops with overshoot; card flip; only a live dot loops.
- **Imagery:** candid phone-shot photos, overcast or blue hour, slightly desaturated. Currently tonal illustrations as placeholders.

Influences: Linear (type), Calendly's 2026 identity (shapes, minus its pastel gradients), plus eleven reference app screenshots (Joi paywall, a jobs app, a gallery app, a case app, a catalogue app, a workout booking app, Material iOS cards, a journal app, a dark widget, an audio app).

---

## 13. Design history and rejected ideas

Do not reintroduce these without the founder asking:
- **Dark backgrounds with a bread-gold accent** (first mockups). Rejected.
- **Yellow accent, peach or pastel gradients** ("warm haze" direction). Rejected.
- **Charcoal and warm stone with a single coral/ember accent** (version A recolour). Superseded.
- **Cool grey, fully monochrome, fanned focus cards** (version B). Rejected.
- **All black and white** (first build of version C): "annoying". Replaced by cobalt plus per-person colours.
- **Offering multiple design options:** the founder wants Claude to make the design calls and deliver one polished app.
- **A personality-test quiz:** reframed into "Find your place", an onboarding that places you in the ecosystem.
- **A board of listings as the core:** replaced by "open slots you fit" and crews.
- **Plug holding money itself:** not allowed without FCA authorisation (see 9.4).
- **A card-only surcharge:** not allowed in the UK; framed as a Plug fee.

Accepted feedback: version C with cobalt and neighbour colours "is starting to feel right" (27 Nov 2026). A two-line button on the Your place card was fixed by making Share a round icon.

Parked side idea: **"The daddy wrangler"**, a spin-off for coordinating several co-parents (check-ins, tick or cross). Not part of Plug; possible case study later.

---

## 14. Open questions and placeholders

| Item | Status |
| --- | --- |
| Money model (provider plus credits / credits only / direct) | **Awaiting founder decision**; Deal, Pay, Done and You screens to be reworked after |
| Payments partner and real fee rate | Stripe Connect preferred; 3% is a stand-in |
| ID partner | [ID PARTNER]; Onfido, Yoti or the payments provider's KYC |
| Sponsor | [SPONSOR] until signed |
| First area | Peckham, SE15 used as a stand-in |
| Banned items list | Draft only; needs writing in full |
| Team and who brokers deals by hand | Unknown |
| Audience platform and size | Unknown |
| Take stakes in ventures, or stay a free community | Unknown |
| Founder fronting Deal of the Day on camera | Unknown |
| Credits to cash ratio and credit rules | Placeholder (£60 ≈ 80 cr) |
| Real photography | Slots hold illustrations |
| Value figures (for example "parcel taking £2 to £5 a parcel") | Illustrative; check against local rates |

---

## 15. Integration notes for merging with another application

**Clear boundaries.** Plug splits naturally into modules. When merging, decide for each whether the host app already owns it:

| Module | Plug owns | Likely shared with host |
| --- | --- | --- |
| Identity and accounts | Role, holdings, area label, avatar colour | Auth, user profile, KYC status (reuse the host's if it has KYC) |
| Onboarding | Find your place (holdings to role scoring), place card | Sign-up screens |
| Marketplace | Asks, slots, matching by role and distance, boosts, campaigns | Search, feeds, notifications |
| Collaboration | Crew room: messages, voice notes, tasks, timeline, decision bar | Chat infrastructure if the host has one |
| Scheduling | Handover booking against availability | Calendar / availability services |
| Trust and safety | Handover codes, contents photos, declared contents, banned list, flags, vouches, trust ledger | Reporting, moderation tooling, media storage |
| Money | Deal schedules, milestone releases, credits ledger, Plug fee | Payments provider integration (Stripe Connect), wallet, payouts |
| Growth | Breadmas campaign, tally, sponsors, share card | Marketing site, analytics |

**Assumptions to confirm with the founder before building:**
1. The money model in 9.4 (nothing about cash should be built until decided).
2. Whether "crew" stays the central unit if the host app has its own group concept.
3. Whether credits are Plug-specific or become a currency across the merged product (cross-product credits raise the e-money question again if they can be bought or cashed out).
4. Whether roles (Holder, Mover, Maker, Connector, Backer) map onto any user types in the host app.
5. Geography: Plug is hyper-local (radius about 1 mile, distances shown in miles). Confirm the host's location model.

**Non-negotiables from the Plug work so far:** 18+ only; KYC before joining a crew; no home addresses on public views; contents declared and photographed for goods; Plug never holds funds itself; every crew ends with vouches; British English copy.

---

## 16. Source artefacts

| Artefact | Link / path |
| --- | --- |
| Concept doc ("Breadmas: community barter concept") | https://claude.ai/artifact/7VaU5F3xpvgVpEBqAhjjrG |
| Design language and product logic (rationale) | https://claude.ai/artifact/5bZ5p99W3vW2r6y71aPQG9 |
| Current app mockup, version C ("Plug: the app", 14 screens) | https://claude.ai/artifact/Xurf5PMf6pN8L4vyuH7WkY |
| Walkthrough video (85 s) | `/mnt/project-files/plug-app/plug-walkthrough.mp4` |
| Superseded mockups (A, B, early directions) | "Plug: the full app", "Plug: version B", "Plug design directions", "Plug mockups" (for history only) |

The links above are private to the owner's claude.ai account; another agent may need them exported or shared.
