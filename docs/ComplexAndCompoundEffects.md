# Complex and Compound Effects
Effects in Pyromancer are designed to be composited and combined to add more variety and complexity

## Complex effects
You will likely have noticed that most functions in Pyromancer accept an array of effect configs, rather than
a single config. Such functions treat the array as a single complex effect made by spawning multiple primitive 
effects together.

![Peony](assets/Shapes/Peony.gif) ![ConeBDir](assets/Complex/ConeBidir.gif)

![Combo](assets/Complex/ComboEffect.gif)

## Compound effects
Pyromancer also allows spawning effect from particles in another effect. The primary use for this is creating
firework shells, where the shell effect spawns the actual firework at the end of its lifetime.

![Shell](assets/Complex/Shell.gif)

However, this can also be used to create shell-of-shells effects where every particle in a firework shell can 
spawn one or more child effects. This can even be done multiple times for a single effect, recursively over 
multiple layers of child effects, from the start of the particle's lifetime or from the end, or all of the above
combined. Pyromancer has helper functions and nodes for this: 

- [AddSOSConfigs](FunctionsReference.md#addsosconfigs) - allows adding a SOS-burst to particles in an existing effect config,
- [WrapEffectsWithShell](FunctionsReference.md#wrapeffectswithshell) - allows adding existing burst configs to an existing shell config
- [CreateShell](FunctionsReference.md#createshell) - allows creating a shell effect and adding existing burst configs to it.

![BasicSOS](assets/Complex/SOSBasic.gif) ![ChainSOS](assets/Complex/ChainSOS.gif)