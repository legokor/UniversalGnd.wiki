Message protocol specification for the 2019 MaM rover. For rover control specifications and control panel layout see <***insert link here***>.

## Packets sent by GND to rover

Packets sent to rover are specified in a way that allows the rover on-board software to hold as little state as possible. All packets are four bytes.

Packet | Description
--- | ---
**SRC`<source>`** | Set control source to `<source>`: **0** is LoRa, **1** is WiFi, **3** is serial
**MFH`<angle>`** | **M**ove **F**orward **H**igh-speed, turn angle `<angle>`
**MFL`<angle>`** | **M**ove **F**orward **L**ow-speed, turn angle `<angle>`
**MBH`<angle>`** | **M**ove **B**ackward **H**igh-speed, turn angle `<angle>`
**MBL`<angle>`** | **M**ove **B**ackward **L**ow-speed, turn angle `<angle>`
**COL`<angle>`** | Tilt collector arm to `<angle>`
**DMP`<angle>`** | Tilt dumper to `<angle>`
**STOP** | Halt doing everything

In all packet types, `<angle>` is a raw byte value ranging from `0` to `255`, to retain as much precision as possible.

## Messages sent to UGND frontend

UGND backend also receives the control packets from the control panel in the same format, and decodes them for proper display of control panel and rover status.

### mode.rover.mam_2019
```json
{
    "type": "mode.rover.mam_2019",
    "mode": "<mode>"
}
```
Where `<mode>` is one of the following: `cruise`, `collect`, `dump`.

### throttle.rover.mam_2019
```json
{
    "type": "throttle.rover.mam_2019",
    "throttle": "<percent>"
}
```
Where `<percent>` is the throttle percentage from 0 (standstill) to 100 (full throttle). With the current rover there are two speed modes, with high speed having a value of `100`, and low speed being ***value TBD***.

### angle.steer.rover.mam_2019
```json
{
    "type": "angle.steer.rover.mam_2019",
    "degs": "<angle>"
}
```
Where `<angle>` is the angle of steering, where `0` is full left turn, `90` is forwards with no turn and `180` is full right turn. Angle is in decimal degrees.
### angle.arm.rover.mam_2019
```json
{
    "type": "angle.arm.rover.mam_2019",
    "degs": "<angle>"
}
```
Where `<angle>` is the angle of the rover collector arm in decimal degrees.
### angle.dumper.rover.mam_2019
```json
{
    "type": "angle.dumper.rover.mam_2019",
    "degs": "<angle>"
}
```
Where `<angle>` is the angle of the rover dumper in decimal degrees.