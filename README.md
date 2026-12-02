# VibeFlight

A browser flight sim in a single `index.html` (Three.js, no build step). Take off from **Hillcrest (HLC)**, fly about 12 km north, land on runway 36 at **Lakeside International (LKS)** and taxi to your gate in roughly two to three minutes.

![747-400 on final to Lakeside](docs/img/teaser_747.png)

| | | |
|---|---|---|
| ![737 glass cockpit](docs/img/cockpit_737.png) | ![F-16 cockpit with HUD and ILS needles](docs/img/cockpit_f16.png) | ![Night airport lighting](docs/img/night_airport.png) |
| 737 glass cockpit: PFD, ND, EICAS, MCP, CDUs | F-16 cockpit: HUD in the combiner, ILS needles, MFDs | Night: runway, taxiway and approach lights, landing lights |
| ![A380 in a thunderstorm](docs/img/storm_a380.png) | ![F/A-18 at sunset](docs/img/sunset_f18.png) | ![ATC taxi instructions at night](docs/img/taxi_atc.png) |
| A380 on approach in a thunderstorm | F/A-18 at sunset over the island | After landing: ATC taxi instructions, airport diagram |
| ![Harbor Point pier runway](docs/img/harbor_pier.png) | ![Breakwater Island offshore runway](docs/img/breakwater_island.png) | ![Random Himalaya world](docs/img/random_himalaya.png) |
| Harbor Point: runway pier 900 m into the sea | Breakwater Island: offshore runway and causeway | Random Himalaya world: high valley airfield |

## Play

Open `index.html` in a desktop browser (it needs internet once for the Three.js CDN), or serve the folder:

```bash
python3 -m http.server 8090   # then open http://localhost:8090/
```

Press **F1** in game for the full key list.

## Features

**Aircraft (9)**: F-16C, F/A-18C, A-10C, Learjet 45, Boeing 737-800, Airbus A320neo, Boeing 777-300ER, Boeing 747-400, Airbus A380-800. Each has its own mass, thrust, wing, flap settings and handling, plus derived takeoff (Vr) and approach (Vref) speeds.

**Flight model**
- Lift and drag curves with stall and wing drop, ground effect, wave drag, thrust that falls off with altitude and speed, and afterburner on the fighters.
- G and angle-of-attack limits on the fly-by-wire fighters, weathervane yaw stability, and realistic rotation rates with tail-strike protection.
- Wind with a ground-level profile, turbulence and gusts.

**Systems**
- Landing gear (G), with spring-damper legs that bounce and shake.
- Flaps (V / Shift+V) with speed limits.
- Speed brake and wheel brakes (B), auto ground spoilers, thrust reversers (F at idle) and **autobrake** (X: 1/2/3/MAX, plus RTO for a rejected takeoff).
- Lights: nav, beacon, strobes, wing landing lights (L), taxi and runway turnoff lights (T).

**Damage instead of instant crash**
- Hard landings strain or collapse the gear.
- Wingtip, tail and nose strikes; belly slides with sparks; engines scraping the ground and catching fire.
- Over-g wing damage and flaps jammed by overspeed.
- Ditching in the water.
- Only a violent impact destroys the jet, leaving a burning wreck.

**Cockpits (C)**
- **Airliners:** primary flight display (PFD) and navigation map (ND) for each pilot, engine and alert display (EICAS), autopilot panel (MCP), flight-computer keypads (CDUs), overhead panel. Moving yokes or sidesticks, throttle, reverse, flap and speedbrake levers, rudder pedals, gear lever with lights, and master warning lights.
- **Fighters:** HUD drawn inside the combiner glass, two multi-function displays, keypad panel, stick and throttle grips, ejection-seat handle and canopy mirrors.

**Instruments and navigation**
- The classic six-pack: airspeed, attitude, altimeter, turn coordinator, heading with a bearing pointer, and vertical speed.
- ILS crosshair needles, PAPI lights, a systems/damage panel, island minimap, and an airport diagram on the ground (K).

**ATC (voice + transcript)**
- Calls in order: takeoff clearance, handoff to approach, cleared ILS, cleared to land.
- After landing, ground control gives taxi instructions ("vacate right at A3, taxi to stand 4 via Alpha"), a green-lit route to follow, and a parking check at the stand.
- Z toggles the voice.

**Airports**
- 3 km runway with markings, edge, centerline and threshold lights, approach lights with sequenced flashers, and PAPI.
- Taxiway Alpha with exits A1 to A3: hold-short bars and signs, direction and location signs, runway distance-remaining boards, and green centerline lights.
- Apron with four numbered stands (lead-in lines and stop bars), jet bridges, a named terminal, tower, hangars, floodlights, windsock and parked airliners.

**World and weather**
- Procedural island: hills, snow-capped mountains, a lake, farmland, forests, a city with lit windows at night, a town, road, wind turbines, a radio mast and a lighthouse.
- Weather: clear, scattered, overcast, rain, thunderstorm (with lightning and thunder), fog and snow, plus wind direction and speed. Time of day: dawn, midday, sunset or night.
- Failures & hazards, picked separately from the scenario (each scenario presets them): none, engine failure on final, engine failure after takeoff, flaps jammed, gear failure, windshear (microburst), runway occupied. A gust slider (0–30 kt) sits next to wind speed.

