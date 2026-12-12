# PyromancerFunctionLibrary

**Purpose:** A Blueprint Function Library that provides static, pure functions for programmatically building, modifying, and combining `PyromancerEffectConfig` structures used to generate fireworks effects.

---
## Effect Creation Functions

These functions build a new `FPyromancerEffectConfig` from scratch. They are **pure functions returning by value** (`FPyromancerEffectConfig`), so you can chain them into other `Add*` functions.

---

### CreateFlare

Creates a single, long streaking "flare" star effect.

```cpp
static FPyromancerEffectConfig CreateFlare(
    float StarSize = 80,
    float Lifetime = 1.5,
    float Velocity = 2500,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 50);
```

| Parameter | Type | Default | Description                           |
|---|---|---|---------------------------------------|
| `StarSize` | float | `80` | Size of the single star sprite.       |
| `Lifetime` | float | `1.5` | Base lifetime (seconds) of the star.  |
| `Velocity` | float | `2500` | Initial speed of the star (uu/s).     |
| `Color` | FLinearColor | `(350, 100, 100, 1)` | Color of the star.                    |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Particle trail attached to the star.  |
| `StarSizeVariance` | float | `0` | Random variance applied to star size. |
| `LifetimeVariance` | float | `0.2` | Random variance applied to lifetime.  |
| `VelocityVariance` | float | `50` | Random variance applied to velocity.  |

**Blueprint metadata:** `AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"`

---

### CreatePeony

Creates a classic spherical "peony" burst — many stars covering a sphere in a uniform pattern.

```cpp
static FPyromancerEffectConfig CreatePeony(
    int StarsCount = 60,
    float StarSize = 40,
    float Lifetime = 1.5,
    float Velocity = 1500,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 50.0f);
```

| Parameter | Type | Default | Description                                |
|---|---|---|--------------------------------------------|
| `StarsCount` | int | `60` | Number of stars in the peony.              |
| `StarSize` | float | `40` | Size of each star sprite.                  |
| `Lifetime` | float | `1.5` | Base lifetime (seconds) of the stars.      |
| `Velocity` | float | `1500` | Initial outward speed of the stars (uu/s). |
| `Color` | FLinearColor | `(350, 100, 100, 1)` | Color of the stars.                        |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Particle trail attached to each star.      |
| `StarSizeVariance` | float | `0` | Random variance applied to star size.      |
| `LifetimeVariance` | float | `0.2` | Random variance applied to lifetime.       |
| `VelocityVariance` | float | `50.0` | Random variance applied to velocity.       |

**Blueprint metadata:** `AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"`

---

### CreateBurst

Creates a 'burst' - a spherical effect with a non-uniform star distribution.

```cpp
static FPyromancerEffectConfig CreateBurst(
    int StarsCount = 30,
    float StarSize = 40,
    float Lifetime = 1.0,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    float Velocity = 1500,
    float VelocityVariance = 700.0f,
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2);
```

| Parameter | Type | Default | Description                                                                |
|---|---|---|----------------------------------------------------------------------------|
| `StarsCount` | int | `30` | Number of stars in the burst.                                              |
| `StarSize` | float | `40` | Size of each star sprite.                                                  |
| `Lifetime` | float | `1.0` | Base lifetime (seconds) of the stars.                                      |
| `Color` | FLinearColor | `(350, 100, 100, 1)` | Color of the stars.                                                        |
| `Velocity` | float | `1500` | Initial outward speed of the stars (uu/s).                                 |
| `VelocityVariance` | float | `700.0` | Random variance applied to velocity (large by default for an uneven look). |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Particle trail attached to each star.                                      |
| `StarSizeVariance` | float | `0` | Random variance applied to star size.                                      |
| `LifetimeVariance` | float | `0.2` | Random variance applied to lifetime.                                       |

**Blueprint metadata:** `AdvancedDisplay = "StarSizeVariance, LifetimeVariance"`

---

### CreateCone

Creates a cone-shaped effect with a variety of parameters.

