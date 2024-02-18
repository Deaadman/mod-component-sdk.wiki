This page provides detailed documentation of the ModComponent SDK's API, designed to help developers understand and utilize the capabilities of the SDK effectively. The SDK is divided into three main sections: Components, Behaviours, and Blueprints. Each section serves a specific purpose in the mod creation process, allowing for extensive customization and functionality in Unity.

## Components

Components form the foundation of items in the ModComponent SDK. Each component is tailored for a specific type of item.

### ModAmmoComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModBedComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModBodyHarvestComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModCharcoalComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModClothingComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModCollectibleComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModCookableComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModCookingPotComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModFirstAidComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModFoodComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModGenericComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModGenericEquippableComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModLiquidComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModPowderComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModPurificationComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModRandomItemComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModRandomWeightedItemComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModResearchComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModToolComponent
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

## Behaviours

Behaviours are scripts that can be attached to items to provide additional functionality. They can be combined with most other behaviours and attached to any item.

> [!IMPORTANT]
> None of these behaviours can be used without a [component](https://github.com/Deaadman/ModComponentSDK/wiki/API#components).

### ModAccelerantBehaviour

| Property          | Type  | Description |
| ----------------- | ----- | ----------- |
| _Destroyed On Use_  | `bool` | This property determines whether the accelerant item is consumed and removed from the player's inventory after a single use. Setting this to `true` means the item will no longer be available once used. |
| _Duration Offset_  | `float` | This float value adjusts the time it takes to start a fire when using the accelerant. The value is specified in in-game seconds and is not affected by the player's fire-starting skill level. A positive value indicates an increase in the time required (making the process slower), while a negative value decreases the time required (speeding up the process). |
| _Success Modifier_ | `float` | This property influences the likelihood of successfully starting a fire with the accelerant. The value represents a modification to the base chance of success in percentage points. Positive values enhance the success rate, making it easier to start a fire, whereas negative values decrease the success rate, adding a challenge to fire-starting activities. |

> [!CAUTION]
> This behaviour isn't compatible with [ModBurnableBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modburnablebehaviour), [ModFireStarterBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modfirestarterbehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModBurnableBehaviour

| Property          | Type  | Description |
| ----------------- | ----- | ----------- |
| _Burning_  | `int` | Specifies the amount of time, in minutes, that the item extends the burn duration of a fire once added. This allows modders to define how effective different burnable items are at sustaining a fire. |
| _Burning Before Allowed To Add_  | `float` | This property determines the minimum amount of time a fire must be burning before the item can be added to it. It is measured in minutes and allows for the creation of items that require a fire to be established before they can be used, adding a strategic layer to fire management. |
| _Success Modifier_ | `float` | Influences the probability of successfully starting a fire when this item is used as part of the process. The value is represented in percentage points, with positive values enhancing the chance of success and negative values reducing it. This allows modders to create items that are either more or less effective at igniting fires. |
| _Temperature Increase_  | `float` | Indicates the amount of temperature increase provided by the item when added to a fire. This property lets modders specify how much hotter a fire gets, impacting gameplay elements like how quickly objects thaw or how long players can stay warm near the fire. |
| _Duration Offset_ | `float` | Adjusts the duration required to start a fire, similar to the `DurationOffset` in `ModAccelerantBehaviour`. This value is not influenced by the player's skill level and can either make the fire-starting process quicker or slower, depending on whether the value is negative or positive, respectively. |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modaccelerantbehaviour), [ModFireStarterBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modfirestarterbehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModCarryingCapacityBehaviour

| Property               | Type    | Description                                                                                       |
|------------------------|---------|---------------------------------------------------------------------------------------------------|
| _Max Carry Capacity Buff_ | `float` | Increases the maximum carrying capacity of the player by a specified amount in kilograms. This property allows modders to create items that enhance the player's ability to carry more weight, improving their capacity for exploration and resource gathering. |

### ModEvolveBehaviour

| Property          | Type              | Description |
|-------------------|-------------------|-------------|
| _Target Item Name_ | `DataGearAsset`   | Specifies the name of the item this current item will transform into after the evolution process is complete. This allows modders to create dynamic items that change properties or functions over time or under specific conditions. |
| _Evolve Hours_     | `int`             | Defines the total number of in-game hours required for the item to evolve from its initial state to its target state. This property enables modders to set a specific duration for the evolution process, adding a layer of planning or anticipation for players. |
| _Indoors Only_     | `bool`            | Indicates whether the item's evolution is restricted to indoor environments. Setting this to `true` means the item will only progress towards its evolved state when placed or stored inside a building, adding a strategic element to storing and managing items in-game. |

### ModFireStarterBehaviour

| Property                | Type              | Description |
|-------------------------|-------------------|-------------|
| _Destroyed On Use_      | `bool`            | Determines if the item is consumed and destroyed after a single use. This property is useful for creating single-use fire starters. |
| _Number Of Uses_        | `float`           | Specifies how many times the fire starter can be used before it's depleted. This allows for reusable fire starters with a finite lifespan. |
| _On Use Sound Event_    | `DataSoundAsset`  | Defines the sound effect that plays when the item is used. This enhances the user experience by providing audio feedback during the fire-starting process. |
| _Requires Sun Light_    | `bool`            | Indicates whether the item can only be used when sunlight is present, adding a realistic constraint to certain types of fire starters, like magnifying glasses. |
| _Ruined After Use_      | `bool`            | If set to true, the item's condition drops to 0% after usage, regardless of whether the fire starting attempt was successful. This simulates wear and tear or a one-time use mechanism. |
| _Ignite Tinder_ | `float`        | The duration, in in-game seconds, it takes for the item to ignite tinder. This value impacts the speed and efficiency of starting fires. |
| _Ignite Torch_ | `float`         | The duration, in in-game seconds, required to ignite a torch with this item. Similar to tinder, it affects how quickly a torch can be lit. |
| _Success Modifier_       | `float`          | Adjusts the chance of successfully starting a fire, with positive values increasing and negative values decreasing success rates. This property allows modders to balance the effectiveness of different fire starters. |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modaccelerantbehaviour), [ModBurnableBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modburnablebehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModHarvestableBehaviour

| Property            | Type                | Description |
|---------------------|---------------------|-------------|
| _Audio_             | `DataSoundAsset`    | The audio clip that plays during the harvesting process. This enhances the immersion by providing auditory feedback to the player. |
| _Duration_           | `int`               | The time required to harvest the item, measured in in-game minutes. This defines how long the player must spend to complete the harvesting action. |
| _Yield Counts_      | `int[]`             | An array specifying the quantity of each item produced through harvesting. This allows modders to define the exact amount of resources players receive. |
| _Yield Names_       | `DataGearAsset[]`   | An array of the names of items that the player will receive upon harvesting. This directly ties the harvestable items to their in-game counterparts. |
| _Required Tool Names_ | `DataGearAsset[]` | An array listing the names of tools required for harvesting. If left empty, it implies that the item can be harvested by hand, offering flexibility in how harvesting mechanics are implemented. |

### ModMillableBehaviour

| Property                   | Type              | Description |
|----------------------------|-------------------|-------------|
| _Repair Duration_  | `int`             | Specifies the time required to repair the item, in minutes. This helps define the investment needed to maintain or fix the item. |
| _Repair Required Gear_     | `DataGearAsset[]` | Lists the specific items necessary for the repair process. This adds a layer of complexity and realism to the repair mechanics. |
| _Repair Required Gear Units_ | `int[]`         | Details the quantity of each required item for repair, allowing modders to set precise requirements for the repair task. |
| _Can Restore From Worn Out_ | `bool`           | Indicates whether the item can be repaired from a completely damaged (ruined) state, offering flexibility in item durability and maintenance. |
| _Recovery Duration_ | `int`             | The time required to fully restore the item from a worn-out state, in minutes. This parameter sets the duration for a complete restoration process. |
| _Restore Required Gear_    | `DataGearAsset[]` | Identifies the gear needed for restoring the item. This property is crucial for defining the resources required for item restoration. |
| _Restore Required Gear Units_ | `int[]`         | Specifies the amount of each gear item needed for restoration, providing clear guidelines for what players need to gather or prepare. |
| _Skill_                    | `SkillType`          | The skill associated with repairing or restoring this item, linking the action to player abilities and progression within the game. |

### ModRepairableBehaviour

| Property           | Type              | Description |
|--------------------|-------------------|-------------|
| _Audio_            | `DataSoundAsset`  | Defines the audio clip that plays during the repair process, enhancing the player's sensory experience and immersion. |
| _Duration_          | `int`             | The time required to repair the item, measured in in-game minutes. This sets the duration of effort needed to restore the item's condition. |
| _Condition_        | `int`             | The amount of condition that is restored to the item through the repair process. This quantifies the effectiveness of repairs. |
| _Required Tools_   | `DataGearAsset[]` | Lists the tools that are suitable for the repair process. At least one of these tools will be needed to carry out repairs, adding a layer of strategy and resource management to maintenance activities. |
| _Material Names_   | `DataGearAsset[]` | Specifies the materials that are required for repairing the item. This detail allows modders to tailor repair requirements to fit the game's resource economy and difficulty level. |
| _Material Counts_  | `int[]`           | The quantity of each required material for the repair, providing clear guidelines on the resources players need to accumulate for maintenance tasks. |

### ModScentBehaviour

| Property        | Type            | Description |
|-----------------|-----------------|-------------|
| _ScentCategory_ | `ScentCategory` | Specifies the type of scent emitted by the item, which influences how wildlife detects and reacts to the player. Different scent categories affect the detection radius and the strength of the smell, playing a crucial role in gameplay dynamics involving wildlife interaction. |

### ModSharpenableBehaviour

| Property         | Type              | Description |
|------------------|-------------------|-------------|
| _Audio_          | `DataSoundAsset`  | Specifies the sound effect to be played during the sharpening process. If left empty, the game will use a default sound, providing auditory feedback to the player. |
| _Minutes Minimum_     | `int`             | The amount of time it takes to sharpen the item with minimum skill, measured in in-game minutes. This value sets the baseline for the time investment required. |
| _Minutes Maximum_     | `int`             | The sharpening duration with maximum skill, also in in-game minutes. This represents the reduced time required as the player's skill improves. |
| _Condition Minimum_   | `float`           | The amount of condition that is restored to the item when sharpened by someone with minimum skill. It quantifies the effectiveness of sharpening at lower skill levels. |
| _Condition Maximum_   | `float`           | The maximum condition restoration achieved when sharpening with maximum skill, indicating increased efficiency and effectiveness at higher skill levels. |
| _Tools_          | `DataGearAsset[]` | Lists the tools that can be used to sharpen the item. If left empty, the item can be sharpened without any specific tools, offering flexibility in gameplay mechanics. |

### ModStackableBehaviour

| Property                          | Type              | Description |
|-----------------------------------|-------------------|-------------|
| _Single Unit Localization Key_              | `string`          | The localization key used for displaying the name of a single item within a stack. This is useful for items that require specific naming when only one unit is present. |
| _Multiple Unit Localization Key_            | `string`          | Similar to the `Single Unit TextId`, this is the localization key for multiple items in a stack, allowing for correct pluralization or different naming conventions. |
| _Stack Sprite_                     | `string`          | An optional sprite that represents the stack visually in the UI, enhancing the visual representation of stacked items. |
| _Full Stack_                    | `int`             | Defines the number of units that constitute a full stack, setting a standard for how items are grouped together in the inventory. |
| _Chance Full_                      | `float`           | The probability, in percentage, that a newly found or spawned item will have a full stack, adding an element of randomness to item distribution. |
| _Share Stack With Gear_              | `DataGearAsset[]` | Lists the items that can be stacked together with this item, facilitating inventory management by allowing similar items to be grouped. |
| _Instantiate Stack Item_            | `DataGearAsset`   | The item to be created when a stack is divided, ensuring that splitting stacks results in logical and consistent outcomes. |
| _Stack Condition Difference_ | `float`         | The maximum allowed difference in condition (wear and tear) between items within a stack, maintaining a semblance of uniformity in item quality. |

### ModTinderBehaviour

| Property          | Type    | Description |
|-------------------|---------|-------------|
| _Duration Offset_  | `float` | This property modifies the duration it takes to start a fire with this tinder. A positive value increases the time required (slows down the process), whereas a negative value decreases it (speeds up the process). This allows modders to customize how different types of tinder affect the fire-starting process, independent of the player's skill level. |
| _Success Modifier_ | `float` | Represents the impact this tinder has on the overall chance of successfully starting a fire, measured in percentage points. Positive values enhance the success rate, making it easier to start a fire, while negative values make the task more challenging. This provides a way to differentiate the effectiveness of various tinder materials in game mods. |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modaccelerantbehaviour), [ModBurnableBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modburnablebehaviour) or [ModFireStarterBehaviour](https://github.com/Deaadman/ModComponentSDK/wiki/API#modfirestarterbehaviour). Do **NOT** attach these on the same GameObject.

## Blueprints

Blueprints are scripts that can be attached to items to provide craftable recipes.

> [!IMPORTANT]
> None of these blueprints can be used without a [component](https://github.com/Deaadman/ModComponentSDK/wiki/API#components).

### ModBlueprint

| Property                  | Type                | Description |
|---------------------------|---------------------|-------------|
| _Name (Optional)_                    | `string`            | An optional identifier for the blueprint, mainly used for error logging purposes. |
| _Required Gear_            | `GearRequirement[]` | Lists the items and their quantities necessary for crafting the specified item. |
| _Kerosene Required_  | `float`             | The volume of kerosene (in liters) required for the crafting process. |
| _Gunpowder Required_     | `float`             | The weight of gunpowder (in kilograms) needed for crafting. |
| _Required Tool_            | `DataGearAsset`     | Identifies the essential tool for the crafting process. |
| _Optional Tools_           | `DataGearAsset[]`   | Specifies additional tools that can either speed up the crafting process or be used as alternatives to the primary tool. |
| _Required Crafting Location_ | `WorkbenchType`    | Defines the specific location type where the item must be crafted, such as a workbench or forge. |
| _Requires Lit Fire_         | `bool`              | Indicates whether a lit fire is necessary for crafting, applicable to certain locations like an ammo workbench. |
| _Requires Light_           | `bool`              | Determines if adequate lighting is required to undertake the crafting process. |
| _Crafted Result_           | `DataGearAsset`     | The item that results from the crafting process. |
| _Crafted Result Count_      | `int`               | The quantity of the crafted item produced. |
| _Duration Time_         | `int`               | The time taken to craft the item, measured in in-game minutes. |
| _Crafting Audio_           | `DataSoundAsset`    | The audio clip that plays during the crafting operation, enhancing the immersive experience. |
| _Applied Skill_            | `SkillType`         | The skill associated with the crafting of this item, which may also benefit from skill level. |
| _Improved Skill_           | `SkillType`         | The skill that receives improvement upon successful completion of the crafting process. |

**Required Gear Properties:**

| Property      | Type            | Description |
|---------------|-----------------|-------------|
| _Gear Item_    | `DataGearAsset` | The specific item required for the crafting process. |
| _Count_       | `int`           | The number of the specified item needed to complete the craft. |

### ModRecipe

> [!NOTE]
> This blueprint inherits _most_ parameters from [ModBlueprint](https://github.com/Deaadman/ModComponentSDK/wiki/API#modblueprint).

| Property              | Type                | Description |
|-----------------------|---------------------|-------------|
| _Recipe Name_          | `string`            | The unique identifier or title of the recipe, providing a clear name for users. |
| _Recipe Description_   | `string`            | Detailed information about the recipe, including what it makes and any relevant details about its use. |
| _Recipe Icon_          | `DataGearAsset`     | A visual icon representing the recipe, used for easy identification in the user interface. |
| _Required Skill Level_  | `int`               | The minimum skill level necessary to successfully use the recipe, ensuring recipes are skill-gated appropriately. |
| _Allowed Cooking Pots_  | `DataGearAsset[]`   | Specifies which cooking pots can be used with this recipe, adding an extra layer of requirements for crafting. |
| _Required Powder_      | `PowderRequirement[]` | Lists the powdered ingredients needed, including their types and quantities required for the recipe. |
| _Required Liquid_      | `LiquidRequirement[]` | Details the liquid ingredients necessary for the recipe, specifying the types and volumes needed. |

**Required Powder Properties:**

| Property              | Type              | Description |
|-----------------------|-------------------|-------------|
| _Powder Item_          | `DataPowderAsset` | Identifies the specific type of powder required for the recipe. |
| _Quantity In Kilograms_ | `int`             | The amount of the powder ingredient needed, measured in kilograms. |

**Required Liquid Properties:**

| Property            | Type              | Description |
|---------------------|-------------------|-------------|
| _Liquid Item_        | `DataLiquidAsset` | Specifies the type of liquid required for the recipe. |
| _Volume In Litres_    | `int`             | The volume of liquid needed for the recipe, in liters. |