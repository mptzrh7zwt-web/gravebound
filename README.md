# Gravebound 2.0 — private multiplayer beta

Upload the contents of this folder (not the ZIP itself) to the root of the GitHub repository. On Render create a Node Web Service linked to the repository, build command `npm install`, start command `npm start`, health check `/health`. No environment variables are required. Locally run `npm start` and open http://localhost:3000.

## Playing
Open the site in two separate browser sessions. Choose one of four built-in decks, create a room, share its eight-character code, join, then both click Ready. Player 1 starts. End turn passes control. Attack Ruses can transfer control to the defender. After the game, Rematch resets the lobby. Refreshing the same tab can restore the last synced state using its session token. Leave room returns to local play.

## Important limitations
This is a trusted-friend prototype, not a competitive or secure multiplayer engine. The server stores revision-checked snapshots and enforces room membership and current control, but the browser resolves game rules. Both clients receive the full state, including hidden cards; developer tools can expose or alter it. Non-attack activation Ruses and some effects belonging to the non-controlling player can resolve automatically rather than offer manual choice. Only built-in decks are supported online; custom and Sealed decks remain local. Room state is in memory and disappears on restart or after two hours of inactivity. Refreshing during a pending choice can lose unsynced progress. No accounts, matchmaking or rankings. Use trusted friends only.

## Testing
JavaScript syntax checks and a two-browser smoke test (browser requests bridged to the local server because direct navigation is restricted in the test environment) covered creating/joining, readying, initial hands and two turn handoffs. Full card interactions, reconnection, reactions and Render deployment are not yet verified.

## 2.1 Sealed multiplayer
Host selects Sealed, card pool and 6/8/10/12 boosters. Both seats receive independent server-generated packs; open and select exactly 30 cards, then Ready. Server checks card multiplicities against each seat's pool. Rematch generates fresh packs. All sets default; 4 common/uncommon plus 1 rare (10% legendary upgrade when available). Pack contents are private from the other seat during the lobby, but the existing trusted-client match engine still exposes complete match state. No ranked play. Browser end-to-end testing remains required.

## 2.3.4.5
Merged the local battlefield and rules into the archived 2.1 multiplayer client. Upload all six files with their directory structure intact. Live repository comparison and full browser multiplayer testing are outstanding.
