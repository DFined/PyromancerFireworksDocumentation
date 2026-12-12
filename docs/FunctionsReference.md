PyromancerFunctionLibrary
Module: PYROMANCERFIREWORKS Header: PyromancerFunctionLibrary.h Base Class: UBlueprintFunctionLibrary Purpose: A Blueprint Function Library that provides static, pure functions for programmatically building, modifying, and combining FPyromancerEffectConfig structures used to generate fireworks effects.

All functions in this library are BlueprintCallable and BlueprintPure, meaning they can be used in both Blueprint visual scripting and C++, and do not modify their own state (side effects only occur through the ref-modified config structs passed in).

Table of Contents
Overview
Effect Creation Functions
CreateFlare
CreatePeony
CreateBurst
CreateCone
CreateRing
Color Functions
AddSecondColor
AddColorChange
AddColorFlash
AddColorWave
AddColorStrobe
Extra Effect Functions
AddCrackle
AddClustering
Shell of Shells Functions
AddSOSConfigs
CreateShell
WrapEffectsWithShell
WrapEffectWithShell
Movement Functions
AddMovementCustom
AddMovementFish
AddMovementSpirals
AddMovementBees
AddMovementWheels
Trail Functions
MakeWillowTrail
MakeCrackleTrail
MakeSmokeTrail
Conversion Functions
Conv_PyromancerConfigToArray
Usage Notes
Overview
UPyromancerFunctionLibrary follows a builder pattern for firework effects:

Create a base effect config with one of the Create* functions (flare, peony, burst, cone, ring).
Customize it with the Add* functions (colors, crackle, clustering, movement).
Attach trails using the Make*Trail functions and pass them into the creation/config functions.
Combine effects into shells (multi-burst fireworks) using the Shell-of-Shells functions.
The core data structure used everywhere is FPyromancerEffectConfig (from PyromancerModel/PyromancerEffectConfig.h), along with supporting types such as FPyromancerParticleTrailConfig, EPyromancerOrientationType, and EPyromancerInstantSoundType.

Note: Default FLinearColor values in this library often use HDR-style values well above 1.0 (e.g. FLinearColor(350, 100, 100, 1)), producing bright, emissive-looking star colors.

Effect Creation Functions
These functions build a new FPyromancerEffectConfig from scratch. They are pure functions returning by value (FPyromancerEffectConfig), so you chain them into other Add* functions or store them directly.

CreateFlare
Creates a single, long streaking "flare" star effect.

C++
static FPyromancerEffectConfig CreateFlare(
    float StarSize = 80,
    float Lifetime = 1.5,
    float Velocity = 2500,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 50);



Parameter	Type	Default	Description
StarSize	float	80	Size of each star sprite.
Lifetime	float	1.5	Base lifetime (seconds) of the stars.
Velocity	float	2500	Initial speed of the stars (uu/s).
Color	FLinearColor	(350, 100, 100, 1)	Color of the stars.
TrailConfig	FPyromancerParticleTrailConfig	default	Particle trail attached to each star.
StarSizeVariance	float	0	Random variance applied to star size.
LifetimeVariance	float	0.2	Random variance applied to lifetime.
VelocityVariance	float	50	Random variance applied to velocity.



Blueprint metadata: AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"

CreatePeony
Creates a classic spherical "peony" burst — many stars radiating outward in all directions.

C++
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



Parameter	Type	Default	Description
StarsCount	int	60	Number of stars in the burst.
StarSize	float	40	Size of each star sprite.
Lifetime	float	1.5	Base lifetime (seconds) of the stars.
Velocity	float	1500	Initial outward speed of the stars (uu/s).
Color	FLinearColor	(350, 100, 100, 1)	Color of the stars.
TrailConfig	FPyromancerParticleTrailConfig	default	Particle trail attached to each star.
StarSizeVariance	float	0	Random variance applied to star size.
LifetimeVariance	float	0.2	Random variance applied to lifetime.
VelocityVariance	float	50.0	Random variance applied to velocity.



Blueprint metadata: AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"

CreateBurst
Creates a fast, short-lived "burst" effect with a wide spread of velocities.

C++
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



