# Deciding on lighting:
Pyromancer has 2 lighting modes - bucketed and per-effect. Neither, either, or both can be active at the same time.

## Bucketed lighting: 
Relies on manually placed point lights around the level. Auto-selects the best light for each 
effect, merging contributions from multiple effects in real time. Highly performant. 
Enabled by default but requires setting up lights within a PyromancerLightController.

<span style="font-size:18px;">**When to use**</span>:<br>
- When effects are spawned in static locations or light up large enough areas that a slight spatial descrepance is
not noticeable
- When effect spawn rates exceed a reasonable number of lights-per-frame

### Setup: 
Position a PyromancerLightController in the scene. Add point light components to it, configure their radii, falloffs, etc.
I personally recommend using a large radius, very low intensity, and a low custom falloff exponent (3-4).

## Per-effect lighting: 
Each effect spawns its own light. Disabled by default. Very detailed, but quickly gets expensive as the effect count grows.
of the instances. For large instance-counts of the same effect, lights can be configured to only spawn for a specified fraction
of instances.

<span style="font-size:18px;">**When to use**</span>:<br>
- Small-scale movable launchers (individual effects, handheld launchers)
- Small one-off hand-triggered effects

### Setup:
- Enable per-effect lighting in the Project settings under Plugins -> Pyromancer -> Enable per-effect lighting
- For each effect that should spawn a light set LightChance to a positive value. This is intentionally 0 everywhere 
by default, because you should only spawn these as a conscious decision.

My personal recommendation: don't use per-effect lighting unless you really need to, and you're sure the scene
looks bad without it. Try bucketed lighting first.