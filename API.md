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

### ModAccelerantBehaviour

| Property          | Type  | Description |
| ----------------- | ----- | ----------- |
| _Destroyed On Use_  | `bool` | This property determines whether the accelerant item is consumed and removed from the player's inventory after a single use. Setting this to `true` means the item will no longer be available once used. |
| _Duration Offset_  | `float` | This float value adjusts the time it takes to start a fire when using the accelerant. The value is specified in in-game seconds and is not affected by the player's fire-starting skill level. A positive value indicates an increase in the time required (making the process slower), while a negative value decreases the time required (speeding up the process). |
| _Success Modifier_ | `float` | This property influences the likelihood of successfully starting a fire with the accelerant. The value represents a modification to the base chance of success in percentage points. Positive values enhance the success rate, making it easier to start a fire, whereas negative values decrease the success rate, adding a challenge to fire-starting activities. |

### ModBurnableBehaviour

| Property          | Type  | Description |
| ----------------- | ----- | ----------- |
| _Burning_  | `int` | Specifies the amount of time, in minutes, that the item extends the burn duration of a fire once added. This allows modders to define how effective different burnable items are at sustaining a fire. |
| _Burning Before Allowed To Add_  | `float` | This property determines the minimum amount of time a fire must be burning before the item can be added to it. It is measured in minutes and allows for the creation of items that require a fire to be established before they can be used, adding a strategic layer to fire management. |
| _Success Modifier_ | `float` | Influences the probability of successfully starting a fire when this item is used as part of the process. The value is represented in percentage points, with positive values enhancing the chance of success and negative values reducing it. This allows modders to create items that are either more or less effective at igniting fires. |
| _Temperature Increase_  | `float` | Indicates the amount of temperature increase provided by the item when added to a fire. This property lets modders specify how much hotter a fire gets, impacting gameplay elements like how quickly objects thaw or how long players can stay warm near the fire. |
| _Duration Offset_ | `float` | Adjusts the duration required to start a fire, similar to the `DurationOffset` in `ModAccelerantBehaviour`. This value is not influenced by the player's skill level and can either make the fire-starting process quicker or slower, depending on whether the value is negative or positive, respectively. |

### ModCarryingCapacityBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModEvolveBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModFireStarterBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModHarvestableBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModMillableBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModRepairableBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModScentBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModSharpenableBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModStackableBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModTinderBehaviour
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

## Blueprints

Blueprints are scripts that can be attached to items to provide craftable recipes.

### ModBlueprint
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.

### ModRecipe
- **Field 1**: Explanation of Field 1.
- **Field 2**: Explanation of Field 2.
