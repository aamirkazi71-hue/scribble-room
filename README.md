# Scribble Room

A shared drawing sheet for you and your friends. Host a room, send the six-character code, and draw together. Every player gets their own cursor color with their name on it.

## Features

- **Host or join with a code.** "Host a new room" creates a code like `K7QM2X`. Friends type it and land in that room. The code is kept in the page link (`#r-k7qm2x`), so reopening the link puts you back in.
- **Live cursors.** Each player gets a different cursor color. If two people pick the same one, whoever joined first keeps it.
- **10 tools:** Pen (P), Marker (M), Calligraphy (B), Spray (S), Crayon (C), Neon (N), Eraser (E), Line (L), Rectangle (R), Ellipse (O).
- **18 inks** plus a custom color picker, a size slider (1–80 px) and an opacity slider.
- **Undo** your own strokes (Ctrl+Z), **Clear all** (hosts with edit access) and **Save PNG**.
- Drawings are saved per room, so late joiners see everything drawn so far.

## How it works

Scribble Room is a single HTML file, published as a [Claude artifact](https://claude.ai/artifact/363bWDbKgw1zRysyXj3eWT). Its multiplayer parts use the artifact runtime (`window.claude`):

| Capability | Used for |
| --- | --- |
| `room` | Live presence: cursors and in-progress strokes, one named room per code |
| `db` | Saved strokes, at `rooms/<code>/strokes/<id>` |
| `user` | Checking whether this viewer can save directly |
| `downloads` | Save PNG |

Viewers with edit access save their strokes directly. Viewers with view-only access put their finished strokes in their presence, and anyone in the room who can write saves them.

## Running it

- **With friends:** open the artifact link while signed in to claude.ai. The owner invites friends from the Share menu (Editor access lets their strokes save directly).
- **Locally:** open `scribble-room.html` in a browser or serve the folder (for example `npx http-server`). Outside claude.ai it runs in solo mode: all the tools work, but there is no multiplayer or saving.
