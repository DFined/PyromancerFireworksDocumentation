# Getting started with Pyromancer

## Project setup:
Pyromancer doesn't strictly require any project settings to be changed. The demo map included
in the plugin's content root can be opened and ran as is, and is a good place to start experimenting with the plugin's features.

## Map setup:
However, to achieve the same visual effects on other maps some configuration may be required:

- Exposure settings and bloom can affect the visual quality of the fireworks. Disabling auto-exposure
 unless you need it, or adding a post-process volume to limit exposure compensation and/or bloom is heavily recommended.
- The antialiasing method can heavily affect firework effect quality. If something doesn't look as good as it should,
try switching around the AA method.
- Pyromancer has its own config section under plugins. Nothing there **requires** manual setup, but if you want to,
for example, configure your own sound effects, you can do so there.


# Deciding on lighting:
Pyromancer has 2 lighting modes - bucketed and per-effect. Neither, either or both can be active at the same time.

**_Bucketed lighting_**: relies on manually placed point lights around the level. Auto-select the best light for each 
effect, merging contributions from multiple effects. Highly performant. Enabled by default, but requires setting up lights
within a PyromancerLightController.

**_Per-effect lighting_**: Each effect spawns its own light. Disabled by default. Very detailed, but quickly gets expensive as effect 
count grows. When spawning multiple instances of an effect, a chance field can be set to only spawn lights on a fraction
of the instances.

The choice, ultimately, comes down to performance and fidelity. 