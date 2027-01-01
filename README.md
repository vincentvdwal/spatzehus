# Spielgruppe Spatzehus

Website of the Spielgruppe Spatzehus, a playgroup in Füllinsdorf, Switzerland:
**[spatzehus.ch](https://spatzehus.ch)**

The site is one page of plain HTML and CSS. There is no build step and it loads
nothing from third parties. Everything that gets published lives in `site/`.

## Preview locally

```
python3 -m http.server 8000 --directory site
```

Then open http://localhost:8000.

## Where things are

- `site/index.html`: the page itself, in German.
- `site/danke.html`: the thank-you page shown after the contact form is sent.
- `site/404.html`: the page shown for addresses that do not exist.
- `site/rahmenbedingungen.html`: the terms of the playgroup. The same text is
  in `site/assets/rahmenbedingungen.pdf`; change both together.
- `site/paedagogik.html`: how the playgroup works, as nine short principles.
- `site/sprachfoerderkonzept.html`: the language support concept.
- `site/datenschutz.html`: the privacy policy.
- `site/styles.css`: all styles. Colours, spacing and fonts are variables at the top.
- `site/assets/`: photos, the map picture, the sparrow logo, the registration
  form and the terms (both PDF).
- `docs/BRIEF.md`: the facts about the playgroup and the decisions still open.

## Contact form

The contact form posts to [Un-static](https://un-static.com), a form service
hosted in Germany, which forwards each message by email to the playgroup. The
form asks for a name, an email address and a message, nothing about the child.

The redirect to the thank-you page and the spam protection are set in the
Un-static dashboard, not in this repository.

Registration itself stays on paper: parents download the form, sign it and send
it back by post or email.

## Changing content

Record new facts in `docs/BRIEF.md` first, then update the page.

Photos must not show recognisable children or readable names. Compress them
before adding them to `site/assets/`.

## Publishing

Every push to `main` publishes the `site/` folder to spatzehus.ch.

## Licence

The code (HTML, CSS and the deployment workflow) is released under the
[MIT licence](LICENSE).

The licence does not cover the content: the photos, texts, logo,
registration form and terms belong to the Spielgruppe Spatzehus and may not be reused
without permission. The map picture is ©
[OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
