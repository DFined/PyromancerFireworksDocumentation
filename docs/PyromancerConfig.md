# Configuring Pyromancer
Pyromancer has its own section under ProjectSettings -> Plugins -> Pyromancer.
The following settings are available:

- EnablePerEffectLighting - Bool Enable or disable per-effect lights. More on that [here](ConfiguringLighting.md).
- InstantSoundOverrides - SoundBase - if you have custom sound assets for instant sounds (firework bursts, mortars), you can configure them here
- ExtendedSoundOverrides - SoundBase - if you have custom sound assets for extended sounds (crackle), you can configure them here
- SpriteScale - Float - Global scaling config for firework star particle sizes
- BrightnessScale - Float - Global scaling config for firework star brightness/color magnitude
- TrailSpawnRateScale - Float Global scaling config for particle trail spawn rate/densities
- TrailBrightnessScale - Float Global scaling config for particle trail brightness/color magnitude
- TrailSpriteScale - Float Global scaling config for particle trail sprite sizes
- MaxEffectConfigsPerSystem - Integer - maximum amount of effect configs per a single Niagara system.
    Generally, dont change this unless youre encountering crashes or errors.
- TimeScale - Float - a global config to slow down or speed up all effects. Mostly for debug purposes
- InitialExtendedSounds - Integer - initial number of SoundComponents to spawn for extended sounds (crackle)
- MaxExtendedSounds - Integer - maximum amount of SoundComponents to spawn for extended sounds (crackle)
- SoundFadeDurationSec - Float - fade in/out duration for extended sounds (crackle)
