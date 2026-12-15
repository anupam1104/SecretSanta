# Christmas puzzle 🎄

A single-file website (`index.html`). Everything (photos, audio, styles, code) is inside that one file, so there is no build step and no dependencies.

## Run it locally
Double-click `index.html`. That's it.

## Put it on GitHub
```bash
cd christmas-puzzle
git init
git add .
git commit -m "Christmas puzzle"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
(Create the empty repo on github.com first.)

## Deploy on Vercel
1. Go to vercel.com → **Add New… → Project** → import your GitHub repo.
2. Framework Preset: **Other**. Leave build command and output directory empty.
3. Click **Deploy**. Every `git push` after that redeploys automatically.

CLI alternative: `npm i -g vercel`, then run `vercel --prod` inside the folder.

## Things you may want to edit (search for these names in index.html)
| What | Search for |
|---|---|
| Letter text (one line = one paragraph) | `LETTER_TEXT` |
| "Real gift" box in the letter | `GIFT_TEXT` |
| Letter audio | `LETTER_AUDIO` |
| Wrong-piece clips (9) | `WRONG_SRCS` |
| Correct-piece clips (9) | `RIGHT_SRCS` |
| Finale clip | `FINAL_SRC` |
| Background song | `BG_SRC` |
| Photos (4) | `PHOTOS` |

### Swapping an audio clip
Convert the new mp3 to base64 and paste it after `data:audio/mpeg;base64,`:
- Mac: `base64 -i new.mp3 | tr -d '\n'`
- Linux: `base64 -w0 new.mp3`
- Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("new.mp3"))`

Keep clips short and mono (`ffmpeg -i in.mp3 -ac 1 -b:a 56k out.mp3`) so the page stays small.

## Testing
Her progress (which puzzles are solved, whether the letter was opened) is saved in that browser's localStorage.
To start fresh while testing, open the site with `#reset` at the end of the URL, e.g. `https://your-site.vercel.app/#reset`. Don't send her that link.

## Note on sound
Phones block sound until the first tap, so the welcome song starts on her first touch.
