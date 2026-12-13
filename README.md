# Heliotrope

A living, interactive sunflower. The flower is a 3D point cloud rendered as a glowing dot-matrix display, and **you are its sun**.

**Live site:** https://akash28797.github.io/sunflower-ascii-style/

## How to interact

| | Desktop | Phone / tablet |
|---|---|---|
| Be the sun: the head turns to follow, colour is revealed under the light | Move the cursor | Touch and drag |
| Warm the flower until it releases pollen | Press and hold | Hold your finger still |
| Spin the whole plant in 3D | Drag sideways | Two-finger drag, or double-tap to twirl |
| Night falls | Move the cursor off the page | (lift your finger and it drifts back to dawn) |

Hidden details: hovering the seed head lights up its Fibonacci spirals (34 and 55), petals lean toward a slow cursor and flick away from a fast one, and fireflies come out at night.

## Tech

One self-contained `index.html`: raw WebGL2 (no libraries), a point-cloud sunflower with phyllotaxis seed layout, spring-driven petals, leaves and head, a dot-matrix post-process, and a decaying "light memory" mask for the colour reveal. Works on desktop, tablet and phone browsers that support WebGL2.

## Fonts

- Title and botanical name: **Ogg** by Sharp Type (trial version, embedded). A commercial web licence from [sharptype.co](https://sharptype.co/typefaces/ogg) is needed for public or commercial use.
- Small text: Archivo (Google Fonts, OFL).
