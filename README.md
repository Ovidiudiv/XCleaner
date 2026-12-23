# X Cleaner

Clean up your X (Twitter) following list, old posts and likes — **safely and manually**, in small review sessions.

X Cleaner runs 100% locally in your browser. It reads selected files from your own X data archive, shows you who doesn't follow you back, and walks you through review sessions. You click Unfollow/Delete/Unlike yourself on x.com — the tool never automates clicks, never asks for your password, and never sends your data anywhere.

## Why

Follow-for-follow eras leave accounts following thousands of people they don't know. Bulk-unfollow bots risk account restrictions. X Cleaner is the slow, safe way: oldest follows first, a batch at a time, with progress saved between days.

## Features

- **Following cleanup** — non-mutual detection, oldest-follows-first review order, sessions of 25/50/75/100/custom
- **Posts review** — find old referral/giveaway/#Ad posts, plus search by your own keywords (your name, a wallet, anything)
- **Likes review** — go through old likes the same way
- **Side-window sessions** — each profile/post opens next to the tool; decide with Unfollowed / Skip / Flag / Keep (keys U/S/F/K)
- **Progress that survives** — decisions saved in your browser, plus one-file Export/Import backup to continue tomorrow or on another computer
- **Private by design** — parsing is local, no account, no API key, no tracking

## How to use

1. Request your X archive: X → Settings → Your account → Download an archive of your data (takes ~24h).
2. Unzip it and load **only** these files from the `data/` folder into X Cleaner:
   - `following.js` (required)
   - `follower.js` (recommended, for non-mutual detection)
   - `tweets.js` (optional, for Posts)
   - `like.js` (optional, for Likes)
   
   ⚠️ Do **not** load the whole archive ZIP or `direct-messages.js` — they contain sensitive data the tool doesn't need.
3. Start a session and review. A prudent pace is ~50 unfollows/day.
4. At the end of the day, **Export progress** and keep the backup file private — it contains your list and posts. Import it next time to continue exactly where you left off.

## Run it

Open `index.html` in any modern browser, or use the GitHub Pages version of this repo. No build step, no dependencies — one HTML file.

## Disclaimer

Not affiliated with X Corp. X Cleaner does not automate any action on x.com; every unfollow/delete/unlike is your own manual click. Use at a human pace and respect X's rules on follow/unfollow behaviour.

## License

MIT
