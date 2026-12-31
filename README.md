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
- `site/styles.css`: all styles. Colours, spacing and fonts are variables at the top.
- `site/assets/`: photos, the map picture and the sparrow logo.
- `docs/BRIEF.md`: the facts about the playgroup and the decisions still open.

## Changing content

Text in square brackets, like `[Verantwortlich für diese Website: Name]`, is a
placeholder for a fact that is still missing. Record new facts in
`docs/BRIEF.md` first, then update the page.

Photos must not show recognisable children or readable names. Compress them
before adding them to `site/assets/`.

## Publishing

Every push to `main` publishes the `site/` folder to spatzehus.ch.

## Licence

The code (HTML, CSS and the deployment workflow) is released under the
[MIT licence](LICENSE).

The licence does not cover the content: the photos, texts and logo belong to
the Spielgruppe Spatzehus and may not be reused without permission. The map
picture is © [OpenStreetMap](https://www.openstreetmap.org/copyright)
contributors.
