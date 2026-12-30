# Sailing and boating simulator

A 3D boat game that runs in the browser, built with [three.js](https://threejs.org). Pick a boat, pick a wind, and head out into an island bay with a harbor town, a lighthouse and a whale.

**Play:** https://sailing-simulator.stanislavlabs.com

![A sloop flying a striped spinnaker near the lighthouse](preview.jpg)

## Boats

| Boat | What it's like |
|---|---|
| Sailing dinghy | One sail, no ballast. Hike out or go for a swim |
| Beach catamaran | The fastest under sail, best with one hull in the air |
| Cruising sloop | Ten meters, with a jib, a spinnaker, a reef and a small diesel |
| Rowboat | Two oars, no excuses |
| Speedboat | Gets up on the plane and jumps waves |
| Lobster boat | Slow, steady and good at hauling traps |

## Things to do

- Race three rivals around the buoys, or beat the clock in a boat without sails
- Haul lobster traps and sell the catch at a pier
- Rescue a stranded paddler
- Tie up at the lighthouse
- Run with the porpoises and find the whale
- Change the wind from 6 to 29 knots, and the light from morning fog to moonlight

## Controls

| Key | Action |
|---|---|
| A / D | Steer |
| W / S | Sheet in or out, throttle, or oars |
| Q | Tack or gybe |
| T | Let the crew trim the sails |
| Space | Hike out (dinghy and catamaran) |
| E | Haul, tie up or pick up |
| R | Right a capsized boat, or reef the sloop |
| G, F | Spinnaker and diesel (sloop) |
| X, H | Anchor and horn |
| C, M | Change view and open the chart |
| P | Start or quit a race |
| B, N | Change the wind and the time of day |
| Drag, scroll | Look around and zoom |

Phones and tablets get a steering pad and a lever.

## How it works

Everything is in `index.html`, with no build step. `preview.jpg` is only the link preview.

- **Sails:** lift and drag come from the apparent wind and the angle of the sail, so they stall when trimmed too tight and flap when too loose. Heel, leeway and capsizing follow from the same forces.
- **Wind:** gusts drift across the bay as dark patches on the water, and islands block the wind behind them.
- **Waves:** six wave trains run in both the water shader and the boat physics, so boats ride the waves you see.
- **Wakes:** a small wave tank follows your boat and is solved on the graphics card each frame.
- **Sound:** made with the Web Audio API, with no sound files.

three.js 0.170.0 loads from the jsDelivr CDN, so the game needs an internet connection. Your logbook, boat names and best times are saved in the browser.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
