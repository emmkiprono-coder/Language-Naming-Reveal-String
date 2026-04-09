# Language Services Naming Reveal

Static site for the Language Services team name reveal campaign. All pages are single-file HTML with no build step. Drop the folder into a GitHub repo, point Vercel (or GitHub Pages) at it, and you are live.

## Files

- `clue1.html` — Teaser Clue 1 (Wednesday, April 28)
- `clue2.html` — Teaser Clue 2 (Thursday, April 29)
- `clue3.html` — Teaser Clue 3 (Friday, April 30), includes the six-letter hint
- `envelope.html` — The Virtual Envelope invitation sent the morning of reveal day
- `index.html` — The gated reveal page itself (password: BRIDGE, winning name: Language Access and Interpreting Services)

## Sharing schedule

| Day | Page | Who to send |
| --- | ---- | ----------- |
| Wed Apr 28 | clue1.html | Whole team |
| Thu Apr 29 | clue2.html | Whole team |
| Fri Apr 30 | clue3.html | Whole team |
| Fri May 1 AM | envelope.html | Whole team (announcement) |
| Fri May 1 | index.html | Link from envelope.html CTA |

## Deploy

1. Create a new GitHub repo, push these 5 files plus this README.
2. Go to vercel.com, New Project, import the repo, click Deploy. No framework preset needed.
3. Vercel gives you a URL like `https://language-services-reveal.vercel.app`. Share that URL in the envelope page CTA.

Alternative: GitHub Pages works too. Settings → Pages → Deploy from branch → main → / (root). Your site will be at `https://USERNAME.github.io/REPO/`.

## Before deploy: one placeholder to fill in

Open `index.html`, find the line:

```js
pledgesBin: "REPLACE_WITH_PLEDGES_BIN_ID"
```

Paste the pledges bin ID from the earlier JSONBin creation step. Without this, the pledge wall will still work on a per-device basis (stored in each visitor's browser) but pledges will not sync across the team.

## The reveal flow

Someone opens `index.html`, sees the floating envelope and a password field, clicks the "Need a hint? Click here" pill to see `BRIDGE`, types it, and the reveal animates through submitter → rationale → unification → big name reveal with fireworks → thank-you → pledge prompt → live pledge wall.

The winning name and all submission details are pulled live from the committee portal's existing submissions JSONBin on unlock, so the page shows whatever the committee decided without any rebuild.

## Password

`BRIDGE`, case insensitive. To change it, edit `password:` in the CONFIG block at the top of the script section of `index.html`.