Parameter	Type	Default	Description
StarsCount	int	30	Number of stars in the burst.
StarSize	float	40	Size of each star sprite.
Lifetime	float	1.0	Base lifetime (seconds) of the stars.
Color	FLinearColor	(350, 100, 100, 1)	Color of the stars.
Velocity	float	1500	Initial outward speed of the stars (uu/s).
VelocityVariance	float	700.0	Random variance applied to velocity (large by default for an explosive look).
TrailConfig	FPyromancerParticleTrailConfig	default	Particle trail attached to each star.
StarSizeVariance	float	0	Random variance applied to star size.
LifetimeVariance	float	0.2	Random variance applied to lifetime.



Blueprint metadata: AdvancedDisplay = "StarSizeVariance, LifetimeVariance"

CreateCone
Creates a cone-shaped effect where stars are emitted within a cone direction.

C++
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



Parameter	Type	Default	Description
StarsCount	int	25	Number of stars in the effect.
StarSize	float	40	Size of each star sprite.
Lifetime	float	1.5	Base lifetime (seconds) of the stars.
ConeAngleDegrees	float	20	Cone angle in degrees.
IsConeUniform	bool	true	Distribute stars uniformly within the cone.
IsConeBiDirectional	bool	false	Emit stars in both directions of the cone axis.
Color	FLinearColor	(350, 100, 100, 1)	Color of the stars.
Velocity	float	1500	Initial speed of the stars (uu/s).
TrailConfig	FPyromancerParticleTrailConfig	default	Particle trail attached to each star.
StarSizeVariance	float	0	Random variance applied to star size.
LifetimeVariance	float	0.2	Random variance applied to lifetime.
VelocityVariance	float	1000.0	Random variance applied to velocity.
ConeAngleVariance	float	0	Random variance applied to the cone angle.



Blueprint metadata: AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance, ConeAngleVariance"

CreateRing
Creates a flat ring-shaped burst of stars.

C++
static FPyromancerEffectConfig CreateRing(
    int StarsCount = 30,
    float StarSize = 40,
    float Lifetime = 1.5,
    FLinearColor Color = FLinearColor(350, 100, 100, 1),
    float Velocity = 1500,
    FPyromancerParticleTrailConfig TrailConfig = FPyromancerParticleTrailConfig(),
    float StarSizeVariance = 0,
    float LifetimeVariance = 0.2,
    float VelocityVariance = 50.0f);



Parameter	Type	Default	Description
StarsCount	int	30	Number of stars in the ring.
StarSize	float	40	Size of each star sprite.
Lifetime	float	1.5	Base lifetime (seconds) of the stars.
Color	FLinearColor	(350, 100, 100, 1)	Color of the stars.
Velocity	float	1500	Initial outward speed of the stars (uu/s).
TrailConfig	FPyromancerParticleTrailConfig	default	Particle trail attached to each star.
StarSizeVariance	float	0	Random variance applied to star size.
LifetimeVariance	float	0.2	Random variance applied to lifetime.
VelocityVariance	float	50.0	Random variance applied to velocity.



Blueprint metadata: AdvancedDisplay = "StarSizeVariance, LifetimeVariance, VelocityVariance"

Color Functions
Category: Pyromancer | Colors. All of these modify the passed config in place (UPARAM(ref)) and return a reference to it for chaining.

AddSecondColor
Adds a second color to the effect so stars can blend between two colors.

C++
static FPyromancerEffectConfig& AddSecondColor(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor SecondColor = FLinearColor(100, 100, 350, 1));



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
SecondColor	FLinearColor	(100, 100, 350, 1)	The secondary blend color.



AddColorChange
Blends the effect's color toward a target color over a time window.

C++
static FPyromancerEffectConfig& AddColorChange(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1.0);



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
TargetColor	FLinearColor	(500, 500, 500, 1)	Color to transition to.
StartTime	float	0	Time (s) when the transition begins.
EndTime	float	1.0	Time (s) when the transition completes.



AddColorFlash
Flashes the effect to a target color during a time window.

C++
static FPyromancerEffectConfig& AddColorFlash(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1.0);



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
TargetColor	FLinearColor	(500, 500, 500, 1)	Color the effect flashes to.
StartTime	float	0	Time (s) when the flash starts.
EndTime	float	1.0	Time (s) when the flash ends.