```cpp
static FPyromancerEffectConfig CreateCone(
    int StarsCount = 25,
    float StarSize = 40,
    float Lifetime = 1.5,
    float ConeAngleDegrees = 20,
    bool IsConeUniform = true,
    bool IsConeBiDirectional = false,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    float Velocity = 1500,
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 1000.0f,
    float ConeAngleVariance = 0);
```

| Parameter | Type | Default | Description                                                                   |
|---|---|---|-------------------------------------------------------------------------------|
| `StarsCount` | int | `25` | Number of stars in the effect.                                                |
| `StarSize` | float | `40` | Size of each star sprite.                                                     |
| `Lifetime` | float | `1.5` | Base lifetime (seconds) of the stars.                                         |
| `ConeAngleDegrees` | float | `20` | Cone angle in degrees.                                                        |
| `IsConeUniform` | bool | `true` | If true, stars are uniformely distributed along the circumference of the cone |
| `IsConeBiDirectional` | bool | `false` | Emit stars in both directions of the cone axis or just one.                   |
| `Color` | FLinearColor | `(350, 100, 100, 1)` | Color of the stars.                                                           |
| `Velocity` | float | `1500` | Initial speed of the stars (uu/s).                                            |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Particle trail attached to each star.                                         |
| `StarSizeVariance` | float | `0` | Random variance applied to star size.                                         |
| `LifetimeVariance` | float | `0.2` | Random variance applied to lifetime.                                          |
| `VelocityVariance` | float | `100.0` | Random variance applied to velocity.                                          |
| `ConeAngleVariance` | float | `0` | Random variance applied to the cone angle.                                    |

**Blueprint metadata:** `AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance, ConeAngleVariance"`

---

### CreateRing

Creates a flat ring-shaped burst of stars.

```cpp
static FPyromancerEffectConfig CreateRing(
    int StarsCount = 30,
    float StarSize = 40,
    float Lifetime = 1.5,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    float Velocity = 100,
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 50.0f);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `StarsCount` | int | `30` | Number of stars in the ring. |
| `StarSize` | float | `40` | Size of each star sprite. |
| `Lifetime` | float | `1.5` | Base lifetime (seconds) of the stars. |
| `Color` | FLinearColor | `(350, 100, 100, 1)` | Color of the stars. |
| `Velocity` | float | `1500` | Initial outward speed of the stars (uu/s). |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Particle trail attached to each star. |
| `StarSizeVariance` | float | `0` | Random variance applied to star size. |
| `LifetimeVariance` | float | `0.2` | Random variance applied to lifetime. |
| `VelocityVariance` | float | `50.0` | Random variance applied to velocity. |

**Blueprint metadata:** `AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"`

---

## Color Functions

Category: **Pyromancer | Colors**. All of these modify the passed config **in place** (`UPARAM(ref)`) and return a reference to it for chaining.

---

### AddSecondColor

Adds a second color to the effect with primary and secondary colors applied to every other star/cluster.

```cpp
static FPyromancerEffectConfig& AddSecondColor(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor SecondColor = FLinearColor(100, 100, 350, 1));
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference). |
| `SecondColor` | FLinearColor | `(100, 100, 350, 1)` | The secondary color. |

---

### AddColorChange

Blends the effect's color toward a target color over a time window.

```cpp
static FPyromancerEffectConfig& AddColorChange(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1.0);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference). |
| `TargetColor` | FLinearColor | `(500, 500, 500, 1)` | Color to transition to. |
| `StartTime` | float | `0` | Time (s) when the transition begins. |
| `EndTime` | float | `1.0` | Time (s) when the transition completes. |

---

### AddColorFlash

Flashes the effect to a target color and back during a time window.

```cpp
static FPyromancerEffectConfig& AddColorFlash(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1.0,
    int NumChanges = 1);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference). |
| `TargetColor` | FLinearColor | `(500, 500, 500, 1)` | Color the effect flashes to. |
| `StartTime` | float | `0` | Time (s) when the flash starts. |
| `EndTime` | float | `1.0` | Time (s) when the flash ends. |
| `NumChanges` | int | `1` | Number of times to change to the target color and back. |

---

### AddColorWave

Sends a wave of the target color through the effect over time.

```cpp
static FPyromancerEffectConfig& AddColorWave(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1,
    float WaveThickness = 0.35);
