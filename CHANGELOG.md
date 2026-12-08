# Changelog

> **Automated notice.** Entries here, and the release emails generated from them,
> are produced automatically on every push to `main`. Nobody types them
> individually and no reply is expected. If something needs discussion, contact
> Fatima directly.

Every change to the site, newest first. Each entry says what changed and
whether anything is needed at deploy time.

The site is a **single static file** — `index.html` — plus `og.jpg` and the
contents of `img/`. There is no build step, no dependencies and no server-side
code. Deploying is a straight file copy.

**Deploy = pull `main` and copy these to the web root:**

    index.html
    og.jpg
    img/            (whole folder)

`og-card.html`, `README.md`, `img/README.md` and this file are source/docs only
and do not need to be served (harmless if they are).

---

## Unreleased

### Thank-you notice on every visit
Hani asked, after the event, for a notice that appears every time someone
opens or reloads the site. It is a centred pop-up over a dimmed page:

> Thank you to all the exhibitors, attendees and organizing committee to make
> Biz Connect a success!
> Stay tuned for the 2027 Biz Connect Expo.

It has a "Follow us on Instagram" button that opens
`https://www.instagram.com/chicagotr53/` in a new tab, and a "Close" button.
Esc or a click outside the box also closes it.

Nothing is remembered, on purpose: closing it lasts only until the next load,
because the request was for it to show on every visit and reload. To take it
down, remove the `<dialog class="thanks">` and the small script under it near
the end of `index.html`.

Deploy: copy `index.html`.

### Mansoor Anjarwala gets a title and a bio, on his card only
Both supplied by him. The title reads **Founder and Partner, Xcelacore AI**, and
the bio sits behind the usual "Read bio" disclosure in the speakers grid.

**It is deliberately absent from the agenda rail.** A title set on a speaker
normally shows twice &mdash; on the profile card and as a `<small>` under the name
in every agenda chip. That is why the 2 December version came back off: in the
rail it was the one title among six names and it pushed the other panellists
around. The React app marks the entry `cardTitleOnly`, and this file simply
does not carry the `<small>`. Keep it that way on any resync.

The supplied text opened with a "Mansoor Anjarwala &mdash; Founder and Partner,
Xcelacore" heading line, which is dropped: the card prints his name and title
directly above the bio, so it would read twice.

The title says "Xcelacore AI" and the bio says "Xcelacore" throughout. Both are
as supplied &mdash; the company is Xcelacore, and Xcelacore AI is how it appears on
the exhibitor floor of this same page.

Deploy: copy `index.html`.

### Mansoor Anjarwala joins the AI panel
With his portrait. The AI session goes from five speakers to six, and the hero
tile from **28 to 29**.

He is appended after Shams's five rather than placed among them, in both the
agenda rail and the speaker grid, because that order is the panel as Shams sent
it on 29 November and is not ours to reshuffle.

**Twenty-one other speakers changed colour.** Avatar tints are assigned by
position in the array, so inserting at index 7 rotates every tint below it.
The new values were computed by running the React app's own assignment over the
updated list rather than chosen by hand, so the two sites still agree &mdash;
verified name by name across all 29. Nobody sharing initials shares a tint.

He carries **no title**, by his own instruction. It read "Founder and Partner,
Xcelacore AI" for a single deploy before he took it back off, so all six on the
panel now show a name and nothing else.

The portrait is 360x360 at quality 82, cropped head-and-shoulders from the
5472x3648 original to match the framing of the other twenty-eight.

Deploy: copy `index.html` and `img/`.

### Rise and Crumble is now "Rise & Crumble"
Hani asked for the exhibitor card's name to read "Rise & Crumble", matching
how the business writes its own name in the description added earlier the
same day. The committee's sheet still has "Rise and Crumble".

The logo file is renamed to match, from `img/exhibitor-rise-and-crumble.jpg`
to `img/exhibitor-rise-crumble.jpg`. The image itself is unchanged.

Deploy: copy `index.html` and `img/exhibitor-rise-crumble.jpg`, and remove
`img/exhibitor-rise-and-crumble.jpg`.

### Rise and Crumble: new description
Hani sent a replacement description for the Rise and Crumble exhibitor card.
The old text was the registrant's note to the committee from the sign-up
sheet ("Hi! I would love a chance to showcase…"). The card now reads:

> Rise & Crumble is a home-based bakery specializing in handcrafted artisan
> sourdough breads and thoughtfully created desserts. From flavored sourdough
> loaves to specialty desserts, every creation is made with care, creativity,
> and attention to detail.

The card's name stays "Rise and Crumble", as the committee's sheet has it; the
new text writes it with an ampersand. The logo and pavilion are unchanged.

Deploy: copy `index.html`.

### Sunday 2:30 pm: Growing and scaling your business, with Mohammad Millwala
Hani asked for a new session on Sunday 6 December from 2:30 to 3:00 pm,
"Growing and scaling your business", and sent the speaker's portrait and bio.

- **Agenda:** the Sunday 2:00 pm cell now holds two cards, Biz Lifecycle and
  then the new session, labelled "2:30 – 3:00 pm". Saturday's side of the row
  is unchanged. No description was supplied, so the card is a title and a
  speaker.
- **Speaker grid:** Mohammad Millwala is added as "CEO, DM Clinical Research",
  with a collapsed bio condensed from the text supplied to the third-person
  form the other bios use.
- **Spelling:** the text sent heads him "Mohammed Millwala" and calls him
  "Mohammad" in the bio. SCRS, ACRP and his company's press releases spell it
  Mohammad, so that is used.
- **Photo:** `img/speaker-mohammad-millwala.jpg`, cropped from the image
  supplied.
- **Counts:** the hero Speakers tile goes from 27 to 28 and Sessions from 13
  to 14.

Deploy: copy `index.html` and `img/speaker-mohammad-millwala.jpg`.

### Export panel added on Saturday at 2:30 pm, with portraits for the panel
Hani asked for the Illinois District Export Council panel to be added "for
Dec 5 at 2:30PM" and sent seven portraits, named by file.

- **Saturday 2:00 pm card (Manufacturing Opportunities):** gains a second
  half under a rule, labelled "From 2:30 pm", with the panel's description,
  moderator and six panelists. It sits inside the existing card because that
  card's description already splits the hour ("From 2:00 to 2:30…") and no
  separate title was supplied.
- **Sunday 12:00 pm card (Insights for Manufacturers):** unchanged. The same
  panel is on both days, which Hani confirmed when asked.
- **Portraits:** new files for Sam Odeh, Dan Kim, Kevin Kim, Mariel Huasanga,
  Tom Neylon and Lisa Waller, and a replacement for Demitrus T. Evans. Each is
  a 360px square crop of the image supplied; six of the seven sources were
  about 270px wide, so they are slightly soft.
- **Spelling:** "Mariel Husanga" becomes "Mariel Huasanga". The text sent has
  the first spelling and her portrait's filename the second; EXIM's own staff
  pages say Huasanga.

Deploy: copy `index.html` and the seven `img/speaker-*.jpg` files (six new,
one replaced).

### Manufacturing Opportunities: "Further speakers to be announced." removed
Hani marked the line on the Saturday 2:00 pm card and asked for it to come
off. The description and Willette LeGrant's speaker chip are unchanged. The
description still names the Illinois Manufacturing Association, which has no
speaker attached.

Deploy: copy `index.html`.

### Insights for Manufacturers becomes a moderated export panel
Hani marked the body of the Sunday 12:00 pm card and sent replacement text: a
new description, a moderator and six panelists.

- **Card:** the "Exporting 101" description and "More speakers to follow" are
  gone. The card now carries the new description, then "Moderator" (Sam Odeh)
  and "Panelists" (Dan Kim, Kevin Kim, Mariel Husanga, Demitrus T. Evans, Tom
  Neylon, Lisa Waller), one per line with a title and what each covers. The
  session title is unchanged.
- **Speaker grid:** the six new names are added under Insights for
  Manufacturers, with titles and no bios. The hero Speakers tile goes from 21
  to 27. Sessions stays at 13.
- **No portraits were supplied** for the six, so they show initials. Adding
  `img/speaker-<name>.jpg` (for example `img/speaker-sam-odeh.jpg`) is all a
  portrait needs; the markup already points at it.
- **Spelling:** the text sent spells one panelist "Demitruis Evans". She stays
  "Demitrus T. Evans", as the committee's 9 Nov document has her. On this card
  her line reads "TEIL Firms", as sent; her speaker card keeps the fuller
  title.
- Names and titles are published as supplied and were not checked
  independently.

Deploy: copy `index.html`.

### Sunday 1:00 pm: OPEN Introduction with Aamir Chalisa
Hani asked for "Aamir Chalisa, OPEN introduction" to be added on Sunday 6
December at 1:00 pm, and sent his portrait and bio.

- **Agenda:** the Sunday 1:00 pm cell now holds two cards, OPEN Introduction
  at 1:00 pm and Sell Differently at 1:20 pm. Saturday's side of the row is
  unchanged. No description was supplied for the introduction, so its card is
  a title and a speaker.
- **Speaker grid:** Aamir Chalisa is added as "Chairman, OPEN Chicago", with a
  collapsed bio. The bio is his supplied text condensed to the third-person
  form the other bios use. It was not checked independently.
- **Photo:** `img/speaker-aamir-chalisa.jpg`, cropped from the image supplied.
- **Counts:** the hero Speakers tile goes from 20 to 21 and Sessions from 12
  to 13. Sessions counts every named non-keynote row in the agenda, so the
  introduction counts as one.
- Adding a speaker mid-list moves the avatar tints behind the photos for the
  speakers after him, so 14 inline tint values changed. They only show if a
  photo fails to load.

