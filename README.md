# Clown party

A first-person, 4-player hidden-role horror party game that runs in the browser, on phones too.
Three players see a birthday clown. One secretly chosen player, the Seer, sees the horror version of the exact same scene.
Talk with proximity voice and text chat, then vote on who the Seer is.

## Play
Open the GitHub Pages link, enter a name and a room code, and have your friends enter the same code.
The first player in a room hosts the connection, so keep that tab open.
Tap **Voice** in a game to turn your mic on. You only hear players within about 3 meters, panned left and right.

## Hosting on GitHub Pages
Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: `main` / root → Save.
The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute.

## Notes
- Online play uses PeerJS's free public signaling server and direct WebRTC connections. Some strict networks (some school, office or mobile carrier networks) block direct connections; if a friend can't join, try another network.
- Libraries load from jsDelivr: three.js 0.149.0 and PeerJS 1.5.5.
