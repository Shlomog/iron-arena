# Iron Arena

An original online tank battle that runs entirely in the browser.

- Open the page, pick a name, press **Create a room**, then **Copy invite link** and send it to friends.
- Anyone, anywhere on the internet, who opens the link joins the same arena. Up to 16 players per room.
- Players connect directly (WebRTC via PeerJS and its free public matchmaking server), with the room creator's browser running the match. If the host closes their tab, the room ends.

Controls: W/S or Up/Down drive, A/D or Left/Right turn, mouse aims, click or Space fires.

It is one static file (`index.html`), so any static host works (GitHub Pages, Netlify, Cloudflare Pages).
