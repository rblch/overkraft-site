# Overkraft website

The static website for Overkraft, https://overkraft.com. Plain HTML and CSS: no build step, scripts, cookies, analytics or external fonts. The privacy policy says so, so keep it that way or change the policy first.

## Local preview

```sh
python3 -m http.server 8090
```

## Publishing

- When the app or the site handles data differently, update `privacy.html`, `de/privacy.html` and their effective dates first.
- GitHub Pages serves the root of `main`. `CNAME` holds the custom domain.
- `de/` holds the German pages; change both languages together. The Impressum is German only and shared.
- The screenshots show made-up training data.