```

| Parameter | Type | Default | Description                                              |
|---|---|---|----------------------------------------------------------|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference).                     |
| `TargetColor` | FLinearColor | `(500, 500, 500, 1)` | Color of the wave.                                       |
| `StartTime` | float | `0` | Time (s) when the wave starts.                           |
| `EndTime` | float | `1` | Time (s) when the wave ends.                             |
| `WaveThickness` | float | `0.35` | Thickness of the wave band as a share of the star count. |

---

---

### AddCustomColorLerp

Manually set all the color lerp parameters

```cpp
static FPyromancerEffectConfig& AddCustomColorLerp(
    FPyromancerEffectConfig& EffectConfig, 
    FLinearColor TargetColor, 
    float StartTime, 
    float EndTime, 
    int LerpWavelength, 
    float LerpFrequency, 
    float LerpDutyCycle, 
    float LerpColorChangeSpeed
)
```

| Parameter        | Type                     | Default | Description                                                                                                      |
|------------------|--------------------------|---------|------------------------------------------------------------------------------------------------------------------|
| `EffectConfig`   | FPyromancerEffectConfig& |         | The config to modify (by reference).                                                                             |
| `TargetColor`    | FLinearColor             |         | Color of the change.                                                                                             |
| `StartTime`      | float                    |         | Time (s) when the wave starts.                                                                                   |
| `EndTime`        | float                    |         | Time (s) when the wave ends.                                                                                     |
| `LerpWavelength` | int                      |         | Number of stars equal to one phase of the wave                                                                   |
| `LerpFrequency`  | float                    |         | How many full color changes happen (i.e. 1 means change to target, to means change to target and back and so on) |
| `LerpDutyCycle`  | float                    |         | What share of the time is spent in the source or the target state                                                |
| `LerpColorChangeSpeed` | float |         | Speed of the color change transition                                                                             |

---

### AddColorStrobe

Makes the effect strobe between its color and the target color.

```cpp
static FPyromancerEffectConfig& AddColorStrobe(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(3000, 3000, 3000, 1),
    float StartTime = 0,
    float EndTime = 1.0,
    float StrobeSpeed = 1.0,
    bool Offset = false);
```

| Parameter | Type | Default | Description                             |
|---|---|---|-----------------------------------------|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference).    |
| `TargetColor` | FLinearColor | `(3000, 3000, 3000, 1)` | Color strobed to.                       |
| `StartTime` | float | `0` | Time (s) when strobing starts.          |
| `EndTime` | float | `1.0` | Time (s) when strobing ends.            |
| `StrobeSpeed` | float | `1.0` | Speed of the strobe flashes.            |
| `Offset` | bool | `false` | Offset the strobe phase per-star if true. |

---

## Extra Effect Functions

---

### AddCrackle

Adds a crackling effect in an area around the base effect.

Category: **Pyromancer**

```cpp
static FPyromancerEffectConfig& AddCrackle(
    UPARAM(ref) FPyromancerEffectConfig& Config,
    float Delay = 1.0,
    float Duration = 0.5,
    float Radius = 500,
    int Intensity = 250,
    float BurstScale = 7,
    FLinearColor Color = FLinearColor(200, 170, 100, 1),
    EPyromancerExtendedSoundType Sound = EPyromancerExtendedSoundType::CRACKLE_MEDIUM,
    float SoundVolume = 1.0);
