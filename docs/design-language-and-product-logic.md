# Plug: design language and product logic

Nov 27, 2026 · @Augustus

Plug is becoming a way for neighbours to form small paid crews around a single job, using what they already have: a garage, a van, free afternoons, a skill. The app has three jobs. Show you where you fit, put the right open slot in front of you, and make the deal safe enough to say yes to someone three streets away.

One idea carries the whole design: the **briefing sentence**. Every key screen opens with one plain sentence about your street, with the live facts set in black and the connecting words in grey, so the app reads like a neighbour telling you what's going on.

## What's emerging

The heart of Plug is the **crew**: two to five neighbours who team up around one ask, get it done, get paid and move on. Most useful local jobs need more than one person (someone with space, someone with wheels, someone with hands), and nothing else makes that easy. Four parts hold it up.

| Part | What it is | Why it matters |
| --- | --- | --- |
| Crews | A short-lived team formed around one ask, with a slot for each role it needs | Filling slots is the thing marketplaces and group chats both do badly |
| Your place | The role the quiz gives you (Holder, Mover, Maker, Connector, Backer) plus what you've declared you have | Turns "I'm always in" or "I've got a car" into something worth money, and drives matching |
| Trust ledger | Vouches, crews finished, handovers on time, and money held until the job is done | People only say yes to a stranger when the downside is covered |
| Cash or swap | Each deal settles in money or in Plug credit you spend on another ask | Lets people with time but no spare cash take part, and keeps value on the street |

Versions A and B were built around a board of listings. This build is built around **open slots you fit**: Home shows asks that need you, the crew room shows what's left to do, and your profile shows what you've proved. Breadmas, boosts and sponsors sit on top as the first season; the crew loop is the product underneath, all year.

## How it has to work

Eight steps take someone from a first look to a name on their street, and the last step feeds back into the third. Each step gets one screen whose job is to make the next step feel safe.

&#91;embedded content: Plug journeys · 8 steps and one loop\]

The loop is the engine: every finished crew adds vouches, and vouches are what make a stranger's offer worth accepting. Four rules fall out of it.

1. Show demand before asking for anything. Welcome shows real asks before any sign-up.
2. Match on role, not category. Home shows asks with a slot your role fills.
3. Money is held by Plug and released on handover, never sent person to person.
4. Every crew ends with a vouch, so reputation builds without anyone having to write a review.

## Safety and fees

Three checks make it safe to hand your garage keys or your boxes to someone three streets away, and one small fee pays for running it.

| Part | What happens | Where you see it |
| --- | --- | --- |
| ID check at sign-up | Photo ID, a five-second video selfie and a postcode check through an ID partner. You can look around first, but you can't join or start a crew until it's done. Neighbours see your first name, role and area, never your ID or address. | 4 ID check, and the ID checked badge on every profile |
| Declared contents | Whoever starts an ask picks what's in the boxes from a short list: toys, clothes, books, kitchen stuff, furniture, sealed food. Nothing can be posted until it's filled in. | 9 Review and pay, and the contents chip on 6 Ask |
| Photographed at handover | Whoever takes the boxes opens a few, photographs the inside and ticks that it matches what was declared. Photos go to the crew and stay on the record. If something undeclared or banned turns up, they don't take it, and one tap pauses the money while Plug looks. | 12 Handover |
| Plug fee on card | Bank transfer is free. Paying by card adds a small fee on top, shown as 3% for now, so £60 becomes £61.80. The crew still gets the full £60 and Plug keeps the fee. | 9 Review and pay |

The fee sits on top of the crew's pay, never inside it, so the people doing the work always see the number they agreed. UK rules don't allow a surcharge just for paying by personal card, so the screens call it a Plug fee that paying by bank waives. The money works out the same.

## What the eleven references teach

You sent eleven screenshots from nine apps. They agree on more than they differ: near-monochrome grounds with one warm accent, big tight headlines that mix two tones, white cards on grey with generous corners, one black pill as the only primary action, and data written into sentences rather than boxed into widgets.

