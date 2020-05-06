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