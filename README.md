# Cava 酒窖大獎賽

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/3dyulun/kart-racer-01/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/3dyulun/kart-racer-01/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A true 3D sake-cellar kart race built with Three.js. The tuxedo cat
girl in her pink sakura kimono drives a pink 3D kart against the shark
in his blue sakura kimono and gold belt, plus four rivals, through
lantern gates and barrel corners, with Cava the tabby waving the flag.
The karts, drivers, cellar track, barrels and lanterns are modelled
in 3D and the camera follows behind the kart with real depth. The
drivers face the direction of travel, so the chase camera sees the
backs of their heads and kimono, while the title and finish cameras
in front of the kart see their faces.

The kart accelerates by itself, so you only steer. Follow the glowing
racing line and the curve signs, hold space while steering to drift,
then release for a boost. Sake cups on the line give instant boost.
Rubber-banding keeps the pack close and finishing is always within
reach. Three laps, big position and lap HUD, progress bar with rival
dots, boost meter, countdown and a finish screen with one-tap restart.

## Controls

Left and right arrows or A and D to steer, touch either half on mobile.
Hold space while steering to drift, release to boost. P pauses, M
toggles sound, R restarts, Enter starts.

## Run

Serve the game folder with any static server, or from the repository root:

    python3 -m http.server 8080 --directory game

Then open http://localhost:8080. No build step. Three.js is vendored
locally in game/assets, so the game needs no network requests.
