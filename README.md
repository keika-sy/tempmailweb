<div align="center">

# tempmailweb

**unofficial web client for driftz temp mail**

<p>
  <a href="https://keika-sy.github.io/tempmailweb/">live demo</a> ·
  <a href="#screenshots">screenshots</a> ·
  <a href="#setup">setup</a>
</p>

<br>

<img src="screenshots/preview.png" width="300" alt="mobile preview">

</div>

---

> **not official.** this is a third-party frontend for the [driftz temp mail api](https://api.driftz.net). i don't own the api, the brand, or the service. built it because i needed a nicer ui to use it.

---

## what it does

- generate throwaway emails that die in 1 hour
- check inbox with auto-refresh
- copy email in one tap
- view emails + download attachments
- check permanent inboxes (with password support)
- lock inboxes via crypto ($0.40)
- monitor api health & domains

## stack

just html + css + js. no frameworks, no build step, no dependencies. single `index.html` file.

glassmorphism ui with a floating bottom nav. works on mobile and desktop.

## quick start

```bash
# clone it
git clone https://github.com/keika-sy/tempmailweb.git
cd tempmailweb

# run it
python3 -m http.server 8080
# open http://localhost:8080
```

or just open `index.html` directly in your browser.

## deploy to github pages

1. fork this repo
2. go to **settings → pages**
3. source: **deploy from a branch** → `main` → `/ (root)`
4. done. live at `https://keika-sy.github.io/tempmailweb/`

## screenshots

| mobile | desktop |
|--------|---------|
| <img src="screenshots/mobile.png" width="200"> | <img src="screenshots/desktop.png" width="380"> |

## api

this app talks to [api.driftz.net](https://api.driftz.net). all email data lives there, not here. i'm just the ui.

key endpoints used:

```
POST /temp/generate          → create temp email
GET  /temp/{address}         → list inbox
GET  /temp/{addr}/{id}       → read email
GET  /emails/{address}       → permanent inbox
POST /payments/create-lock-invoice  → lock with password
GET  /health                 → status check
GET  /domains                → available domains
```

if driftz changes their api, this might break. i'll try to keep it updated.

## customize

change the api url:

```js
// in index.html, line ~15
const API = 'https://api.driftz.net';
```

tweak colors:

```css
:root {
  --primary: #6366f1;   /* indigo accent */
  --accent:  #06b6d4;   /* cyan accent */
  --bg:      #0a0a0f;   /* dark bg */
}
```

## browser support

needs `backdrop-filter` for the glass effect. works in:

- chrome 90+
- firefox 88+
- safari 14+
- edge 90+

## contributing

pr's welcome. keep it simple — no frameworks, no bundlers.

```bash
git checkout -b fix/something
git commit -m "fix: something"
git push origin fix/something
```

## license

[mit](LICENSE) — do whatever, just don't blame me if something breaks.

---

<div align="center">

built because the default ui was boring. not affiliated with driftz.

</div>
