# Scribble Room

A shared drawing sheet for you and your friends. Host a room, send the six-character code or invite link, and draw together. Every player gets their own cursor color with their name on it.

**Play it:** https://aamirkazi71-hue.github.io/scribble-room/ (works in any modern browser, no sign-up)

## Features

- **Host or join with a code.** "Host a new room" creates a code like `K7QM2X`. Friends type it, or open the invite link (`…/scribble-room/#r-k7qm2x`), and land in that room.
- **Live cursors.** The host gives every player a different cursor color.
- **10 tools:** Pen (P), Marker (M), Calligraphy (B), Spray (S), Crayon (C), Neon (N), Eraser (E), Line (L), Rectangle (R), Ellipse (O).
- **18 inks** plus a custom color picker, a size slider (1–80 px) and an opacity slider.
- **Undo** your own strokes (Ctrl+Z), **Clear all**, and **Save PNG**.
- Late joiners get everything drawn so far. Up to 16 people per room.

## How it works

`index.html` is a single static page. Players connect directly to each other over WebRTC using [PeerJS](https://peerjs.com/); the free PeerJS cloud server is only used to introduce the browsers to each other.

- The host's browser registers the room code and acts as the hub. It assigns cursor colors, keeps the drawing, and relays strokes and cursors between players.
- Guests connect to the host. Everything they draw goes through the host, so every player sees strokes in the same order.
- **Relay fallback.** Many mobile and international networks block direct connections. If a guest can't connect directly within about 9 seconds, the game switches that guest to a relay: messages go through the free public MQTT broker at `broker.emqx.io`, on topics under `scribbleroom/v1/<code>/`. Direct and relayed players can share a room.
- The host's tab keeps its room registered even in the background (a worker timer sends PeerJS's heartbeat), and a host who reloads can press **Reopen my room** to bring the same code and drawing back.

**Limits**

- The room lives in the host's tab. When the host closes it, the room ends (guests can still save a PNG).
- The relay is a public test server: it isn't private (anyone who knows the room code could listen in) and it has no uptime guarantee. Don't draw anything secret.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The browser version above (GitHub Pages) |
| `scribble-room.html` | A version made for claude.ai artifacts. It uses the artifact runtime (`room`, `db`) instead of PeerJS, so drawings are saved, but every player needs a claude.ai account. [Open it](https://claude.ai/artifact/363bWDbKgw1zRysyXj3eWT) |

## Run it locally

Serve the folder with any static server, for example:

```
npx http-server -p 8080
```

Then open http://localhost:8080 in two browser tabs: host in one, join in the other.
