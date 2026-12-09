# Little Quiz

A small Vue quiz app. From this folder, run:

```powershell
npm install
npm run dev
```

Put one question per line in a `.txt`, `.text`, or `.csv` file:

```text
[What is the capital of France? | Paris]
[Name a primary color | Red, Blue, Yellow]
[Which is a mammal? | Trout, Dolphin ANSWER, Lizard]
```

For typed answers, comma-separated values are all accepted answers. For
multiple choice, mark exactly one choice by adding `ANSWER` after it. Missed
questions can be saved as a new text file in the same format.

Select or enter an answer and choose **Check answer** to see whether it is
correct. Correct answers are highlighted green; incorrect answers are gray.
For an incorrect response, use **Reveal Answer** before moving to the next
question. Use **Skip** to return to a question after the first pass. Skipped
identification questions show an underscore for each answer letter; each time
you skip one again, another random letter is revealed.

The **Default** button lists the `.txt` files in `default/`; choose one file to
load per quiz. In development, new files are discovered when the app reloads.
For a production build, rebuild the app after adding files.

## Deploy to GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and deploys this app to
`https://ci-calizar.github.io/goquiz/` whenever `main` is updated. In the
repository, set **Settings → Pages → Build and deployment → Source** to
**GitHub Actions**. The published site is public even though the source
repository is private.
