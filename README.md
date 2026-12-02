# FlightFrame updates

The frame checks `flightframe.json` every night at 3 am and installs a newer `FlightFrame-update.bin` by itself.
It reads `content.json` (messages, watch list, facts, yearly days) every 3 hours.

- **New software:** replace `FlightFrame-update.bin`, then raise `version` in `flightframe.json`.
- **Messages and extras:** edit `content.json` here in the browser (pencil icon → Commit changes).
  If an edit has a mistake, the frame keeps the last good version.

Everything here is public: never put an address or phone number in these files.
