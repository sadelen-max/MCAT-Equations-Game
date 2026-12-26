# MCAT Study Hub

A study app built around the MileDown MCAT Review Sheets, organized chapter by chapter.

- **Guide**: all 72 chapters in sheet order. Each chapter has figures from the review sheets (tap to enlarge), diagrams, mnemonics, equations, structures and key terms, plus a "Quiz this chapter" button. There's also a metabolism map with an ATP calculator, a structures gallery and a glossary of 1,961 terms.
- **Quiz**: multiple choice, typed answers or flashcards. You can quiz one chapter, a whole subject or everything, with timers and a "weak spots first" option.
- **Review**: every question you miss in the Quiz or Equation Quest goes here, until you get it right twice in a row.
- **Equations**: Equation Quest. You type MCAT physics and gen chem equations on a symbol keyboard or write them by hand with an Apple Pencil.
- **Settings** (gear icon): light or dark mode, five color themes (including high contrast and colorblind-friendly), text size, dyslexia-friendly fonts, extra spacing and reduced motion.

Fonts and libraries are bundled in the `vendor` folder. After the first visit the app works offline, and on an iPad or iPhone you can add it to your Home Screen.

## Put it on GitHub Pages

1. Unzip the download. You'll get a folder called `mcat-study-hub`.
2. On github.com, click **+ → New repository**. Give it a name, for example `mcat-study-hub`, and click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Open the `mcat-study-hub` folder on your computer, select everything inside it (including the `img` and `vendor` folders) and drag it onto the page. Then click **Commit changes**.
   - Upload what's *inside* the folder, so that `index.html` ends up at the top level of the repository.
   - Your computer may hide `.nojekyll` because its name starts with a dot. Upload it too if you can see it; the site still works without it.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then choose the **main** branch and the **/ (root)** folder, and click **Save**.
5. After a minute or two your site is live at `https://YOUR-USERNAME.github.io/mcat-study-hub/`.
6. On an iPad or iPhone: open that link in Safari, tap **Share → Add to Home Screen**.

### Privacy

The figures in `img/` come from the review sheets. A public repository lets anyone browse them. If you'd rather keep the repository private, GitHub Pages needs GitHub Pro, which is free for students through the GitHub Student Developer Pack. The website itself stays reachable by anyone who has the link.

### Updating later

Upload the new files over the old ones and commit. The app checks for a new version each time it opens online.

## Notes

- Your progress (quiz stats, review list, Equation Quest XP, settings) is saved in your browser on each device. It doesn't sync between devices.
- In the hosted version, handwriting in Equation Quest is graded by you: it shows the answer and you mark whether you had it. Automatic reading of handwriting only works inside Claude.