Deploy: copy `index.html` and `img/speaker-aamir-chalisa.jpg`.

### Sell Differently now starts at 1:20 pm on Sunday
Hani asked for the Sunday 6 December session "Sell Differently: the mindset
shift that changes everything" to show a 1:20 pm start instead of 1:00 pm.

The agenda has one time rail shared by both days, and Saturday's 1:00 pm
workshop in the same row still starts on the hour, so the rail keeps reading
1:00 pm. The Sell Differently card now carries its own label, "Starts 1:20
pm", above the title. On phones, where the rail is replaced by a time on each
card, that card reads 1:20 pm. No end time was given, so none is shown.

Deploy: copy `index.html`.

### Seven exhibitor logos, taken from the exhibitors' own websites
Hani asked for logos on the exhibitor cards that had only a monogram. Seven
now have one: AMAZ, Avicenna Clinical Research, DM Clinical Research, Raihaan
Oudh, Reliant Billing Services LLC, Taza Construction and The Ink Well. Logos
on the floor go from 49 to 56 of 86.

**How each site was tied to the business.** Each is the domain of the email
address that exhibitor registered with in the committee's sheet. None was
found by a name search. Each logo is the one the site's own header uses,
flattened onto white as a PNG.

**This goes against the rule in CLAUDE.md** that images are not taken from the
subjects' own sites. It was done on Hani's explicit instruction, and nobody at
these businesses was asked. A logo supplied by the exhibitor should replace
the matching `img/exhibitor-<name>.png` if one arrives.

**Still without a logo: 30.** Bohri & Associates (site is a "Coming Soon"
placeholder), Popular Sign & Fences (site did not respond), Smooth Solutions
Medspa (site offers only a wave mark), Ambees + Viking (two brands, one
card), and 26 who registered with a Gmail, Yahoo or Hotmail address, so
nothing identifies their website.

Deploy: copy `index.html` and the seven new `img/exhibitor-*.png` files.

### iThink Solutions: the card now links to their website
Hani reported that hovering over the iThink Solutions card did nothing. The
card had a logo and a description but no website, so neither the logo nor the
name was a link. Both now open `https://ithinksolutions.ai/` in a new tab,
like every other card with a website.

The address was not on record: they registered with a Gmail address. It was
found by trying the business name as a domain and is published because the
page carries, almost word for word, the description the exhibitor supplied
through Mansoor on 12 Nov. It returns 200. Worth a confirmation from the
exhibitor.

Deploy: copy `index.html`.

### Remotation: logo, description and website
Remotation was already on the exhibitor floor as a name and a pavilion. Hani
passed on a forwarded WhatsApp message from the exhibitor with a description,
a website and a logo file, and asked for them on the site. The card now shows
all three.

- **Description:** the exhibitor's own words, carried as written.
- **Website:** `https://remotation.com/`. The message read "remotation.con";
  the `.com` address returns 200 and the site names the same founder and the
  same Houston and Karachi offices.
- **Logo:** `img/exhibitor-remotation.png`, the file they sent, resized to
  640px wide with its off-white background lifted to white.
- The pavilion stays as the committee's sheet has it, Real Estate &
  Construction. The exhibitor count stays at 86.

Deploy: copy `index.html` and `img/exhibitor-remotation.png`.

### Insights for Manufacturers: Turan Quettawala removed
Hani sent the session card with two things circled for removal: Turan
Quettawala's half of the description ("From 12:00 to 12:30, Turan Quettawala
of Jafferjees…") and his speaker chip. Both are gone. The session now reads
"Exporting 101 — the practical challenges of entering foreign markets, with
Demitrus T. Evans of the Illinois District Export Council.", with Demitrus T.
Evans as its one named speaker and "More speakers to follow." underneath.

Two things followed from that and were not circled:

- **The "From 12:30 to 1:00," lead-in is gone too.** It sat inside the circle
  and only made sense beside a first half. Whether Exporting 101 now takes the
  whole hour is the committee's to say.
- **He is off the speaker grid as well**, with his bio and photo, since he no
  longer has a session on the page. The hero's Speakers tile drops from 21
  to 20.

Jafferjees itself is untouched: it is still on the exhibitor floor and among
the sponsors.

Avatar tints for the speakers after him each moved one along, matching what
the React page now derives.

Deploy: copy `index.html` and delete `img/speaker-turan-quettawala.jpg` from
the web root.

### Hussain Ezzy: a new photo
Supplied by Hani on 29 November. Cropped square around the face at 360×360
like the others. Same filename, so no markup changed; a returning visitor may
see the old photo until their browser's cached copy expires. He is listed
under "Working with the Government: Practical Workshop".

Deploy: copy `img/speaker-hussain-ezzy.jpg`.

### AI panel: five speakers, Alifya Kagalwala removed
Shams sent the Sunday 10:00 session as it should read: "How AI can help SMBs
Grow Revenue and Scale Their Business", with panel speakers Mufaddal Khambaty,
Abdeali Nagarwala, Yusuf Hakim, Mustansir Saifuddin and Shabbir Tapal.

The title and those five were already on the page, in that order. The one
difference was a sixth speaker, Alifya Kagalwala, who is not in his list. On
Hani's instruction she comes off the page entirely: the AI session's speaker
row, the speaker grid and her photo. The hero's Speakers tile drops from 22
to 21.

The title keeps the capitalisation it already had on the page; the words are
the same as Shams's.

Avatar tints are assigned by position in the speaker list, so the speakers
after her each moved one tint along, matching what the React page now
derives. Tints only show where a photo fails to load.

Deploy: copy `index.html` and delete `img/speaker-alifya-kagalwala.jpg` from
the web root.

### Minuteman Press of EGV: their logo, and what they do
Both asked for by the exhibitor on 29 November, by WhatsApp through Mariam
Ezzy, and passed on by Hani.

**The logo** replaces the "MP" monogram. It is cropped from the image they
sent, which arrived as a screenshot, so it is soft at full size; on the card
it is shown small and reads cleanly. A proper logo file would be a straight
swap for `img/exhibitor-minuteman-press-of-egv.jpg`.

**The description** now reads "Commercial printing and promotional products."
They asked for the category line to say that. That line is the pavilion, one
of the eight the page filters by, so it stays as the committee's sheet has it
(Retail & Consumer Goods) and their wording goes underneath as the card's
description, on Hani's decision.

Deploy: copy `index.html` and `img/exhibitor-minuteman-press-of-egv.jpg`.

### Ammar Saifuddin: a new photo again
Supplied by Hani on 23 November, replacing the one that went in on
18 November. Cropped square around the face at 360×360 like the others. Same
filename, so no markup changed; a returning visitor may see the old photo
until their browser's cached copy expires.

Deploy: copy `img/speaker-ammar-saifuddin.jpg`. Nothing else changed.

### Six confirmed exhibitors added: the floor is 86
The page now carries every business the committee's sheet counts as
Confirmed, not only the ones marked Paid. On 23 November the sheet's Summary
tab showed 85 confirmed (79 Paid, 6 "Confirmed not paid") and its
"exhibitors 4 mktg" tab listed the same 85. The six that were missing:

- AL RAWI (Creative Services)
- HAVA HVAC (Real Estate & Construction)
- Raihaan Oudh (Manufacturing)
- Scentivana (Retail & Consumer Goods)
- SpotGenius (Technology & Innovation)
- The Ink Well (Creative Services)

**This reverses the paid-only rule of 9 November**, on Hani's instruction.
None of the six has paid yet, so each is a booking that has not completed. If
one drops out, the next import removes its card when the sheet's status
changes.

The page shows **86**, one more than the sheet, because Medtelligent stays:
it was Paid on 11 November and its status cell now holds a sponsorship note.

Scentivana keeps the description it had before 9 November, and SpotGenius its
logo and link. The other four are name and pavilion only. Names are as the
sheet has them, capitals included. The hero tile, the proof bullet and the
pavilion counts all follow.

Read from the sheet in a browser rather than from a CSV export, so the sheet's
"Additional Comments" for these six were not seen; a later import from an
export may add a description to some of them.

Deploy: copy `index.html`. Nothing else changed.

### Demitrus T. Evans: TEIL Firms added to her affiliation
Her company name now follows the Export Council wherever her affiliation is
shown, on Hani's instruction. The agenda row under "Insights for
Manufacturers" reads **Illinois District Export Council, TEIL Firms**, and her
speaker card reads "International business attorney; Illinois District Export
Council, TEIL Firms". The session description and her bio are unchanged.

Deploy: copy `index.html`. Nothing else changed.

### Huzaifa Hussain removed from the speakers
Removed on Hani's instruction. He is gone from the "Working with the
Government: Practical Workshop" agenda card, from that session's description
and from the speaker grid, and the hero's Speakers tile drops from 23 to 22.

Avatar tints are assigned by position in the speaker list, so the eleven
speakers after him each moved one tint along, matching what the React page
now derives. Tints only show where a photo fails to load.

Deploy: copy `index.html`. Nothing else changed.

### The 20 November sheet: 80 paid exhibitors
Exhibitors 71 to 80, from the committee's sheet of 20 November. Still
paid-only. Nine businesses are new to the floor, all with a Paid row and a
booth type in the sheet:

- Avicenna Clinical Research (Professional Services)
- E53 Fulfillment (Professional Services)
- Kismet Ventures Inc (Professional Services)
- Minuteman Press of EGV (Retail & Consumer Goods)
- Potohar Design and Remodeling (Real Estate & Construction)
- Remotation (Real Estate & Construction)
- Scrum Sweat (Professional Services)
- SMB Contracting (Real Estate & Construction)
- Taza Construction (Real Estate & Construction)

None of them has a logo or a description yet, so each card is name and
pavilion. Kismet Ventures gets the usual capitalisation fix ("inc" to "Inc").

