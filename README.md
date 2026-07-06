# 🌌 A Cosmic Birthday — for her

A self-contained, single-file birthday website. Deep night-sky starfield, drifting
constellations, shooting stars, a live countdown to her birthday, a heartfelt
animated letter, a "memory lane" timeline of her year, and a make-a-wish candle
that unlocks a surprise message with confetti.

No build step, no dependencies. Just open `index.html`.

---

## 1. Make it hers (2 minutes)

Open `index.html` and find the **`CONFIG`** block near the bottom (in the
`<script>` tag). Change these:

| Field | What it is |
|---|---|
| `name` | Her name — shown on the opening gate and the giant hero title |
| `birthday` | Her birthday this year as `YYYY-MM-DD` — powers the live countdown. On the day itself the site auto-switches to a celebration. |
| `heroSubtitle` | The romantic one-liner under her name |
| `wishMessage` | The surprise revealed after she blows out the candle |
| `footerText` | Your sign-off |
| `memories` | Her year in moments (see below) |

You can also edit the letter directly in the HTML — look for
`<section id="letter">` and rewrite the paragraphs in your own words. Make it
personal; that's what makes it hers.

---

## 2. Memory lane — adding her videos & photos

The "Look how far you've come" timeline is built to hold **her own videos**
(the TikToks she made this year work beautifully here — it literally shows her
growing over the year).

**How to add them:**

1. Put the video/photo files inside the `assets/` folder next to `index.html`.
2. In the `CONFIG.memories` list, point each moment at its file:

```js
memories: [
  { date: "Last Summer", title: "Where it began to bloom",
    caption: "The version of you a year ago…", video: "assets/summer.mp4" },

  { date: "Winter", title: "Cozy chaos & big dreams",
    caption: "That spark that never dims.", image: "assets/winter.jpg" },
]
```

- Use `video: "assets/clip.mp4"` for a clip, or `image: "assets/photo.jpg"` for a photo.
- Leave both `""` and it shows a gentle placeholder card.
- Portrait (9:16) TikTok-style clips fit the layout perfectly.

> **On downloading her TikToks:** I couldn't pull them automatically — that
> needs access to her account/handle and TikTok doesn't allow scraping. The
> easy way: in the TikTok app, open each video → **Share → Save video**, then
> drop the files into `assets/`. That's it.

---

## 3. Share it with her

Any of these work (all free):

- **Just send the file** — zip the folder and AirDrop/message it; she opens `index.html`.
- **GitHub Pages** — push this folder to a repo, enable Pages, share the link.
- **Netlify / Vercel** — drag-and-drop the folder onto their dashboard for an instant URL.

---

## Little touches built in
- ✨ Live twinkling starfield with parallax + shooting stars
- 💌 Scroll-revealed love letter
- ⏳ Live countdown that becomes a celebration on the day
- 🕯️ Make-a-wish candle — tap it, or actually blow into your mic (with permission) to put it out
- 🎉 Confetti on the surprise
- 🎵 Gentle ambient music toggle (bottom-right)
- 📱 Fully responsive + respects reduced-motion preferences

Made with love. 🤍
