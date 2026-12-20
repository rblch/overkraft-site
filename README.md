# Overkraft website

The static website for Overkraft, https://overkraft.com. Plain HTML and CSS: no build step, scripts, cookies, analytics or external fonts. The privacy policy says so, so keep it that way or change the policy first.

## Local preview

```sh
python3 -m http.server 8090
```

## Publishing

- When the app or the site handles data differently, update `privacy.html` and its effective date first.
- GitHub Pages serves the root of `main`. `CNAME` holds the custom domain.
- The screenshots show made-up training data.
