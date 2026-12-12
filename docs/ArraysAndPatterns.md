# Arrays and Patterns

In addition to launchers, Pyromancer adds the concept of **launcher arrays**, which can also be used to spawn many effects together.

## Launcher Arrays

A `PyromancerLauncherArray` is exactly what it sounds like—a collection of `PyromancerLauncher` actors, along with its own control actor. The array actor contains the array's name, the total number of launchers in the array, and anchor components for repositioning the launchers. Launcher actors are spawned and repositioned evenly along a line between the locations of the two anchors. To create an array, place the array actor, set a unique name and the number of launchers, then reposition the anchor components to the desired locations.

### Creating Launcher Arrays
1. **Place the array actor**: Start by placing a `PyromancerLauncherArray` actor in your scene.
2. **Set the array properties**:
   - **Array Name**: Enter a unique name for the array.
   - **Number of Launchers**: Define how many launcher actors the array should contain.
3. **Reposition the anchor components**: Adjust the anchor components to position the launchers as desired.

### Spawning Effects from an Array
Spawning effects from a launcher array is done through the `PyromancerGlobalCoordinator` world subsystem. You specify the array's name and the pattern to use. For example:
```cpp
	UFUNCTION(BlueprintCallable)
	void LaunchEffectsForArray(
		float CommonDelay, 
		FName ArrayName, 
		UPARAM(ref) TArray<FPyromancerEffectConfig>& EffectConfig, 
		FPyromancerLauncherArrayPattern ArrayPattern,
		FPyromancerLauncherPattern Pattern,
		EPyromancerInstantSoundType SoundType, 
		float SoundVolumeMultiplier, 
		float FlashIntensity, 
		float LightChance, 
		float LightBrightness
	);
```
| Field           | Type                            | Description                                                           |
|-----------------|---------------------------------|-----------------------------------------------------------------------|
| CommonDelay     | Float                           | A common delay Delay before the first effect instance (s)             |
| ArrayName       | String                          | Name of the launcher array to target                                  |
| EffectConfig    | Array of PyromancerEffectConfig | The effect configs to spawn at each launcher                          |
| ArrayPattern    | PyromancerLauncherArrayPattern  | Array pattern to use                                                  |
| Pattern         | PyromancerLauncherPattern       | Launcher pattern to use                                               |
| SoundType       | PyromancerInstantSoundType      | Sound to use when spawning the effect                                 |
| FlashIntensity  | Float                           | Intensity of the flash to use when spawning the effect (0 to disable) |
| LightChance     | Float                           | Chance of creating a light (if using per-effect lighting)             |
| LightBrightness | Float                           | Brightness scale of the light (both per-effect and bucketed)          |

## Array Patterns

To govern how and in what order effects are spawned from a launcher array, a `PyromancerLauncherArrayPattern` is used. It contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `Step` | Integer | **Array Traversal Step**. Determines which launchers are used. For example, a value of `1` uses every launcher, a value of `2` uses every other launcher, and so on. |
| `Interval` | Float | **Time Between Triggers**. The interval in seconds between each time a launcher is triggered. |
| `PyromancerLaunchOrder` | Enum | **Launcher Trigger Order**. Defines the order in which the launchers are triggered. Possible values: `START_TO_END`, `END_TO_START`, `MIDDLE_TO_ENDS`, `ENDS_TO_MIDDLE`, `FROM_BOTH_ENDS`. |
| `Return` | Boolean | **Reverse Order Trigger**. If set to `true`, the launchers will first be triggered in the specified order and then in reverse order. |
| `StartAngle` | Integer | **Offset Angle (Start Launcher)**. An offset angle in degrees applied to the first launcher in the array. If a launcher uses its own pattern, this offset will apply to all instances in that pattern. |
| `EndAngle` | Integer | **Offset Angle (End Launcher)**. An offset angle in degrees applied to the last launcher in the array. If a launcher uses its own pattern, this offset will apply to all instances in that pattern. All launchers in between will have an interpolated offset between `StartAngle` and `EndAngle`. |
| `NumSegments` | Integer | **Number of Segments**. Divides the array into segments. If set to `1`, the entire array is used as a single segment. If set to `2`, the array is virtually divided into halves, each of which processes the pattern independently. |
| `SegmentsSerial` | Boolean | **Segment Triggering Order**. If set to `true`, segments are triggered in sequence, with each segment waiting for the previous one to complete. If set to `false`, all segments are triggered simultaneously. |

Array patterns can be **combined** with individual **launcher patterns** to create complex, dynamic effects.

---

This reformatted version presents the information in a structured and easily readable manner. The fields are neatly organized in tables, and key information is emphasized through bolding and bullet points.