# Ink Portfolio — Vanshu Agarwal

A one-page, hand-written portfolio website where a photo-real fountain pen writes the entire page live as you scroll — and rewinds as you scroll back up.

## ✨ Features

- **Live handwriting intro:** A fountain pen glides in, writes `"hi, i'm Vanshu"`, and draws the word `"portfolio"` on a 2D canvas with a slanted italic nib (thick down-strokes, thin up-strokes, t-cross, i-dot, and signature swoosh).
- **Scroll-driven ink line:** One continuous SVG ink line runs down the entire page, writing every heading, circling process steps, drawing line icons (`talk`, `sketch`, `build`, `launch`), ticking each project card, and finishing at Contact with a hand-drawn arrow, circled CTA button, heart, and dropping red wax seal.
- **Rewinds on scroll up:** Scrolling back up smoothly un-writes everything in reverse.
- **Interactive doodle canvas:** Draw directly on the hero paper with a mouse or stylus, and clear anytime.
- **Ink bottle colour switcher:** Dip the pen in the ink bottle to cycle through Blue-Black (`#1b2560`), Cobalt (`#2343c4`), Tomato (`#ff5a36`), and Emerald (`#1f6f54`). Choice is saved in `localStorage`.
- **Zero dependencies & zero build step:** Plain HTML, CSS, and JavaScript. Works straight from `file://` or any static host.
- **Responsive & accessible:** Respects `prefers-reduced-motion` and adapts cleanly from desktop to mobile.

## 🚀 Featured Projects

- **[Spectra](https://spectra-tweaker.pages.dev/)** — Material 3 Expressive Android tweak & utility suite.
- **[Petal Browser](https://petal-browser.pages.dev/)** — Material 3 Expressive browser for Android.
- **[GitSwift](https://gitswift.pages.dev/)** — Fast GitHub client for Android — PRs, Actions & APKs.
- **[GitRate](https://gitrate.pages.dev/)** — Community ratings & reviews explorer for GitHub & F-Droid.
- **[NextUp Resource](https://nextup-resource.vercel.app/)** — Creative resource hub built for the NextUp Studio community.
- **[Switcher 5G](https://switcher5g.pages.dev/)** — Material 3 Expressive 5G network mode tweaker for Android.

## 📁 Structure

```text
portfolio/
├── index.html          # Entire site (HTML, CSS, JS & inlined prop coordinates)
└── assets/
    ├── props/          # Fountain pen, cap, ink bottle, wax seal & points.json
    └── work/           # Project card thumbnails
```

## 🛠️ Local Preview

Open `index.html` directly in your browser, or run a quick local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## ✏️ Customizing

All content lives in the `ME`, `SKILLS`, `STEPS`, and `WORK` constants near the top of the `<script>` tag inside `index.html`.

## 📬 Contact

- Telegram: [@hereyourchampion](https://t.me/hereyourchampion)
- Email: [hereyourchampion@gmail.com](mailto:hereyourchampion@gmail.com)
- Website: [vanshubhai.vercel.app](https://vanshubhai.vercel.app)

---

© Vanshu Agarwal
