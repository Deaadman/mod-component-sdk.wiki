This page provides detailed documentation of the ModComponent SDK's API, designed to help developers understand and utilize the capabilities of the SDK effectively. The SDK is divided into three main sections: Components, Behaviours, and Blueprints. Each section serves a specific purpose in the mod creation process, allowing for extensive customization and functionality in Unity.

## Components

Components form the foundation of items in the ModComponent SDK. Each component is tailored for a specific type of item.

### ModAmmoComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property            | Type             | Description                                                                                                                                                                                                                                        |
|---------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Ammo For Gun Type_ | `AmmoForGunType` | Defines the specific type of firearm that the ammunition can be used with. This ensures compatibility between ammo and guns, allowing for a realistic and immersive gameplay experience where ammunition must match the firearm it's intended for. |

### ModBedComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                    | Type             | Description                                                                                                                                         |
|-----------------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| _Condition Gain_            | `float`          | Initial health points restored for the first hour of sleep, setting the base rate for condition recovery.                                           |
| _Additional Condition Gain_ | `float`          | Health points gained in addition to the base rate from the second hour of sleep onwards, allowing for increased recovery over longer sleep periods. |
| _Warmth Bonus_              | `float`          | The temperature increase provided by the bed, offering additional protection against cold environments.                                             |
| _Degrade_                   | `float`          | The rate at which the bed's condition deteriorates with each hour of use, reflecting wear and tear.                                                 |
| _Bear Attack Modifier_      | `float`          | Adjusts the likelihood of bear encounters while sleeping, with positive values reducing risk.                                                       |
| _Wolf Attack Modifier_      | `float`          | Adjusts the likelihood of wolf encounters while sleeping, with positive values reducing risk.                                                       |
| _Open Audio_                | `DataSoundAsset` | The audio played when the player starts sleeping, enhancing the immersive experience.                                                               |
| _Close Audio_               | `DataSoundAsset` | The audio played when the player wakes up, adding to the realism of the sleeping experience.                                                        |
| _Packed Mesh_               | `GameObject`     | Visual representation for the bed when not in use, allowing for a realistic portrayal of the item being carried or stored.                          |
| _Usable Mesh_               | `GameObject`     | Visual representation for the bed when set up for use, offering visual feedback on the bed's state.                                                 |

### ModBodyHarvestComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                 | Type             | Description                                                                                        |
|--------------------------|------------------|----------------------------------------------------------------------------------------------------|
| _Can Carry_              | `bool`           | Indicates whether the carcass can be carried by the player, similar to smaller animal carcasses.   |
| _Harvest Audio_          | `DataSoundAsset` | The sound effect played during the harvesting process, enhancing the audio feedback to the player. |
| _Gut Prefab_             | `DataGearAsset`  | The prefab used to represent guts harvested from the carcass.                                      |
| _Gut Quantity_           | `int`            | Specifies the number of gut units obtained from each harvesting action.                            |
| _Gut Weight Unit_        | `float`          | The weight of each individual gut unit before harvesting, measured in kilograms.                   |
| _Hide Prefab_            | `DataGearAsset`  | The prefab used to represent hide harvested from the carcass.                                      |
| _Hide Quantity_          | `int`            | The number of hide units obtained from each harvest.                                               |
| _Hide Weight Unit_       | `float`          | The weight of each individual hide unit before harvesting, in kilograms.                           |
| _Meat Prefab_            | `DataGearAsset`  | The prefab for raw meat obtained during the harvest.                                               |
| _Meat Available Minimum_ | `float`          | The minimum weight of meat available for harvesting from the carcass, in kilograms.                |
| _Meat Available Maximum_ | `float`          | The maximum weight of meat that can be harvested, providing a range of potential yields.           |
| _Gut Override Label_     | `string`         | The localization key that will override the label of the gut.                                      |
| _Hide Override Label_    | `string`         | The localization key that will override the label of the hide.                                     |
| _Meat Override Label_    | `string`         | The localization key that will override the label of the meat.                                     |

### ModCharcoalComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                | Type             | Description                                                                                                                          |
|-------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| _Survey Time_           | `float`          | Duration required to complete a survey in-game, measured in minutes.                                                                 |
| _Survey Real Time_      | `float`          | Real-world time in seconds required to complete a survey, reflecting the actual waiting time for the player.                         |
| _Survey Skill Extended_ | `float`          | Extra in-game hours added to the survey time based on the player's skill level, allowing for skill progression to impact efficiency. |
| _Survey Loop Audio_     | `DataSoundAsset` | The audio that plays continuously during the survey process, enhancing the player's immersive experience.                            |

### ModClothingComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                         | Type                    | Description                                                                                           |
|----------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------|
| _Region_                         | `ClothingRegion`        | Defines where the clothing item is worn on the body.                                                  |
| _Minimum Layer_                  | `ClothingLayer`         | The base layer the item can occupy, indicating its position closest to the body.                      |
| _Maximum Layer_                  | `ClothingLayer`         | The furthest layer from the body the item can occupy, showing its versatility in layering.            |
| _Movement Sound_                 | `ClothingMovementSound` | Sound produced by the clothing during movement, contributing to the game's audio realism.             |
| _Footwear_                       | `FootwearType`          | Specifies if the item is footwear and its type, impacting movement and protection.                    |
| _Decay Worn Outside_             | `float`                 | Time it takes for the item to decay completely when worn outdoors, in days.                           |
| _Decay Worn Inside_              | `float`                 | Time it takes for the item to decay completely when worn indoors, in days.                            |
| _Warmth_                         | `float`                 | Warmth provided by the item when dry, enhancing survival in cold conditions.                          |
| _Warmth When Wet_                | `float`                 | Warmth retained by the item when wet, crucial for survival mechanics.                                 |
| _Windproof_                      | `float`                 | Wind protection offered by the item, important for resisting cold winds.                              |
| _Waterproofness_                 | `float`                 | Level of water resistance, affecting how the item performs in wet conditions.                         |
| _Toughness_                      | `float`                 | Protection against damage, measured as a percentage reduction in received damage.                     |
| _Sprint Bar Reduction_           | `float`                 | Impact on the player's sprint stamina, indicating how the item affects mobility.                      |
| _Decrease Attack Chance_         | `int`                   | Reduces the likelihood of wolf attacks, enhancing player safety in wildlife encounters.               |
| _Increase Flee Chance_           | `int`                   | Increases the chance wolves will flee on sight, offering strategic advantages in wildlife management. |
| _Dry Near Fire_                  | `float`                 | Time required to dry the item next to a fire, in hours.                                               |
| _Dry Without Fire_               | `float`                 | Time required to dry the item without a fire source, in hours.                                        |
| _Freeze_                         | `float`                 | Time it takes for the item to freeze when wet, in hours.                                              |
| _Main Texture_                   | `Texture2D`             | Base texture name used in the UI for representing the clothing item.                                  |
| _Blend Texture_                  | `Texture2D`             | Additional texture for visual effects in the UI representation.                                       |
| _Draw Layer_                     | `int`                   | Determines the item's order in the drawing stack, affecting visual layering in the UI.                |
| _Implementation Type_            | `string`                | Specifies the class name for custom behavior implementation, allowing for extended functionality.     |
| _Prevent All Damage From Source_ | `DamageSource`          | The type of DamageSource that will be prevented from damaging the clothing item.                      |
| _First Person Prefab Male_       | `string`                | The name of the prefab used to load custom first-person clothing on the players male arms.            |
| _First Person Prefab Female_     | `string`                | The name of the prefab used to load custom first-person clothing on the players female arms.          |

### ModCollectibleComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                          | Type            | Description                                                                                                             |
|-----------------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| _HUD Message Localization Key_    | `string`        | Identifies the message displayed on the HUD after the item is collected, enhancing player feedback.                     |
| _Narrative Text Localization Key_ | `string`        | The key for localized narrative text associated with the item, offering backstory or information upon collection.       |
| _Text Alignment_                  | `TextAlignment` | Specifies the alignment (Left, Center, Right) of the narrative text, affecting how the text is presented to the player. |

### ModCookableComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                | Type             | Description                                                                           |
|-------------------------|------------------|---------------------------------------------------------------------------------------|
| _Can Be Cooked_         | `bool`           | Determines whether the item can be cooked or heated.                                  |
| _Cooking Time_          | `int`            | The required cooking or heating time, in in-game minutes.                             |
| _Amount Required_       | `int`            | Number of units of the item needed for one cooking session.                           |
| _Water Amount Required_ | `float`          | Liters of water needed for cooking, applicable only to potable water.                 |
| _Result_                | `DataGearAsset`  | The item produced upon completing cooking. If empty, the item is only heated.         |
| _Time Until Burnt_      | `int`            | Duration after cooking completes before the item becomes burnt, in minutes.           |
| _Type_                  | `CookableType`   | Specifies the cooking method and location appropriate for the item.                   |
| _Cooking Audio_         | `DataSoundAsset` | Audio clip played during cooking, with a default used if not specified.               |
| _Start Cooking Audio_   | `DataSoundAsset` | Sound effect for beginning the cooking process, with a default used if not specified. |

### ModCookingPotComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property          | Type            | Description                                                                                                                |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| _Can Cook Liquid_ | `bool`          | Specifies if the cooking pot can be used to cook or boil liquids, enhancing gameplay variety.                              |
| _Can Cook Grub_   | `bool`          | Indicates whether the pot can cook canned food and similar items, expanding culinary options.                              |
| _Can Cook Meat_   | `bool`          | Determines if meat can be cooked using the pot, reflecting its versatility in preparing various dishes.                    |
| _Capacity_        | `float`         | The pot's total capacity for holding water, measured in liters, affecting how much liquid can be cooked or boiled at once. |
| _Template_        | `DataGearAsset` | A reference item used for the cooking process, potentially guiding the cooking mechanics or visual representation.         |

### ModFirstAidComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                        | Type             | Description                                                                                                               |
|---------------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------|
| _Progress Bar Localization Key_ | `string`         | The ID for localizing the message shown on the progress bar while the item is being used, enhancing user feedback.        |
| _Remedy Localization Key_       | `string`         | Localized text ID that describes the potential action or use of the item, providing clarity on its application.           |
| _Restored Condition_            | `int`            | The amount of health restored instantly by using the item, critical for gameplay balance and emergency healing.           |
| _First Aid Type_                | `FirstAidType`   | Categorizes the type of first aid provided, such as antiseptic or bandage, defining its role in the game's health system. |
| _Use Time_                      | `int`            | The duration required to apply or use the item, in seconds, adding realism and tactical decision-making in emergencies.   |
| _Amount Per Use_                | `int`            | Specifies how many of the item are consumed with each application, impacting inventory management and planning.           |
| _Use Audio_                     | `DataSoundAsset` | Audio clip played during item use, contributing to the immersive experience of administering first aid.                   |