```

| Parameter | Type | Default | Description                                   |
|---|---|---|-----------------------------------------------|
| `Config` | FPyromancerEffectConfig& | — | The config to modify (by reference).          |
| `Delay` | float | `1.0` | Delay (s) before crackling begins.            |
| `Duration` | float | `0.5` | Duration (s) of the crackle.                  |
| `Radius` | float | `500` | Radius (uu) of the crackle area.              |
| `Intensity` | int | `250` | Number/intensity of crackle particles.        |
| `BurstScale` | float | `7` | Scale of the invididual crackle micro-bursts. |
| `Color` | FLinearColor | `(200, 170, 100, 1)` | Color of the crackle sparks.                  |
| `Sound` | EPyromancerExtendedSoundType | `CRACKLE_MEDIUM` | Sound played during the crackle.              |
| `SoundVolume` | float | `1.0` | Volume multiplier for the sound.              |

---

### AddClustering

Groups stars into clusters with a configurable in-cluster spread. Each cluster behaves as a single star in an effect with
a lower spawn count.

Category: **Pyromancer**

```cpp
static FPyromancerEffectConfig& AddClustering(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    int ClusterSize = 5,
    float ClusterSpread = 0.5);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `EffectConfig` | FPyromancerEffectConfig& | — | The config to modify (by reference). |
| `ClusterSize` | int | `5` | Number of stars per cluster. |
| `ClusterSpread` | float | `0.5` | Spread radius between clustered stars. |

---

## Shell of Shells Functions

Category: **Pyromancer | Shell Of Shells**. These functions allow spawning child effects from each star in a parent effect.

---

### AddSOSConfigs

Adds a config to spawn child effects from the parent config, with timing, orientation, and light/sound behavior.

```cpp
static FPyromancerEffectConfig& AddSOSConfigs(
    UObject* WorldContextObject,
    UPARAM(ref) FPyromancerEffectConfig& Config,
    float Delay,
    float DelayVariance,
    bool FromEnd,
    UPARAM(ref) TArray<FPyromancerEffectConfig>& Effects,
    EPyromancerOrientationType Orientation,
    FVector CustomForwardVector,
    EPyromancerInstantSoundType SoundType,
    float SoundVolumeMultiplier,
    float FlashIntensity,
    float LightChance,
    float LightBrightness);
```

| Parameter | Type | Description                                                                                |
|---|---|--------------------------------------------------------------------------------------------|
| `WorldContextObject` | UObject* | Context object (defaults to self in Blueprint).                                            |
| `Config` | FPyromancerEffectConfig& | The shell config to append to (by reference).                                              |
| `Delay` | float | Delay (s) before the child effect fires.                                                   |
| `DelayVariance` | float | Random variance added to the delay.                                                        |
| `FromEnd` | bool | If true, delays count backwards from the end of each star's lifetime.                      |
| `Effects` | TArray<FPyromancerEffectConfig>& | Array of child-effects to add. These are overlayed (spawned at the same time and location) |
| `Orientation` | EPyromancerOrientationType | How child-effects are oriented. Either RANDOM, VELOCITY_ALIGNED or CUSTOM                  |
| `CustomForwardVector` | FVector | Custom forward direction to use with CUSTOM orientation value.                             |
| `SoundType` | EPyromancerInstantSoundType | Sound played when the child-effects fire.                                                  |
| `SoundVolumeMultiplier` | float | Volume multiplier for the sound.                                                           |
| `FlashIntensity` | float | Intensity of the light flash.                                                              |
| `LightChance` | float | Probability that a light is spawned for each of the effects if using per-effect lighting.  |
| `LightBrightness` | float | Brightness of spawned lights (both per-effect and bucketed).                               |

**Blueprint metadata:** `DefaultToSelf = "WorldContextObject"`

---

### CreateShell

Creates a simple flare-like shell and wraps provided configs with it.

```cpp
static FPyromancerEffectConfig CreateShell(
    UObject* WorldContextObject,
    UPARAM(ref) TArray<FPyromancerEffectConfig>& EffectConfigs,
    EPyromancerOrientationType Orientation,
    EPyromancerInstantSoundType SoundType,
    float FlashIntensity,
    float LightBrightness,
    FLinearColor Color,
    float SpriteSize,
    float Velocity,
    float Lifetime,
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float VelocityVariance = 0,
    float LifetimeVariance = 0,
    FVector CustomForwardVector = FVector(0, 0, 1),
    float LightChance = 0,
    float SoundVolumeMultiplier = 1);
```