**Scenarios (menu → Scenario)**: 22 scenarios at 20 different airfields.
- **🎲 Random landing:** every roll generates a whole new world (new terrain, new airfield) plus a random challenge:
  - **World:** Himalaya (peaks of 7,000–9,000 m, snowline above 4 km), Alps (3,000–4,200 m), fjord coast or islands. The fixed island, its airports, city and carrier are left out.
  - **Airfield:** Himalaya: a Paro-style high valley at 2,000–3,000 m with a turning approach between giant walls, or a high-altitude plateau. Alps: a canyon, a high valley, a basin or a field between tall peaks. Coasts and islands: a pier runway into the sea, an offshore island runway, an approach over a lake, or a lowland field.
  - **Winding approaches:** every mountain airfield (Paro-style valley, canyon, basin, between tall peaks, high plateau) is reached through a valley with 2–4 random turns of 40–95°, carved through the mountains and marked by sequenced strobes. Paro-style fields have only a 0.7–1.3 km straight final after the last turn.
  - **Thin air:** speeds are shown as indicated airspeed, so at a high field the true airspeed and the landing roll are longer, and engines give less thrust.
  - **Challenge:** a plane that fits the runway, random weather, time of day, wind, gusts, and in about a third of rolls a failure (engine, jammed flaps, gear, windshear or a blocked runway).
  - **Pick it yourself:** the Random worlds group has a card per world (Any, Himalaya, Alps, Fjords, Islands), and the selected card shows chips for its airfield types (e.g. Paro-style valley, High plateau, Between tall peaks). Your choice is kept for later rolls.
  - Click the Random card again, or press **Shift+Enter** / "🎲 New random scenario" after landing, to re-roll (the page reloads to build the new airfield). Enter retries the same roll. Every scenario has its own runway except the classic Hillcrest/Lakeside trio, and landings are both northbound (36) and southbound (18).
- **Ridgeback Mountain (RBK):** a 1.6 km strip at about 800 m elevation, reached through a mountain valley. No ILS, just PAPI lights.
- **Over water:** runways built on reclaimed piers with rock revetments, with nothing but sea if you land short, long or off the side:
  - **Harbor Point (HBP):** the runway sticks 900 m out into the sea, with an approach-light jetty, a storm and a 30 kt crosswind.
  - **Gull Rock (GRK):** a short 1.7 km pier runway on the south coast in a gusty crosswind off the sea.
  - **Sandspit (SSP):** a 1.6 km spit runway, entirely over water, with the sea at the far end, a tailwind and a wet runway.
  - **Breakwater Island (BWI):** an offshore runway linked to the coast by a causeway, flown in a 777 at night in fog with a 25 kt crosswind.
- **Frost Lake ice strip (FRL):** braking action poor on the ice, so use reverse thrust.
- **Carrier trap on CVN Resolute:** F/A-18 with tailhook (J), four arrestor wires and the meatball glideslope light. Miss the wires and it's a bolter; fly in low and it's a ramp strike.
- **Turning mountain approaches** (sequenced strobes mark the path at night):
  - **Eagle Pass:** an S-turn canyon, right then hard left.
  - **Saddle Strip:** a curving 110° valley arc onto a 2.5 km final, flown in the A320.
  - **Hidden Valley:** at night in snow.
- **Mountains:** Hidden Valley, a dog-leg canyon approach to a short strip with a waypoint and a late turn onto final. Ridgeback with a tailwind and downdrafts, in a night snowstorm, with an engine failure after takeoff, or with a vehicle on the runway forcing a go-around. Wind over ridges now gives real updrafts on the windward side and downdrafts in the lee.
- **ACLS:** press Y on the carrier for the F/A-18's automatic carrier landing system.
- **Failures:** engine failure on short final (asymmetric thrust), flapless approach, a main gear that won't extend, and windshear on short final.
- **CAT III autoland (Y):** for the airliners, plus a ☠ worst-case preset with zero visibility, night and a 30 kt crosswind.

**Challenge**
- **Graded landings:** every landing gets a grade from S to F, like a check ride, and your best grade per scenario is saved. It checks:
  - stabilized at 500 ft: speed −5…+15 kt, sink rate under 1,000 ft/min, on the centerline, gear down and landing flaps
  - a touchdown-zone hit, within 5 m of the centerline, under 400 ft/min, at the right speed
  - stopping on the runway with no damage
  - After the grade, press **U** (or throttle up) to keep flying: taxi, take off again or fly a circuit, and the next landing gets a new grade.
- **Gusts:** sudden 10–25 kt gusts, mostly from the wind direction, on top of the turbulence. Wet, snowy and stormy runways reduce braking.
- **Difficulty:** Normal, Hard (the default) or Expert. Expert removes the tail-strike protection, rotation limiting and automatic ground spoilers, lowers the sink-rate damage limit, and makes turbulence and gusts much stronger.
- **Harder scenarios:**
  - 1.15–1.35 km mountain strips and narrow canyons
  - stacked emergencies: an engine failure in a storm, flapless with a tailwind on a wet runway, a gear failure at night in a gusty crosswind
  - a microburst: a headwind balloon, then a strong downdraft, then a tailwind

**Cameras**: chase, cockpit, fly-by and tower, with mouse-drag look-around and zoom.

**Sound**: engine and turbine, afterburner, wind, rain, tyre screech on touchdown, runway rumble, gear motor and clunk, warning tones and thunder.

**Performance**
- Detects the GPU and adjusts graphics automatically (Potato → Ultra): resolution, shadows, view distance, clouds, trees, lights and effects.
- The menu has a manual override, and warns if the browser is drawing without GPU acceleration.

**Other**: gamepad support (press a button to activate), pause, mute, and settings remembered between sessions.

## Developer notes

- `?selftest`: runs scripted physics checks and logs them to the console: takeoffs, landings, autobrake, rejected takeoff, damage, hands-off ground rolls, and the full ATC taxi-to-gate flow.
- `?auto&plane=…&start=…&time=…&weather=…&cam=…&gfx=…`: starts a flight straight away. Used for the screenshots above.