AddColorWave
Sends a wave of the target color through the effect over time.

C++
static FPyromancerEffectConfig& AddColorWave(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(500, 500, 500, 1),
    float StartTime = 0,
    float EndTime = 1,
    float WaveThickness = 0.35);



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
TargetColor	FLinearColor	(500, 500, 500, 1)	Color of the wave.
StartTime	float	0	Time (s) when the wave starts.
EndTime	float	1	Time (s) when the wave ends.
WaveThickness	float	0.35	Thickness of the wave band.



AddColorStrobe
Makes the effect strobe between its color and the target color.

C++
static FPyromancerEffectConfig& AddColorStrobe(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    FLinearColor TargetColor = FLinearColor(3000, 3000, 3000, 1),
    float StartTime = 0,
    float EndTime = 1.0,
    float StrobeSpeed = 1.0,
    bool Offset = false);



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
TargetColor	FLinearColor	(3000, 3000, 3000, 1)	Color strobed to (very bright by default).
StartTime	float	0	Time (s) when strobing starts.
EndTime	float	1.0	Time (s) when strobing ends.
StrobeSpeed	float	1.0	Speed of the strobe flashes.
Offset	bool	false	Offset the strobe phase.



Extra Effect Functions
AddCrackle
Adds a crackling sub-effect (tiny popping sparks + sound) to the config.

Category: Pyromancer

C++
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



Parameter	Type	Default	Description
Config	FPyromancerEffectConfig&	—	The config to modify (by reference).
Delay	float	1.0	Delay (s) before crackling begins.
Duration	float	0.5	Duration (s) of the crackle.
Radius	float	500	Radius (uu) of the crackle area.
Intensity	int	250	Number/intensity of crackle particles.
BurstScale	float	7	Scale of crackle bursts.
Color	FLinearColor	(200, 170, 100, 1)	Color of the crackle sparks.
Sound	EPyromancerExtendedSoundType	CRACKLE_MEDIUM	Sound played during the crackle.
SoundVolume	float	1.0	Volume multiplier for the sound.



AddClustering
Groups stars into clusters so the effect appears in grouped patches rather than uniformly.

Category: Pyromancer

C++
static FPyromancerEffectConfig& AddClustering(
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    int ClusterSize = 5,
    float ClusterSpread = 0.5);



Parameter	Type	Default	Description
EffectConfig	FPyromancerEffectConfig&	—	The config to modify (by reference).
ClusterSize	int	5	Number of stars per cluster.
ClusterSpread	float	0.5	Spread radius between clustered stars.



Shell of Shells Functions
Category: Pyromancer | Shell Of Shells. These functions combine multiple effect configs into a "shell of shells" — a shell whose payload is multiple timed sub-effects (like a real multi-break firework cake).

AddSOSConfigs
Appends a set of sub-effect configs to a shell with timing, orientation, and light/sound behavior.

C++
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



Parameter	Type	Description
WorldContextObject	UObject*	Context object (defaults to self in Blueprint).
Config	FPyromancerEffectConfig&	The shell config to append to (by reference).
Delay	float	Delay (s) before each sub-effect fires.
DelayVariance	float	Random variance added to the delay.
FromEnd	bool	If true, delays count backwards from the end of the shell.
Effects	TArray<FPyromancerEffectConfig>&	Array of sub-effects to add.
Orientation	EPyromancerOrientationType	How sub-effects are oriented.
CustomForwardVector	FVector	Custom forward direction for orientation.
SoundType	EPyromancerInstantSoundType	Sound played when the sub-effect fires.
SoundVolumeMultiplier	float	Volume multiplier for the sound.
FlashIntensity	float	Intensity of the light flash.
LightChance	float	Probability that a light is spawned.
LightBrightness	float	Brightness of spawned lights.



Blueprint metadata: DefaultToSelf = "WorldContextObject"

CreateShell
Creates a complete shell-of-shells config from an array of effect configs.

C++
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



