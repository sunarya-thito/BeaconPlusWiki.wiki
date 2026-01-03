# Beacon Effects Configuration Manual

This document details the functional operation and configuration parameters for all effect types available in BeaconPlus. It serves as a reference for defining effect behavior within the `effects/` configuration files.

---

# 1. Potion Effect Configuration
**Type Identifier**: `POTION_EFFECT`

This effect type applies standard Minecraft status effects to entities within the beacon's radius. It interfaces directly with the vanilla potion system.

### Functional Description
The effect module scans for eligible entities on every update tick. If an entity is within range and meets all conditions, the specified potion effect is applied. If the entity is already under the influence of the same potion type with a higher amplifier, the beacon's application is ignored to preserve the stronger effect.

### Configuration Parameters

#### **Effect**
Defines the specific potion type to be applied. This value must correspond to a valid internal Minecraft potion name.
*   **Format**: String
*   **Validity**: The system accepts standard names such as `SPEED`, `FAST_DIGGING`, `INCREASE_DAMAGE`, `HEAL`, `JUMP`, `REGENERATION`, `FIRE_RESISTANCE`, `WATER_BREATHING`, `INVISIBILITY`, `NIGHT_VISION`, `WEAKNESS`, `POISON`, `WITHER`, `SLOW`, `SLOW_FALLING`, `LEVITATION`, `LUCK`, `DOLPHINS_GRACE`, `CONDUIT_POWER`.

#### **Amplifier**
Defines the intensity level of the potion effect.
*   **Format**: Integer
*   **Scaling**: The value `0` corresponds to Level I. The value `1` corresponds to Level II.
*   **Impact**: Higher values increase specific attributes (e.g., movement speed, damage dealt) according to vanilla Minecraft mechanics.

#### **Duration**
Defines the length of time the effect remains active on the entity after each application cycle.
*   **Format**: Time String (e.g., "15s", "200t")
*   **Function**: A duration longer than the update interval ensures continuity. If the duration is shorter than the interval, the effect will expire before being re-applied, resulting in intermittent pulsing.

#### **Ambient**
Toggles the rendering style of the potion particles.
*   **Format**: Boolean (`true` / `false`)
*   **True**: Particles are rendered as translucent/ambient, similar to vanilla beacon effects.
*   **False**: Particles are rendered as opaque, similar to drinking a potion bottle.

#### **Particles**
Controls the visibility of the particle packets entirely.
*   **Format**: Boolean (`true` / `false`)
*   **True**: The client receives particle packets and renders swirls around the entity.
*   **False**: No particle packets are sent. The effect is invisible to the visual client, though the icon remains.

#### **Icon**
Controls the visibility of the effect icon in the player's HUD.
*   **Format**: Boolean (`true` / `false`)
*   **True**: The square buff icon is displayed in the top-right corner.
*   **False**: The icon is suppressed.

#### **Remove On Leave**
Determines the behavior when an entity exits the beacon's effective radius.
*   **Format**: Boolean (`true` / `false`)
*   **True**: The effect is programmatically removed from the entity immediately upon exit.
*   **False**: The effect remains on the entity and persists until its remaining `Duration` expires naturally.

### Configuration Examples

**Example A: Standard Haste**
Configures a specialized mining buffs.
```yaml
- Type: POTION_EFFECT
  Effect: FAST_DIGGING
  Amplifier: 1
  Duration: "15s"
  Ambient: true
  Particles: false
  Icon: true
  Remove On Leave: true
```

**Example B: Hidden Resistance**
Configures a defensive buff with no visual indicators.
```yaml
- Type: POTION_EFFECT
  Effect: DAMAGE_RESISTANCE
  Amplifier: 0
  Duration: "10s"
  Ambient: true
  Particles: false
  Icon: false
  Remove On Leave: false
```

**Example C: Environmental Hazard**
Configures a localized Wither effect.
```yaml
- Type: POTION_EFFECT
  Effect: WITHER
  Amplifier: 1
  Duration: "5s"
  Ambient: false
  Particles: true
  Icon: true
  Remove On Leave: false
```