| Reference | What it does | The idea Plug takes |
| --- | --- | --- |
| Joi paywall | Bold headline with small icons set between the words; a grey option card with a badge and price; full-width black button; quiet grey Back and Skip | Icons inside a headline, and a price that reads like a sentence. Used on Deal terms |
| Jobs app | Hazy dark welcome with a light and bold headline and glass buttons; light home with avatar greeting, Filters pill, a notched white card with icon tile, location pill and black Apply | One white card that holds who, what, where and a single action. Used for every ask |
| Gallery | Huge pale search text, outlined tag chips you can remove, circular photo crops with a + badge, text tabs marked by a dot | Search as display type, people as circles. Used on Explore |
| Case app | Bold title and close; date chips on a dotted timeline; voice-note pills; a task chip with a time estimate; dark decision bar with cross, question and tick, warning it cannot be undone | A shared room where every decision is explicit. Used in the crew room |
| Catalogue | Black pill menu, centred headline in black over grey, rotated photo tiles orbiting an upload tile, outlined scrolling pills | Your things arranged around you. Used in Find your place |
| Workout booking | Full-bleed photo header with bold title and "With…"; white sheet; black selected day chip; time wheel with a hairline band; outline Cancel, black Confirm | The strongest booking pattern in the set. Used for handovers almost as is |
| Material iOS (two screens) | Cool grey ground; translucent cards fanned behind one white focus card; dashed star; two-line name over time; inner grey panel; round controls; nav reduced to a black round + | One decision at a time with the next one visible behind. Used on Home |
| Journal | Stacked grey cards, each with app icon and avatar; sentences where the data is black and the joining words grey | The direct source of the briefing sentence |
| Dark widget | "Fri" beside a coral dot; a grey and white sentence with an inline avatar and icons | One warm dot as the only colour. The rule for the accent |
| Audio app | Charcoal top with figures underlined in dotted orange; a stats row; stone sheet with a handle; list rows with tinted icon tiles; Popular and New badges | The dark top over a light sheet, and the dotted underline for live figures. Used on Home and You |

What none of them do, and Plug has to: show *other people* as the main content. Faces, initials and role slots carry the warmth that colour carries in most apps.

## The design system

Cobalt and stone, a strong colour for each person, and one tangerine signal. Cobalt is Plug's own colour: the welcome, the tops of Home and You, every main button and anything you've picked. Each neighbour gets one bold colour on their avatar (green is always you), so a crew reads from its faces before you read a word. Green also means done and checked. Tangerine stays small and live.

The second pass borrows from two places. Calendly's new identity (Smith & Diction, August 2026) gave the shapes: squircle containers for icons, "flex bubbles" that run together like drops of water to hold people, times and statuses, and rows of calendar blocks sitting quietly behind the main action. Its pastel gradients were left out. Linear's site gave the type: Inter at weights 510 and 590 in place of bold, tight tracking on headlines, and colour doing the work of hierarchy before size does.

| Token | Value | Used for |
| --- | --- | --- |
| Cobalt | #2F54EB | Main buttons, selected states, the + and progress |
| Deep cobalt | #2342D6 | Welcome, the tops of Home and You, decision bars, info cards |
| Cobalt tint | #E6EBFF | Soft fills behind cobalt icons and the current step |
| Green | #0F7A55 | You, done states, the ID checked badge, money in |
| Raspberry | #D42A64 | A neighbour's avatar (Grace) |
| Violet | #7B4CF0 | A neighbour's avatar (Kemi) |
| Tangerine | #F26A1B | Live dots, Breadmas, the dotted underline under live figures. Never a button, never body text |
| Ink | #111110 | Text |
| Stone | #EDECE8 | The ground of every light screen |
| Card | #FFFFFF | Focus cards and sheets |
| Panel | #F5F4F1 | Panels inside cards |
| Hairline | #DEDCD6 | Dividers and the dashed edge of open slots |
| Grey text | #67665F | Secondary text, passes 4.5:1 on stone |
| Grey display | #85847E | The grey half of large headlines, passes 3:1 at 24px and up |

**Type.** Inter for everything, switching to its display cut at headline sizes, with the same two alternate letterforms Linear turns on (cv01 and ss03). Money and times use Inter's tabular figures so columns line up. Geist Mono is kept only for the four-digit handover code. There are three weights and no bold: 400 to read, 510 for headlines and labels, 590 for titles and buttons.

| Style | Size / line | Weight | Where |
| --- | --- | --- | --- |
| Display | 64 / 62, tracking −0.022em | 510 | The place card and the paid amount |
| Headline | 26 to 35 / 32 to 40, tracking −0.022em | 510 | The briefing sentence on each screen |
| Title | 15 to 22 / 20 to 26 | 590 | Card titles, names, buttons |
| Body | 15 to 16 / 21 to 22, tracking −0.01em | 400 | Everything people read |
| Label | 12 to 13 / 17 to 18 | 510 | Section labels in sentence case, meta lines, chips |
| Figures | 13 to 64, tabular | 510 to 590 | Prices, times, counts |
| Code | 40, Geist Mono | 510 | The handover code only |

**Shape.** A 4-point spacing grid with 20px gutters. Focus cards take a 28px radius and rows 22 to 24. Icon tiles are squircles rather than rounded squares, the softer superellipse shape Calendly uses for its icons. Buttons and chips are full pills. Every tap target is at least 44px.

**Components.**