| Parameter | Type | Default | Description                                                                   |
|---|---|---|-------------------------------------------------------------------------------|
| `WorldContextObject` | UObject* | — | Context object (defaults to self).                                            |
| `EffectConfigs` | TArray<FPyromancerEffectConfig>& | — | Array of child-effect configs in the shell.                                   |
| `Orientation` | EPyromancerOrientationType | — | How the child-effects are oriented. Either RANDOM, VELOCITY_ALIGNED or CUSTOM |
| `SoundType` | EPyromancerInstantSoundType | — | Sound played on shell burst.                                                  |
| `FlashIntensity` | float | — | Intensity of the shell's light flash.                                         |
| `LightBrightness` | float | — | Brightness of spawned lights (both per-effect and bucketed).                  |
| `Color` | FLinearColor | — | Color of the shell's stars.                                                   |
| `SpriteSize` | float | — | Size of the shell's star sprites.                                             |
| `Velocity` | float | — | Launch/travel velocity of the shell (uu/s).                                   |
| `Lifetime` | float | — | Lifetime (s) of the shell.                                                    |
| `TrailConfig` | FPyromancerParticleTrailConfig | default | Trail attached to the shell.                                                  |
| `VelocityVariance` | float | `0` | Random variance applied to velocity.                                          |
| `LifetimeVariance` | float | `0` | Random variance applied to lifetime.                                          |
| `CustomForwardVector` | FVector | `(0, 0, 1)` | Custom forward direction if using CUSTOM orientation.                         |
| `LightChance` | float | `0` | Chance (0–1) of spawning a light if using per-effect lighting.                |
| `SoundVolumeMultiplier` | float | `1` | Volume multiplier for the burst sound.                                        |

**Blueprint metadata:**
`AdvancedDisplay = "VelocityVariance, LifetimeVariance, CustomForwardVector, LightChance, SoundVolumeMultiplier"`, `DefaultToSelf = "WorldContextObject"`

---

### WrapEffectsWithShell

Wraps existing effect configs with an existing shell config.

```cpp
static FPyromancerEffectConfig& WrapEffectsWithShell(
    UObject* WorldContextObject,
    UPARAM(ref) FPyromancerEffectConfig& Shell,
    UPARAM(ref) TArray<FPyromancerEffectConfig>& EffectConfigs,
    EPyromancerOrientationType Orientation,
    EPyromancerInstantSoundType SoundType,
    float FlashIntensity,
    float LightBrightness,
    FVector CustomForwardVector = FVector(0, 0, 1),
    float LightChance = 0,
    float SoundVolumeMultiplier = 1);
```

| Parameter | Type | Default | Description                                                                    |
|---|---|---|--------------------------------------------------------------------------------|
| `WorldContextObject` | UObject* | — | Context object (defaults to self).                                             |
| `Shell` | FPyromancerEffectConfig& | — | The shell config to wrap into (by reference).                                  |
| `EffectConfigs` | TArray<FPyromancerEffectConfig>& | — | Array of effects to wrap.                                                      |
| `Orientation` | EPyromancerOrientationType | — | Orientation of the wrapped effects. Either RANDOM, VELOCITY_ALIGNED or CUSTOM. |
| `SoundType` | EPyromancerInstantSoundType | — | Sound type on burst.                                                           |
| `FlashIntensity` | float | — | Intensity of the flash on burst.                                               |
| `LightBrightness` | float | — | Brightness of lights (both per-effect and bucketed).                           |
| `CustomForwardVector` | FVector | `(0, 0, 1)` | Custom forward direction if using CUSTOM orientation.                          |
| `LightChance` | float | `0` | Chance of spawning a light if per-effect configs are enabled.                  |
| `SoundVolumeMultiplier` | float | `1` | Sound volume multiplier.                                                       |

**Blueprint metadata:** `AdvancedDisplay = "CustomForwardVector, LightChance, SoundVolumeMultiplier"`, `DefaultToSelf = "WorldContextObject"`

---

### WrapEffectWithShell