---

# 2. Immortality Field Configuration
**Type Identifier**: `IMMORTALITY_FIELD`

This effect type intercepts damage events that would result in the death of an entity. It cancels the damage event and modifies the entity's health value.

### Functional Description
The system listens for damage events of all types (Physical, Magic, Environmental, Void). If the calculated final damage exceeds the entity's current health, the intervention logic triggers. The event is cancelled, and the entity's health is forced to the configured minimum value.

### Configuration Parameters

#### **Min Health**
Defines the exact health value set on the entity after a fatal damage event is intercepted.
*   **Format**: Double (Floating Point Number)
*   **Scale**: `20.0` represents full health (10 hearts). `1.0` represents half a heart.
*   **Function**: This is an absolute set operation, not a heal or add operation.

#### **Survival Chance**
Defines the probability that the intervention logic will execute.
*   **Format**: Double (0.0 to 100.0)
*   **Function**: Each fatal event rolls a pseudo-random number. If the roll is within the percentage based on `Survival Chance`, the entity is saved. If outside, the entity dies normally.

### Configuration Examples

**Example A: Guaranteed Safety**
Configures a zone where death is mathematically impossible.
```yaml
- Type: IMMORTALITY_FIELD
  Min Health: 20.0
  Survival Chance: 100.0
```

**Example B: Partial Protection**
Configures a zone where intervention occurs 50% of the time.
```yaml
- Type: IMMORTALITY_FIELD
  Min Health: 1.0
  Survival Chance: 50.0
```

---

# 3. Potion Duration Boost Configuration
**Type Identifier**: `POTION_DURATION_BOOST`

This effect type modifies existing active potion effects on an entity. It does not apply new effects but extends the duration of specific matching effects found on the entity.

### Functional Description
On every update tick, the system iterates through the entity's active potion effects. If an effect matches the configured type, its current duration is incremented by the configured tick amount.

### Configuration Parameters

#### **Potion Effect Type**
Defines the target effect to modify.
*   **Format**: String
*   **Validity**: Must match a valid Minecraft potion name (e.g., `NIGHT_VISION`).

#### **Duration Boost Tick**
Defines the integer amount of ticks added to the effect's duration.
*   **Format**: Integer
*   **Scale**: 20 ticks equals 1 second.
*   **Function**: Values higher than the beacon's update interval result in a net increase in duration. Values lower than the interval result in a slower-than-normal decay.

### Configuration Examples

**Example A: Night Vision Extender**
Configures an infinite extension for Night Vision.
```yaml
- Type: POTION_DURATION_BOOST
  Potion Effect Type: NIGHT_VISION
  Duration Boost Tick: 40
```

**Example B: Resistance Stabilizer**
Configures a maintenance mode for Resistance potions.
```yaml
- Type: POTION_DURATION_BOOST
  Potion Effect Type: DAMAGE_RESISTANCE
  Duration Boost Tick: 20
```

---

# 4. Flight Configuration
**Type Identifier**: `FLY`

This effect type toggles the `allowFlight` state for players, enabling double-tap flight mechanics similar to Creative Mode.

### Functional Description
Upon entering the radius, the player's flight capability is enabled. When the player exits the radius, the system checks if the flight capability was granted by this beacon. If confirmed, the flight capability is disabled, and the player is subjected to normal gravity.

### Configuration Parameters

#### **Height**
Defines a vertical boundary relative to the beacon core's Y-coordinate.
*   **Format**: Integer
*   **Function**: Players above this relative Y offset are considered "Outside" the zone.
*   **Value -1**: Disables the height check; flight is allowed at any altitude within the horizontal radius.
*   **Value > 0**: Enforces a ceiling. For example, `50` allows flight up to 50 blocks above the beacon.

### Configuration Examples

**Example A: Unrestricted Flight**
Configures flight with no vertical limit.
```yaml
- Type: FLY
  Height: -1
```

**Example B: Constrained Flight**
Configures flight limited to 20 blocks above the beacon.
```yaml
- Type: FLY
  Height: 20
```

---