### ModFoodComponent

> [!NOTE]
> This component inherits all parameters from [ModCookableComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modcookablecomponent).

| Property                       | Type             | Description                                                        |
|--------------------------------|------------------|--------------------------------------------------------------------|
| _Decay Outdoors_               | `int`            | Decay time outdoors; '0' for indefinite preservation.              |
| _Decay Indoors_                | `int`            | Indoor decay time; '0' means it doesn't decay.                     |
| _Calories_                     | `int`            | Total caloric content, scaling with weight/servings.               |
| _Servings_                     | `int`            | How many servings the item contains; '1' for complete consumption. |
| _Eating Time_                  | `int`            | Time to consume one serving, in real-time seconds.                 |
| _Eating Audio_                 | `DataSoundAsset` | Audio for eating opened food.                                      |
| _Eating Packaged Audio_        | `DataSoundAsset` | Sound for consuming packaged items.                                |
| _Thirst Effect_                | `int`            | Impact on thirst, with negative values increasing thirst.          |
| _Food Poisoning_               | `int`            | Chance of food poisoning from items above 20% condition.           |
| _Food Poisoning Low Condition_ | `int`            | Food poisoning risk from items below 20% condition.                |
| _Parasite Risk Increments_     | `float[]`        | Incremental risk of parasites per unit consumed.                   |
| _Natural_                      | `bool`           | Indicates if the item is a natural food source.                    |
| _Raw_                          | `bool`           | Specifies if the food is raw.                                      |
| _Drink_                        | `bool`           | Determines if the item is a liquid consumable.                     |
| _Meat_                         | `bool`           | Identifies the item as animal meat.                                |
| _Fish_                         | `bool`           | Designates the item as fish.                                       |
| _Canned_                       | `bool`           | Indicates if the food comes in a can.                              |
| _Opening_                      | `bool`           | Required tool for opening.                                         |
| _Opening With Can Opener_      | `bool`           | Can be opened with a can opener.                                   |
| _Opening With Knife_           | `bool`           | Openable with a knife.                                             |
| _Opening With Hatchet_         | `bool`           | Hatchet can be used for opening.                                   |
| _Opening With Smashing_        | `bool`           | Can be opened by smashing.                                         |
| _Affect Condition_             | `bool`           | Influences condition recovery during sleep.                        |
| _Condition Rest Bonus_         | `float`          | Condition points restored per sleep hour.                          |
| _Condition Rest_               | `float`          | Effective duration for the condition rest bonus.                   |
| _Affect Rest_                  | `bool`           | Immediate rest change upon consumption.                            |
| _Instant Rest Change_          | `float`          | Instantaneous rest adjustment post-consumption.                    |
| _Rest Factor_                  | `int`            | Active period for rest factor effect.                              |
| _Affect Cold_                  | `bool`           | Immediate cold impact upon consumption.                            |
| _Instant Cold Change_          | `float`          | Immediate change in cold feeling after eating/drinking.            |
| _Cold Factor_                  | `int`            | Duration for cold factor effect.                                   |
| _Contains Alcohol_             | `bool`           | Specifies if the item includes alcohol.                            |
| _Alcohol Percentage_           | `float`          | Percentage of the item's weight attributed to alcohol.             |
| _Alcohol Uptake_               | `float`          | Time for alcohol to fully affect the player.                       |
| _Vitamin C_                    | `int`            | Amount of Vitamin C provided upon consumption.                     |

### ModGenericComponent

| Property                            | Type                | Description                                                                                        |
|-------------------------------------|---------------------|----------------------------------------------------------------------------------------------------|
| _Display Name Localization Key_     | `string`            | Key for the item's name in the game's localization system.                                         |
| _Description Localizaton Key_       | `string`            | Localization key for the item's description, providing details on its use or background.           |
| _Inventory Action Localization Key_ | `string`            | Text key for the action button in the inventory, customizable for various item interactions.       |
| _Weight_                            | `float`             | The item's weight in kilograms, impacting inventory management.                                    |
| _Decay_                             | `int`               | Specifies how many days the item takes to decay outdoors or indoors, with '0' indicating no decay. |
| _Max Health_                        | `float`             | Maximum durability or health points of the item, affecting its lifespan during use.                |
| _Initial Condition_                 | `InitialCondition`  | Sets the condition of the item when it is first discovered or crafted by the player.               |
| _Inventory Category_                | `InventoryCategory` | Determines the inventory section the item belongs to, aiding in organization.                      |
| _Pick Up Audio_                     | `DataSoundAsset`    | Sound effect played upon item pickup, enhancing the immersive experience.                          |
| _Put Back Audio_                    | `DataSoundAsset`    | Audio played when the item is dropped, adding to realism.                                          |
| _Stow Audio_                        | `DataSoundAsset`    | Sound for holstering the item, if applicable.                                                      |
| _Worn Out Audio_                    | `DataSoundAsset`    | Audio cue for when the item breaks or wears out during use.                                        |
| _Inspect On Pickup_                 | `bool`              | Whether the item is inspected in a detailed view upon pickup, contributing to player engagement.   |
| _Inspect Distance_                  | `float`             | Camera distance from the item during inspection, affecting visibility.                             |
| _Inspect Angles_                    | `Vector3`           | Rotation angles for the item in the inspect view, allowing for detailed examination.               |
| _Inspect Offset_                    | `Vector3`           | Positional offset for the item in the inspect view, for precise framing.                           |
| _Inspect Scale_                     | `Vector3`           | Scale adjustments during item inspection, ensuring proper sizing.                                  |
| _Normal Model_                      | `GameObject`        | The default 3D model of the item for general gameplay.                                             |
| _Inspect Model_                     | `GameObject`        | An alternative model used during the inspection process for enhanced detail.                       |

### ModGenericEquippableComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                | Type             | Description                                                                                                                                                                     |
|-------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Equipped Model Prefab_ | `DataGearAsset`  | Identifies the 3D model to display when the item is actively equipped by the player, ensuring visual consistency with the item's equipped state.                                |
| _Implementation Type_   | `string`         | Specifies the class name of the custom logic that governs how the item functions when equipped, allowing for specialized behaviors beyond the standard component functionality. |
| _Equipping Audio_       | `DataSoundAsset` | The sound effect played upon equipping the item, enhancing the immersive experience of using the item in the game.                                                              |

### ModLiquidComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property              | Type         | Description                                                                                                                       |
|-----------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------|
| _Liquid Type_         | `LiquidType` | Specifies the type of liquid the container holds, such as water or fuel, impacting its use within the game.                       |
| _Liquid Capacity_     | `float`      | The maximum amount of liquid, in liters, that the container can hold, defining its storage capacity.                              |
| _Randomized Quantity_ | `bool`       | Determines whether the initial amount of liquid in the container should be randomized, adding variability to item discovery.      |
| _Initial Amount_      | `float`      | Sets the initial liquid amount in the container, used when `RandomizedQuantity` is false to provide a specific starting quantity. |

### ModPowderComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property      | Type         | Description                                                                                                                        |
|---------------|--------------|------------------------------------------------------------------------------------------------------------------------------------|
| _Powder Type_ | `PowderType` | Specifies the type of powder the container is designed to hold, such as gunpowder, defining its use within the game.               |
| _Capacity_    | `float`      | The total weight capacity of the container in kilograms, determining how much powder it can store.                                 |
| _Chance Full_ | `float`      | The likelihood, expressed as a percentage, that the container will be discovered fully loaded, influencing item spawn variability. |

### ModPurificationComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                        | Type             | Description                                                                                                                          |
|---------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| _Purify_                        | `float`          | The volume of water, in liters, that can be purified with this item, determining its efficiency in making water safe to drink.       |
| _Progress Bar Duration_         | `float`          | The duration of the purification process, measured in seconds, indicating how long the player must wait for the process to complete. |
| _Progress Bar Localization Key_ | `string`         | Localization key for the text displayed on the progress bar during purification, enhancing user feedback.                            |
| _Purify Audio_                  | `DataSoundAsset` | Audio clip played during the water purification action, contributing to the immersive experience of using the item.                  |

### ModRandomItemComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property     | Type              | Description                                                                                                                               |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| _Item Names_ | `DataGearAsset[]` | Lists the possible gear items that can be generated by this component, enabling dynamic loot spawning and enhancing gameplay variability. |

### ModRandomWeightedItemComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property       | Type              | Description                                                                                                                                                                  |
|----------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Item Names_   | `DataGearAsset[]` | Lists the gear items that can potentially be generated by this component, providing a variety of outcomes for item spawns.                                                   |
| _Item Weights_ | `int[]`           | Corresponding weights for the listed gear items, where higher values increase the chance of the item being spawned, allowing for controlled randomness in loot distribution. |

### ModResearchComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent).

| Property                    | Type             | Description                                                                                                                                      |
|-----------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| _Skill Type_                | `SkillType`      | Identifies the skill that is improved through research, linking the activity directly to player development.                                     |
| _Time Requirement_          | `int`            | The total number of hours required to fully research or study the item, reflecting the commitment needed for skill improvement.                  |
| _Skill Points_              | `int`            | Specifies the amount of skill points awarded upon successful completion of the research, quantifying the learning benefit.                       |
| _No Benefit At Skill Level_ | `int`            | The skill level threshold beyond which studying the item no longer provides benefits, ensuring learning resources are appropriately challenging. |
| _Read Audio_                | `DataSoundAsset` | The audio clip that plays during the research activity, enhancing immersion and the sense of time passage.                                       |

### ModToolComponent

> [!NOTE]
> This component inherits all parameters from [ModGenericEquippableComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericequippablecomponent).

