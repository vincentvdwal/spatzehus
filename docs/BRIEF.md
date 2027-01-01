# Brief

Fill this in. Claude Code reads it before writing content or changing the design.
Anything still marked TODO will be asked about rather than guessed.

## The playgroup

- Name: Spielgruppe Spatzehus
- Place (town, venue): Füllinsdorf, Kath. Pfarreizentrum Dreikönig
- Run by (association, person, parish, ...): led by Sandra Sütterlin and Ebru
  Yegen (both names are public on the site)
- Age range of the children: from 2½ years until kindergarten
- Group size and number of leaders: TODO
- What a session looks like (free play, crafts, outdoors, snack, ...): TODO
- Anything that makes it special (forest days, bilingual, ...): TODO

## Practical information

- Days and times: Tuesday and Thursday, 9:00–11:30
- Term dates and holidays: TODO
- Prices (per session, per term, trial session): CHF 550 per semester (half a
  year) for one morning a week. The site links to the municipality's page on
  early language support (reduced fee for children who need it). A trial morning is possible.
- What children should bring: TODO, will follow
- How to register (email, phone, form, waiting list): paper registration form
  (one or two mornings a week), signed and returned by post to the leader; the
  registration is binding and reserves a place. Decided flow: parents first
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
- Who is named as responsible for the site (imprint): nobody; the line was
  removed from the footer on request

## Site

- Language(s): German (Swiss spelling, no ß)
- Domain: spatzehus.ch (bought; DNS records set at the registrar)
- Hosting: GitHub Pages
- Pages wanted beyond the one-page start (team, gallery, news, downloads): TODO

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
  Until this line says otherwise, no recognisable children on the site.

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
