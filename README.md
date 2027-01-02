# Tower of Babble

A daily word game. Everyone gets the same three-letter word each day and stacks words on it until the lopsided tower falls.

Play it at **[haseebnain.com/tower-of-babble](https://haseebnain.com/tower-of-babble/)**.

Plain HTML, CSS and JavaScript. No build step and no server.

## Making a change

1. Make the change on a branch and open a pull request.
2. Merge it into `main`. GitHub Pages rebuilds the page, and the website shows the new version, usually within about 10 minutes.

The website doesn't hold a copy. Its `_redirects` file passes `haseebnain.com/tower-of-babble/` through to this repository's GitHub Pages site, so nothing needs changing there.

To undo a change, revert its pull request.

## Try it on your computer

The page expects to live at `/tower-of-babble/`, so start a web server in the folder **above** this one:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/tower-of-babble/. Opening `index.html` straight from disk won't load the word list.

## The files

| File | What it is |
|---|---|
| `index.html` | The whole game: rules, look and drawing |
| `words.json` | The accepted words (ENABLE list, with offensive words removed) |
| `matter.min.js` | Matter.js, the physics behind the fall |
| `fonts/` | Aref Ruqaa and Alegreya |
| `LICENSES.txt` | Licenses for the fonts, physics and word list |

Worth knowing before you edit `index.html`:

- `STARTERS` is the list of daily words. The day picks the word, so adding or removing one changes which word falls on which day.
- Every colour has a name in `:root` near the top. Dark mode follows the player's device and gives the same names night colours, so a new colour needs both.
- `limit` sets how far the tower can lean before it falls.
- Players' towers are saved in their browser under `babble2`. Changing that name wipes everyone's progress.
- `/track.js` is haseebnain.com's visitor counter. It only loads on the website. `tell()` lets it know when a tower is started and finished, for haseebnain.com/stats.