| Property                          | Type             | Description                                                                               |
|-----------------------------------|------------------|-------------------------------------------------------------------------------------------|
| _Tool Type_                       | `ToolKind`       | Identifies the tool's general purpose, determining its applicability for various actions. |
| _Tool Kind_                       | `ToolKind`       | Specifies the tool's specific kind for detailed action compatibility.                     |
| _Degrade On Use_                  | `float`          | Amount of condition the tool loses with each use, affecting its durability.               |
| _Usage_                           | `ToolUsage`      | The tool's application in crafting, repairing, or both, defining its utility.             |
| _Skill Bonus_                     | `int`            | Bonus to skill level when using the tool, enhancing player efficiency.                    |
| _Crafting Time Multiplier_        | `float`          | Adjusts the duration for crafting and repair tasks, influencing work speed.               |
| _Degrade Crafting_                | `float`          | Condition degradation rate per hour while crafting, determining maintenance needs.        |
| _Break Down_                      | `bool`           | Indicates if the tool can be used to dismantle items, expanding its utility.              |
| _Break Down Time Multiplier_      | `float`          | Alters the time required to break down items, affecting speed of dismantlement.           |
| _Force Locks_                     | `bool`           | Whether the tool can be used to force open locks, adding to its versatility.              |
| _Force Lock Audio_                | `DataSoundAsset` | Audio played during lock forcing, enhancing the action's realism.                         |
| _Ice Fishing Hole_                | `bool`           | Usability for clearing ice fishing holes, contributing to survival activities.            |
| _Ice Fishing Hole Degrade On Use_ | `float`          | Condition loss when clearing an ice fishing hole, impacting tool longevity.               |
| _Ice Fishing Hole Time_           | `int`            | Time required to clear an ice hole, measured in minutes.                                  |
| _Ice Fishing Hole Audio_          | `DataSoundAsset` | Sound effect for ice hole clearing activity.                                              |
| _Carcass Harvesting_              | `bool`           | Applicability for carcass harvesting, essential for survival gameplay.                    |
| _Per Kilogram Meat_               | `int`            | Harvest time for unfrozen meat, affecting resource gathering efficiency.                  |
| _Per Kilogram Frozen Meat_        | `int`            | Time needed to harvest frozen meat, reflecting environmental challenges.                  |
| _Per Hide_                        | `int`            | Harvest time for hides, key for crafting and survival.                                    |
| _Per Gut_                         | `int`            | Time to harvest guts, essential for crafting and traps.                                   |
| _Degrade Harvesting_              | `float`          | Tool wear rate during carcass harvesting.                                                 |
| _Struggle Bonus_                  | `bool`           | Utility in wildlife struggles, affecting survival outcomes.                               |
| _Damage Multiplier_               | `float`          | Amplifies damage dealt in struggles, potentially turning the tide.                        |
| _Flee Chance Multiplier_          | `float`          | Adjusts the likelihood of an animal fleeing during a struggle.                            |
| _Tap Multiplier_                  | `float`          | Influences the rate of struggle bar progress with each hit.                               |
| _Can Puncture_                    | `bool`           | Ability to cause bleed-out wounds in wildlife, adding tactical depth.                     |
| _Bleedout Multiplier_             | `float`          | Modifies the duration an animal takes to bleed out, impacting hunting strategies.         |

## Behaviours

Behaviours are scripts that can be attached to items to provide additional functionality. They can be combined with most other behaviours and attached to any item.

