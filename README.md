# დედამიწა / dedamitsa

Documentation site for *dedamitsa*.

## Files

```
index.html        the whole site (layout, styles, text)
media/env.mp4     main video at the top
media/splat.mp4   gaussian splat study
media/aerial.mp4  overhead video at the end
media/p1.jpg …    process screenshots, in order
```

## Putting it online with GitHub Pages

1. Create a new repository on GitHub (for example `dedamitsa`).
2. Click **Add file → Upload files** and drag in `index.html`, `README.md` and the whole `media` folder.
3. Click **Commit changes**.
4. Go to **Settings → Pages**. Under **Branch**, pick `main` and `/ (root)`, then **Save**.
5. After a minute the site is live at `https://YOUR-USERNAME.github.io/dedamitsa/`.

## Editing

- **Text:** open `index.html` and look for the comments in capitals, like `<!-- ABOUT: your text goes here -->`. Replace the `<span class="ln"></span>` lines under each one with your own `<p>` text.
- **Captions:** each image has a `<span class="ln cap"></span>` under it; replace it with something like `<figcaption>your caption</figcaption>`.
- **Swapping media:** keep the same file name in `media/`, or change the `src="media/..."` in `index.html`.
