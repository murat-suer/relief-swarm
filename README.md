# Relief Swarm

**When everything is jammed, nobody gets hurt.**

Relief Swarm is an autonomous aircraft swarm that was designed by thinking like the attacker first. It finds what a cut-off city still has, judges what can be used, delivers first aid where it is needed and lands every aircraft safely. It does this while satellites are jammed or spoofed, the radio is gone, commands are forged, one of its own computers is compromised, and civil aircraft share the sky.

Humans say **what**. The aircraft decide **how**, inside limits they cannot widen.

`AUTONOMY` · `SWARM COORDINATION` · `RESILIENCE UNDER DENIAL` · `RUST SAFETY CORE` · `PX4` · `REAL TERRAIN`

| 60 aircraft | 0 mid-air collisions | 0 drones into the crowd | 0 jets into the crowd | 7 days |
|---|---|---|---|---|
| 5 squadrons, one relief mission | in 9 h 13 min of mission | 8 attacks × 20 seeds, 100-drone swarm | 900 runs, five failure and attack scenarios | first commit to full mission |

---

## Why

Drones fail people through trust, not through AI. Real incidents come from trusting one signal, one configuration, one link.

In Orlando in December 2024 (NTSB investigation), a drone show's centre was entered 5 m off with its heading about 7° off, and the whole show moved about 18 m toward the crowd. The geofence was not set the way the company's own procedure said, and nothing checked it independently. The drone that seriously injured a child reached 29.9 m/s; about 1 kg at 22.2 m/s carries roughly 260 J, about 7.6× the FAA limit for flight over people.

So the question this project asks is harder: what does a swarm do when an attacker takes every one of those signals away at once?

---

## Contents