**Two pavilion moves, from the sheet.** The committee's industry column now
puts iThink Solutions and Reliant Billing Services under Technology &
Innovation rather than Professional Services, and the cards follow it.
Professional Services is still the biggest pavilion at 17; Technology and Real
Estate are level on 12.

**Medtelligent stays, against the sheet.** Their status cell now reads "Can be
platinum", which is a sponsorship note rather than a booking status (the
Sponsors tab lists them as Bronze). They were Paid in the 11 November sheet and
have been on the floor since, so the import script carries an explicit
override for them until the committee restores the cell.

**Nafees Consulting's description is back.** The sheet now capitalises the C,
which silently un-matched the curated blurb and let the raw sheet comment
through; the key is corrected in the script.

The hero stat and the "exhibitors and more to come" line both read 80. The
exhibitor block itself is regenerated by `tr-react-app/scripts/build-exhibitors.mjs`,
so the card tints reshuffle (they go by position), which is why the diff is
larger than nine cards.

Deploy: copy `index.html`. No image changes.

### New photos for Munira Zahabi and Ammar Saifuddin
Both speaker headshots replaced with newer photos, cropped square around the
face at 360×360 like the others. Same filenames, so no markup changed.

Deploy: copy `img/speaker-munira-zahabi.jpg` and `img/speaker-ammar-saifuddin.jpg`.
Nothing else changed.

### Parwaaz Consulting: new logo, their own words, and a link
All three supplied by Mansoor.

**The logo** is the same artwork as before, but the copy taken from their Drive
folder had been trimmed tight to the ink and was clipping the descenders on
"consulting corporation". This one is their web version, which carries its own
padding. 600x253, 12 KB.

**The description** is now the company's full wording, replacing the condensed
third-person summary written from their Drive `.docx` earlier today. Like
Kettle & Oak and Ambees + Viking it is kept verbatim, so it keeps their first
person. It is the longest blurb on the floor, deliberately: its second sentence
explains what a PMO is, which is what a reader outside their industry needs
before the rest of the card means anything. Do not trim that to even the card
lengths up.

**The card is now linked** to parwaazcc.com, verified 200 and serving their own
site. It had no URL until now, so the card gains both the `exh-mark-link`
wrapper and the `exh-link` heading the other linked cards use.

Deploy: copy `index.html` and `img/`.

### DM Clinical Research gets its logo
Supplied by Mansoor. Their platinum tile was carrying the name set in type
because no artwork had been sent; it now carries the logo. Nothing else changed
&mdash; the fallback exists precisely so that adding a `file` is the whole edit.

The artwork arrived dark-on-light and already the right way round for the white
tile, so it needed only a trim and a strip. It is 270x107, small beside the rest
of `img/`, but the tile renders at 96x52 so that is still about 2.8x headroom.
A larger original would be worth swapping in if one turns up.

**smbiz is now the only sponsor without a logo**, and still the only one
without a confirmed address.

Deploy: copy `index.html` and `img/`.

### Sponsors become three tiers, and Shapiro+Raj leads
The band was a flat row of four. The committee's tote-bag artwork is the first
document to state tiers at all, and this follows it: **platinum, gold and
bronze, twelve sponsors**. The eyebrow changes from "Platinum sponsors" to
"Our valued sponsors", since the band is no longer only platinum.

**Platinum** &mdash; Shapiro+Raj, Kettle & Oak, Zee Signs, HarborTechAI, Ezzy
Manufacturing, DM Clinical Research. The four already here keep their places;
Shapiro+Raj and DM Clinical Research are new. Shapiro+Raj leads, as Mansoor
asked and as the artwork shows.

**Gold** &mdash; AI-Skills, Royal Cyber. **Bronze** &mdash; ALIS, Jafferjees, smbiz,
SpotGenius.

**Two sponsors have no logo artwork**, so the tile falls back to their name set
in Marcellus: DM Clinical Research and smbiz. They are not dropped &mdash; a missing
file is our gap, not theirs, and somebody who paid for a tier belongs on the
wall. Supply either logo and it replaces the text with no other change.

**smbiz is deliberately not linked.** `smbiz.com` answers 200 but serves no
`<title>` and nothing identifying them, so it cannot be confirmed as theirs. An
unverified link under a sponsor's name is worse than no link. Every other
address here was opened and checked: `shapiroraj.com` serves their own site,
`dmclinical.com` redirects to `dmclinicalresearch.com` so the target is what is
stored, and `spotgenius.com` is the parking-management company whose car mark is
on the artwork.

**Shapiro+Raj's logo was supplied as white artwork on transparency**, which is
the exact inverse of what this band needs &mdash; the tiles are white precisely
because every other logo is dark on light. It was inverted to black rather than
rasterised from the artwork photo. That loses the red accent on the "+"; a
proper colour lockup would be better if one is supplied.

Column counts are fixed per tier above 60rem rather than left to `auto-fit`,
which packed platinum 4+2 and bronze 3+1 and left a half-empty row under each.
Platinum is three up and bronze four, matching the artwork. Gold and bronze
tiles are shorter than platinum, so the tier reads in the layout and not only
in the label.

Deploy: copy `index.html` and `img/`.

### Twelve exhibitor logos from the committee's Drive
The floor goes from 34 logos to **46 of 71**. Color Along Pediatric Therapy,
Greenback Holdings, Medtelligent, Melt N Dip, Parwaaz Consulting, Pioneer Tours
& Travels, Simplify Recruiting, Rise and Crumble, Simply Delicious, The Trendy
Store, Vanilla Bean and Zee Signs Inc all stop showing a monogram.

This finishes the job the previous entry could not: the folder is now on disk,
so the artwork could actually be read.

**Four needed real work rather than a copy:**

- **Medtelligent** supplied only an Illustrator EPS, and ghostscript is not
  installed, so nothing could rasterise it. It is a DOS EPS, which carries a
  TIFF preview in its binary header — that was extracted directly (offset
  639851, 536415 bytes) and used. 557x461, enough for a 96px tile.
- **Pioneer Tours & Travels** supplied no logo at all, only a business card and
  a banner as PDF. The card was rendered with `sips`, the logo cropped out of
  it, and the card's pale mint ground flooded to white so the tile does not
  render as a tinted block.
- **Simply Delicious** supplied a promotional flyer, not a logo. The wordmark
  badge across the top of it was cropped out. Its pink ground is part of the
  badge artwork, not a background this added.
- **Greenback** and **Simplify Recruiting** arrived as SVG and are kept as SVG
  rather than rasterised.

Sizes follow the rest of `img/`: longest side 900px or less, 8&ndash;40 KB.
Artwork with transparency stays PNG and is quantised; artwork without it
becomes JPEG, since the tiles render at 96x52 and nothing here needs more.

**Still monogrammed: 25 of 71.** Those businesses have no folder in the Drive at
all, so there is nothing to add. Separately, Luxe Fine Jewelry, Namaa
Properties, Pioneer Tours and Simplify Recruiting have a logo but still no
description &mdash; their folders hold artwork and video only, so that copy has to
come from the committee.

Deploy: copy `index.html` and `img/`.

### Five descriptions from the committee's Drive
Color Along Pediatric Therapy, Melt N Dip, Parwaaz Consulting Corporation, The
Trendy Store and Zee Signs Inc. The floor now has **42 descriptions of 71**.

Each company supplied first-person marketing copy to the committee's shared
Drive folder of exhibitor materials — a .docx for Melt N Dip, Parwaaz and Zee
Signs, and text set inside a promotional image for Color Along and The Trendy
Store. These are neutral third-person condensations of it, the same treatment
the 6 November batch got. The facts are the exhibitors' own, not researched.

**The logos in that folder are NOT here.** The same folder holds usable logo
artwork for at least Color Along, Melt N Dip, Parwaaz, The Trendy Store, Zee
Signs and Simplify Recruiting, plus archives and vector files for Vanilla Bean,
Greenback, Medtelligent and Pioneer Tours. None could be retrieved: the folder
lives on a shared drive that is not synced to the machine doing this work, and
the connector returns images for viewing rather than files that can be written
to disk. Those cards still render a monogram. Getting the folder onto disk —
syncing that shared drive, or downloading it — is all that is needed.

Deploy: copy `index.html`.

### Ambees + Viking and HarborTechAI describe themselves
Both supplied by the committee on 17 November and kept verbatim, so like Kettle
& Oak they carry the company's own voice rather than the neutral third-person
summary the rest of the floor uses. The floor now has **37 descriptions of 71**.

**Ambees + Viking** had no description at all — its card was name and pavilion
only. It is a family-run Chicagoland manufacturer of awards, plaques, trophies,
medals, signage and personalised gifts, made in-house in Westchester, IL.

**HarborTechAI** replaces one. The old line was a neutral summary of their
6 November email ("an AI and automation consultancy founded in 2025..."); the
new copy is their own pitch and leads with a named product, Combo Studio,
instead of the consultancy framing.

Both live in the `BLURBS` map inside the import script, not in the generated
array, so the next sheet export keeps them. Regenerating against the 12
November sheet reproduced the committed file exactly apart from these two
lines — 71 exhibitors, unchanged.

Deploy: copy `index.html`.

### Mustansir Saifuddin and Shabbir Tapal join the AI panel
Both with portraits, supplied by the committee. The AI session goes from four
speakers to six and the hero tile from **21 to 23**.

**Mustansir Saifuddin is not Ammar Saifuddin.** They are two different people
who share a surname, and the page now carries both — Ammar on Biz Lifecycle,
Mustansir here. Worth stating plainly because Ammar's entry was itself written
"Mustansir Saifuddin" until the committee corrected his first name, so the two
names have already been confused once. The supplied photographs are plainly
different men. Their initials keep them apart in the grid as well: MS and AS.

