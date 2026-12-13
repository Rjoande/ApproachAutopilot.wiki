*Approach Autopilot: straight down the runway.*

On the wheels AtmosphereAutopilot's Fly-By-Wire and Cruise Flight do nothing. **Ground assist** (GND) fills the gap: rudder and wheel steering keep the aircraft straight on the **take-off run** and on the **landing roll**. It has nothing to do with APR being armed: it works on every take-off and every hand-flown landing.

> **On by default**, per craft. It needs the AtmosphereAutopilot **master on**, with Fly-By-Wire or Cruise Flight selected. Tuned for **tricycle gear** (see [Known limits](#known-limits)).

---

## 1. The take-off run

Line up, stand still, open the throttle. Above **75%** Ground assist engages:

- on a runway NavInstruments knows: **GND: runway track SC09**, and it holds the **centerline**;
- anywhere else: **GND: track hold 092**, and it holds a **straight line** on the heading you had.

![Throttle open on runway 09: GND: runway track top right, Ground assist: takeoff in the window](images/ga-01-takeoff.jpg)

It lets go at lift-off; a short hop does not make it lose the line. **Pitch is always yours**: rotate when you are ready.

From the **second flight** of a craft on it also keeps the **wings level** during the run: on the first one it does not know the ailerons yet.

It never engages while you taxi: below 75% of throttle nothing happens.

## 2. Rejected take-off, touch and go

Cut the throttle during the run and Ground assist keeps the same line while you brake, down to 15 m/s (**GND: released**). A touch and go keeps the line too.

## 3. The landing roll

After a hand-flown landing, or an approach ended at *MINIMUMS*, Ground assist engages at touchdown, holds the centerline (or the track, away from a runway) and keeps the wings level. Below 15 m/s: **GND: released**.

## 4. Your inputs win

Rudder, steering or ailerons you deflect are yours for as long as you hold them. When you let go:

- on a **runway track**, Ground assist goes back to the centerline;
- on a **track hold**, it holds the new direction.

While a line is held your **wheel steering fades with speed**, like the autopilot's own: full deflection at high speed would only tip the aircraft over. Want it back at full strength? Switch *Pilot steering* to *full at any speed* under *Advanced*.

Steer gently at speed: after a full rudder kick the correction is sharp.

Release the controls with the aircraft more than 45 degrees away from the line and Ground assist lets go (**GND: released**). It does not engage again by itself until you bring the throttle back (after a landing, until you slow down to taxi speed), so it won't fight you while you turn around; *GND track here* engages it at once.

## 5. Autobrake

Off by default: *Autobrake: off (brakes are yours)* in the Ground assist window. Switched on, it brakes by itself:

- on the **landing roll**, at 3 m/s2, half a second after the nose wheel is down (*GND: autobrake 3 m/s2*);
- on a **rejected take-off**, at 6 m/s2, as soon as you cut the throttle.

It lets go below 15 m/s, or as soon as the throttle goes up again. It is the same autobrake as [Autoland](Autoland#6-rollout-and-autobrake): partial braking, Brakes group untouched, brake key to override.

## 6. Hotkeys

Two entries in AtmosphereAutopilot's *Hotkeys manager*, unassigned by default:

| Hotkey | What it does |
|---|---|
| **GND assist on/off** | Switches Ground assist on and off for this craft. |
| **GND track here** | Engages now, without waiting for the throttle: on the runway under the wheels, or on a line straight ahead. Pressed during a run, it realigns the line. |

## 7. Messages

| Message | Meaning |
|---|---|
| *GND: runway track SC09* | Engaged on the centerline of that runway. |
| *GND: track hold 092* | Engaged on a straight line, heading 092. |
| *GND: released* | Below 15 m/s, or more than 45 degrees off the line. |
| *GND: steering limit* | Rudder and steering are at their stops: the aircraft is getting away. Help with the rudder, or cut the throttle. |
| *GND: autobrake 3 m/s2* | The autobrake has started. |
| *GND: autopilot master is off* / *GND: APR is flying* / *GND: not on the wheels* / *Ground assist is off* | Why *GND track here* did nothing. |

## 8. Settings

The **Ground assist window** opens with *settings* next to the Ground assist button.

![The Ground assist window](images/ga-02-window.png)

| Setting | Default | What it does |
|---|---|---|
| Ground assist | on | The master switch of this page. |
| Off runway | track hold | Away from a known runway: hold a straight line, or *no assist*. |
| engage above throttle (%) | 75 | Throttle that starts a take-off run. |
| Takeoff speed gate | off | On: no engagement below the speed shown. |
| release below (m/s) | 15 | Taxi speed: where Ground assist, and the Autoland rollout, let go. |
| Autobrake | off | Landing roll and rejected take-off. |
| autobrake (m/s2) | 3 | Shared with Autoland. |
| rejected takeoff (m/s2) | 6 | Shared with Autoland's *off the runway*. |

All per craft. The status lines show what Ground assist is doing (*idle*, *takeoff*, *landing roll*, with the distance from the line and the heading error). **Advanced** holds the steering gains and *Pilot steering*, shared by all craft: leave the gains alone unless an aircraft misbehaves.

## Known limits

- Tuned for **tricycle gear**. On a **taildragger** the steering weaves more and more: switch Ground assist off for that craft.
- Aircraft with the main gear very close to the centre of mass can weave too. If yours does, switch it off for that craft.
- A runway whose definition is wrong (some runway packs) is held on the wrong line: switch Ground assist off there, or steer yourself.
- Reporting a problem? Switch **Telemetry** on (*Advanced* in the Approach window), repeat the run and attach `KSP.log` to your post on the forum thread.