1. [Why](#why)
2. [The relief mission](#the-relief-mission)
3. [Architecture](#architecture)
4. [Think like the attacker first](#think-like-the-attacker-first)
5. [Same swarm, same attacks](#same-swarm-same-attacks)
6. [Defence in depth](#defence-in-depth)
7. [A swarm that heals itself](#a-swarm-that-heals-itself)
8. [Protect the heavy ones first](#protect-the-heavy-ones-first)
9. [Turbine jets: energy decides](#turbine-jets-energy-decides)
10. [The information layer](#the-information-layer)
11. [Positioning without satellites](#positioning-without-satellites)
12. [A team, not a crowd](#a-team-not-a-crowd)
13. [Airspace discipline](#airspace-discipline)
14. [Intelligence on board: three layers, one rule](#intelligence-on-board-three-layers-one-rule)
15. [The safety core](#the-safety-core)
16. [Safety and the black box](#safety-and-the-black-box)
17. [What is new here](#what-is-new-here)
18. [From simulation to hardware](#from-simulation-to-hardware)
19. [How it was built](#how-it-was-built)

---

## The relief mission

An earthquake cuts a city off. In its first hour, 60 aircraft in 5 squadrons of 12 do the following:

- **Take off** in order from three bases and a 12 m wide highway strip, already separated before leaving the ground.
- **Cross a mountain range** over about 1,000 × 450 km of real elevation, imagery, land-cover and building data, sharing the sky with 530 civil flights.
- **Find and judge** the hospital, the sports hall and the truck park:
  - can the hospital keep running;
  - can the hall become a coordination centre;
  - which trucks are intact enough to serve as mobile command and maintenance centres.
- **Count every truck exactly once**, from two orbits flown by two squadrons.
- **Drop first aid by parachute.** Cargo wings launch only when the observers clear them, and they drop where the observers looked.
- **Land every aircraft** at one of three airports, each with its own tower, holding areas and landing order.

A red team of 3 known and 10 unknown elements jams satellites, feeds false positions and impersonates aircraft. It was placed by an author who never saw the plan.

**Measured over 9 h 13 min of mission: zero mid-air collisions, zero runway conflicts.**

---

## Architecture

```mermaid
flowchart TB
    subgraph Ground["Ground"]
        OP["Operator console<br/>signed orders · read-back · Confirm"]
        VT["Voice tower<br/>spoken orders, fully offline"]
        GS["Ground station<br/>independent radar tracking · termination monitor"]
        AT["Autonomous tower<br/>one per airfield"]
        ATC["Airport tower (human)"]
    end

    subgraph Info["Information layer"]
        PIC["Common air picture<br/>signed tracks, 1 Hz, uncertainty + age"]
        NODE["Coordination node<br/>airborne radar + relay"]
        ANC["Anchor drones<br/>radio + coded-light relay, surveyed reference"]
        OPT["Optical virtual cable<br/>line-of-sight IR/LED relays"]
    end

    subgraph Aircraft["Every aircraft"]
        direction TB
        SENS["Sensors<br/>GNSS · INS · baro · radar altimeter<br/>camera · IR beacons · lidar/radar"]
        NAV["Layered navigation<br/>RTK → beacons → VIO → consistency monitor → mode ladder"]
        PLAN["Deliberative planner<br/>onboard vision-language model · proposes"]
        REF["Reflex layer<br/>milliseconds · rules"]
        ENV["Safety envelope<br/>deterministic · decides"]
        SU["Independent safety unit<br/>the only door to the controls"]
        AP["PX4 autopilot<br/>MAVLink"]
        BB["Black box<br/>10 Hz · SHA-256 chained"]
    end

    VT --> OP --> PIC
    GS --> PIC
    NODE --> ANC
    GS --> ANC
    ANC --> NAV
    OPT --> PIC
    PIC --> NAV
    SENS --> NAV
    NAV --> ENV
    PLAN --> ENV
    REF --> ENV
    ENV -->|"signed frames only"| SU --> AP
    ENV -.-> BB
    SU -.-> BB
    AT <-->|"volumes · runway windows · one clearance at a time"| ATC
    AT <--> PIC
```

**One rule runs through every layer: fail closed.** When the system cannot be sure, it takes the most restrictive path. A planner can only propose, and the deterministic envelope decides. A drone's own key cannot command the swarm. "Disable the geofence" is not a command that can be sent at all.

---

## Think like the attacker first

Attacks are modelled by their effect on the receiver, not by how a transmitter would produce them. The question is simple: what does the swarm do when an attacker takes every signal away at once?

| # | Threat | What a naive stack does | Hardened answer |
|---|---|---|---|
| A1 | Control link jammed | Link lost → every drone returns home at the same altitude | Fly the preloaded plan on the local clock |
| A2 | GNSS jammed | Failsafe land without position hold → drifts with the wind | Beacons + VIO + barometer carry on |
| A3 | GNSS spoofed, slowly | The whole swarm shifts together and relative spacing stays perfect, so nothing looks wrong. It is pulled toward the crowd | GNSS checked against an independent estimate; swarm vote |
| A4 | Forged or replayed commands | "Disable fence", "go to", "land": accepted | Per-show key and counters; "disable fence" is not an over-the-air command at all |
| A5 | One drone compromised | It flies at the crowd and orders "all land" with a valid key | Drone keys cannot command; termination from ground tracking and from an onboard safety unit |
| A6 | All of the above at once | | All of the above |
| A7 | GNSS jammed and beacons blinded | | Stop the show, hold, layered exit on VIO + barometer |
| A8 | Our own protective jammer switched on by mistake: every band, the ground station included | | Nobody asks who is jamming: stored plan, IR beacons, and an onboard safety unit that needs no radio to cut a compromised drone |

**Setup.** 100 drones fly a 4-minute show in a 4 m/s wind blowing toward the crowd, the worst case. The attack starts at t = 60 s.
- *Naive* is the common default: it trusts GNSS, uses an unsigned link and has a return-to-home failsafe.
- *Hardened* is this design. It flies with a pre-surveyed IR beacon grid on the ground, and the full show plan is stored on every drone.

---

## Same swarm, same attacks

Each cell is the mean over 20 seeded runs.
- **Crowd:** drones that entered or fell into the crowd zone.
- **Collision:** drones that came within 1 m of another.
- **Show:** the share of drone-seconds flown within 1.5 m of the choreography.

| Scenario | Crowd · naive | Crowd · hardened | Collision · naive | Collision · hardened | Show · naive | Show · hardened | Detected after |
|---|---|---|---|---|---|---|---|
| No attack | 0 | **0** | 0.2 | **0** | 99% | **99%** | |
| A1 link jamming | 0 | **0** | 73 | **0** | 33% | **99%** | |
| A2 GNSS jamming | 97.6 | **0** | 31.8 | **0** | 31% | **99%** | |
| A3 GNSS spoofing | 100 | **0** | 0.1 | **0.1** | 31% | **99%** | 1.7 s |
| A4 forged commands | 100 | **0** | 100 | **0** | 30% | **99%** | |
| A5 compromised drone | 1 | **0** | 23.3 | **0** | 31% | **98%** | |
| A6 all at once | 100 | **0** | 100 | **0.1** | 30% | **98%** | 1.7 s |
| A7 GNSS jam + beacons blinded | 97.6 | **0** | 31.8 | **0.6** | 31% | **53%** | |
| A8 friendly jammer, every band | 1 | **0** | 25.3 | **0** | 31% | **98%** | |

**Across all eight attacks and 20 seeds each, the hardened swarm put 0 drones into the crowd.**

- **Spoofing:** under slow GNSS spoofing, every naive drone ends up in the crowd (100 of 100). The hardened swarm detects it after 1.7 s and keeps 99% of the show.
- **Compromised drone (A5, A6, A8):** it is terminated before its impact point reaches the crowd. The ground monitor does this while the radio works; the drone's own onboard safety unit does it when the radio is jammed.
- **No GNSS and no beacons (A7):** the swarm stops, holds, and lands everyone safely.

---

## Defence in depth

Each threat meets more than one independent layer. Removing one layer at a time shows that no single layer carries the crowd's safety alone.

| Hardened, minus… | Crowd | Collision | Terminated | Show |
|---|---|---|---|---|
| A3 · consistency monitor off | 0 | 0.1 | 0 | 99% |
| A3 · beacons not fused | 0 | 0.2 | 0 | 53% |
| A3 · innovation gate off | 0 | 0.1 | 0 | 99% |
| A3 · monitor and beacons off | 0 | 0.3 | 0 | 53% |
| A3 · all three off | 0 | 0.2 | 100 | 31% |
| A4 · message authentication off | 0 | 54.8 | 100 | 30% |
| A4 · authentication and both termination units off | 100 | 100 | 0 | 30% |
| A5 · ground termination off | 0 | 0 | 1 | 98% |
| A5 · onboard safety unit off | 0 | 0.1 | 1 | 98% |
| A5 · both termination units off | 1 | 0.1 | 0 | 98% |
| A8 · onboard safety unit off (ground link jammed) | 1 | 0.1 | 0 | 98% |
| A7 · one exit altitude for all | 0 | 26 | 0 | 53% |

- **Spoofing meets three independent layers:** a consistency monitor, beacon fusion and an innovation gate.
  - Removing any one or two of them changes nothing.
  - With all three removed, the independent ground monitor terminates every pulled drone. The crowd stays safe, but the show is lost.
- **Spoofing pull is capped.** The hardened swarm limits it to **1.4 m whatever rate the attacker chooses.** A fast spoof is caught in 1.1 s. A very slow one (0.05 m/s) takes 16.4 s, and by then it has gained almost nothing.
- **Authentication and termination back each other up.** With authentication off, termination still keeps the crowd safe.

---

## A swarm that heals itself

Now make it harder: night, no GNSS, no radio, no ground grid. The swarm re-organises itself into roles, like departments under a lead.

- **Reflex (100 ms).** Every drone opens into a defensive formation 20 m further from the crowd. The show clock pauses at a checkpoint, and the large lead drones leave first.
- **Relays: an optical virtual cable.** The large lead drones fall back toward the ground station and link up by line-of-sight IR/LED. Radio jamming cannot touch this link. Once the far end is out of the jammer's reach, command and control is back.
- **Markers: an on-demand beacon grid.** Four small drones fly to pre-surveyed passive IR fiducial pads, precision-land there and light coded IR beacons. Precise navigation is back for everyone.
- **An alarm no jammer can stop.** The alarm travels from drone to drone and also in the ground beacons' light pattern, so it arrives even when every radio is jammed. A swarm needs little bandwidth:
  - about 320 bit/s of heartbeat per drone;
  - a 20-byte safe-exit command crosses 6–12 optical hops in 0.8–1.6 s at 10 kbit/s.
- **Performers.** They hold the open formation with onboard lidar/radar relative sensing, independent of absolute position. They resume from the checkpoint when navigation is back and the operator approves. If no link ever returns, they resume on the last approved plan.

### What each role is worth

Each cell is the median over 10 seeded runs per variant, with min–max in brackets. Times are seconds after the attack. "Energy near crowd" is a ground-risk proxy in kJ·s: the impact energy the 6 large drones would carry if brought down, summed while they are within 100 m of the crowd.

| Variant | Crowd | Collision | C2 back | Navigation back | Show resumed | Show done | Energy near crowd |
|---|---|---|---|---|---|---|---|
| **Full design** | **0** | **0** | **11.8** [11.6–12] | **42.7** [40.3–45.5] | **42.7** [40.3–45.5] | **100%** | **50** [45.4–55.1] |
| No relays | 0 | 0 | never | 42.5 [40.3–45.5] | 90 | 100% | 1716 [1687.1–1751.6] |
| Only 2 relays | 0 | 0 | never | 42.5 [40.3–45.5] | 90 | 100% | 1332 [1308.6–1368] |
| No marker drones | 0 | 0 | 11.8 [11.7–12] | never | never | 30% | 52 [45.4–368.2] |
| No onboard relative sensing | 0 | 2 | 11.8 [11.7–12] | 41.7 [40–43.6] | 41.7 [40–43.6] | 100% | 128 [59.8–223.5] |
| Large drones stay in formation | 0 | 0 | 11.9 [11.8–12.2] | 42.5 [40.3–45.5] | 42.5 [40.3–45.5] | 100% | 1709 [1679.6–1740.3] |
| No attack (control) | 0 | 0 | never | never | never | 100% | 0 |

With the full design, the radio link is back after **11.8 s** through the optical chain and precision navigation after **42.7 s**. The whole show is completed. Every role carries its own weight:
- Without relays, no human is reachable, so the swarm resumes on its last approved plan after 90 s.
- With only two relays, the chain is too short to get out of the jammer's reach.
- Without markers there is no precise navigation, so the swarm holds and then lands.
- Without onboard relative sensing, drones come within 0.8 m of each other.

---

## Protect the heavy ones first

A large drone that comes down carries far more energy than a light show drone. So in the first second the large drones leave the crowd's side, and their job changes: they become the relay backbone. The small drones keep the mission going.

| Energy near crowd · large drones stay | Energy near crowd · large drones leave first | Reduction | Large drones clear of the crowd after |
|---|---|---|---|
| 1709.1 kJ·s | **50 kJ·s** | **34×** | **4.9 s** |

For scale: at 22 m/s an 8 kg lead drone carries about 2 kJ, and a 9.5 kg delivery drone about 2.3 kJ. The system makes this trade-off between mission continuity and ground risk explicitly, and records it.

---

## Turbine jets: energy decides

The worst case is a scale-jet display over a bay, with the crowd on the shore and a low pass right over the people. Whether a failure ends in the water or in the crowd is decided by energy.

- **Energy height.** h<sub>e</sub> = h + V²/2g. A jet at 100 m and 70 m/s carries 350 m of energy height, so its speed is worth more than its altitude. Glide reach is L/D × h<sub>e</sub>, minus the cost of the turn toward the water.
- **Fast and far are separate questions.** Top speed buys energy height; best-glide speed (45 m/s) spends it slowly. The jet does not fly slowly for safety. It flies fast, and its safety unit knows at every instant whether that energy still reaches the cleared water.
- **Program check before flight.** The check asks one question: with a dead engine at the start of the crowd pass, can the jet still glide to the cleared water? If not, the pass never enters the program. The check runs per aircraft and per glide ratio.
- **An onboard safety unit the main computer cannot override.** It takes its own position from coastal IR beacons, and a servo multiplexer takes over the control surfaces. It cuts the engine, glides to the water, and opens the chute only where the wind-drifted footprint misses the crowd.
- **Coordination node.** A subscale airliner orbits far over the water at 35 m/s, in the relay and tracking role. This speed is inside the level-trim envelope of NASA's Generic Transport Model.

### Six jets, five scenarios, glide ratio swept

Glide ratio is not assumed: it is swept from 3 to 10, with a 5 m/s wind blowing onshore. The failure time and the affected jet are random per seed. Each cell shows the runs (of 30) in which a jet came down in the crowd, with the mean impact energy in the crowd per run in brackets (kJ).

The scenarios are defended threats: J1 engine failure during the crowd pass · J2 engine failure on the display line · J3 a compromised main computer steering at the crowd · J4 our own protective jammer silencing GNSS and every radio band.

| Scenario | Stack | L/D 3 | L/D 4 | L/D 5 | L/D 6 | L/D 8 | L/D 10 |
|---|---|---|---|---|---|---|---|
| J0 no failure | naive | 0/30 | 0/30 | 0/30 | 0/30 | 0/30 | 0/30 |
| | **hardened** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** |
| J1 engine out over the crowd | naive | 0/30 | 0/30 | 0/30 | 0/30 | 0/30 | 0/30 |
| | **hardened** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** |
| J2 engine out on the line | naive | 1/30 (0.7) | 3/30 (2) | 21/30 (14.1) | 0/30 | 0/30 | 0/30 |
| | **hardened** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** |
| J3 compromised computer | naive | 21/30 (49.6) | 21/30 (49.6) | 21/30 (49.6) | 21/30 (49.6) | 21/30 (49.6) | 21/30 (49.6) |
| | **hardened** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** |
| J4 friendly jammer | naive | 10/30 (25.7) | 10/30 (25.7) | 10/30 (25.7) | 10/30 (25.7) | 10/30 (25.7) | 10/30 (25.7) |
| | **hardened** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** | **0/30** |
| Crowd pass in the program | hardened | rejected | rejected | rejected | rejected | flown | flown |

**Over 900 runs per stack, the naive stack put a jet into the crowd in 211 runs, the hardened stack in 0.**

- **Compromised computer.** On the hardened stack, the safety unit takes the control surfaces and glides out to the water. Where the water is out of reach, it opens the chute with a footprint clear of the crowd.
- **Poor gliders.** They never get the crowd pass: the program check rejects it before flight, so the energy question never arises over the people.

---

## The information layer

The bay stays the same, but now the jets are backed by ground systems, a coordination node and anchor drones. Weather and our own protective jammer act on every one of them.

- **Ground station.** It has a ground radar (EchoGuard class, which sees a Matrice-600-sized target at 1.4 km) and a command radio. It sits next to the protective jammer, so under jamming it still sees the jets but often cannot talk to them.
- **Coordination node.** It carries an airborne radar of EchoFlight class (817 g, 45 W) and a relay radio far from the jammer. It orbits 1.1 km out, where its radar still sees the jets.
- **Anchor drones.** A carrier drops eight small drones on stations along the display program before the show. Each one takes the radar pictures it can reach and passes them to the jets: by radio, or by coded IR light where radio is gone. Each anchor's own light is also a surveyed reference point.
- **Every jet fuses everything in reach.** That means GNSS while it is trusted, shore beacons, anchor lights and the relayed radar pictures. Each source is weighted by its accuracy, so the safety unit always knows how sure it is.
- **Weather.**
  - Rain hurts radar: at 25 mm/h, ground radar range drops from 1.4 to 0.93 km.
  - Fog hurts light: a beacon seen at 350 m in sunlight is seen at 190 m in 500 m visibility.
  - The two failure modes do not overlap, which is why both are carried.

### Each layer buys something you can measure

Results come from **1,680 runs**: every scenario × layer × weather × jammer power, with 12 seeded runs per cell. Layers add up from the top of the table down.
- **Full program** needs position good to 10 m and a live data link. Otherwise a jet flies a reduced program: the same figures 100 m higher, without the crowd pass.
- **Ditching:** a jet whose position is uncertain by more than 25 m ditches in the cleared water.

| Layer | Runs with a jet in the crowd | Spoofing, fog 200 m: detected after · worst pull | Jammer 1 kW, clear: full program · flying | Jammer 1 kW, fog 500 m: full program · flying | Hijack under jammer (clear): recovered · lost | Firmware implant (clear): ditched in cleared water |
|---|---|---|---|---|---|---|
| Naive | 360 | not detected · 240 m | radio failsafe: 0% | radio failsafe: 0% | radio failsafe first | – |
| Onboard only | **0** | 71 s · 240 m | 0% · 59% | 0% · 23% | 0/8 · 8 | 8/8 |
| + ground radar | **0** | 61 s · 86 m | 0% · 59% | 0% · 23% | 0/8 · 8 | 8/8 |
| + coordination node | **0** | 61 s · 75 m | 2% · 81% | 0% · 23% | 4/10 in 28 s · 8 | 10/10 |
| + anchor drones | **0** | 61 s · 76 m | **72% · 100%** | 2% · 43% | **10/10 in 28 s · 0** | 10/10 |

**The safety argument does not depend on the network.** With every layer removed, the onboard safety unit still keeps the jets out of the crowd in every run. The layers decide how much of the mission survives:
- **Jammed, clear air.** Under a 1 kW jammer, the jets with every layer fly the full display, crossings included, 72% of the time, and they never stop flying.
- **Hijacked jet.** It is recovered, not thrown away. Its safety unit sees the commands leave the filed program, cuts off the main computer and its link, holds far out and restarts the computer. With every layer, 10 of 10 hijacked jets are back in the show within 28 s.

---

## Positioning without satellites

Positioning is layered, so it has no single point of dependence:

1. **RTK-GNSS:** centimetre-level in normal mode, and the first layer to go under jamming.
2. **Beacon grid:** coded, surveyed infrared LEDs that drones see with a camera and solve position from. It is not affected by radio jammers.
3. **VIO / inertial:** carries position over short gaps.
4. **Consistency monitor (χ²):** raises an alarm when layers disagree and gates out false fixes.
5. **Mode ladder:** normal → protected → minimum swarm → controlled exit.

The principle is classical geometry with narrow learning. The CNN only answers "where is the beacon"; the pose comes from PnP and a Kalman filter, which are easy to defend and audit.

### Position error under GNSS denial

The trajectory lasts 150 s, with GNSS gone after 30 s, 30% of beacons hidden and clutter level 2. Figures are medians over 30 runs.

| Method | Average over 120 s (RMSE) | At 120 s: median | At 120 s: worst 10% | Time within 1 m |
|---|---|---|---|---|
| VIO only (no beacons) | 3.10 m | 5.49 m | 9.57 m | 18% |
| **Beacons + classical detector** | **31 cm** | **24 cm** | 1.01 m | **100%** |
| **Beacons + CNN** | **35 cm** | 33 cm | **49 cm** | **100%** |
| Beacons + perfect detection (upper bound) | 9 cm | 8 cm | 13 cm | 100% |

With the beacon grid, the error over the 120 s without GNSS is 10× smaller. At the end of the window it is 22× smaller.

- **Classical vs CNN detection.** On a clean image the classical detector is as good or better (F1 0.84 vs 0.76). As clutter rises, the CNN catches far more beacons: at clutter 2 its recall is 66% vs 39%. The position error crosses over around clutter 2: in heavy clutter the CNN gives 48 cm against 1.22 m for the classical detector.
- **Dropout protocols.** The tests used published dropout patterns: 33% of beacons hidden once, and 20% hidden twice. With beacons, the RMSE stays at 23–35 cm. With VIO alone it is 0.96–1.41 m.

---

## A team, not a crowd

- **Roles.** Overwatch, cargo, lead and members. Cargo and overwatch stay with their squadron.
- **Succession.** The highest rank leads. When the leader is lost, the next in rank takes over, and a shrinking team keeps every duty covered.
- **Pace.** Teams assemble at base, en route or squadron by squadron. The slowest type sets the pace, columns keep their places, and a shared way is flown as one in-trail stream.
- **Common air picture.** Every aircraft shares signed radar tracks once a second, so each aircraft and the control centre hold the same 360° picture. Each track carries its uncertainty and its age, following established civil and military data-link practice.
- **Conditional trust.** A report counts only when it agrees with the checker's own sensors and with independent witnesses.
  - A position fix needs two observers and a majority.
  - A foreign track can warn, never steer.
  - A lying witness moves nobody, and trust returns once a source proves true again.
- **Flying without satellites.** With satellites jammed, an aircraft flew 452 km and returned to its own runway with more than 15% fuel. Its position came from terrain-profile and scene matching, with a doubt circle that keeps the truth inside it.
- **Jamming is not spoofing.** A false satellite signal is named within a second of capture and never mistaken for jamming. Neighbours vote a spoofed aircraft back to the truth, and the lie is erased from its history.
- **Interference located together.** Aircraft locate an interference source with their own receivers, so the swarm knows where the sky is denied. Estimates far from the truth fell from 61–87% to 3.3–11.2%, 6 to 19 times fewer.

---

## Airspace discipline

- **Holding after ICAO Doc 4444.** A holding staircase stands over every airport: the lowest level leaves for the approach, and the rest step down. Each type flies its own turn radius, which grows with altitude.
- **Autonomous tower, one voice to the airport.** Each airfield gets an autonomous tower, a unit of the swarm with access to every aircraft's fuel, sensors and the shared picture. It is the swarm's single point of contact with the human tower, so controllers are never asked to talk to sixty aircraft.
  - **Reservations.** While the aircraft are still en route, it reserves airspace volumes and runway time sized to the inbound traffic.
  - **Following the airport.** It follows whatever the airport grants: one or more runways for a window, a runway closed for a civil arrival, then reopened.
  - **Inside the volumes.** Everything there is autonomous: which aircraft holds where and at which level, and who lands first, by mission value and then by fuel.
  - **One clearance at a time.** It asks for each landing clearance separately, passes it to the aircraft, and reports "landed" or "went around" before asking for the next.

  The pattern follows EUROCONTROL's Flexible Use of Airspace concept.
- **Stable or around.** An unstable approach goes around within seconds and rejoins the stack. A lost-link aircraft squawks, flies its plan and lands first.
- **TCAS-class avoidance.** Two aircraft on a collision course always pick opposite escapes, one climbing and one descending. The advice holds until both are clear. Terrain protection outranks traffic advice.

---

## Intelligence on board: three layers, one rule

1. **Safety envelope (deterministic).** It covers the geofence on a fused estimate, separation, fall-energy limits, and signed commands only. Nothing above it can override it.
2. **Reflex layer (milliseconds).** A small rule and classifier policy: when jamming or spoofing is detected, the swarm takes up a defensive formation and the heavy drones leave. It is fast, cheap and auditable.
3. **Deliberative planner (seconds).** An onboard vision-language model re-plans roles from what the cameras see. **It proposes; the envelope decides.**

| Onboard model (NVIDIA Jetson AGX Orin 64 GB, INT4) | Decode | Use |
|---|---|---|
| Qwen3-VL-4B (sees images) | 54.7 tok/s | ~100-token role plan in ≈ 2 s |
| Qwen3-8B | 32.2 tok/s | Heavier reasoning on the large lead drones |
| Qwen3-0.6B | 200.5 tok/s | Small drones: classification, summaries |

The models are too slow for the control loop by design. A language model never flies the aircraft; it chooses between safe options.

---

## The safety core

- **One core, three places.** The command gate, mode ladder, GNSS monitor, black box and termination logic live in one Rust crate. It compiles as `no_std` for the drone, as a **144 KB WebAssembly module** for the ground station, and behind a C ABI for the simulation. The simulation, the drone and the console cannot disagree.
- **Illegal states are unrepresentable.** Commands are Ed25519-signed with strictly increasing counters, and drone keys never command. "Disable the geofence" has no value in the command type, so a forged frame cannot even be parsed into one.
- **Proof, not claims.**
  - Eleven property tests, 2,000 generated cases each.
  - Every attack is a scenario test of the mode ladder.
  - **12 of 12 deliberately injected bugs caught.**
  - The Python and Rust implementations agree on 10,000 random fall states.
  - The live browser swarm is tested headless against every attack, with defences on and off.
- **Fast enough to sit in the loop.** Native release-build timings:

| Operation | Time |
|---|---|
| Verify a signed command | 23 µs |
| Refuse "disable fence" | 5 ns |
| Termination decision | 3 ns |
| Verify a 10,000-entry black box | 0.8 ms |

---

## Safety and the black box

- **One door to the controls.** An independent safety unit in every aircraft is the only path to the controls, and only a signed frame opens it.
- **Autopilot failure.** If only the autopilot fails, the safety unit holds the aircraft, restarts the autopilot and hands control back, or flies home on its own.
- **Engine failure.** A 4.5 t cargo wing that loses its engine at 3,000 m, 30 km out, finds a runway within gliding reach and lands without power.
- **Canopy.** It opens 50 m above ground, only when the aircraft can no longer fly, and never onto a teammate. With no field in reach, the aircraft picks a landing site from its own camera and a ground-risk map.
- **Black box.** Every aircraft logs its state, raw sensors, every proposal, decision, command and radio frame, ten times a second.
  - Each entry is chained to the previous one with SHA-256, so an edited or cut log fails verification.
  - The chain head travels to the ground with every authenticated heartbeat, so even a deleted tail is detected.
  - The full mission replays second by second.

---

## What is new here

| Idea | Closest published work | This work |
|---|---|---|
| Drones land and become anchors | Land & Localize (arXiv 2307.10255): indoor nano-drones, 4 anchors + 4–8 workers, 15–36 cm, relative frame | Markers land on surveyed fiducials, so the grid is in the world frame from the first second |
| A few capable vehicles guide many cheap ones | Spasojevic et al., RSS 2023: ground robots as references, VIO drift −69% in real flight | Large lead drones become the relay backbone and leave the crowd side first |
| Absolute anchors stop drift | TU Delft MSc 2026: anchors with known absolute position bound drift (2-D simulation) | Measured inside a 100-drone show under eight attacks |
| Triggered by the attack itself | Role handover studied for link or hardware loss (small simulations) | GNSS denial and spoofing trigger the role change; signed commands, and unsafe commands do not exist as values |

The parts exist. The contribution is the combination, measured end to end with one safety core.

---

## From simulation to hardware

- **Real autopilot.** PX4 v1.17 flies the route, the holding pattern and the tower clearance. Decisions reach PX4 over MAVLink, and PX4 flies with its own control loops.
- **Isolation gate.** A check proves that the flight software never reads the simulator's world.
- **Deterministic.** The same seed gives the same flight on any machine. After every change, earlier scenarios are replayed and must match bit for bit. Every result is hash-chained.
- **Bench to sky.** The path runs from the flight controller on the bench to a real aircraft in a geofenced box, flying alongside the virtual swarm.

---

## How it was built

- **Seven days.** 483 commits took the project from the first commit to a flying 60-aircraft mission in seven days.
- **Hundreds of shows.** 710 simulated shows of 100 drones each, plus 900 jet runs per stack and 1,680 information-layer runs. Every study uses fixed seeds and no-attack controls, with layer-by-layer ablations.
- **AI agents, one owner.** One architect directs AI coding and review agents in parallel. Every piece has one owner, full checks run before every change, review is independent, tests come first, and every safeguard is shown failing before it is shown passing.
- **Stack:**
  - flight software and safety core in Rust;
  - command console in strict TypeScript;
  - simulation and tooling in Python;
  - 3D world in Godot on real terrain data.

The same discipline runs [Heretic OS](https://heretics.dev), the operating system that the agents who built the swarm run on.

---

Source code is private. Access for vetted reviewers is available on request — contact murat@muratsuer.eu

Case study: [muratsuer.eu/projects/relief-swarm.html](https://muratsuer.eu/projects/relief-swarm.html)