- **Briefing sentence.** Facts in ink, joining words in grey, with small avatars and icon chips sitting on the line. On cobalt tops, live figures get the tangerine dotted underline.
- **Focus stack.** One white card with two ghosts fanned behind it. Skip slides it away and the next one rises.
- **Slot row.** A soft bubble per role, each joined to the next by a narrow neck, so a crew reads as one shape. Filled shows a face, open is a dashed circle, and the slot that fits you wears a green ring.
- **Sheet.** A deep cobalt top with a stone sheet and handle overlapping it, for screens that open with a summary.
- **Buttons.** One cobalt pill per screen for the main action, lifted by a soft cobalt glow, a white pill for the second, plain grey text for the rest.
- **Nav.** A floating white pill with Home, Crews and You, plus a separate cobalt + to start an ask. Explore folds into Home, so the bar has four targets instead of five.
- **Fill-in sentence.** Starting an ask means completing one sentence with tappable blanks, the briefing sentence turned into an input.
- **Joined bubbles.** Pills that run into each other to show things that belong together: the tags on an ask, and a booked slot shown as day, start and end. Booking turns the whole chain cobalt.
- **Calendar blocks.** Faint rows of rounded blocks, like a week view, fading in behind the cobalt tops of Home and You.

**Motion.** Card moves take 320ms with a soft ease-out; presses scale to 0.97 for 120ms; a slot filling pops in with a small overshoot. The place card flips, the handover track fills as each step completes, and the only thing that ever loops is the pulse on a live dot.

**Imagery.** Ask headers and the welcome have photo slots. Until real photos exist they hold a tonal illustration of the place (a garage door, stacked boxes, a street at dusk) so nothing reads as missing. Real photos should be candid, phone-shot, overcast or blue hour and slightly desaturated, so cobalt and people's colours stay the brightest things on screen.

## Screen by screen

Fourteen screens, laid out on the canvas in journey order and linked so you can tap straight through. Edem's Holder journey runs from first open, through the ID check, to a vouch, with Start an ask and Review and pay showing the other side.

| # | Screen | What you can do | Drawn from |
| --- | --- | --- | --- |
| 1 | Welcome | See what your street needs before signing up; switch between this week and Breadmas | Jobs app, Dark widget |
| 2 | Find your place | Tap what you've got in an orbit around you; your role mix updates live | Catalogue, Gallery |
| 3 | Your place | A card naming your role; flip it to see what that role does in a crew | Material iOS, Dark widget |
| 4 | ID check | Photo ID, video selfie and your street, one tap each; finishing earns the ID checked badge | Case app |
| 5 | Home | A briefing on your street, then a stack of asks that need you; take a slot or skip | Audio app, Material iOS, Jobs app |
| 6 | Ask | Photo header, what's in the boxes, who's in, who's missing, pay in cash or credits | Workout booking, Jobs app |
| 7 | Crew room | Dates on a timeline, voice notes, tasks you tick off, and a decision bar to lock the deal | Case app |
| 8 | Start an ask | Write one sentence with tappable blanks; the slots it needs appear as you go | Journal, Material iOS |
| 9 | Review and pay | Say what's in the boxes, pick bank, card or credits, and see the Plug fee before anything is held | Joi paywall |
| 10 | Deal | Pick cash or credits and see exactly what's held, when, and how to cancel | Joi paywall |
| 11 | Book handover | Day chips and a time wheel against the other person's free slots | Workout booking |
| 12 | Handover | A live track, a four-digit code to read out, then photograph inside the boxes and tick that they match | Case app, Audio app |
| 13 | Paid and vouch | What's arrived and when, then tags to vouch for each person in the crew | Joi paywall, Gallery |
| 14 | You | Your record in one sentence, what people say, your things and their availability, your ledger | Audio app, Journal |

## Still open

- **Photography.** The image tools in this workspace are out of credit for today, so photo slots hold tonal illustrations. CapCut through Codex on your Mac can fill them; that needs the Mac on and your go-ahead for any credit spend.
- **ID partner.** The ID check shows \[ID PARTNER\]. It needs a UK provider that does ID, selfie match and address in one flow, such as Onfido or Yoti.
- **Fee rate.** 3% is a stand-in. Card processing will take part of it, so the real rate gets set once the payments partner is chosen. The Plug fee wording is worth a quick legal check before launch.
- **Banned list.** Weapons, drugs, cash, stolen goods, anything alive and anything perishable are the obvious start. It needs writing in full and sitting one tap away from every contents check.
- **Sponsor.** Boosts and the Breadmas tag show \[SPONSOR\] until one is signed.
- **First area.** Every screen is set in Peckham, SE15 as a stand-in.
- **Money held by Plug.** Holding payment until a job is done needs a payments partner with escrow-style payouts; the copy promises it, so it has to be real before launch.
- **What to test first.** Whether people fill a crew slot from the Home stack without a chat first. If they do, the crew loop works; if they don't, the Ask screen needs a lighter "I'm interested" step.