# 5. Magnet Configuration
**Type Identifier**: `MAGNET`

This effect type applies a velocity vector to entities and items, directing them towards or away from the beacon's center coordinates.

### Functional Description
The system calculates a normalized vector from the entity to the beacon. This vector is multiplied by the configured `Magnitude` and applied to the entity's velocity component.

### Configuration Parameters

#### **Magnitude**
Defines the scalar strength of the velocity vector.
*   **Format**: Double
*   **Positive Values**: The vector points towards the beacon (Attraction).
*   **Negative Values**: The vector points away from the beacon (Repulsion).
*   **Zero**: No force is applied.

### Configuration Examples

**Example A: Item Collection**
Configures a gentle attraction force.
```yaml
- Type: MAGNET
  Magnitude: 0.2
```

**Example B: Area Denial**
Configures a strong repulsion force.
```yaml
- Type: MAGNET
  Magnitude: -0.5
```

---

# 6. Spawner Boost Configuration
**Type Identifier**: `SPAWNER_BOOST`

This effect type interacts with `CreatureSpawner` tile entities. It modifies the internal spawn delay counters to accelerate mob generation.

### Functional Description
The system iterates through loaded tile entities within the radius. Upon identifying a Spawner, it reduces its `SpawnDelay`, `MinSpawnDelay`, and `MaxSpawnDelay` values by a calculated percentage.

### Configuration Parameters

#### **Speed Up Percentage**
Defines the percentage of time removed from the vanilla spawn delay.
*   **Format**: Double (0.0 to 100.0)
*   **Calculation**: `NewDelay = OriginalDelay * (1.0 - (Percentage / 100.0))`
*   **Value 50**: Results in spawners operating at 200% speed (half the delay).
*   **Value 100**: Results in near-instantaneous spawning logic (0 delay).

### Configuration Examples

**Example A: Moderate Boost**
Configures a 25% reduction in spawn timers.
```yaml
- Type: SPAWNER_BOOST
  Speed Up Percentage: 25.0
```

**Example B: High Intensity**
Configures a 50% reduction in spawn timers.
```yaml
- Type: SPAWNER_BOOST
  Speed Up Percentage: 50.0
```

---

# 7. Crops Boost Configuration
**Type Identifier**: `CROPS_BOOST`

This effect type interacts with blocks implementing the `Ageable` interface (crops, saplings). It programmatically increments the age property of the block.

### Functional Description
The system scans blocks within the radius. Valid targets receive an age increment. The system effectively simulates the application of Bone Meal.

### Configuration Parameters

#### **Speed Up Stage**
Defines the integer amount added to the crop's `Age` property per application.
*   **Format**: Integer
*   **Value 1**: Advancing age by 1 stage.
*   **Value 3**: Advancing age by 3 stages (rapid growth).

#### **Crops Whitelist**
Defines a specific list of Material types to target.
*   **Format**: String List
*   **Empty List**: Targeting defaults to all `Ageable` blocks found.
*   **Populated List**: Targeting is restricted strictly to the defined materials.

#### **Prevent Instant Growth**
Toggles safety logic for instant-break crops (Kelp, Sugar Cane, Bamboo, Cactus).
*   **Format**: Boolean (`true` / `false`)
*   **True**: The system verifies the crop is not at maximum age before applying growth.
*   **False**: The system forces growth, which triggers the block to break itself if it exceeds height limits or age properties.

### Configuration Examples

**Example A: Wheat Specialist**
Configures growth logic strictly for Wheat.
```yaml
- Type: CROPS_BOOST
  Speed Up Stage: 1
  Prevent Instant Growth: true
  Crops Whitelist:
    - WHEAT
```

**Example B: General Agriculture**
Configures rapid growth for standard food crops.
```yaml
- Type: CROPS_BOOST
  Speed Up Stage: 2
  Prevent Instant Growth: true
  Crops Whitelist:
    - CARROTS
    - POTATOES
    - BEETROOTS
```

---

# 8. Keep Chunk Loaded Configuration
**Type Identifier**: `KEEP_CHUNK_LOADED`

