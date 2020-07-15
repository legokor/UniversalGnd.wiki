UGND is structured around (JSON) message "packets" of certain types sent and received between the client, and its components reacting to these messages if their type concerns them. This page aims to catalog the message types UGND uses, and the data they should contain.

## Message types sent by the server (to the client)

### `rawpacket`

Contents of a packet without processing, as it was received by a radio station.
Field | Contents
------|-----
`time` | UNIX timestamp.
`ars` | Name of the radio station that received the packet.
`packet` | *TBD*

---

### `prediction.hab.flight`

Flight prediction for a high-altitude balloon flight.
Field | Contents
------|-----
`locations` | Array of `location.hab` messages

---

### `percent.throttle`

Throttle percentage (for rovers).
Field | Contents
------|-----
`time` | UNIX timestamp.
`percent` | Number between 0 and 100 (inclusive).

---

### `rssi`

[Received signal strength indicator](https://en.wikipedia.org/wiki/Received_signal_strength_indication) (of a radio station).

Field | Contents
------|-----
`time` | UNIX timestamp.
`dbm` | dBm value.

---

### `frequency.radio`

Radio frequency.

Field | Contents
------|-----
`time` | UNIX timestamp.
`hz` | Value in Hertz.

---

### `distance`

Distance of a thing from a thing, eg. a HAB from an ARS.

Field | Contents
------|-----
`time` | UNIX timestamp.
`meters` | Value in metres.

---

### `angle`

Angle of a thing.

Field | Contents
------|-----
`time` | UNIX timestamp.
`degs` | Value in decimal degrees.

---

### `angle.steering`

Steering angle (of a rover).

Field | Contents
------|-----
`time` | UNIX timestamp.
`degs` | Value in decimal degrees. `0` is straight, `-90` is left, and `90` is right.

---

### `voltage`

Voltage of a thing.

Field | Contents
------|-----
`time` | UNIX timestamp.
`volts` | Value in volts.

---

### `current`

Electric current of a thing.

Field | Contents
------|-----
`time` | UNIX timestamp.
`amps` | Value in amperes.

---

### `coords.geo`

Location of a thing on (or above) the globe.

Field | Contents
------|-----
`time` | UNIX timestamp.
`lat` | Latitude in decimal degrees.
`lng` | Longitude in decimal degrees.
`alt` | Altitude in decimal degrees.

---

### `coords.hor`

Coordinates in the [horizontal system](https://en.wikipedia.org/wiki/Horizontal_coordinate_system), eg. for rotation angles of an antenna.

Field | Contents
------|-----
`time` | UNIX timestamp.
`elevation` | Elevation (altitude) angle in decimal degrees. `0` is the horizon, `90` is zenith.
`azimuth` | Azimuth angle in decimal degrees.

---

### `temperature`

Temperature of a thing.

Field | Contents
------|-----
`time` | UNIX timestamp.
`c` | Degrees Celsius.

---

### `mission`

Properties of a mission.

Field | Contents
------|-----
`id` | Identifier in the DB.
`name` | The name of the mission.

---

### `mission.hab`

Properties of a high-altitude balloon mission.

Field | Contents
------|-----
`id` | Identifier in the DB.
`name` | The name of the mission.
`balloon_dry_mass` | Mass of the empty balloon, in kilograms.
`parachute_dry_mass` | Mass of the parachute, in kilograms.
`payload_dry_mass` | Mass of the payload, in kilograms.
`nozzle_lift` | Lift measured at the nozzle of the inflated balloon, in kilograms.
`parachute_area` | Area of the parachute, in square meters.
`parachute_drag_c` | Drag coefficient of the parachute, a dimensionless constant.
`balloon_drag_c` | Drag coefficient of the balloon, a dimensionless constant.
`design_burst_diam` | Design burst diameter of the balloon.

---

### `ars`

Properties of a radio station.

Field | Contents
------|-----
`name` | Name of the radio station.
*TBD* | *TBD*

---

### `task`

Properties of a task.

Field | Contents
------|-----
*TBD* | *TBD*

---

### `list.missions`

A list of available missions.

Field | Contents
------|-----
`missions` | An array of `mission`

---

### `list.tasks`

A list of tasks.

Field | Contents
------|-----
*TBD* | *TBD*

## Message types sent by the client (to the server)

***TBD***