> [!IMPORTANT]
> None of these behaviours can be used without a [component](https://github.com/Deaadman/mod-component-sdk/wiki/API#components).

### ModAccelerantBehaviour

| Property           | Type    | Description                                                                                                                                                                                                                                                                                                                                                           |
|--------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Destroyed On Use_ | `bool`  | This property determines whether the accelerant item is consumed and removed from the player's inventory after a single use. Setting this to `true` means the item will no longer be available once used.                                                                                                                                                             |
| _Duration Offset_  | `float` | This float value adjusts the time it takes to start a fire when using the accelerant. The value is specified in in-game seconds and is not affected by the player's fire-starting skill level. A positive value indicates an increase in the time required (making the process slower), while a negative value decreases the time required (speeding up the process). |
| _Success Modifier_ | `float` | This property influences the likelihood of successfully starting a fire with the accelerant. The value represents a modification to the base chance of success in percentage points. Positive values enhance the success rate, making it easier to start a fire, whereas negative values decrease the success rate, adding a challenge to fire-starting activities.   |

> [!CAUTION]
> This behaviour isn't compatible with [ModBurnableBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modburnablebehaviour), [ModFireStarterBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modfirestarterbehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModBurnableBehaviour

| Property                        | Type    | Description                                                                                                                                                                                                                                                                                                                                  |
|---------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Burning_                       | `int`   | Specifies the amount of time, in minutes, that the item extends the burn duration of a fire once added. This allows modders to define how effective different burnable items are at sustaining a fire.                                                                                                                                       |
| _Burning Before Allowed To Add_ | `float` | This property determines the minimum amount of time a fire must be burning before the item can be added to it. It is measured in minutes and allows for the creation of items that require a fire to be established before they can be used, adding a strategic layer to fire management.                                                    |
| _Success Modifier_              | `float` | Influences the probability of successfully starting a fire when this item is used as part of the process. The value is represented in percentage points, with positive values enhancing the chance of success and negative values reducing it. This allows modders to create items that are either more or less effective at igniting fires. |
| _Temperature Increase_          | `float` | Indicates the amount of temperature increase provided by the item when added to a fire. This property lets modders specify how much hotter a fire gets, impacting gameplay elements like how quickly objects thaw or how long players can stay warm near the fire.                                                                           |
| _Duration Offset_               | `float` | Adjusts the duration required to start a fire, similar to the `DurationOffset` in `ModAccelerantBehaviour`. This value is not influenced by the player's skill level and can either make the fire-starting process quicker or slower, depending on whether the value is negative or positive, respectively.                                  |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modaccelerantbehaviour), [ModFireStarterBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modfirestarterbehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModCarryingCapacityBehaviour

| Property                  | Type    | Description                                                                                                                                                                                                                                                     |
|---------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Max Carry Capacity Buff_ | `float` | Increases the maximum carrying capacity of the player by a specified amount in kilograms. This property allows modders to create items that enhance the player's ability to carry more weight, improving their capacity for exploration and resource gathering. |

### ModEvolveBehaviour

| Property           | Type            | Description                                                                                                                                                                                                                                                                |
|--------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Target Item Name_ | `DataGearAsset` | Specifies the name of the item this current item will transform into after the evolution process is complete. This allows modders to create dynamic items that change properties or functions over time or under specific conditions.                                      |
| _Evolve Hours_     | `int`           | Defines the total number of in-game hours required for the item to evolve from its initial state to its target state. This property enables modders to set a specific duration for the evolution process, adding a layer of planning or anticipation for players.          |
| _Indoors Only_     | `bool`          | Indicates whether the item's evolution is restricted to indoor environments. Setting this to `true` means the item will only progress towards its evolved state when placed or stored inside a building, adding a strategic element to storing and managing items in-game. |

### ModFireStarterBehaviour

| Property             | Type             | Description                                                                                                                                                                                                             |
|----------------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Destroyed On Use_   | `bool`           | Determines if the item is consumed and destroyed after a single use. This property is useful for creating single-use fire starters.                                                                                     |
| _Number Of Uses_     | `float`          | Specifies how many times the fire starter can be used before it's depleted. This allows for reusable fire starters with a finite lifespan.                                                                              |
| _On Use Sound Event_ | `DataSoundAsset` | Defines the sound effect that plays when the item is used. This enhances the user experience by providing audio feedback during the fire-starting process.                                                              |
| _Requires Sun Light_ | `bool`           | Indicates whether the item can only be used when sunlight is present, adding a realistic constraint to certain types of fire starters, like magnifying glasses.                                                         |
| _Ruined After Use_   | `bool`           | If set to true, the item's condition drops to 0% after usage, regardless of whether the fire starting attempt was successful. This simulates wear and tear or a one-time use mechanism.                                 |
| _Ignite Tinder_      | `float`          | The duration, in in-game seconds, it takes for the item to ignite tinder. This value impacts the speed and efficiency of starting fires.                                                                                |
| _Ignite Torch_       | `float`          | The duration, in in-game seconds, required to ignite a torch with this item. Similar to tinder, it affects how quickly a torch can be lit.                                                                              |
| _Success Modifier_   | `float`          | Adjusts the chance of successfully starting a fire, with positive values increasing and negative values decreasing success rates. This property allows modders to balance the effectiveness of different fire starters. |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modaccelerantbehaviour), [ModBurnableBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modburnablebehaviour) or [ModTinderBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modtinderbehaviour). Do **NOT** attach these on the same GameObject.

### ModHarvestableBehaviour

| Property              | Type              | Description                                                                                                                                                                                      |
|-----------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Audio_               | `DataSoundAsset`  | The audio clip that plays during the harvesting process. This enhances the immersion by providing auditory feedback to the player.                                                               |
| _Duration_            | `int`             | The time required to harvest the item, measured in in-game minutes. This defines how long the player must spend to complete the harvesting action.                                               |
| _Yields_              | `Yields[]`        | An array list containing two fields for simplicity.                                                                                                                                              |
| _Required Tool Names_ | `DataGearAsset[]` | An array listing the names of tools required for harvesting. If left empty, it implies that the item can be harvested by hand, offering flexibility in how harvesting mechanics are implemented. |

**Yields Properties:**

| Property       | Type            | Description                                                                                                                                             |
|----------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Yield Counts_ | `int`           | An array specifying the quantity of each item produced through harvesting. This allows modders to define the exact amount of resources players receive. |
| _Yield Names_  | `DataGearAsset` | An array of the names of items that the player will receive upon harvesting. This directly ties the harvestable items to their in-game counterparts.    |

> [!Warning]
> This behaviour won't work correctly if the `Duration` field is set to a value of `1` or less.

### ModMillableBehaviour

| Property                    | Type                 | Description                                                                                                                                         |
|-----------------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| _Repair Duration_           | `int`                | Specifies the time required to repair the item, in minutes. This helps define the investment needed to maintain or fix the item.                    |
| _Repair Required_           | `Repair Required[]`  | An array list containing two fields for simplicity.                                                                                                 |
| _Can Restore From Worn Out_ | `bool`               | Indicates whether the item can be repaired from a completely damaged (ruined) state, offering flexibility in item durability and maintenance.       |
| _Recovery Duration_         | `int`                | The time required to fully restore the item from a worn-out state, in minutes. This parameter sets the duration for a complete restoration process. |
| _Restore_ Required_         | `Restore Required[]` | An array list containing two fields for simplicity.                                                                                                 |
| _Skill_                     | `SkillType`          | The skill associated with repairing or restoring this item, linking the action to player abilities and progression within the game.                 |

