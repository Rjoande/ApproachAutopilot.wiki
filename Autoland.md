*Approach Autopilot: from minimums to taxi speed, hands off.*

With **Autoland** on, APR does not stop at the decision height: it flares, touches down, lowers the nose, keeps the runway centerline and brakes. This page continues the approach of the [Flight Manual](Flight-Manual): fly that one first.

> Autoland is **off by default** and switched on per craft. The ground part is tuned for **tricycle gear** (see [Known limits](#known-limits)).

---

## 1. Before you try it

- **Launch from the runway** and let the aircraft sit still for a couple of seconds: APR measures the **gear height** (how high the root part sits above the wheels) and the **ground pitch** (the pitch at rest). Without them the flare starts at the wrong height. A craft that was never measured is also measured the first time it is parked on level ground.
- Switch **APR speed control** on: only then APR works the throttle, and brings it to idle for you (*RETARD*). With it off the throttle is yours all the way down.
- Set a **speed at DH** your aircraft can hold with some elevator to spare. If the field turns red it is too low: raise it to the *min* shown next to it, or press **auto** (see [Minimum speed](Flight-Manual#minimum-speed)).

## 2. Switch it on

In the Approach window press **Autoland**: the button reads *Autoland: Air Force style*. The *settings* button next to it opens the **Autoland window**.

![The Autoland window](images/al-01-window.png)

Two styles, chosen with the **Flare** button:

| Style | What happens |
|---|---|
| **Air Force style** (*Flare: on*, default) | APR flares: the descent is slowed down to about 0.6 m/s at touchdown. |
| **Navy style** (*Flare: off*) | No flare: the glideslope is flown all the way to the deck. For sturdy gear and short runways. |

If the window says *gear height not measured: park and press Set*, park on level ground and press **Set gear height**.

## 3. Final

Fly the approach as usual. At the decision height the message is now **APR: MINIMUMS, aim point +0 m**, and nothing else happens: APR keeps flying. The button reads *FINAL - flare armed* (or *no flare*).

![Minimums with Autoland on: APR keeps flying, the button reads FINAL - flare armed](images/al-04-minimums.jpg)

Below the decision height APR keeps the centerline with small bank angles and trusts the ground it sees below over the published runway elevation. If that ground is well above the runway level it gives up: *TERRAIN - autopilot disconnected*.

## 4. Flare and RETARD

- **Air Force style**: a few metres above the runway the message is **APR: FLARE** and the nose comes up. With APR speed control on, **APR: RETARD** brings the throttle to idle (5% by default) at the same moment.
- **Navy style**: no flare; *RETARD* comes at touchdown.

![Flare over the threshold: FLARE and RETARD top right](images/al-02-flare.jpg)

The status line of the Autoland window shows the height of the wheels above the runway and where the flare will start (*flare at ... m*).

## 5. Touchdown

When the wheels touch, APR keeps the elevator where it was and eases it off as the nose comes down, 2 degrees per second at most, with the wings level. It never pulls harder than in flight.

If the aircraft bounces:

| Bounce | What APR does |
|---|---|
| under 3 m | Rides it out, holding the attitude. |
| higher (*APR: bounce*) | Flares again, in Navy style too. The throttle stays at idle. |
| above 10 m | **APR: GO AROUND**: full throttle (even if the throttle was yours), straight ahead over the runway up to 300 m. Then Cruise Flight or Fly-By-Wire gets the aircraft and APR is armed again: fly out and come back for another approach. |

Prefer no go-around? Switch **High bounce** to *flare again* in the Autoland window.

APR also goes around **before** the touchdown, if the aircraft can't hold the glideslope near the ground: see [Minimum speed](Flight-Manual#minimum-speed).

## 6. Rollout and autobrake

With the nose wheel down the message is **APR: ROLLOUT, nose down**: APR holds the centerline with rudder and wheel steering, and **APR: autobrake 3 m/s2** starts the braking.

![Rollout on the centerline, autobrake on](images/al-03-rollout.jpg)

> *The landing gear in the picture comes from a part mod and has no stock brakes: that is why the last message is there. See *landing gear without stock brakes* below.*

About the autobrake:

- It holds a **deceleration**, applying the wheel brakes partially. The **Brakes action group is not touched**: airbrakes or spoilers you put on it stay yours, and the brake light next to the altimeter stays off.
- It works within the **brake %** you set on each wheel in the editor.
- It **lets go** if the nose dips or part of the gear is in the air, and brakes **half as hard** if the heading runs away.
- **Hold the brake key** and the brakes are yours at full strength; let go and APR takes over again.
- Landing gear without stock brakes (some part mods): APR taps the Brakes group on and off instead (*no wheel brakes, pulsing the Brakes group*). Everything on that group pulses with it, and the braking is jerky.
- **autobrake 0** switches it off: APR steers, you brake.

## 7. The end of the rollout

| *Rollout ends* | What happens |
|---|---|
| *hand-over at 15 m/s* (default) | **TAXI SPEED - autopilot disconnected**: brakes released, Fly-By-Wire selected, throttle lever at idle. Taxi away. |
| *full stop, parking brake* | APR brakes to a standstill, switches the Brakes group on and says **ROLLOUT COMPLETE - autopilot disconnected**. Throttle lever at zero. |

An aircraft that drifts more than 25 m off the centerline (**APR: runway excursion**) is always braked to a full stop, at 6 m/s2.

With **Rollout: off** APR says *TOUCHDOWN - autopilot disconnected* as soon as the nose is down; [Ground assist](Ground-Assist), if on, takes the landing roll from there.

## 8. The aim point

Some runway definitions put the glideslope antenna right on the threshold, so the aircraft touches down at the very start of the runway, or just before it. In the Autoland window, under the runway name, set **aim point past GS antenna (m)**: below the decision height APR shifts its path down the runway by that much. Saved per runway.

## 9. Settings

| Setting | Default | What it does |
|---|---|---|
| Flare | on | Air Force style (on) or Navy style (off). |
| touchdown sink (m/s) | 0.6 | Descent rate the flare aims for at touchdown. |
| flare time const (s) | 3 | How early and how gently the flare is flown (higher = earlier, gentler). |
| RETARD idle throttle (%) | 5 | Throttle after RETARD. Needs APR speed control. |
| derotation rate (deg/s) | 2 | How fast the nose is lowered, at most. |
| Rollout | on | Centerline and autobrake after touchdown. |
| autobrake (m/s2) | 3 | Deceleration held in the rollout; 0 = off. Shared with Ground assist. |
| off the runway (m/s2) | 6 | Deceleration after a runway excursion (and for a rejected take-off with Ground assist). |
| Rollout ends | hand-over at 15 m/s | Or full stop with the parking brake. |
| High bounce | go around | Or flare again. |
| go around above (m) | 10 | Bounce height that triggers it. |
| climb to (m above rwy) | 300 | Where the go-around ends. |
| aim point past GS antenna (m) | 0 | Per runway. |
| gear height (m), ground pitch (deg) | measured | Measured at launch or the first time the craft is parked on level ground, or with *Set gear height*. |

All per craft, except the aim point. **Advanced** holds the flare, ground and brake gains, shared by all craft: leave them alone unless an aircraft misbehaves.

## Known limits

- Rollout and autobrake are tuned for **tricycle gear**. A taildragger weaves and the autobrake waits for the tail wheel: keep *Rollout* off for that craft.
- Aircraft with the main gear very close to the centre of mass can weave during the rollout, some more and more until they leave the runway. If yours does, switch *Rollout* off for that craft and brake by hand.
- Reporting a problem? Switch **Telemetry** on (*Advanced* in the Approach window), repeat the landing and attach `KSP.log` to your post on the forum thread.

## Quick reference

1. Launch from the runway, parked for two seconds (gear height). **APR speed control** on.
2. **Autoland** on; choose *Flare: on* or *off*.
3. Fly the approach as in the Flight Manual. *MINIMUMS*: keep your hands off.
4. *FLARE*, *RETARD*, touchdown, *ROLLOUT*, *autobrake*.
5. *TAXI SPEED - autopilot disconnected*: taxi away.
