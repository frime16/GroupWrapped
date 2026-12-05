# Group Wrapped

A Spotify Wrapped-style recap for WhatsApp group chats, built for a 5-a-side football group.

- Drop in a WhatsApp chat export (.txt or .zip, exported **Without media**).
- Get group awards, a personal wrapped, a league table, a team shuffler and shareable snapshot images.

## Privacy

Everything runs in the browser. There is no server, database, analytics or cookies.
The page's Content-Security-Policy sets `connect-src 'none'`, so it cannot send data anywhere.
Fonts and the zip reader are bundled in this repo, so the page loads nothing from other sites.

## Files

- `index.html` – the whole app
- `img/` – images and 3D icons
- `fonts/` – Barlow and Barlow Condensed (SIL Open Font License)
- `vendor/jszip.min.js` – JSZip 3.10.1 (MIT), for .zip exports
- `vercel.json` – security headers for Vercel
