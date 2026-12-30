# Playgroup website

A small, friendly information website for a children's playgroup. Parents should
find out in under a minute what the playgroup is, when it runs, what it costs,
where it is and how to get in touch.

Read `docs/BRIEF.md` before doing content or design work. It holds the facts
about the playgroup and the decisions that are still open. If something you need
is marked TODO there, ask instead of inventing it.

## Stack

- Plain HTML and CSS, no framework, no build step, no package manager.
- JavaScript only where it clearly earns its place, as a small vanilla script.
- Everything that gets published lives in `site/`. Nothing outside it is deployed.

Keep it this way unless I ask for a change. Do not add a static site generator,
CSS framework, npm dependency or bundler on your own initiative; propose it first.

## Structure

```
site/                 the published website (deployed as-is)
  index.html          one-page site: intro, about, times & prices, location, contact
  styles.css          all styles; design tokens are CSS variables at the top
  404.html            not-found page
  assets/             images, favicon (create when needed)
docs/BRIEF.md         playgroup facts, tone, open decisions
.github/workflows/    GitHub Pages deployment
```

## Commands

```
python3 -m http.server 8000 --directory site    # preview at http://localhost:8000
```

There are no tests and no linter. Before calling something done, open the page in
the preview and check it at phone width (about 380px) and desktop width.

## Conventions

- Semantic HTML first: one `h1`, headings in order, real `<a>` and `<button>`,
  `alt` text on every image, visible focus styles.
- Mobile first. Most parents will open this on a phone.
- Colours, spacing and fonts come from the CSS variables in `styles.css`. Change
  the variable rather than hard-coding a value.
- System fonts only. No Google Fonts, no CDN links, no third-party scripts,
  no analytics, no cookies. The site must work with every external request blocked.
- Relative links only (`styles.css`, not `/styles.css`), so the site works both
  on a custom domain and under a `username.github.io/repo/` path. The one
  exception is `404.html`, which is served at arbitrary paths and therefore uses
  root-absolute links; it only looks right once the custom domain is in place.
- Images: compress before committing, aim for under 200 KB each, set `width`
  and `height` attributes, use `loading="lazy"` below the fold.
- Text is written for parents: short sentences, warm, concrete, no jargon.

## Privacy rules (do not relax these)

This is a site about young children and the repository is public.

- No photos in which a child is recognisable unless `docs/BRIEF.md` records that
  the parents have agreed. Prefer photos of the room, materials, crafts, hands.
- No children's names, birthdays or family details anywhere, including in file
  names, alt text and commit messages.
- No private phone numbers or home addresses of staff unless the brief says they
  are meant to be public.
- No sign-up form that collects data about a child without asking me first.
  The default contact route is an email link and a phone number.

## Deployment

Pushing to `main` publishes `site/` to GitHub Pages through
`.github/workflows/deploy.yml`. One-time setup in the repository: Settings →
Pages → Source: "GitHub Actions".

The custom domain is spatzehus.ch. It is set under Settings → Pages plus DNS
records at the registrar (steps in `README.md`); no `CNAME` file is needed with
the GitHub Actions deployment.

The same `site/` folder can instead be uploaded unchanged to any ordinary web
host (rsync or SFTP), since nothing in it depends on GitHub.

## Working agreement

- Make small, reviewable changes and say what you changed.
- Do not commit or push unless I ask.
- Placeholder text is marked with square brackets, like `[Playgroup name]`.
  Replace placeholders only with facts from the brief or from me.
