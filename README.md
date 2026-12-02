# Study for one mutant

A generative, self-playing organism: an abstract protist assembled from organs of different single-celled creatures (amoeba, paramecium, euglena, heliozoan). Every organ is both a visual element and a sound source, and together they form a slow, textured background soundscape.

Open `index.html` in a browser and press the start button. Sound needs one tap to begin.

## What it does

- **Feeding.** Tap on empty space or press «покормить» to drop food: rod bacteria, flagellates and diatoms. Each kind looks, moves, sounds and digests differently.
- **Mouth and gullet.** Food is drawn in by a ciliary vortex, carried along the body to the mouth, swallowed down the gullet and enclosed in a digestive vacuole.
- **Digestion.** The silhouette of the prey cracks apart inside the vacuole. Nutrients scatter into the cytoplasm as coloured reserves: proteins (violet), sugars (green), fats (gold). Organs then burn them: sugars at the flagellum, proteins at the nucleus, fats only when hungry.
- **Waste.** Spent vacuoles turn brown and wrinkled, drift with the cytoplasm to a sac behind the cytoproct, and are expelled when the sac is full.
- **Water.** The contractile vacuole slowly fills through its canals and pumps water out through the membrane.
- **Needles.** Axopodia grab prey, retract with it and hand it to the cilia.
- **Inheritance.** The micronucleus stores the melody; «новая» starts a new generation that inherits part of it with one mutated note.
- **Cartoon mode.** The «мульт» button redraws the same living organism as an ugly hand-drawn creature in coloured markers: boiling wobbly outlines, hatched fills, mismatched bloodshot eyes that blink and follow food, crooked teeth, drool and warts. «партитура» switches back; the choice is remembered.
- **Swim mode (cartoon only).** «плавать» turns feeding into exploring: proteins, sugars and fats lie in clumps across an endless map. The organism no longer swims on its own: it only twitches in place. Touch anywhere outside it (a faint joystick at the bottom shows where) and drag: it first turns its mouth that way, then swims; the further the drag, the faster. Arrows at the screen edges point to the nearest food of each kind. Top speed depends on reserves: sugar powers the flagellum, too much fat makes it sluggish. Whatever it eats changes it the same way as in feeding mode; too much protein also turns its round teeth into sharp fangs. The camera zooms out in this mode, so the organism looks smaller and more of the map is visible. «кормить» switches back.
- **Touch.** Drag the organism through the water (it keeps its momentum), or tap it to make it flinch and fire trichocysts.

## Sound

Low, noisy and unhurried: crackles, rustles, muted knocks and soft thuds over a quiet water bed, with a very slow underlying pulse. Notes come from one pentatonic scale.

## Tech

A single self-contained HTML file: Canvas 2D for graphics, Web Audio API for sound, no libraries. State is kept in the browser's localStorage.
