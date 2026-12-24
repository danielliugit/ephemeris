# Ephemeris

An interactive map of the solar system showing where the planets are right now, or on any date from 1800 to 2050.

![Ephemeris showing the planets on their orbits](preview.png)

## Run it

Open `index.html` in a browser. It is one self-contained file, with nothing to install.

## Controls

- Drag to tilt the view, scroll to zoom
- Click a planet for its distance, orbital speed, period and light time
- Drag the ruler, or use the month and year buttons, to travel in time
- Use the "Space fold" slider to compress the distances so every orbit fits on screen

## How it works

Positions come from JPL's approximate Keplerian orbital elements (J2000), plus their rates of change per century. They are approximations, so don't use them for precise astronomy. Planets are drawn larger than scale so you can see them.