Legacy compatibility version of [WrapEffectsWithShell](#WrapEffectsWithShell).
Exactly the same but with a single effect config instead of an array.

---

## Movement Functions

Category: **Pyromancer | Movement**. These add movement behaviors (wobble, spirals, rotation, thrust) to an existing effect. All accept a `StartTime`/`EndTime` window; a negative `EndTime` (default `-1`) means the movement runs until the effect ends.

---

### AddMovementCustom

Adds a fully configurable custom movement behavior.

```cpp
static FPyromancerEffectConfig AddMovementCustom(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float WobbleSpeed = 0,
    float WobbleAmplitude = 0,
    float RotationSpeed = 0,
    bool RotationPerpendicular = false,
    bool TrailEjectionPerpendicular = false,
    float TrailEjectionSpeed = 150,
    float ThrustScale = 1000,
    bool ThrustRandom = false);
```

| Parameter | Type | Default | Description                                                                                    |
|---|---|---|------------------------------------------------------------------------------------------------|
| `Effect` | FPyromancerEffectConfig& | — | The config to modify (by reference).                                                           |
| `StartTime` | float | `1.0` | Time (s) when the movement starts.                                                             |
| `EndTime` | float | `-1` | Time (s) when it ends (`-1` = until effect ends).                                              |
| `WobbleSpeed` | float | `0` | Speed of the wobble oscillation.                                                               |
| `WobbleAmplitude` | float | `0` | Amplitude of the wobble.                                                                       |
| `RotationSpeed` | float | `0` | Speed of rotation.                                                                             |
| `RotationPerpendicular` | bool | `false` | Rotate perpendicular to travel direction (around velocity vector if false).                    |
| `TrailEjectionPerpendicular` | bool | `false` | Eject trail particles perpendicular to travel (along negated velocity vector if false).        |
| `TrailEjectionSpeed` | float | `150` | Speed at which trail particles are ejected.                                                    |
| `ThrustScale` | float | `1000` | Scale of the thrust force applied to each particle.                                            |
| `ThrustRandom` | bool | `false` | If true, the direction of thrust is random per-particle, if false, its along current velocity. |

---

### AddMovementFish

Adds an undulating "fish swimming" motion to the effect.

```cpp
static FPyromancerEffectConfig& AddMovementFish(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float WaveSpeed = 20,
    float WaveAmplitude = 1.5,
    float TrailEjectionSpeed = 50);
```

| Parameter | Type | Default | Description                                       |
|---|---|---|---------------------------------------------------|
| `Effect` | FPyromancerEffectConfig& | — | The config to modify (by reference).              |
| `StartTime` | float | `1.0` | Time (s) when the movement starts.                |
| `EndTime` | float | `-1` | Time (s) when it ends (`-1` = until effect ends). |
| `WaveSpeed` | float | `20` | Speed of the wave motion.                         |
| `WaveAmplitude` | float | `1.5` | Amplitude of the wave motion.                     |
| `TrailEjectionSpeed` | float | `50` | Speed at which trail particles are ejected.       |

---

### AddMovementSpirals

Adds a spiraling motion to the effect.

```cpp
static FPyromancerEffectConfig& AddMovementSpirals(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float SpiralSpeed = 8,
    float TrailEjectionSpeed = 150);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Effect` | FPyromancerEffectConfig& | — | The config to modify (by reference). |
| `StartTime` | float | `1.0` | Time (s) when the movement starts. |
| `EndTime` | float | `-1` | Time (s) when it ends (`-1` = until effect ends). |
| `SpiralSpeed` | float | `8` | Speed of the spiral. |
| `TrailEjectionSpeed` | float | `150` | Speed trail particles are ejected. |

---

### AddMovementBees

Adds erratic, randomized "swarm of bees"-like movement.

```cpp
static FPyromancerEffectConfig& AddMovementBees(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float ThrustScale = 2000,
    float TrailEjectionSpeed = 0,
    float RotationSpeed = 5,
    bool ThrustRandom = true);
```

| Parameter | Type | Default | Description                                       |
|---|---|---|---------------------------------------------------|
| `Effect` | FPyromancerEffectConfig& | — | The config to modify (by reference).              |
| `StartTime` | float | `1.0` | Time (s) when the movement starts.                |
| `EndTime` | float | `-1` | Time (s) when it ends (`-1` = until effect ends). |
| `ThrustScale` | float | `2000` | Scale of the per-particle thrust force.           |
| `TrailEjectionSpeed` | float | `0` | Speed at which trail particles are ejected.       |
| `RotationSpeed` | float | `5` | Speed of rotation.                                |
| `ThrustRandom` | bool | `true` | Randomize thrust direction.                       |

**Blueprint metadata:** `AdvancedDisplay = "RotationSpeed, ThrustRandom"`

---

### AddMovementWheels

Adds a wheel/spinning motion to the effect along with strong trail ejection.

```cpp
static FPyromancerEffectConfig& AddMovementWheels(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float ThrustScale = 4000,
    float TrailEjectionSpeed = 500,
    float RotationSpeed = 15);
```

| Parameter | Type | Default | Description                                       |
|---|---|---|---------------------------------------------------|
| `Effect` | FPyromancerEffectConfig& | — | The config to modify (by reference).              |
| `StartTime` | float | `1.0` | Time (s) when the movement starts.                |
| `EndTime` | float | `-1` | Time (s) when it ends (`-1` = until effect ends). |
| `ThrustScale` | float | `4000` | Scale of the thrust force.                        |
| `TrailEjectionSpeed` | float | `500` | Speed at which trail particles are ejected.       |
| `RotationSpeed` | float | `15` | Speed of the spinning motion.                     |

**Blueprint metadata:** `AdvancedDisplay = "RotationSpeed, ThrustRandom"` *(note: as declared, this references a `ThrustRandom` parameter that does not exist in this function's signature)*

---

## Trail Functions

Category: **Pyromancer | Trails**. These are **pure factory functions** that return a configured `FPyromancerParticleTrailConfig`, which can then be passed into any `Create*` function's `TrailConfig` parameter.

---

### MakeWillowTrail

Creates a "willow" trail (long-lived, soft sparks).

```cpp
static FPyromancerParticleTrailConfig MakeWillowTrail(
    int SpawnRate = 30,
    FLinearColor Color = FLinearColor(200, 200, 100, 1),
    float Lifetime = 1.0,
    float SpriteSize = 4,
    float Spread = 0.75,
    float LifetimeVariance = 0.1);
```

| Parameter | Type | Default | Description                                      |
|---|---|---|--------------------------------------------------|
| `SpawnRate` | int | `30` | Trail particles spawned per second per particle. |
| `Color` | FLinearColor | `(200, 200, 100, 1)` | Color of the trail particles.                    |
| `Lifetime` | float | `1.0` | Lifetime (s) of trail particles.                 |
| `SpriteSize` | float | `4` | Size of the trail sprites.                       |
| `Spread` | float | `0.75` | Spread of trail particle spawning.               |
| `LifetimeVariance` | float | `0.1` | Random variance applied to particle lifetime.    |

**Blueprint metadata:** `AdvancedDisplay = "LifetimeVariance"`

---

### MakeCrackleTrail

Creates a crackling trail with fast-spawning, sparky particles.

```cpp
static FPyromancerParticleTrailConfig MakeCrackleTrail(
    int SpawnRate = 100,
    FLinearColor Color = FLinearColor(200, 200, 100, 1),
    float Lifetime = 1.0,
    float SpriteSize = 12,
    float Spread = 7,
    float LifetimeVariance = 0.1);
```

| Parameter | Type | Default | Description                                   |
|---|---|---|-----------------------------------------------|
| `SpawnRate` | int | `100` | Trail particles spawned per second.           |
| `Color` | FLinearColor | `(200, 200, 100, 1)` | Color of the trail particles.                 |
| `Lifetime` | float | `1.0` | Lifetime (s) of trail particles.              |
| `SpriteSize` | float | `12` | Size of the trail sprites.                    |
| `Spread` | float | `7` | Spread of trail particle spawning.            |
| `LifetimeVariance` | float | `0.1` | Random variance applied to particle lifetime. |

**Blueprint metadata:** `AdvancedDisplay = "LifetimeVariance"`

---

### MakeSmokeTrail

Creates a soft smoke-style (ribbon) trail.

```cpp
static FPyromancerParticleTrailConfig MakeSmokeTrail(
    int SpawnRate = 20,
    FLinearColor Color = FLinearColor(1, 1, 1, 0.01),
    float Lifetime = 1.0,
    float SpriteSize = 8,
    float Spread = 7,
    float LifetimeVariance = 0.1);
```

| Parameter | Type | Default | Description                                               |
|---|---|---|-----------------------------------------------------------|
| `SpawnRate` | int | `20` | Trail particles spawned per second.                       |
| `Color` | FLinearColor | `(1, 1, 1, 0.01)` | Color of the smoke particles (barely visible by default). |
| `Lifetime` | float | `1.0` | Lifetime (s) of trail particles.                          |
| `SpriteSize` | float | `8` | Size of the trail sprites.                                |
| `Spread` | float | `7` | Spread of trail particle spawning.                        |
| `LifetimeVariance` | float | `0.1` | Random variance applied to particle lifetime.             |

**Blueprint metadata:** `AdvancedDisplay = "LifetimeVariance"`

---

## Conversion Functions

---

### Conv_PyromancerConfigToArray

A Blueprint **auto-cast** helper that wraps a single `FPyromancerEffectConfig` into an array of configs. Shown in Blueprint as a `->` compact node under category **Fireworks | Conversion**.

```cpp
UFUNCTION(BlueprintPure, meta = (DisplayName = "To Firework Provider", CompactNodeTitle = "->", BlueprintAutocast), Category = "Fireworks|Conversion")
static TArray<FPyromancerEffectConfig> Conv_PyromancerConfigToArray(const FPyromancerEffectConfig& InConfig);
```

| Parameter | Type | Description |
|---|---|---|
| `InConfig` | FPyromancerEffectConfig& | The config to convert. |

**Returns:** `TArray<FPyromancerEffectConfig>` — an array containing the single input config. Useful for feeding a single effect into functions (like `CreateShell` / `WrapEffectsWithShell`) that expect an array of effect configs.

---

## Usage Notes

### Typical Blueprint / C++ workflow

```cpp
// 1. Build a base effect with a willow trail
FPyromancerParticleTrailConfig Trail = UPyromancerFunctionLibrary::MakeWillowTrail();
FPyromancerEffectConfig Effect = UPyromancerFunctionLibrary::CreatePeony(
    60, 40.f, 1.5f, 1500.f, FLinearColor(350, 100, 100, 1), Trail);

// 2. Customize it (these modify Effect in place)
UPyromancerFunctionLibrary::AddSecondColor(Effect, FLinearColor(100, 100, 350, 1));
UPyromancerFunctionLibrary::AddCrackle(Effect);
UPyromancerFunctionLibrary::AddMovementSpirals(Effect);

// 3. Wrap multiple effects into a shell
TArray<FPyromancerEffectConfig> Effects;
Effects.Add(Effect);
FPyromancerEffectConfig Shell = UPyromancerFunctionLibrary::CreateShell(
    WorldContext, Effects, /*Orientation*/ ..., /*SoundType*/ ..., ...);
```

### Key conventions

- **`Create*` functions** return a new config **by value** — assign or chain from them.
- **`Add*` functions** take the config **by reference** (`UPARAM(ref)`) and mutate it in place, returning a reference for chaining.
- **`Make*Trail` functions** return a `FPyromancerParticleTrailConfig` by value, intended to be passed into a `Create*` function.
- **Shell-of-Shells functions** take a `WorldContextObject` (`DefaultToSelf` in Blueprint) and require an orientation type and sound type enum.
- Variance parameters (`*Variance`) add randomized ranges to make effects look more organic.
- HDR color values greater than 1.0 are intentional and drive emissive/bloom appearance.

---