Parameter	Type	Default	Description
WorldContextObject	UObject*	—	Context object (defaults to self).
EffectConfigs	TArray<FPyromancerEffectConfig>&	—	Array of sub-effect configs in the shell.
Orientation	EPyromancerOrientationType	—	How the sub-effects are oriented.
SoundType	EPyromancerInstantSoundType	—	Sound played on shell burst.
FlashIntensity	float	—	Intensity of the shell's light flash.
LightBrightness	float	—	Brightness of spawned lights.
Color	FLinearColor	—	Color of the shell's stars.
SpriteSize	float	—	Size of the shell's star sprites.
Velocity	float	—	Launch/travel velocity of the shell (uu/s).
Lifetime	float	—	Lifetime (s) of the shell.
TrailConfig	FPyromancerParticleTrailConfig	default	Trail attached to the shell.
VelocityVariance	float	0	Random variance applied to velocity.
LifetimeVariance	float	0	Random variance applied to lifetime.
CustomForwardVector	FVector	(0, 0, 1)	Custom forward direction (default: straight up).
LightChance	float	0	Chance (0–1) of spawning a light.
SoundVolumeMultiplier	float	1	Volume multiplier for the sound.



Blueprint metadata: AdvancedDisplay = "VelocityVariance, LifetimeVariance, CustomForwardVector, LightChance, SoundVolumeMultiplier", DefaultToSelf = "WorldContextObject"

WrapEffectsWithShell
Wraps an array of existing effect configs inside a given shell config.

C++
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



Parameter	Type	Default	Description
WorldContextObject	UObject*	—	Context object (defaults to self).
Shell	FPyromancerEffectConfig&	—	The shell config to wrap into (by reference).
EffectConfigs	TArray<FPyromancerEffectConfig>&	—	Array of effects to wrap.
Orientation	EPyromancerOrientationType	—	Orientation of the wrapped effects.
SoundType	EPyromancerInstantSoundType	—	Sound type on burst.
FlashIntensity	float	—	Intensity of the flash.
LightBrightness	float	—	Brightness of lights.
CustomForwardVector	FVector	(0, 0, 1)	Custom forward direction.
LightChance	float	0	Chance of spawning a light.
SoundVolumeMultiplier	float	1	Sound volume multiplier.



Blueprint metadata: AdvancedDisplay = "CustomForwardVector, LightChance, SoundVolumeMultiplier", DefaultToSelf = "WorldContextObject"

WrapEffectWithShell
Wraps a single effect config inside a given shell config.

C++
static FPyromancerEffectConfig& WrapEffectWithShell(
    UObject* WorldContextObject,
    UPARAM(ref) FPyromancerEffectConfig& Shell,
    UPARAM(ref) FPyromancerEffectConfig& EffectConfig,
    EPyromancerOrientationType Orientation,
    EPyromancerInstantSoundType SoundType,
    float FlashIntensity,
    float LightBrightness,
    FVector CustomForwardVector = FVector(0, 0, 1),
    float LightChance = 0,
    float SoundVolumeMultiplier = 1);



Parameter	Type	Default	Description
WorldContextObject	UObject*	—	Context object (defaults to self).
Shell	FPyromancerEffectConfig&	—	The shell config to wrap into (by reference).
EffectConfig	FPyromancerEffectConfig&	—	The single effect to wrap.
Orientation	EPyromancerOrientationType	—	Orientation of the wrapped effect.
SoundType	EPyromancerInstantSoundType	—	Sound type on burst.
FlashIntensity	float	—	Intensity of the flash.
LightBrightness	float	—	Brightness of lights.
CustomForwardVector	FVector	(0, 0, 1)	Custom forward direction.
LightChance	float	0	Chance of spawning a light.
SoundVolumeMultiplier	float	1	Sound volume multiplier.



Blueprint metadata: AdvancedDisplay = "CustomForwardVector, LightChance, SoundVolumeMultiplier", DefaultToSelf = "WorldContextObject"

Movement Functions
Category: Pyromancer | Movement. These add movement behaviors (wobble, spirals, rotation, thrust) to an existing effect. All accept a StartTime/EndTime window; a negative EndTime (default -1) means the movement runs until the effect ends.

AddMovementCustom
Adds a fully configurable custom movement behavior.

C++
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