**Nine other speakers changed colour.** Tints are assigned by position in the
array, so inserting two people at index 5 and 6 rotates every tint after them —
Yusuf Hakim, Ian Quan, Hussain Ezzy, Fakhruddin Cutlerywala, Huzaifa Hussain,
Shabbir Katabji, Willette LeGrant, Turan Quettawala and Demitrus T. Evans. The
new values were computed with the React app's own assignment, not picked by
hand, so the two sites still agree. Nobody sharing initials shares a tint.

This is the drift the 3 November entry warned about: the grid here is a copy of
a list that lives somewhere else, and an insertion reshuffles most of it.

Deploy: copy `index.html` and `img/`.

### Zain Raj's description, replaced with the committee's own copy
His keynote card now carries the text the committee supplied, in place of the
third-person rewrite that had been there since 6 November. Nothing else about
him changes — name, title and the CEO Stories session are the same, and the
agenda rail never carried a bio.

It is a straight replacement, so what the old copy had and this one does not
goes with it: the Epsilon Agency Services and Euro RSCG Discovery roles, the
FCB/JWT/Grey history, the two-time Amazon bestseller line for *Brand Rituals*,
the Wall Street Journal/Forbes/Fast Company mentions, and the framing of the
keynote as being about brand loyalty. If any of that should stay, it needs
adding back deliberately.

**Two paragraphs now, not one.** The copy opens with a pitch for the session
and then gives the biography; they do different jobs and run together badly as
a single block. `.spk-more > p` already carries its own `margin-top`, so a
second `<p>` spaces itself and no CSS changed. He is the only speaker with a
multi-paragraph bio.

One thing to note: the first paragraph speaks to the reader directly — "Think
beyond...", "Learn about...". No other bio on the page does, and it is the
voice the 6 November rewrite had removed. It is kept because it is the
committee's wording, but it is theirs to reconsider.

`exhibitors.html` is untouched: it has no Zain Raj at all, so there is nothing
there to correct twice.

Deploy: copy `index.html`.

### Kettle & Oak's company description
Supplied by the committee, so it keeps their first-person voice where the rest
of the exhibitor blurbs are neutral third-person. Their sheet comment was the
single word "Platinum" — logistics, not a description — which the import
rightly discarded; this replaces it. It lives in the import script, so the next
sheet export keeps it. The floor now has 20 descriptions of 54.

### The mobile agenda groups by day, and the platinum badge carries
On a phone the agenda collapsed to one column **still interleaved hour by
hour** — 9am Saturday, 9am Sunday, 10am Saturday — which is correct across a
shared time axis and nonsense read as a single list. It now runs **all of
Saturday, then all of Sunday**.

No second DOM to do it. Desktop genuinely needs the interleaved order, because
that is what puts 11am level with 11am in a three-column grid; mobile reorders
with `order`, fed by a `--o` custom property set per cell as
`dayIndex * 100 + hourIndex`. The two day headings, hidden on mobile until now,
take `--o` 0 and 100 and become the thing that separates the groups.

The hour rail goes with it, so `.sess-when` swaps from naming the day to naming
the hour — the day is the heading now, and *when* is the one thing each card
still has to say. The old note that grouping by day "would need a different DOM
order than the desktop grid" is gone; it does not.

Desktop is untouched: still two columns of seven, rail and day headings
visible, hour-on-card hidden.

**The platinum eyebrow becomes a badge.** At the page's default eyebrow size it
read as a caption on the heading rather than a billing, which is the wrong
weight for the one line stating what the top tier bought. Gold rule, gold tint
and more tracking — borrowing the `.key-badge` treatment the keynote cards
already use — and the heading goes up to `clamp(2rem, 4.4vw, 3rem)`.

Deploy: copy `index.html`.

### Platinum sponsors take the slot under the hero
Four sponsors — Ezzy Manufacturing, HarborTechAI, Kettle & Oak and Zee Signs —
each a logo tile linked to their site with the domain printed underneath. A
sponsor at the top tier is buying the most-seen position on the page, and the
slot straight after the fold is it.

**The keynote promo is moved, not deleted.** It went back to its original home
after the programme, so Abidali's artwork and the page's only Register CTA
attached to a named draw both survive. Deleting it would have traded the
strongest conversion element on the page for a sponsor wall.

Three details that took iterations, recorded so nobody undoes them:

- **White tiles on the dark band.** Every logo supplied is dark artwork on a
  light ground; on `#150c1d` they are empty rectangles.
- **A fixed tile height, not `aspect-ratio`.** A grid item keeps
  `min-height:auto`, so the box grows to whatever the logo wants and four tiles
  end up four different heights — the one thing a sponsor wall must not do.
- **`width/height:100%` + `object-fit:contain`, not `max-width/max-height`.**
  `max-*` let an oversized logo push out of the fixed-height tile and over the
  domain beneath it.

Ezzy's logo arrived as a 1200×1200 file whose artwork occupied only y 467–732 —
two thirds was padding, so `contain` fitted it by height and rendered it a third
the size of the wordmarks beside it. Trimmed to its content bounds.

Each URL was confirmed before listing: `ezzymanufacturing.com` redirects to
`ezzymfg.com`, which is the form stored, and Zee Signs is at
`zeesignschicago.com` — the `zeesigns.com` their wordmark implies does not
resolve.

Deploy: copy `index.html` and `img/`.

### Speaker bios collapse, so the cards stay even
Four of twenty speakers have a bio and sixteen do not. Printed open, those four
ran several times taller than their neighbours — and because grid rows stretch
to the tallest card, every short card sharing a row with one gained a hole
underneath it.

The bios are not deleted; the committee supplied them and three arrived only
last week. They sit behind a **"Read bio"** disclosure instead: one line when
collapsed, so a row is even whether or not the cards in it have a bio, and
expanding grows only the row it is in. The `summary` is restyled off its
default triangle to a small uppercase label with a +/− affordance.

Also fixed: a source comment on the Sunday 12:00 slot quoted the committee's
internal "Locked for Org (TBD)" phrasing. Comments ship in page source, so that
published the exact shorthand the previous release said it was withholding. The
comment now says the slot is reserved and not yet public.

Deploy: copy `index.html`.

### The committee's 3 November speaker schedule, reconciled
Every open slot is filled and the programme now matches the committee's own
document. **Speakers 18 → 20, sessions 8 → 12**, and no slot anywhere reads
"Programme to be announced".

**Added.** Shabbir Katabji to the government workshop, Munira Zahabi to Biz
Lifecycle, and Turan Quettawala with the Sunday 12:00 slot the schedule
creates ("Insights from Manufacturers"). Bios for Ian Quan, Tasneem Talib Ali
and Turan Quettawala.

**Removed.** Hussain Presswala, who appears nowhere in the 3 November document
and was live on the AI panel until now. This is the only change that takes a
named person off a published page.

**Renamed.** "Selling to the Government" → "Working with the Government:
Practical Workshop". "How do I use AI in my business?" → "How AI can help SMBs
grow revenue and scale their business". "Mustaali Kanch" → "Mustaali
Kanchwala", which the schedule spells in full.

Yusuf Hakim finally has a session — the AI panel — so his card stops reading
"Session to be announced".

**Not published**, because it is internal scheduling language rather than
programme: the three "Locked for Org (TBD)" blocks, the two parenthesised TBD
names on Biz Lifecycle, and the MC/host list. The to-be-announced lines carry
the same information without publishing the shorthand.

**Held back.** Abidali's title, which the document reverts to "Co-Founder and
Director at Dallas Venture Capital" against what has been live since 23
October, and the Wipro bio attached to it. Pending a decision.

The draft note above the agenda is gone — it promised that remaining slots and
the keynotes would be announced as finalised, which describes a page that no
longer exists.

**The speaker grid is now generated** from the React app's SPEAKERS array
rather than hand-written. Avatar tints are assigned by array position, so a
single insertion reshuffles most of them, and hand-maintaining that here is
exactly how the two sites drift. Agenda chips are tinted from the same source,
which they never were before.

Deploy: copy `index.html`.

### Five speaker portraits
Mufaddal Khambaty and Tasneem Talib Ali stop showing initials; Abdeali
Nagarwala, Alifya Kagalwala and Yusuf Hakim get replacements.

All squared and resized to 360×360 to match every other portrait. The crops are
**not** centred: three originals are portrait or landscape orientation with the
face high or off-centre, and a naive centre crop takes the top off someone's
head. Each was framed by eye and checked at both 64px circular and card size
before committing.

Two filenames did not match a speaker and were resolved by surname rather than
guessed — "Muffadal khambaty" is Mufaddal Khambaty, and "Tasneen Ali" is
Tasneem Talib Ali, where the other Tasneem on the roster is Tasneem Khokha.

### Willette LeGrant speaks on Manufacturing Opportunities
The sixth portrait arrived unattached and was held back — there was no session
or title to put with it. The committee supplied both on 4 November, so she goes
in as the **first named speaker** on Saturday 2:00 pm, a slot that had read
"Speakers to be announced" since launch.

Her 2:00–2:30 segment is in the session note: SBA manufacturing resources, the
Made in America Initiative, and the DoW–SBA memorandum of understanding on the
industrial defense base. The to-be-announced line narrows from "Speakers" to
"Further speakers" rather than disappearing — the Illinois Manufacturing
Association half of that slot still has nobody attached.

"US-SBA" is spelled out, because the page writes out Apex Accelerator and the
Illinois Manufacturing Association too.

Her card sits before Yusuf's rather than at the end, which would strand a plain
card after Abeezar's full-width keynote row. That shifts the React page's tint
rotation for Yusuf Hakim and Abeezar Tybejee, and both are updated here to
match. Speakers 17 → 18.