This effect type applies a persistence ticket to chunks, preventing the server from unloading them when no players are present.

### Functional Description
The system registers a plugin ticket for the specified chunks. This forces the server's chunk provider to keep the chunk in memory and process entities/tile entities within it.

### Configuration Parameters

#### **Single Chunk**
Scope selector for the loading logic.
*   **Format**: Boolean (`true` / `false`)
*   **True**: Logic is applied only to the single chunk containing the beacon block.
*   **False**: Logic is applied to all chunks intersected by the beacon's radius.

#### **Load Chunk**
Behavior selector for unloaded chunks.
*   **Format**: Boolean (`true` / `false`)
*   **True**: If a chunk in range is currently unloaded, the system forces it to load immediately.
*   **False**: The system only maintains tickets for chunks that are already loaded. It will not wake up unloaded chunks.

### Configuration Examples

**Example A: Local Persistence**
Configures persistence for the beacon's chunk only.
```yaml
- Type: KEEP_CHUNK_LOADED
  Single Chunk: true
  Load Chunk: false
```

**Example B: Area Persistence**
Configures persistence for the entire radius.
```yaml
- Type: KEEP_CHUNK_LOADED
  Single Chunk: false
  Load Chunk: true
```

---

# 9. Apply Mending Configuration
**Type Identifier**: `APPLY_MENDING`

This effect type repairs item durability for items in the inventory that possess the Mending enchantment.

### Functional Description
The system iterates over the player's inventory slots (Main Hand, Offhand, Armor, Storage). It checks each item for the presence of `Enchantment.MENDING`. If found and the item is damaged, durability is restored.

### Configuration Parameters

#### **Mending Repair Amount**
Defines the quantity of durability points restored per update cycle.
*   **Format**: Integer
*   **Value**: Absolute number of durability points.

### Configuration Examples

**Example A: Standard Repair**
Configures a repair rate of 5 points.
```yaml
- Type: APPLY_MENDING
  Mending Repair Amount: 5
```

**Example B: Fast Repair**
Configures a repair rate of 20 points.
```yaml
- Type: APPLY_MENDING
  Mending Repair Amount: 20
```

---

# 10. Command Executor Configuration
**Type Identifier**: `COMMAND_EXECUTOR`

This effect type executes a server command string.

### Functional Description
The system parses the command string, replaces placeholders, and dispatches the command to the server's command map.

### Configuration Parameters

#### **Command**
Defines the command syntax.
*   **Format**: String
*   **Placeholders**:
    *   `{player}`: The target player's name.
    *   `{uuid}`: The target player's UUID.

#### **Console**
Defines the executor identity.
*   **Format**: Boolean (`true` / `false`)
*   **True**: The command is executed by the Server Console (Operator privileges).
*   **False**: The command is executed by the Player (Subject to permissions).

### Configuration Examples

**Example A: Economy Integration**
Configures a monetary reward.
```yaml
- Type: COMMAND_EXECUTOR
  Command: "eco give {player} 5"
  Console: true
```

**Example B: Messaging**
Configures a title message.
```yaml
- Type: COMMAND_EXECUTOR
  Command: "title {player} title {\"text\":\"Welcome\"}"
  Console: true
```

---

# 11. Glow Configuration
**Type Identifier**: `GLOW`

This effect type applies the glowing status outline to the entity.

### Functional Description
The system renders a localized glowing outline around the target.

### Configuration Parameters

#### **Method**
Defines the technical implementation for rendering the glow.
*   **AUTO**: Selects the optimal method for the server version.
*   **BLOCK_DISPLAY**: Uses 1.19.4+ BlockDisplay entities.
*   **SHULKER**: Uses legacy invisible Shulker entities.
*   **SCOREBOARD**: Uses vanilla Scoreboard Teams.

### Configuration Examples

**Example A: Standard Glow**
Configures a standard white outline.
```yaml
- Type: GLOW
  Method: AUTO
```

**Example B: Sharp Glow**
Configures a high-fidelity outline using Block Displays.
```yaml
- Type: GLOW
  Method: BLOCK_DISPLAY
```
