# SopadePalabras * WordSoup 🍲

A colorful, bilingual Spanish word game website.

## Site structure

```
/                     → Homepage + Word Unscrambler
/flags/               → Country Flags + Weekly History Facts
/puzzles/             → Weekly Bilingual Word Search
/about.html           → About page
/contact.html         → Contact form
/privacy.html         → Privacy Policy (required for AdSense)
/terms.html           → Terms of Service (required for AdSense)
```

## Deploy to GitHub Pages in 4 steps

1. Create a new GitHub repo named `sopadePalabras` (or `yourusername.github.io`)
2. Upload all files keeping the folder structure intact
3. Go to repo Settings → Pages → set Source to `main` branch, `/ (root)`
4. Your site will be live at `https://yourusername.github.io/sopadePalabras/`

## Connect a custom domain (optional)

1. Buy `SopadePalabras.com` from Namecheap or Porkbun (~$10/year)
2. In your repo, add a file called `CNAME` containing just: `sopadePalabras.com`
3. Point your domain's DNS to GitHub Pages (see GitHub Pages docs)
4. Enable free Cloudflare SSL

## AdSense setup

Replace the `[ Google AdSense ]` placeholder divs with your actual AdSense code snippets.
Required pages for approval are already included: Privacy Policy, Terms, About, Contact.

## Adding new weekly puzzle themes

Open `puzzles/index.html` and add a new entry to the `THEMES` object:

```js
"Holidays / Fiestas": [
  {en:"CHRISTMAS", es:"NAVIDAD"},
  {en:"EASTER",    es:"PASCUA"},
  // ... 10 pairs total
]
```

## Adding weekly history facts

Open `flags/index.html` and update the `facts` array for any country in `COUNTRIES`.
Each fact has: `{tag: "Person"|"Place"|"Thing", text: "...", year: "..."}`

## Tech stack

- Pure HTML + CSS + Vanilla JS — no frameworks, no build step
- Google Fonts: Fredoka + Nunito
- Hosted free on GitHub Pages
- CDN / SSL free via Cloudflare

## Color palette

| Name    | Hex       | Use               |
|---------|-----------|-------------------|
| Mango   | `#F5A623` | Buttons, borders  |
| Chili   | `#E8392A` | Headlines, CTAs   |
| Turquoise | `#1ABCB0` | Links, accents  |
| Cream   | `#FDF8F0` | Background        |
| Orange  | `#F07B2A` | Hover states      |