Deploy: copy `img/`. No markup changed — the page already referenced every one
of these filenames and was falling back to initials.

### Sunday's keynote is Abeezar Tybejee
The Sunday 11:00 slot read "Keynote Open" in the committee's draft — a keynote
with no session and no speaker — and this page carried it as a pending card
with no invented title. The committee confirmed him on 31 October.

**Both days now run a CEO Stories keynote at 11:00.** That is the committee's
own framing, not a duplicated row, and the session line is theirs verbatim:
"Prominent CEOs share their journeys and learnings — so you don't make the same
mistake."

**Abeezar Tybejee, CEO, Shipcom Wireless**, with his portrait. Speakers 16 →
17. He is the only speaker carrying a bio: Abidali's standing is made by the
promo band with his artwork and a Register CTA, and Abeezar has no artwork, so
his case has to be made in words. A bio under every name would turn a scannable
grid into an essay.

His card is last in the grid rather than beside Abidali's. `.spk-card.key`
takes a full-width row wherever it falls, so Saturday's keynote opens the grid
and Sunday's closes it — and the React page assigns avatar tints by position,
where inserting him second would move 15 of 16 existing speakers onto new
tints, every one hand-written twice here.

Deploy: copy `index.html` and `img/`.

### Raffle ticket, AI panel portraits, and Yusuf Hakim
Carried across from the Jamaat-portal version, where both shipped on 27
October. This page had neither.

**Every registration includes a raffle ticket.** Committee wording: a fifth
line on the Attendee pass list, and a sentence in the registration lede —
"prizes include big-screen TV, iPad, and more!". The committee also wants that
sentence inside the JotForm, under the over-16 notice; that lives on JotForm,
not here.

**Portraits for Abdeali Nagarwala and Alifya Kagalwala.** Both were already
referenced by the AI-panel avatars and speaker cards, which fell back to
initials because the files were missing — so adding the files was the whole
change.

**Yusuf Hakim joins the speaker grid**, taking the count from 15 to 16. He has
no slot yet, so his card reads "Session to be announced" and he is deliberately
absent from every agenda lineup: a speaker on the grid with no session is
honest, a speaker in the wrong session is not. His avatar tint matches the one
the React page's rotation assigns him at index 15 — keep the two in step.

Deploy: copy `index.html` and `img/`.

### Cysora's logo, and a dark tile for white logos
Cysora's mark is drawn in white — `fill="white"`, nothing else — which is what
a company uses on its own dark header, and which renders as an **empty box** on
this grid's white slot. It is the third exhibitor to supply one, after Kettle &
Oak and Smooth Solutions, so it is worth handling rather than working around.

Recolouring somebody's logo is not ours to do, so the **backing** changes
instead: the card swaps its white tile for the violet tint it already carries.
Every tint clears 5:1 against white.

One trap found in the first render: the `<img>` backing has to become the tint
too, not `transparent`. The monogram sits underneath every logo as the
missing-file fallback, and a see-through image let the "CY" show through the
mark. Matching the tile hides it while keeping the fallback — a failed load
still hides the image and uncovers the letters as intended.

**15 logos, 17 links** across 54 exhibitors.

Deploy: copy `index.html` and `img/`.

### Xcelacore AI's description, and links for Emrixtech and Cysora
**Xcelacore AI** gets a description — the company's own wording, supplied by
its owner, so it is the one blurb on this page that is not a neutral summary
written for it.

**Emrixtech** and **Cysora** get links but no logos, for reasons worth
recording so nobody re-attempts them:

- Emrixtech's header logo (`Asset-10.svg`, lazy-loaded behind a base64
  placeholder) is a partial asset that renders as a bare orange "x" on its own
  — a broken image rather than a mark.
- Every logo image on Cysora's homepage belongs to a **client** of theirs
  (burhani, panxpan, siimgroup, zeloop). Taking one would put another company's
  mark on Cysora's card, which is the worst outcome available here.

**19 blurbs, 14 logos, 17 links** across 54 exhibitors.

Deploy: copy `index.html`.

### Royal Cyber's logo, and Xcelacore AI joins the floor
**Royal Cyber** now has its logo. It had to be supplied as a file: the site
sits behind a Cloudflare challenge that returns 403 to anything without a
browser session, so it cannot be read programmatically. The SVG is a single
path filled `#003863`, a dark navy drawn for light backgrounds, so it needed
none of the handling Kettle & Oak and Smooth Solutions did.

**Xcelacore AI** is added at Mansoor's request, and is published **against its
status in the committee's sheet** — that row reads "Contacted n wtg" as of the
23 October export, a lead rather than a confirmed exhibitor. It goes in as a
declared override in the import script rather than a hand-edit here, which the
next import would silently undo, and every run now prints `PUBLISHED AGAINST
SHEET STATUS` naming the business and the sheet's own wording. **The real fix
is updating the sheet**; when that row says "Confirmed not paid" the override
should be deleted and the import will pick it up by itself.

Its pavilion comes from the sheet's own industry column — Technology &
Innovation, which takes that pavilion from 8 to 9 and the floor from **53 to
54**. The hero tile and proof bullet follow.

The section now carries **14 logos and 15 links**.

Deploy: copy `index.html` and `img/`.

### Four more exhibitor logos and links
**Shirin Marvi Real Estate** supplied a business card — which beats both routes
used so far, since she registered with a Gmail address and neither the email
domain nor a name search would have found her. The logo is cropped out of the
card; the card also carried a phone number and a personal Gmail, and neither
belongs on a public page, so the crop stops above them and the card itself is
not committed.

**Ezzy Associates** publishes `logo-lockup-black.svg` — a dark lockup meant for
light backgrounds, which is exactly what this grid needs and rarer than it
should be.

**Royal Cyber** gets a link but no logo. The site sits behind a Cloudflare
challenge that returns 403 to anything without a browser session, so it cannot
be read programmatically at all; the URL is the committee's and resolves for a
human, but unlike every other entry it could not be confirmed from here.

**Smooth Solutions Medspa** gets a link but no logo. Their only web logo is
white-on-transparent and ships as an inline SVG sprite icon rather than a file,
so there is nothing to put on a white card — the Kettle & Oak trap again,
without a dark variant to fall back on.

The section now carries **12 logos and 14 links**.
Deploy: copy `index.html` and `img/`.

### The exhibitor floor goes on the page
This page has claimed "80 exhibitors and more to come, across eight industry
pavilions" and "Eight focused zones" since launch, and then showed neither.
Not one exhibitor was named, and of the eight pavilions only Manufacturing was
ever mentioned. A new **Who is on the floor** section, between the guests of
honour and the registration choice, delivers both.

**53 exhibitors, not 80.** The committee's sheet lists 92 businesses, of which
53 are marked Paid or Confirmed-not-paid. The rest are leads, declines and
undecideds, and none of them can be announced. The hero tile and the proof
bullet now both say 53 — the old 80 did not survive putting the actual floor
on the page beneath it.

**The eight pavilions, named at last**, with a count each: Food & Hospitality
12, Retail & Consumer Goods 8, Technology & Innovation 8, Professional Services
7, Manufacturing 7, Real Estate & Construction 7, Healthcare & Wellness 3,
Creative Services 1. The strip doubles as a filter — 53 cards is past what is
browsable on a phone, and the counts are the thing the committee asked to
highlight, so one control does both jobs.

**Ten real logos, and a slot shaped to hold them.** They come from the
exhibitors' own websites, and the sheet's email column is what makes them
attributable — 15 of the 53 gave a company-domain address, so the business and
the site are linked by their own data rather than by a name search. The other
38 use Gmail or Yahoo, and guessing from a name like WOLF, AMAZ or Tip Top
risks putting the wrong company's logo on the page. Those keep a monogram.

Logos get a **wide** slot, 96×52, because company logos are overwhelmingly
wordmarks and a wordmark letterboxed into a square comes out a few pixels tall
— BluPencil Consulting and SBS America were unreadable at 52×52. The monogram
keeps its square, so the grid only changes shape where there is a logo, and the
monogram stays underneath so a missing file uncovers letters rather than an
empty box.

Which card gets which is decided at import, not in the browser: the script
looks for `img/exhibitor-<slug>.{svg,png,jpg,jpeg,webp}`. **Dropping a logo
into `img/` is no longer enough on its own — re-run the script.**

**Those ten link to the company's website**, opening in a new tab. Each URL was
opened and confirmed to resolve before being listed — a link is a stronger
claim than a logo, because sending a reader to the wrong business is worse than
showing them the wrong mark. The name carries the link and gets an underline
and an external-link icon; the logo repeats it for the mouse but is
`aria-hidden` with `tabindex="-1"`, so neither the tab order nor a screen
reader meets the same destination twice. All carry `rel="noopener noreferrer"`.

The other 43 cards are deliberately not linked and are not clickable. Their
exhibitors gave a Gmail or Yahoo address, so nothing in the committee's data
identifies their website, and a wrong link is a worse failure than no link.

**The cards are generated, not hand-written.** Everything between the
`EXHIBITORS` markers comes from the sheet via
`tr-react-app/scripts/build-exhibitors.mjs`, which rewrites this file and the
React page from one source. Hand-editing that block loses the edit on the next
import; name and description corrections belong in the script. The filter
script and the styles are hand-written and are left alone.

Note the cards carry no `.rv` class. The reveal observer runs once at load and
`.rv` starts at `opacity: 0`, so a card first revealed by a filter click would
never be observed and would stay invisible.

**Still missing:** sponsorship. The sheet's Sponsors columns are empty on all
92 rows, so there is nothing to show — Kettle & Oak's "platinum booth $950" is
a booth size, not a sponsor tier. And only 18 of 53 exhibitors have a usable
description; the rest render as name and pavilion, which stands on its own.

