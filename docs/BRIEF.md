# Brief

Fill this in. Claude Code reads it before writing content or changing the design.
Anything still marked TODO will be asked about rather than guessed.

## The playgroup

- Name: Spielgruppe Spatzehus
- Place (town, venue): Füllinsdorf, Kath. Pfarreizentrum Dreikönig
- Slogan: "Kleine Flügel, grosse Entdeckungen" (line above the main heading)
- Run by (association, person, parish, ...): Verein Spielgruppe Spatzehus; led
  by the certified playgroup leaders Sandra Sütterlin and Ebru Yegen (both
  names are public on the site)
- Age range of the children: from 2½ years until kindergarten
- Group size and number of leaders: aim of 5 to 10 children with two leaders
- What a session looks like (free play, crafts, outdoors, snack, ...): greeting,
  free play, Znüni, creative work, circle and singing rounds (rhymes, songs,
  picture books), closing round. From the playgroup's Sprachförderkonzept
  (dated October 2025). Whether the group goes
  outside: TODO (the concept mentions "in der Natur", nothing else does).
- Anything that makes it special (forest days, bilingual, ...): since August
  2025 a cantonally recognised offer of early language support (Kanton
  Basel-Landschaft). On the main page under "Sprache fördern".

## Practical information

- Days and times: Tuesday and Thursday, 9:00–11:30
- Terms (Rahmenbedingungen): valid from 1 January 2027. The source is the PDF
  (`site/assets/rahmenbedingungen.pdf`); `site/rahmenbedingungen.html` carries
  the same text unchanged, in the formal "Sie". Change both together.
- Term dates and holidays: the playgroup year starts after the summer holidays
  in August. No playgroup during the Füllinsdorf school holidays and on public
  holidays.
- Prices (per session, per term, trial session): per semester (half a year)
  CHF 550 for one morning a week, CHF 1'100 for two. The site links to the
  municipality's page on early language support (reduced fee for children who
  need it). A trial morning is possible.
- What children should bring: small rucksack or playgroup bag, Znüni in a box,
  water bottle, slippers, spare clothes if needed; comfortable clothes that may
  get dirty.
- How to register (email, phone, form, waiting list): paper registration form
  (one or two mornings a week), signed and returned by post to the leader or by
  email; the registration is binding and reserves a place. The form itself only
  mentions the postal address. Decided flow: parents first
  write through the contact form on the site (question or interest in a place),
  then finalise with the paper form, offered as a PDF download
  (`site/assets/anmeldeformular.pdf`). The form carries the leader's postal
  address as return address; publishing it with the form is agreed. No online
  form that collects data about the child.

## Contact

- Public email address: sandra@suetterlin.ch
- Public phone number, if any: none; no phone number on the site
- Address shown on the site: Spielgruppe Spatzehus, Kath. Pfarreizentrum Dreikönig,
  Mühlemattstrasse 2, 4414 Füllinsdorf
- Parking: free, under the building, any space. No description of the entrance
  on the site; it is easy to find.
- Who is named as responsible for the site (imprint): no person; the line was
  removed from the footer on request. The privacy page names the Verein
  Spielgruppe Spatzehus with the venue address and the public email address.

## Site

- Language(s): German (Swiss spelling, no ß)
- Domain: spatzehus.ch (bought; DNS records set at the registrar)
- Hosting: GitHub Pages
- Pages wanted beyond the one-page start (team, gallery, news, downloads):
  `paedagogik.html` (pedagogy), `sprachfoerderkonzept.html` (language support
  concept), `rahmenbedingungen.html` (terms) and `datenschutz.html` (privacy),
  all linked from the footer. Others: TODO
- Membership: the playgroup is a member of the Schweizerischer
  Spielgruppen-LeiterInnen-Verband (SSLV); stated on the pedagogy page.
- Main page section "Gut zu wissen": one panel with language support and
  pedagogy on one side and what the child brings on the other. It has no entry
  in the navigation.
- Pedagogy page (`paedagogik.html`): the nine principles of the
  "Spielgruppenpädagogik" brochure by IG Spielgruppen Schweiz (2nd edition
  2019), each with a short text in our own words. The brochure is copyrighted:
  link to it, do not copy its text or host the PDF. The short texts were
  written for the site and still need the leaders' approval.
- Official documents on the site are in the formal "Sie": terms, privacy
  policy and language support concept. The main page stays in "du".
- Privacy page (`datenschutz.html`): the playgroup's own Datenschutzerklärung
  (dated January 2027), extended with what its PDF lacked: the host (GitHub
  Pages, USA), the country of the form service (Un-static, Germany), no
  cookies, contact by form or email, and the remaining fields of the
  registration form. The page is now the complete version; the playgroup's own
  document should be brought in line. Update the page when a service changes.
- Language support page (`sprachfoerderkonzept.html`): the playgroup's
  Sprachförderkonzept (dated October 2025), text unchanged. No PDF on the site.

## Look and tone

- Feeling it should give (calm, colourful, natural, playful, ...): TODO
- Logo: hand-sketched sparrow with a peach cheek (brand handover, January
  2027). The bird alone is used in the site header, on the thank-you page and
  as the favicon; the full emblem with the name is on the registration form.
  Show the bird at 64 px or wider and the full emblem at 180 px or wider.
- Colours: the site keeps its own palette (CSS variables in `styles.css`). The
  palette and fonts suggested in the handover were reviewed and not adopted.
- Look: warm cream and terracotta palette, soft wave divider under the intro
- Form of address for parents (formal or informal): informal, "du"

## Photos

- Photos available: raw photos sit in the repo root (git-ignored). In use, as
  compressed copies in `site/assets/`: crafts (owls, pumpkins, lanterns, Chlaus
  hats), circle centre with candle, vegetable caterpillar snack, children's hands
  on a plush dog.
- Not used: the story-time photo and the huddle photo from above (children and a
  leader recognisable), and the two gift-mug photos (name cards readable).
- Consent from parents for recognisable photos of children: none recorded.
  Until this line says otherwise, no recognisable children on the site. The
  playgroup's own Datenschutzerklärung says the same: recognisable photos only
  with the parents' explicit consent.

## Open decisions

- [x] Contact form: yes, through the form service Un-static (hosted in Germany).
      Fields are name, email and message only, nothing about the child. After
      sending, the service should redirect to `danke.html` (set in its dashboard).
- [x] Map: static image (`site/assets/karte.png`, from OpenStreetMap tiles, zoom 17,
      centred on 47.50352, 7.72695) that links to Google Maps. No embed.
- [ ] Does anyone non-technical need to edit the content later?

## Unconfirmed: found in public listings, check before using

From the Füllinsdorf municipal site and the spielgruppe.ch directory (2026-12-30).
These may be out of date. Nothing here is on the site yet.

- Groups of about ten.
- One to three sessions a week (the listing shows mornings on all five weekdays;
  the site now says Tuesday and Thursday).
- Registration contact and leaders are named there with a phone number and email.
  Not copied here; confirm which contact details are meant to be public.
