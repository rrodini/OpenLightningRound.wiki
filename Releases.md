# v. 4.2.0
- Upgrade all infrastructure: node and npm modules (except winston logger)
- Breaking changes w/ sockit.io (easy to fix)
- version to 4.2.0.

# v. 4.1.1
Fixes
- 'logger' variable is not instance variable of Scoreboard. It's a global.
- tweak to size of 'setup-window'
- diagnosed "Bad player index" log message. It's due to emcee marking 'incorrect' multiple times.
- updated version to 4.1.1.

# v. 4.1.0
Multiple simultaneous games
- required OO changes to ScoreBoard and concrete (PR, OLR, CR) Game types.
- consistent use of 'this' to qualify instance variable references.
- for local functions must pass 'this' as parameter 'self'
- minimal testing on local machine (passed) of 2 OLR games with same player names.
- no send of 'update-scoreboard' to projector client.
- updated version to 4.1.0.

# v. 4.0.7
Allow reconnection of players during game
- OLD: when a player disconnects it is removed at various (but not all levels).
  This revealed an anomoly when the player reconnected and magically reclaimed
  old score after answering question correctly.
- NEW: the player still disconnects at the "Room" level, but is not removed at
  the game level. At game level there is a status change to notify the emcee.
  The player can reconnect and pick up previous score!
- updated version to 4.0.7

# v. 4.0.6
- adjustments to projector.css
- schema change
  -allow eol characters in QF description
- new QF (Question File)
# v. 4.0.5
- change location of popup timer window to upper left
- deleted admin-orig.js
- created a stylesheet projector.css
# v. 4.0.4
-skipped
# v. 4.0.3
* set attendee names for 'emcee' and 'projector'
* check player name not blank
* change message for duplicate name
* shortened doorbell length
* buzzer rings on player device
* removed bogus log.error message in scoreboard.js
# v. 4.0.2
* Disconnects from an active game are reported to other participants. E.g. If the projector connection disconnects, the emcee is given notice via an alert.
* Attempt to force use of SSL was abandoned.  It may not be too hard with node-sslify module, but it is not implemented.
* Startup directions for emcee give more information.