# Bhool Bhulaiyaa 3D

A haveli whose rooms do not fit together. Corridors join up with themselves, and huts are bigger inside.

**Play it: https://shineyrbl-byte.github.io/bhool-bhulaiyaa-3d/**

![Bhool Bhulaiyaa 3D](screenshot.png)

## How to play

- Arrow keys walk and turn, and A and D step sideways. On a phone, drag on the left to walk and on the right to look.
- Find every key, then the bright doorway. There are six levels.

## How it works

- The 3D engine is written from scratch. It sends one ray for each column of the screen, as games did in 1992.
- Rays pass through hidden doorways and turn, exactly as your feet do. So you can really see into rooms that could not be there.
- The tests solve every level and check that you can never be trapped.

## Run it

Plain HTML, CSS and JavaScript. There is nothing to install or build.

```
npm run dev    # http://localhost:4190
npm test       # checks the rules
```