Deploy: copy `index.html`. Nothing else changed.

### Abidali Neemuchwala is "Tech Investor and Ex-CEO Wipro" everywhere
He carried two different titles on this page. The hero proof bullet, the
keynote image alt text, the speaker row and the speaker card all described him
as "Co-Founder and Director at Dallas Venture Capital, previously CEO and
Managing Director of Wipro"; the Jamaat-portal version had already been
shortened to **Tech Investor and Ex-CEO Wipro**. All four now use the short
form, so the two sites agree and the page no longer contradicts itself.

The short form is also the stronger one in the hero: "Ex-CEO Wipro" is the
claim that persuades, and it was buried at the end of a 17-word title.

Deploy: copy `index.html`. Nothing else changed.

### Entry is free, pre-registration required
The committee made attendee entry free on 21 October. Every "$5 in advance,
$10 at the door" reference on this site is gone, replaced by free entry stated
alongside the condition that attends it.

**Both halves, every time.** "Free" on its own reads as walk-up, which is
exactly what pre-registration exists to prevent, so the requirement travels
with the price everywhere it appears: the hero glance tile (now **Free /
Entry / Pre-registration required**), the hero deadline line, the Attendee
price block, the registration lede, the form note, and the "How do I register?"
answer.

**Zelle is gone from the page.** The registration lede said "Payment is $5 by
Zelle"; it now says there is nothing to pay but everyone attending must
register. The form note promised confirmation "once payment is received" and
now promises it once the form is in.

**The JotForm still contradicts this.** The embedded attendee form at
`form.jotform.com/262430125585151` continues to state a fee and ask for Zelle
payment to `tr@chicagojamaat.org`. That lives on JotForm, not in this
repository, and has to be changed there. Until it is, a reader is told entry is
free and then asked to pay — the single most damaging thing currently on the
site.

`exhibitors.html` was not touched: it carries no attendee price block, and it
is already well behind `index.html`.

Deploy: copy `index.html`. Nothing else changed.

### Conversion pass on the hero
Three changes aimed at one thing: more people registering.

**A proof stack replaces the single exhibitor line.** Three rows, one reason
each &mdash; the 80 exhibitors, the opening keynote (Abidali Neemuchwala, ex-CEO
of Wipro), and the two Congressmen attending as guests of honour. Those names
were the most persuasive thing on the page and they sat 55&ndash;60% down it, so
a reader decided whether to register long before meeting them. Numbers persuade
nobody; a former Wipro CEO and two sitting Congressmen do.

**A deadline under the buttons.** The page had no urgency of any kind &mdash; no
"closes", no "limited", no early-bird. The $5/$10 split already was an incentive
and was never framed as one with a date.

> **The date is a placeholder.** "3 December" was not set by anybody. Confirm it
> or change it. If advance registration has no cut-off, drop the date and keep
> "$5 in advance, $10 at the door", which is true today, rather than inventing
> one.

**The keynote band moved to directly after the hero**, from ~55% down. It is the
only block that shows a face, names the draw and carries a Register button, and
almost nobody was scrolling far enough to reach it. Section tints re-flipped
through the rest of the page to keep the alternation.

Checked for horizontal overflow at 500, 820 and 1280px: none. Not verified on a
real handset &mdash; headless Chrome clamps the viewport at 500px, so anything
narrower cannot be measured here.

**Not addressed, and worth more than all of the above:** the registration form
tells people to pay $5 in advance and gives them no way to do it &mdash; it has no
payment field and the word "Zelle" does not appear on it, though the FAQ says
the details are there. It also asks for ten required fields for a $5 ticket,
three of which are city/state/country for a Chicagoland event. Both are in the
JotForm account, not this repo.

### The exhibitor floor, in the hero &mdash; and the 20 Oct agenda updates
**80 exhibitors** now leads the at-a-glance stats, and a line under them says
what kind of floor it is: eight industry pavilions, with a dedicated focus on
manufacturing. An expo is judged on how many businesses are on the floor and
the hero said nothing about it.

Worded for **this** page's audience: the attendee version has no exhibitor form
and no "Exhibit with us" CTA, so the floor is something to come and see &mdash;
"two days to walk the floor and meet them" &mdash; not something to join. The
Jamaat-facing page carries the same figure with an exhibitor CTA under it.

"14 Hours / Of programme across the weekend" comes out to make room: the meta
block two lines above already says "8:30am &ndash; 3:30pm both days", so the hours
were stated twice within a screen.

**80 is a committee figure.** Unlike the other three it derives from nothing on
this page, so it cannot be checked here and will go stale unless someone updates
it &mdash; in the stat and in the line, both marked.

Carried across from the Jamaat site, which had them first:
- Saturday 1pm is **"Selling to the Government: A Hands-On Workshop"**, with
  **Ian Quan** of Apex Accelerator joining Hussain Ezzy, Fakhruddin Cutlerywala
  and Huzaifa Hussain. Speakers 14 &rarr; 15.
- **3pm on both days is "Raffles and Networking Bingo"**, so those two slots stop
  being open. Sessions 6 &rarr; 8 &mdash; that figure is derived from the agenda and
  has to be re-counted whenever a slot stops being open.
- Portraits for **Saba Haider, Ian Quan**, and the three remaining guests of
  honour &mdash; **Dr. M. Anand Prakash, Zaman Mehdi, John Curran**. Every guest
  card now has a face.
- Pending keynote reads "Speaker to be announced".

### The Saturday keynote gets a promo band, and Abidali a portrait
The committee's own social card for the keynote now runs as a band straight
after the programme, so it lands on a reader who has just passed the 11:00 am
slot. It is the one place on the page with a direct **Register to attend** CTA
attached to a named draw.

The artwork already carries his name and title in its own typography, so the
copy beside it deliberately does **not** repeat them &mdash; it gives the slot,
the session and the action instead.

His face was cropped out of the same card for `img/speaker-abidali-neemuchwala.jpg`,
which the speaker card and his agenda avatar pick up automatically &mdash; the
first real photograph of any of the fourteen. The crop keeps the card's yellow
backing, which reads deliberately in a circle.

**Two naming notes from the artwork.** It gives his full name as **Abidali
Zainuddin Neemuchwala**, where the page says "Abidali Neemuchwala". And its
title line is **"Co-Founder and Director at Dallas Venture Capital"** with no
mention of Wipro &mdash; the "previously CEO and Managing Director, Wipro" half on
the page came from project notes, not from committee material. Both left as they
are for now; the committee should pick which is correct.

### Guests of honour get a section
The five public officials were one sentence &mdash; "Also expected to attend:" &mdash;
run together at the foot of the agenda. They now have a section of their own
with a card each, following the brochure's page 2 ("Distinguished Guests of
Honor"), which gives the two Congressmen a portrait and the honorific.

**Portrait rights are not a question here, for once.** Both are official US
House portraits &mdash; works of the federal government, so public domain. They
were pulled out of the brochure PDF with `pdfimages` and its gold frame cropped
off. New files: `img/guest-raja-krishnamoorthi.jpg`,
`img/guest-jonathan-jackson.jpg`.

The cards borrow the speaker card's shape but frame the portrait as a rounded
rectangle rather than a disc: a circular crop cuts the composition of a formal
portrait, and the different shape says "not a speaker" without a label. The
three guests with no photograph fall back to initials on a tint, exactly as the
speaker avatars do.

**Still outstanding, and more pointed now there are faces:** none of these
offices has been asked whether they are content to be named and pictured on a
public page.

### The schedule shares one time axis
The two days were independent stacks, so the hours did not line up. Saturday
10am is a one-line open slot; Sunday 10am carries a four-speaker panel &mdash; so
by 11am the two keynotes, the thing a reader most wants to compare, sat about
150px apart, and 1pm on one day was level with 2pm on the other. "11:00 am" was
printed fourteen times.

Both days run the identical seven hours, which makes a shared axis possible.
There is now **one grid**: an hour rail down the left, then that hour on each
day. Rows size to the taller card. The keynotes line up and read as a pair &mdash;
one named, one pending. "What is on at 1pm" is a glance. Fourteen time labels
become seven.

Open slots stretch to their row and centre their text, so a short card reads as
a deliberate block rather than floating in the gap left by a tall neighbour.

**Below 880px** there is no room for a rail plus two columns, so it collapses to
one column grouped **by hour**: the rail label becomes a full-width row heading
and each card names its own day. Grouping by day instead would need a different
DOM order than the desktop grid.

### Who attends, and why &mdash; rewritten from the 2026 brochure
Both sections now use the committee's own "Biz Connect Showcase &mdash; Event of
the Year 2026" brochure, which makes the case far better than the page did.

**Who attends** was twelve chips &mdash; Entrepreneurs, Business owners,
Professionals, Manufacturers &mdash; naming audiences without saying why any of
them was there. It is now **"Who you'll meet"**: six roles, each with the reason
that role is in the room (Executives, seeking partners and vendors; Founders,
ready to raise or launch; Investors, looking for vetted opportunities; and so
on). A motive is what makes a room legible &mdash; it tells a reader who they
want to find, and whether anyone wants to find them.

