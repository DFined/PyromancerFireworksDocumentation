# Launchers and Patterns

Pyromancer can spawn effects provided just a transform, but it is often easier to use a launcher.

## Launchers

A Launcher, at its core, is just a marker actor subclassed from `PyromancerLauncher`. Its main purpose is to provide a physical transform representation for spwaning effects.

## Launcher Patterns

Often, its convenient to spawn multiple instances of a single effect with various transforms. For example a fan pattern of flares as a ground effect.

This is done via a `PyromancerLauncherPattern`, a struct with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `NumShots` | Integer | The number of effects to create |
| `Interval` | Float | The time between each shot |
| `PyromancerLaunchOrder` | Enum | Defines how to arrange the sequence of effect instances. Values: `START_TO_END`, `END_TO_START`, `MIDDLE_TO_ENDS`, `ENDS_TO_MIDDLE`, `FROM_BOTH_ENDS` |
| `Return` | Bool | If true, the launcher will first spawn effects in the specified order, then reverse the order and spawn again |
| `StartAngle` | Integer | Angle in degrees for the first effect instance |
| `EndAngle` | Integer | Angle in degrees for the last effect instance. Any instance inbetween will be interpolated between the start and end angles |
| `AngleRandomization` | Float | Randomize the angle of each effect instance by this amount |
| `DelayRandomization` | Float | Randomize the delay of each effect instance by this amount |

## Spawning effects from a launcher
To spawn an effect from a launcher, call the following function on the launcher actor:
```cpp
	UFUNCTION(BlueprintCallable)
	void LaunchEffect(
		UPARAM(ref) TArray<FPyromancerEffectConfig>& Config, 
		EPyromancerInstantSoundType SoundType, 
		float SoundVolumeMultiplier, 
		float FlashIntensity,
		UPARAM(ref) FPyromancerLauncherPattern& LauncherPattern,
		float CommonDelay, 
		float CommonAngle, 
		float LightChance=1, 
		float LightBrightness=1
	);
```
| Field                   | Type                            | Description                                                                |
|-------------------------|---------------------------------|----------------------------------------------------------------------------|
| `Config`                | Array of PyromancerEffectConfig | The effect configs to spawn                                                |
| `SoundType`             | PyromancerInstantSoundType      | The sound to use when spawning effects                                     |
| `SoundVolumeMultiplier` | Float                           | Sound volume scale                                                         |
| `FlashIntensity`        | Float                           | The brightness of the flash to use when spawning effects (0 to disable)    |
| `LauncherPattern`       | PyromancerLauncherPattern       | The launcher pattern to use                                                |
| `CommonDelay`           | Float                           | Common delay before the first effect spawns                                |
| `LightChance`           | Float                           | Chance for each effect to spawn a light if using per-effect lighting       |
| `LightBrightness`       | Float                           | Brightness scale for both per-effect and bucketed lighting for this effect |
