# Playgroup website

Static website for a children's playgroup. Plain HTML and CSS, no build step.

## Preview locally

```
python3 -m http.server 8000 --directory site
```

Then open http://localhost:8000.

## Work on it with Claude Code

1. Fill in `docs/BRIEF.md`.
2. Run `claude` in this folder. `CLAUDE.md` is loaded automatically.
3. A good first prompt:

   > Read docs/BRIEF.md and replace the placeholders in site/ with real content.
   > Ask me about anything still marked TODO before you guess.

## Publish on GitHub Pages

1. Push this folder to a public GitHub repository, branch `main`.
2. Repository Settings → Pages → Source: **GitHub Actions**.
3. Every push to `main` now publishes the `site/` folder.

### Custom domain (spatzehus.ch)

1. Repository Settings → Pages → Custom domain: enter `spatzehus.ch` and save.
2. At the registrar's DNS settings, add four A records for the bare domain (`@`):
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Add a CNAME record for `www` pointing to `vincentvdwal.github.io`, so
   www.spatzehus.ch redirects to spatzehus.ch.
4. Wait until the Pages settings show the DNS check as successful, then tick
   "Enforce HTTPS".

No `CNAME` file is needed in `site/`: with the GitHub Actions deployment the
domain is stored in the repository settings.

## Publish somewhere else

Upload the contents of `site/` to any web host, for example:

```
rsync -av --delete site/ user@host:/path/to/webroot/
```
