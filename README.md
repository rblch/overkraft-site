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
- Support, Privacy and Impressum stay out of search through their `noindex` tag, and away from AI crawlers through `robots.txt`. New pages of this kind need both.
- The screenshots show made-up training data.
- `w.html` and `e.html` are what a shared workout or exercise link (`/w#…`, `/e#…`) shows without the app. The shared content is after the `#`, so it never reaches the site. Links have one address for everyone, so both languages are on the page.
- `.well-known/apple-app-site-association` lets those links open the iPhone app. Its app ID and paths must match the app (`TrainingShareLink.swift` and the entitlements in the app's repository). Apple caches it for up to a day.
