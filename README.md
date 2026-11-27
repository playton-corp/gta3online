# GTA3Online — Harbor City (prototype)

Independent open-world multiplayer prototype. No Rockstar assets or code are included. No external dependencies.

## Multiplayer

Run `npm start` with Node.js 20+; open http://localhost:8080. Set a publicly reachable HTTPS server address in the client for internet play. Create a room and share the room code; both players must enter the same server address. Up to 20 players per room; inactive sessions expire after 30 seconds. This prototype synchronizes player position and vehicle state, not persistent worlds.

## GitHub Pages

Publish the root folder on the default branch. GitHub Pages only hosts the client; deploy `server.mjs` independently on a Node-compatible HTTPS host. HTTPS is required for browser requests from a GitHub Pages site.

Keyboard: WASD, arrow keys to rotate, E to toggle vehicle, Shift to run. Touch: two sticks, car and run buttons.

## Limitations

Prototype: procedural city geometry, no original GTA map, no missions, no authoritative physics, no persistent accounts. Public server needs operational hardening before large-scale deployment.
