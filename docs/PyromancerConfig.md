# Configuring Pyromancer

Pyromancer has its own section under ProjectSettings -> Plugins -> Pyromancer.
The following settings are available:

| Name                             | Type      | Description                                                                                                                            |
|----------------------------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------|
| EnablePerEffectLighting          | Bool      | Enable or disable per-effect lights. More on that [here](ConfiguringLighting.md)                                                       |
| PerEffectLightingBrightnessScale | Float     | Global brightness multiplier for per-effect lights                                                                                     |
| PerEffectLightingRadiusScale     | Float     | Global radius multiplier for per-effect lights                                                                                         |
| PerEffectLightingChanceScale     | Float     | Global spawn chance multiplier for per-effect lights                                                                                   |
| InstantSoundOverrides            | SoundBase | If you have custom sound assets for instant sounds (firework bursts, mortars), you can configure them here                             |
| ExtendedSoundOverrides           | SoundBase | If you have custom sound assets for extended sounds (crackle), you can configure them here                                             |
| SpriteScale                      | Float     | Global scaling config for firework star particle sizes                                                                                 |
| BrightnessScale                  | Float     | Global scaling config for firework star brightness/color magnitude                                                                     |
| TrailSpawnRateScale              | Float     | Float Global scaling config for particle trail spawn rate/densities                                                                    |
| TrailBrightnessScale             | Float     | Float Global scaling config for particle trail brightness/color magnitude                                                              |
| TrailSpriteScale                 | Float     | Float Global scaling config for particle trail sprite sizes                                                                            |
| MaxEffectConfigsPerSystem        | Integer   | Maximum amount of effect configs per a single Niagara system. Generally, dont change this unless youre encountering crashes or errors. |
| TimeScale                        | Float     | A global config to slow down or speed up all effects. Mostly for debug purposes                                                        |
| InitialExtendedSounds            | Integer   | Initial number of SoundComponents to spawn for extended sounds (crackle)                                                               |
| MaxExtendedSounds                | Integer   | Maximum amount of SoundComponents to spawn for extended sounds (crackle)                                                               |
| SoundFadeDurationSec             | Float     | Fade in/out duration for extended sounds (crackle)                                                                                     |