Parameter	Type	Default	Description
Effect	FPyromancerEffectConfig&	—	The config to modify (by reference).
StartTime	float	1.0	Time (s) when the movement starts.
EndTime	float	-1	Time (s) when it ends (-1 = until effect ends).
WobbleSpeed	float	0	Speed of the wobble oscillation.
WobbleAmplitude	float	0	Amplitude of the wobble.
RotationSpeed	float	0	Speed of rotation.
RotationPerpendicular	bool	false	Rotate perpendicular to travel direction.
TrailEjectionPerpendicular	bool	false	Eject trail particles perpendicular to travel.
TrailEjectionSpeed	float	150	Speed trail particles are ejected.
ThrustScale	float	1000	Scale of applied thrust force.
ThrustRandom	bool	false	Apply random thrust variation.



AddMovementFish
Adds an undulating "fish swimming" motion to the effect.

C++
static FPyromancerEffectConfig& AddMovementFish(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float WaveSpeed = 20,
    float WaveAmplitude = 1.5,
    float TrailEjectionSpeed = 50);



Parameter	Type	Default	Description
Effect	FPyromancerEffectConfig&	—	The config to modify (by reference).
StartTime	float	1.0	Time (s) when the movement starts.
EndTime	float	-1	Time (s) when it ends (-1 = until effect ends).
WaveSpeed	float	20	Speed of the wave motion.
WaveAmplitude	float	1.5	Amplitude of the wave motion.
TrailEjectionSpeed	float	50	Speed trail particles are ejected.



AddMovementSpirals
Adds a spiraling motion to the effect.

C++
static FPyromancerEffectConfig& AddMovementSpirals(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float SpiralSpeed = 8,
    float TrailEjectionSpeed = 150);



Parameter	Type	Default	Description
Effect	FPyromancerEffectConfig&	—	The config to modify (by reference).
StartTime	float	1.0	Time (s) when the movement starts.
EndTime	float	-1	Time (s) when it ends (-1 = until effect ends).
SpiralSpeed	float	8	Speed of the spiral.
TrailEjectionSpeed	float	150	Speed trail particles are ejected.



AddMovementBees
Adds erratic, buzzing "bee-like" movement.

C++
static FPyromancerEffectConfig& AddMovementBees(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float ThrustScale = 2000,
    float TrailEjectionSpeed = 0,
    float RotationSpeed = 5,
    bool ThrustRandom = true);



Parameter	Type	Default	Description
Effect	FPyromancerEffectConfig&	—	The config to modify (by reference).
StartTime	float	1.0	Time (s) when the movement starts.
EndTime	float	-1	Time (s) when it ends (-1 = until effect ends).
ThrustScale	float	2000	Scale of the erratic thrust force.
TrailEjectionSpeed	float	0	Speed trail particles are ejected.
RotationSpeed	float	5	Speed of rotation.
ThrustRandom	bool	true	Randomize thrust direction.



Blueprint metadata: AdvancedDisplay = "RotationSpeed, ThrustRandom"

AddMovementWheels
Adds a wheel/spinning motion to the effect.

C++
static FPyromancerEffectConfig& AddMovementWheels(
    UPARAM(ref) FPyromancerEffectConfig& Effect,
    float StartTime = 1.0,
    float EndTime = -1,
    float ThrustScale = 4000,
    float TrailEjectionSpeed = 500,
    float RotationSpeed = 15);



Parameter	Type	Default	Description
Effect	FPyromancerEffectConfig&	—	The config to modify (by reference).
StartTime	float	1.0	Time (s) when the movement starts.
EndTime	float	-1	Time (s) when it ends (-1 = until effect ends).
ThrustScale	float	4000	Scale of the thrust force.
TrailEjectionSpeed	float	500	Speed trail particles are ejected.
RotationSpeed	float	15	Speed of the spinning motion.



