# FlightFrame updates

The frame checks `flightframe.json` every night at 3 am and installs a newer `FlightFrame-update.bin` by itself.
It reads `content.json` (messages, watch list, facts, yearly days) every 3 hours.

- **New software:** replace `FlightFrame-update.bin`, then raise `version` in `flightframe.json`.
- **Messages and extras:** edit `content.json` here in the browser (pencil icon → Commit changes).
  If an edit has a mistake, the frame keeps the last good version.

## Family flights

Add your flight to `content.json` and the frame follows it anywhere in the world on its days:
a "Family flight" page with the route, a landing countdown, altitude, speed and distance to go,
plus pop-ups when it takes off and, with confetti, when it lands.

```json
"track": [
  { "flight": "SIA225", "from": "2027-01-10", "to": "2027-01-10", "title": "Ryan & Ceci to Perth" }
]
```

Use the airline's ICAO code in the flight number: Singapore Airlines is `SIA`, Scoot `TGW`, Qantas `QFA`
(SQ 225 is `SIA225`). Put `"track"` next to `"messages"`, with a comma between them.

Everything here is public: never put an address or phone number in these files.
