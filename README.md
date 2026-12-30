# Lupus in Fabula

Browser version of the party game known in English as Werewolf or Mafia. Everyone joins from their own phone, and the app handles roles, night actions and votes for the narrator.

**[Play it online](https://lupus-in-fabula-rimasto.netlify.app/)** (the interface is in Italian)

<p>
  <img src="docs/lobby.png" width="200" alt="Lobby with QR code and player list">
  <img src="docs/roles.png" width="200" alt="Role selection">
  <img src="docs/narrator.png" width="200" alt="Narrator dashboard during the night">
  <img src="docs/player.png" width="200" alt="Player's role card">
</p>

## Features

- **Join in seconds:** a 5-character code or a QR code, no account needed.
- **26 roles:** 8 on the wolves' side, 15 in the village, 2 special figures and 1 who plays alone.
- **Narrator dashboard:** guides the night role by role, with undo, a vote counter and an event log.
- **Player view:** hidden role card, plus silenced and eliminated status.
- **Dev mode:** bots that fill the lobby and act at night, to test a game without real players.

## How it works

- **Frontend:** HTML, CSS and vanilla JavaScript (ES modules), with no framework and no build step.
- **Backend:** Firebase Realtime Database with anonymous authentication.

**Roles as plugins.** Each role is a self-contained object in [`roles.js`](assets/js/engine/roles.js). The engine runs them by night priority, without a central switch.

**Night pipeline.** Roles interact: one can block another, save a target or turn into a wolf instead of dying. [`nightEngine.js`](assets/js/engine/nightEngine.js) resolves the night in a fixed order: collect the actions, apply saves and transformations, apply deaths and their chain effects, check who has won, then write to the database.

**Hidden information.** Secret fields are stored separately from public player data, and the [database rules](database.rules.json) let only the player concerned and the narrator read them.

## Run it locally

```bash
npx serve .
```

The app connects to the Firebase project set in [`firebase.js`](assets/js/firebase.js). To use your own, replace that configuration and publish `database.rules.json`.

## Structure

```
index.html, lobby.html, game.html   # the three screens
assets/js/
  app.js, lobby.js, game.js         # logic of each screen
  ui.js                             # dialogs and notifications
  firebase.js                       # configuration and anonymous login
  engine/
    roles.js                        # role logic
    roleData.js                     # role descriptions shown in the app
    nightEngine.js                  # night resolution
    eventLog.js, gameReset.js       # event log, new game
database.rules.json                 # access rules
```

## Authors

Tommaso Federici and Matteo Pupo.

## Credits

Icons from [Flaticon](https://www.flaticon.com/): roles and narrator by Freepik, settings and lobby by [Chanut](https://www.flaticon.com/packs/basic-ui-set), roles tab by Dimitry Miroliubov.