**Repair Required Properties:**

| Property                     | Type            | Description                                                                                                                     |
|------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------|
| _Repair Required Gear_       | `DataGearAsset` | Lists the specific items necessary for the repair process. This adds a layer of complexity and realism to the repair mechanics. |
| _Repair Required Gear Units_ | `int`           | Details the quantity of each required item for repair, allowing modders to set precise requirements for the repair task.        |

**Restore Required Properties:**

| Property                      | Type            | Description                                                                                                                           |
|-------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------|
| _Restore Required Gear_       | `DataGearAsset` | Identifies the gear needed for restoring the item. This property is crucial for defining the resources required for item restoration. |
| _Restore Required Gear Units_ | `int`           | Specifies the amount of each gear item needed for restoration, providing clear guidelines for what players need to gather or prepare. |

### ModRepairableBehaviour

| Property         | Type              | Description                                                                                                                                                                                              |
|------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Audio_          | `DataSoundAsset`  | Defines the audio clip that plays during the repair process, enhancing the player's sensory experience and immersion.                                                                                    |
| _Duration_       | `int`             | The time required to repair the item, measured in in-game minutes. This sets the duration of effort needed to restore the item's condition.                                                              |
| _Condition_      | `int`             | The amount of condition that is restored to the item through the repair process. This quantifies the effectiveness of repairs.                                                                           |
| _Required Tools_ | `DataGearAsset[]` | Lists the tools that are suitable for the repair process. At least one of these tools will be needed to carry out repairs, adding a layer of strategy and resource management to maintenance activities. |
| _Materials_      | `Materials[]`     | An array list containing two fields for simplicity.                                                                                                                                                      |

**Materials Properties:**

| Property          | Type            | Description                                                                                                                                                                         |
|-------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Material Names_  | `DataGearAsset` | Specifies the materials that are required for repairing the item. This detail allows modders to tailor repair requirements to fit the game's resource economy and difficulty level. |
| _Material Counts_ | `int`           | The quantity of each required material for the repair, providing clear guidelines on the resources players need to accumulate for maintenance tasks.                                |

### ModScentBehaviour

| Property        | Type            | Description                                                                                                                                                                                                                                                                        |
|-----------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _ScentCategory_ | `ScentCategory` | Specifies the type of scent emitted by the item, which influences how wildlife detects and reacts to the player. Different scent categories affect the detection radius and the strength of the smell, playing a crucial role in gameplay dynamics involving wildlife interaction. |

### ModSharpenableBehaviour

| Property            | Type              | Description                                                                                                                                                             |
|---------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Audio_             | `DataSoundAsset`  | Specifies the sound effect to be played during the sharpening process. If left empty, the game will use a default sound, providing auditory feedback to the player.     |
| _Minutes Minimum_   | `int`             | The amount of time it takes to sharpen the item with minimum skill, measured in in-game minutes. This value sets the baseline for the time investment required.         |
| _Minutes Maximum_   | `int`             | The sharpening duration with maximum skill, also in in-game minutes. This represents the reduced time required as the player's skill improves.                          |
| _Condition Minimum_ | `float`           | The amount of condition that is restored to the item when sharpened by someone with minimum skill. It quantifies the effectiveness of sharpening at lower skill levels. |
| _Condition Maximum_ | `float`           | The maximum condition restoration achieved when sharpening with maximum skill, indicating increased efficiency and effectiveness at higher skill levels.                |
| _Tools_             | `DataGearAsset[]` | Lists the tools that can be used to sharpen the item. If left empty, the item can be sharpened without any specific tools, offering flexibility in gameplay mechanics.  |

### ModStackableBehaviour

| Property                         | Type              | Description                                                                                                                                                             |
|----------------------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Single Unit Localization Key_   | `string`          | The localization key used for displaying the name of a single item within a stack. This is useful for items that require specific naming when only one unit is present. |
| _Multiple Unit Localization Key_ | `string`          | Similar to the `Single Unit TextId`, this is the localization key for multiple items in a stack, allowing for correct pluralization or different naming conventions.    |
| _Stack Sprite_                   | `string`          | An optional sprite that represents the stack visually in the UI, enhancing the visual representation of stacked items.                                                  |
| _Full Stack_                     | `int`             | Defines the number of units that constitute a full stack, setting a standard for how items are grouped together in the inventory.                                       |
| _Chance Full_                    | `float`           | The probability, in percentage, that a newly found or spawned item will have a full stack, adding an element of randomness to item distribution.                        |
| _Share Stack With Gear_          | `DataGearAsset[]` | Lists the items that can be stacked together with this item, facilitating inventory management by allowing similar items to be grouped.                                 |
| _Instantiate Stack Item_         | `DataGearAsset`   | The item to be created when a stack is divided, ensuring that splitting stacks results in logical and consistent outcomes.                                              |
| _Stack Condition Difference_     | `float`           | The maximum allowed difference in condition (wear and tear) between items within a stack, maintaining a semblance of uniformity in item quality.                        |

### ModTinderBehaviour

