# 💗 A Love-Shaped Birthday — for Ariella

A self-contained, single-file birthday website. Light and playful: a blush-pink
world full of floating hearts, drifting balloons, a big beating gradient heart,
glassy cards, tap-to-pop heart bursts, a live countdown, a heartfelt letter, a
"memory lane" of her year, a "reasons I'm crazy about you" grid, and a
make-a-wish heart that bursts into confetti.

No build step, no dependencies, no internet needed — the fonts are embedded.
Just open `index.html`.

---

## 1. Make it hers (2 minutes)

Open `index.html` and find the **`CONFIG`** block near the bottom (inside the
`<script>` tag). Change these:

| Field | What it is |
|---|---|
| `name` | Her name — on the gate and the giant gradient hero title *(set to Ariella)* |
| `birthday` | `YYYY-MM-DD` — powers the live countdown *(set to 2026-07-07)*. On the day, the site auto-switches to a celebration with a heart burst. |
| `heroSubtitle` | The one-liner under her name |
| `reasons` | The playful "reasons I'm crazy about you" cards |
| `wishMessage` | The surprise revealed after she taps the wish heart |
| `footerText` | Your sign-off |
| `memories` | Her year in moments (see below) |

You can also edit the letter directly in the HTML — look for
`<section id="letter">` and rewrite it in your own words. That's what makes it
unmistakably *yours*.

---

## 2. Memory lane — adding her videos (her TikToks)

The "Look how far you've come" timeline is built to hold **her own videos** —
her TikToks from this past year are perfect here; played in order they literally
show her growing.

**Add them:**

1. Put the video/photo files inside the `assets/` folder next to `index.html`.
2. In `CONFIG.memories`, point each moment at its file:

```js
memories: [
  { date: "Last Summer", title: "Where it began to bloom",
    caption: "The version of you a year ago…", video: "assets/summer.mp4" },

  { date: "Winter", title: "Cozy chaos",
    caption: "That spark that never dims.", image: "assets/winter.jpg" },
]
```

- `video: "assets/clip.mp4"` for a clip, `image: "assets/photo.jpg"` for a photo.
- Leave both `""` to show a gentle placeholder card.
- Portrait (9:16) TikTok clips fit the layout perfectly.

> **Why I couldn't auto-download them from `@ririinweb3`:** the secure sandbox I
> run in blocks all access to TikTok's servers (the network proxy returns 403),
> so no download tool can reach them from here. Two easy ways to get them:
>
> **Option A — phone (no tech):** in the TikTok app, open each video →
> **Share → Save video**, then drop the files into `assets/`.
>
> **Option B — one command on your own computer** (TikTok isn't blocked there):
>
> ```bash
> pip install yt-dlp
> cd birthday-website
> yt-dlp "https://www.tiktok.com/@ririinweb3" -o "assets/%(upload_date)s_%(id)s.%(ext)s"
> ```
>
> Then list the downloaded filenames under `CONFIG.memories`. Send them to me
> (push them to the repo) and I'll wire them into the timeline for you.

---

## 3. Share it with her

All free:

- **Just send the file** — zip the folder and AirDrop/message it; she opens `index.html`.
- **GitHub Pages** — push this folder, enable Pages, share the link.
- **Netlify / Vercel** — drag-and-drop the folder for an instant URL.

---

## Little touches built in
- 💗 Floating-heart ambient field + drifting balloons
- ✨ Tap anywhere → little hearts pop and float
- ⏳ Live countdown that becomes a celebration on the day
- 💌 Scroll-revealed love letter in a glass card
- 🎂 Make-a-wish heart — tap it and it bursts into confetti hearts
- 🎵 Gentle ambient music toggle (bottom-right)
- 🖱️ A heart that follows the cursor (desktop)
- 📱 Fully responsive + respects reduced-motion

Made with love. 🤍
