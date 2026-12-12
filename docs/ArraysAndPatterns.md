# Launchers and Patterns
Pyromancer can spawn effects provided just a transform, but it is often easier to use a launcher

## Launchers
A Launcher, at its core, is just a marker actor subclassed from PyromancerLauncher. Its main purpose is to 
provide a physical transform representation for spwaning effects.

## Launcher Patterns
Often, its convenient to spawn multiple instances of a single effect with various transforms. For example
a fan pattern of flares as a ground effect.

This is done via a PyromancerLauncherPattern, a struct with the following fields:

    - NumShots - Integer - The number of effects to create
    - Interval - Float - The time between each shot
    - PyromancerLaunchOrder - Enum[START_TO_END, END_TO_START, MIDDLE_TO_ENDS, ENDS_TO_MIDDLE, FROM_BOTH_ENDS] defines 
    how to arrange the sequence of effect instances
    - Return - Bool - if true, the launcher will first spawn effects in the specified order, then reverse the order and spawn again
    - StartAngle - Integer - angle in degrees for the first effect instance
    - EndAngle - Integer - angle in degrees for the last effect instance. Any instance inbetween will be interpolated between the start and end angles
    - AngleRandomization - Float - randomize the angle of each effect instance by this amount
    - DelayRandomization - Float - randomize the delay of each effect instance by this amount
This allows spawning effects like a fan or cake with a single config and call.