Blueprint metadata: AdvancedDisplay = "RotationSpeed, ThrustRandom" (note: as declared, this references a ThrustRandom parameter that does not exist in this function's signature)

Trail Functions
Category: Pyromancer | Trails. These are pure factory functions that return a configured FPyromancerParticleTrailConfig, which can then be passed into any Create* function's TrailConfig parameter.

MakeWillowTrail
Creates a drooping "willow" style trail (long-lived, soft, downward sparks).

C++
static FPyromancerParticleTrailConfig MakeWillowTrail(
    int SpawnRate = 30,
    FLinearColor Color = FLinearColor(200, 200, 100, 1),
    float Lifetime = 1.0,
    float SpriteSize = 4,
    float Spread = 0.75,
    float LifetimeVariance = 0.1);



Parameter	Type	Default	Description
SpawnRate	int	30	Trail particles spawned per second.
Color	FLinearColor	(200, 200, 100, 1)	Color of the trail particles.
Lifetime	float	1.0	Lifetime (s) of trail particles.
SpriteSize	float	4	Size of the trail sprites.
Spread	float	0.75	Spread of trail particle ejection.
LifetimeVariance	float	0.1	Random variance applied to particle lifetime.



Blueprint metadata: AdvancedDisplay = "LifetimeVariance"

MakeCrackleTrail
Creates a crackling trail with fast-spawning, sparky particles.

C++
static FPyromancerParticleTrailConfig MakeCrackleTrail(
    int SpawnRate = 100,
    FLinearColor Color = FLinearColor(200, 200, 100, 1),
    float Lifetime = 1.0,
    float SpriteSize = 12,
    float Spread = 7,
    float LifetimeVariance = 0.1);



Parameter	Type	Default	Description
SpawnRate	int	100	Trail particles spawned per second.
Color	FLinearColor	(200, 200, 100, 1)	Color of the trail particles.
Lifetime	float	1.0	Lifetime (s) of trail particles.
SpriteSize	float	12	Size of the trail sprites.
Spread	float	7	Spread of trail particle ejection.
LifetimeVariance	float	0.1	Random variance applied to particle lifetime.



Blueprint metadata: AdvancedDisplay = "LifetimeVariance"

MakeSmokeTrail
Creates a soft smoke-style trail.

C++
static FPyromancerParticleTrailConfig MakeSmokeTrail(
    int SpawnRate = 20,
    FLinearColor Color = FLinearColor(1, 1, 1, 0.01),
    float Lifetime = 1.0,
    float SpriteSize = 8,
    float Spread = 7,
    float LifetimeVariance = 0.1);



Parameter	Type	Default	Description
SpawnRate	int	20	Trail particles spawned per second.
Color	FLinearColor	(1, 1, 1, 0.01)	Color of the smoke particles (nearly transparent white).
Lifetime	float	1.0	Lifetime (s) of trail particles.
SpriteSize	float	8	Size of the trail sprites.
Spread	float	7	Spread of trail particle ejection.
LifetimeVariance	float	0.1	Random variance applied to particle lifetime.



Blueprint metadata: AdvancedDisplay = "LifetimeVariance"

Conversion Functions
Conv_PyromancerConfigToArray
A Blueprint auto-cast helper that wraps a single FPyromancerEffectConfig into an array of configs. Shown in Blueprint as a -> compact node under category Fireworks | Conversion.

C++
UFUNCTION(BlueprintPure, meta = (DisplayName = "To Firework Provider", CompactNodeTitle = "->", BlueprintAutocast), Category = "Fireworks|Conversion")
static TArray<FPyromancerEffectConfig> Conv_PyromancerConfigToArray(const FPyromancerEffectConfig& InConfig);



Parameter	Type	Description
InConfig	FPyromancerEffectConfig&	The config to convert.



Returns: TArray<FPyromancerEffectConfig> — an array containing the single input config. Useful for feeding a single effect into functions (like CreateShell / WrapEffectsWithShell) that expect an array of effect configs.

Usage Notes
Typical Blueprint / C++ workflow
C++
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



Key conventions
Create* functions return a new config by value — assign or chain from them.
Add* functions take the config by reference (UPARAM(ref)) and mutate it in place, returning a reference for chaining.
Make*Trail functions return a FPyromancerParticleTrailConfig by value, intended to be passed into a Create* function.
Shell-of-Shells functions take a WorldContextObject (DefaultToSelf in Blueprint) and require an orientation type and sound type enum.
Variance parameters (*Variance) add randomized ranges to make effects look more organic.
HDR color values greater than 1.0 are intentional and drive emissive/bloom appearance.