| Property           | Type    | Description                                                                                                                                                                                                                                                                                                                                                    |
|--------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Duration Offset_  | `float` | This property modifies the duration it takes to start a fire with this tinder. A positive value increases the time required (slows down the process), whereas a negative value decreases it (speeds up the process). This allows modders to customize how different types of tinder affect the fire-starting process, independent of the player's skill level. |
| _Success Modifier_ | `float` | Represents the impact this tinder has on the overall chance of successfully starting a fire, measured in percentage points. Positive values enhance the success rate, making it easier to start a fire, while negative values make the task more challenging. This provides a way to differentiate the effectiveness of various tinder materials in game mods. |

> [!CAUTION]
> This behaviour isn't compatible with [ModAccelerantBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modaccelerantbehaviour), [ModBurnableBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modburnablebehaviour) or [ModFireStarterBehaviour](https://github.com/Deaadman/mod-component-sdk/wiki/API#modfirestarterbehaviour). Do **NOT** attach these on the same GameObject.

## Blueprints

Blueprints are scripts that can be attached to items to provide craftable recipes.

> [!IMPORTANT]
> None of these blueprints can be used without a [component](https://github.com/Deaadman/mod-component-sdk/wiki/API#components).

### ModBlueprint

| Property                     | Type                  | Description                                                                                                              |
|------------------------------|-----------------------|--------------------------------------------------------------------------------------------------------------------------|
| _Name (Optional)_            | `string`              | An optional identifier for the blueprint, mainly used for error logging purposes.                                        |
| _Required Gear_              | `GearRequirement[]`   | Lists the items and their quantities necessary for crafting the specified item.                                          |
| _Required Liquid_            | `LiquidRequirement[]` | Details the liquid ingredients necessary for the recipe, specifying the types and volumes needed.                        |
| _Required Powder_            | `PowderRequirement[]` | Lists the powdered ingredients needed, including their types and quantities required for the recipe.                     |
| _Required Tool_              | `DataGearAsset`       | Identifies the essential tool for the crafting process.                                                                  |
| _Optional Tools_             | `DataGearAsset[]`     | Specifies additional tools that can either speed up the crafting process or be used as alternatives to the primary tool. |
| _Required Crafting Location_ | `WorkbenchType`       | Defines the specific location type where the item must be crafted, such as a workbench or forge.                         |
| _Requires Lit Fire_          | `bool`                | Indicates whether a lit fire is necessary for crafting, applicable to certain locations like an ammo workbench.          |
| _Requires Light_             | `bool`                | Determines if adequate lighting is required to undertake the crafting process.                                           |
| _Crafted Result_             | `DataGearAsset`       | The item that results from the crafting process.                                                                         |
| _Crafted Result Count_       | `int`                 | The quantity of the crafted item produced.                                                                               |
| _Duration Time_              | `int`                 | The time taken to craft the item, measured in in-game minutes.                                                           |
| _Crafting Audio_             | `DataSoundAsset`      | The audio clip that plays during the crafting operation, enhancing the immersive experience.                             |
| _Applied Skill_              | `SkillType`           | The skill associated with the crafting of this item, which may also benefit from skill level.                            |
| _Improved Skill_             | `SkillType`           | The skill that receives improvement upon successful completion of the crafting process.                                  |

**Required Gear Properties:**

| Property    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| _Gear Item_ | `DataGearAsset` | The specific item required for the crafting process.           |
| _Count_     | `int`           | The number of the specified item needed to complete the craft. |
| _Unit_      | `UnitType`      | The type of unit in which this item should be measured in.     |

**Required Powder Properties:**

| Property                | Type              | Description                                                        |
|-------------------------|-------------------|--------------------------------------------------------------------|
| _Powder Item_           | `DataPowderAsset` | Identifies the specific type of powder required for the recipe.    |
| _Quantity In Kilograms_ | `float`           | The amount of the powder ingredient needed, measured in kilograms. |

**Required Liquid Properties:**

| Property           | Type              | Description                                            |
|--------------------|-------------------|--------------------------------------------------------|
| _Liquid Item_      | `DataLiquidAsset` | Specifies the type of liquid required for the recipe.  |
| _Volume In Litres_ | `float`           | The volume of liquid needed for the recipe, in liters. |

### ModRecipe

> [!NOTE]
> This blueprint inherits _most_ parameters from [ModBlueprint](https://github.com/Deaadman/mod-component-sdk/wiki/API#modblueprint).

| Property               | Type                  | Description                                                                                                       |
|------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| _Recipe Name_          | `string`              | The unique identifier or title of the recipe, providing a clear name for users.                                   |
| _Recipe Description_   | `string`              | Detailed information about the recipe, including what it makes and any relevant details about its use.            |
| _Recipe Icon_          | `DataGearAsset`       | A visual icon representing the recipe, used for easy identification in the user interface.                        |
| _Required Skill Level_ | `int`                 | The minimum skill level necessary to successfully use the recipe, ensuring recipes are skill-gated appropriately. |
| _Allowed Cooking Pots_ | `DataGearAsset[]`     | Specifies which cooking pots can be used with this recipe, adding an extra layer of requirements for crafting.    |
| _Required Powder_      | `PowderRequirement[]` | Lists the powdered ingredients needed, including their types and quantities required for the recipe.              |
| _Required Liquid_      | `LiquidRequirement[]` | Details the liquid ingredients necessary for the recipe, specifying the types and volumes needed.                 |