**New section: "Eight reasons to attend"** (brochure page 3, "What's in it for
you"), between Who attends and Programme. Fresh perspectives, sector pavilions,
brand visibility, real conversations, hands-on workshops, connections that last,
CEO stories, networking bingo. Nav gains a "Why Attend" entry and every section
below it flips tint to keep the alternation.

One correction carried in: the brochure titles its seventh reason
**"Manufacturing"** but the body reads "Learn from CEOs as they share their
journeys and insights", which describes **CEO Stories**, the Saturday keynote.
The body is unambiguous and matches a real session, so it is titled CEO Stories
here. If a manufacturing reason was intended, the Manufacturing Opportunities
session is the one to point at.

### Speakers become cards, and the keynote is featured
The portrait strip was fourteen identical 88px discs with a name and a session
under each. It had nowhere to put a title &mdash; so Abidali Neemuchwala's
credentials appeared once, buried in an agenda card &mdash; and fourteen across six
columns ended 6/6/2 with the last row stranded.

Each speaker is now a **card**: avatar, name, title where there is one, session.
The **keynote takes the full first row** with a gold border, a "Keynote" badge and
a larger avatar; he is the headline booking and was previously indistinguishable
from the other thirteen.

**Avatar tints.** Three shades from one hue family, assigned in list order rather
than hashed from the name. Fourteen identical discs read as a placeholder grid,
and two pairs collide on their initials &mdash; Abidali Neemuchwala / Abdeali
Nagarwala are both "AN", Mufaddal Khambaty / Mustaali Kanch are both "MK" &mdash;
so without this they are literally the same circle. The assignment guarantees no
two people sharing initials share a tint. All three carry white text above 5:1
(#6B2F9E 8.1:1, #4A2470 12.4:1, #8B4BBF 5.2:1); keep any replacement above 4.5:1,
since the initials are the only content in the disc.

**Photographs are still missing &mdash; all fourteen.** Nothing matches
`img/speaker-<first>-<last>.jpg` yet, so every card shows initials. Dropping a
file in is the whole change; no code edit.

### The full agenda moves under the two day cards
The timetable now sits inside the **Programme** section, directly beneath the 01
Discover / 02 Grow cards and the line that introduces it &mdash; "Confirmed
sessions and speakers are listed below." That sentence pointed at content two
sections away; it now points at the thing immediately under it.

**Speakers** keeps the portrait lineup and the "Also expected to attend" notice,
and its intro no longer says sessions are listed below, because they are not &mdash;
they are above. It describes the people instead, and the eyebrow drops "&amp;
sessions" to match.

### The agenda gets a real heading
"Full agenda, both days" was a 0.74rem uppercase label sitting between the lineup
strip and the timetable, where it read as a caption on the portraits above rather
than a title for the grid below. It is now **Biz Connect Chicago 2026 Speaker
Agenda** &mdash; a serif `<h3>` at display size with a gold rule under it, which
also puts the timetable under the section `<h2>` in the document outline instead
of leaving it as an unlabelled grid.

### Saturday's keynote is named, and the open slots are shown
**Abidali Neemuchwala** &mdash; Co-Founder and Director at Dallas Venture Capital,
previously CEO and Managing Director of Wipro &mdash; is published as the speaker
for the Saturday 11am keynote, **CEO Stories**. Confirmed by Mansoor Anjarwala on
16 October. Speaker count in the hero goes 13 &rarr; 14, and he leads the lineup
strip. A photograph drops in at `img/speaker-abidali-neemuchwala.jpg` if one is
supplied; until then the avatar shows his initials like everyone else's.

**The Sunday 11am slot was never a session.** The schedule reads "Keynote Open"
&mdash; an open keynote slot with no session and no speaker. This page had been
showing a "Closing keynote" with a description of what it would cover; both were
invented here, not taken from the schedule, and are now gone. The card reads
"Keynote" and carries the "Speaker announced soon" pill, nothing more.

**Both days now run 9am&ndash;3pm, as the schedule does.** The five hours it marks
"Open slot &mdash; Program to be announced" (9am, 10am and 3pm Saturday; 9am, 12pm
and 3pm Sunday) are published as dashed, muted cards rather than left out. Leaving
them out made a half-built programme look finished, and the page claims
8:30am&ndash;3:30pm days while showing nothing before 11am.

Two small CSS additions: `.sess.open` for those cards, and a keynote-card override
so a named speaker on the violet gradient is legible &mdash; the `--ink-3` title
colour and the violet avatar disc both vanish against it.

**`exhibitors.html` does not have any of this.** It still has no speakers section
at all, so this is not a three-line fix there; the whole section needs porting
across.

### Countdown replaced by the at-a-glance stats
The hero's days/hours/minutes/seconds counter is gone, along with its script and
CSS. A ticking clock seven weeks out is motion without information. The four
stats &mdash; 2 days, 13 speakers, 6 sessions, $5 entry &mdash; now sit in its place,
and the separate band below the hero is removed so the figures appear once.

Two CSS notes for whoever edits this next:
- `.glance-grid li` needs `min-width:0`, or grid cells refuse to shrink below
  their content and the hero clips them.
- The `.hero-stats` media query must sit **after** the base `.glance-grid` rule.
  It was written before it, so it was dead &mdash; `auto-fit` happened to give the
  right answer, which hid the mistake.

Verified at a real 375px viewport: two columns, zero clipped cells, no document
overflow. Headless screenshots below ~500px are misleading here (see Working
notes in CLAUDE.md) &mdash; measure with a DOM probe instead.

### Keynote cards, and an at-a-glance band
The two keynote slots were dashed outlines reading "to be announced" &mdash; they
looked like holes. They are now the strongest cards in the agenda: dark violet
gradient, gold keynote label, and a gold "Speaker announced soon" pill. Saturday
carries its real session theme from the schedule, **CEO Stories**, which is in the
source and is not a person's name, so it publishes safely while the speaker is
still marked TBD.

A dark **at-a-glance band** sits under the hero: 2 days, 13 speakers, 6 sessions,
$5 entry. Every figure is drawn from what the page already states. It breaks up a
long run of text and puts the scale of the event above the fold-ish.

Contrast checked on the new dark cards: 15.93:1 heading, 8.96:1 gold label and
badge, 7.72:1 body. No horizontal overflow at 1280 or 375px.

### Speakers section leads with the people &mdash; and a contrast fix
A lineup strip now opens the section: all thirteen named speakers as 88px
portraits with their name and session beneath, before the timetable. The section
asks "Who you will hear from" and previously answered with a schedule whose
speakers were 34px discs at the bottom of each card.

**Accessibility fix.** `.sess-time` and the audience-card icons used
`--hero-gold` (#E3BE63) on white: **1.78:1**, well under the 4.5:1 AA needs.
Both now use `--gold` (#7E5D12), the token the palette already carries for light
surfaces and which `.place-kind` was already using &mdash; **6.07:1**. This was a
regression introduced with those two components; the rest of the site was
unaffected because gold elsewhere sits on the dark hero and band.

Checked at 1280, 768 and 375px: no horizontal overflow, and portraits drop to
68px below 520px.

### Preferred hotel gets a block of its own
The hotel moved out of the venue facts list into its own card below the venue
photographs: exterior photograph, address, the group-rate note, and two links
&mdash; Google Maps directions and the Marriott page. On both versions.

`img/hotel-delta-willowbrook.jpg` is the hotel's own marketing photograph,
supplied by Fatima. **Permission to use it has not been confirmed** &mdash; hotels
normally welcome this from a partner event, but a line to the hotel would settle
it. The `onerror` handler hides the photo panel if the file is ever removed.

### Audience-specific reasons to attend
Five cards under the Who Attends chips, one each for manufacturers, service
providers and professionals, startups, retailers and wholesalers, and anyone
trying to sell more. Each points at a **real session on the agenda** rather than
making a generic promise &mdash; the page previously listed twelve audience types
and offered all of them the same thing.

### One ticket, either day
The ticket card now says one ticket covers both days and you may come to either,
and a new FAQ answers it directly with what each day leans toward. Two full days
read as a large ask; this lowers it without inventing a single-day price.

### Sessions updated from the 15 Oct speaker agenda
**Kristin Richards removed.** She had been published as "Director, Illinois Dept.
of Commerce &amp; Economic Opportunity" on the Manufacturing panel; the updated
agenda replaces her with "Illinois Manufacturing Association (TBD)". The live site
was naming a state official for a session she is no longer listed for. That card
now reads "Speakers to be announced".

Newer titles and descriptions throughout &mdash; "Sell Differently: the mindset
shift that changes everything", "Biz Lifecycle: from start to finish", "Community
and Public Leadership", and the AI panel's revenue framing. Saba Haider's card
describes the session rather than her candidacy, which the updated draft dropped
too.

**Keynote slots shown as pending.** Both 11am slots now appear as dashed-outline
cards reading "Keynote &mdash; speaker and session to be announced", so the agenda
shows the event has keynotes without naming anyone. No name goes on the page until
acceptance is confirmed.

**Keynotes still not published.** The 11am Saturday slot is marked "Keynote
Speaker (TBD)" in the source, above Abidali Neemuchwala (Co-Founder and Director
at Dallas Venture Capital, previously CEO and MD of Wipro). The Sunday keynote is
"Open". The source document is footed "This is a draft schedule. Please do not
distribute." Nothing goes on the public page until someone confirms acceptance.

### Around Chicago moved below the FAQ
The tourism and city-restaurant content took a lot of room for a mostly local
audience, so it is now the last section. Nav order follows the page and the
background tints were re-flipped to keep alternating.

### Speakers & sessions section &mdash; attendee page
New `#speakers` section after the programme, listing the six confirmed sessions
across both days with named speakers. Answers the main criticism of the page:
it asked people to give up a weekend without naming a single speaker or session.

Speaker photographs drop in as `img/speaker-<first>-<last>.jpg` &mdash; slugged from
the name, so `img/speaker-saba-haider.jpg`. Until a file exists, the avatar shows
the person's initials on a violet disc and the `<img>` removes itself, so missing
photos look deliberate. No code change needed to add one.

**Deliberately NOT published**, from the source schedule:
- The three keynote names. The source row reads "List is TBD" above them, so they
  are candidates, not confirmations. Announcing a sitting CEO who has not agreed
  would be a serious error.
- The "TR Coordinator" / "Expo Coordinator" assignments and the MC list &mdash;
  internal organising data.

The five public officials under "Notable Attendees" **are** published, as "Also
expected to attend", on Fatima's instruction. Worth confirming their offices are
content to be named.

### Preferred hotel &mdash; both versions
The venue block's "Hotel details will be shared with registered attendees" row is
replaced with Delta Hotels by Marriott Chicago Willowbrook, 7800 S Kingery
Highway, with a Maps link. Address corroborated from two independent listings;
Marriott's own site blocks automated requests so the link could not be checked,
and a Maps search link is used instead. No rate or booking code is stated &mdash;
if the committee negotiated one, it should be added.

### Attendee version is now a TWO-day event - 5&ndash;6 December
The attendee page describes a two-day event. Friday 4 December ("Orientation")
was removed from the programme entirely, and the remaining days renumbered: day
one is Saturday 5 December ("Discover"), day two is Sunday 6 December ("Grow").

Everything downstream of that changed with it: the seven date strings across the
meta tags, hero and footer; the countdown target (now `2026-12-05T09:00:00-06:00`
&mdash; the 09:00 start time is an assumption, since only Friday had a stated
time); "three days"/"three-day" copy throughout, including the pass inclusion;
and the programme intro, which described three days each having their own job.

Dropping Friday also removed the Business Reception Darees, so that pass inclusion
was deleted &mdash; it promised something no longer on the schedule.

**`exhibitors.html` still says 4&ndash;6 December and three days.** The event
dates are a fact about the event, not a per-audience presentation choice, so if
the event really is two days that file is now wrong and needs the same treatment.

**`og.jpg` is stale.** The social preview card still has "4&ndash;6 December" and
the Hijri date rendered into the image. It needs regenerating from `og-card.html`
(command in README.md), which itself still carries the old dates.

### Hijri dates removed from the attendee version
All five references gone: the hero block, the footer line and the three programme
day labels. `exhibitors.html` keeps them.

### Ticket card widened and trimmed
The single Attendee card now spans 58rem with the two lists side by side, since
one card in a three-column grid looked stranded. "Why attend" cut from six bullets
to four. A "Buy now" button was added &mdash; **its `href` is a placeholder `#`**
and needs the real ticket purchase URL before this page goes anywhere public.

### Two versions of the site — IMPORTANT FOR DEPLOY
The site is now two files. `index.html` is the **attendee version** and is the
only one published to `bizconnectchicago.org`. `exhibitors.html` is the previous
full version, byte-identical at the point of the split, and is what the Chicago
Jamaat portal should deploy.

`_config.yml` excludes `exhibitors.html` from the published GitHub Pages site, so
it is present in the repository but not reachable on the public domain. The same
exclude list also stops the internal docs being served — `CLAUDE.md` and the rest
were previously readable at the public URL.

**Deploy note for the portal:** deploy `exhibitors.html` (rename it to
`index.html` at the web root, or serve it directly). Deploying `index.html` from
this repository to the portal would publish the attendee version.

**Keeping them in step:** roughly two-thirds of the two files is shared — venue,
dates, programme, Around Chicago, halal dining, FAQ. A correction to any of that
has to be made twice. `diff index.html exhibitors.html` shows what is
intentionally different.

**What differs in the attendee version:** the whole vision section is gone,
taking the Mawaaiz quote with it (a direct quotation could not be reworded without
misquoting). `Mumineen`, `Bohra`, `Dawoodi`, `Aqa Moula`, `Dua Mubarak` and `TUS`
no longer appear anywhere on the page. The "Why exhibit" card, the Exhibitor and
Sponsor passes, the sponsorship band, the exhibitor FAQ answers and the "How do I
register?" FAQ are all removed, as is the `#register` section — it embedded a
*Vendor Interest Form* for exhibitors, which was the wrong form for this audience.
The "Why attend" bullets are merged into the single Attendee card alongside the
pass inclusions, under **$5 presale, $10 at the door**. The nav item reads Tickets
and the FAQ heading reads "Good to know". The presenting organisations stay.

Layout follow-ons: containers that lost children were switched to a single column,
and section `alt` classes were re-flipped twice so the background tint keeps
alternating after sections were removed.

**Not resolved — the attendee page has no registration path.** Removing the
vendor form also removed all five calls to action, so the only button left is a
scroll link. An attendee registration form does not exist yet; until one does, the
page cannot be published as-is. The FAQ is down to two items: the
"How do I register?" and single-day answers were removed, both having referred to
a form that is no longer on the page. The Attendee card deliberately ends on the
pass inclusions with no button, since every available target is either the wrong
form or a mailbox that bounces.

### Embedded mode for the Jamaat portal — IMPORTANT FOR DEPLOY
The page now adapts when it is hosted inside another site.

**The host template needs no changes at all.** On load the page checks whether
anything renders above its own nav. If so it switches to embedded mode and
measures the host header itself, setting `--parent-nav-h` automatically. That
value offsets the sticky bar and every in-page anchor so headings never land
behind the combined header. Re-measured on resize.

To force it either way: `<html class="embedded">` turns it on regardless.

**In embedded mode:** the Biz Connect wordmark and theme toggle are hidden (the
portal owns brand and theme), the bar slims from 70px to 52px, and the hero
padding tightens. Standalone rendering is unchanged.

**Also:** nav `z-index` dropped 60 → 40 so the portal's nav always wins a
collision. Added a skip-to-content link, a `<main>` landmark and
`aria-label="Showcase sections"` on the nav — with two navs on the page, keyboard
and screen-reader users previously had no way past ~15 links or to tell the two
navigations apart.

### Halal dining near the venue
Split the halal list into two groups: six sit-down restaurants within about
5&ndash;22 minutes of Compass Arena (Willowbrook and Naperville), and the
existing city options below them. Each near-venue card carries cuisine, drive
time, street address and a Google Maps link for directions and phone.

All entries are sourced from Zabihah, the community-verified halal directory,
and none is listed there as serving alcohol. Card layout switched to CSS grid
rows so titles and links align across a row regardless of address length.

### Around Chicago section
New `#chicago` section between the venue and sponsorship band: six things to see
and do with official booking links, plus a halal dining list.

**Deploy note:** adds six more image slots in `img/` —
`chicago-artinstitute.jpg`, `chicago-skydeck.jpg`, `chicago-rivercruise.jpg`,
`chicago-millennium.jpg`, `chicago-msi.jpg`, `chicago-navypier.jpg`. All show
patterned placeholders until supplied. Filenames and licensing guidance are in
`img/README.md`.

**Also in this change:** the nav gained an item and started wrapping at ~1024px,
so nav elements are now `white-space: nowrap`, the duplicate "Register" text link
was removed (the button covers it), and the mobile breakpoint moved from 900px to
1040px.


---

## 2026-08-24

### Venue photo gallery — `49ce659`
Replaced the single decorative panel in the venue section with three photo
slots: a large one beside the venue facts, and two smaller ones below.

**Deploy note:** this adds a new **`img/` folder**. Make sure it is copied to
the web root or the slots will 404. The folder currently contains only
`README.md` — no photos yet.

Until a photo exists, each slot shows a patterned placeholder reading
"Photograph to come". Dropping a correctly named file into `img/` makes it
appear automatically — no code change:

| File | Slot | Guidance |
| --- | --- | --- |
| `venue-exterior.jpg` | Large panel | Landscape 4:3, 1600px+ |
| `venue-floor.jpg` | Lower left | Landscape 3:2, 1200px+ |
| `venue-dining.jpg` | Lower right | Landscape 3:2, 1200px+ |

### Light theme by default, opt-in dark switch — `e8959e0`
Removed the `prefers-color-scheme` media query so the site no longer follows the
visitor's OS theme. Light is now always the default. Added a moon/sun button in
the nav that switches to dark and remembers the choice in `localStorage` under
the key `bcs-theme`.

**Deploy note:** a small inline script now runs in the document head *before*
the stylesheet, to stamp the theme before first paint. If your pipeline moves,
defers or minifies scripts, keep that one inline and in place — moving it causes
a white flash for anyone who has chosen dark.

### WhatsApp / social preview card — `04d4926`
Added `og.jpg` (1200×630, 133 KB) and the full set of `og:image` tags so links
preview properly when shared.

**Deploy note:** `og.jpg` must be served from the web root. The card is
regenerated from `og-card.html` — the command is in `README.md`.

**Action needed on domain change:** three tags hardcode the current host —
`og:url`, `og:image` and `og:image:secure_url`. When the site moves to its real
domain these must be updated or link previews will keep pointing at the old
address.

### Favicon, description and Open Graph tags — `6c9e371`
Added an inline SVG favicon (data URI, no file), a meta description, and
Open Graph / Twitter card tags.

### Initial site — `6b815ea`
First build. Sections: hero with countdown, vision, who attends, why attend /
why exhibit, three-day programme, passes, embedded registration form, venue,
sponsorship, FAQ, footer.

**Deploy notes:**
- The registration section embeds the JotForm at
  `https://form.jotform.com/261984324758066` in an iframe. The host must allow
  outbound framing of `form.jotform.com`; JotForm sends no `X-Frame-Options` or
  `frame-ancestors`, so it embeds fine.
- Fonts load from Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`).
  Everything else is self-contained.
- The countdown targets `2026-12-04T09:00:00-06:00`, hardcoded in the script.

---

## Known placeholders

These are wrong on the page today and will change:

- **Contact email** — `info@bizconnectchicago.com` is a placeholder. The domain
  is unregistered, so mail bounces.
- **Pricing** — attendee and exhibitor cards both read "Rates announced soon".
- **Sponsorship tiers** — "Tiers on request".
- **Venue photos** — all three slots empty.
- **Logos** — the site has no organisation logos. The nav mark is a generic
  eight-point star drawn in SVG.
