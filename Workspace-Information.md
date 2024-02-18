This guide is dedicated to walking you through the myriad of features available in Unity once you've installed the ModComponent SDK. The SDK introduces a new suite of tools into Unity's toolbar, designed to streamline the modding process and enhance your productivity.

## ModComponent SDK Toolbar Options
With the ModComponent SDK installed, Unity's toolbar is enriched with a new set of tools. These tools are meticulously organized into sections, making it easier for you to navigate and utilize them efficiently.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ModComponentSDKDropdownToolbar.png)

---

### Mod Manager
The Mod Manager acts as the central hub for managing the mods you're working on. It's advisable to dock this window within your Unity Workspace for easy access, as you'll frequently need to refer to it.

- **Layout:** The window is divided into three main sections:
  - **Top:** Features three buttons - Refresh (reloads the tree view), Docs (opens the SDK's wiki page in a browser), and Export (exports the selected mod).
  - **Middle:** A tree view displaying your mods, subdivided by prefabs and textures, allowing you to expand each section to view the gear items and textures added to your mod.
  - **Bottom:** Includes "Expand All" and "Collapse All" buttons for quality of life improvements, especially useful when the Unity Workspace refreshes during mod exportation.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ModManager.png)

---

### New Mod Definition
Creating a new mod is streamlined with a Wizard menu, guiding you through the process of defining your mod's metadata.

- **Process:** Upon opting to create a new mod, you're prompted to enter the `Mod Name` and `Mod Author`. After creation, a new ModDefinition ScriptableObject is generated in `Assets/_ModComponent/{YOUR MOD NAME HERE}`, where you can further edit details like `Version`, `Required Mods`, and `Requires DLC`.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ModDefinitionWizard.png)

### Validate GEAR Prefab
This feature allows for a quick review of your GEAR prefabs for any potential errors, ensuring compatibility with ModComponent upon game load.

- **Layout:** Similar to the Mod Manager, it comprises three sections - top (prefab selection), middle (displays checks and outcomes), and bottom (validation process initiation and results summary).

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ValidatePrefabBefore.png)
![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ValidatePrefabAfter.png)

> [!Important]
> While optional, validating GEAR prefabs is a recommended practice to save time and avoid issues.

---

### Validate Project
Validation is crucial for new SDK installations, ensuring your project's compatibility with ModComponent.

- **Checks:** The validation process includes verifying the optional installation of the Example Mod and the mandatory presence of Data Assets, which are vital for integrating both vanilla and modded items, sounds, scenes, and more into your project.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ProjectValidator.png)

### Check for Updates
This function performs version checks for both the Example Mod and the ModComponent SDK against their latest versions on GitHub, facilitating easy updates directly from the interface.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/UpdateChecker.png)

---

### About
The About section provides quick access to various information sources, including the current SDK version, supported The Long Dark version, and acknowledgments to contributors. It serves as a gateway to further resources and community connections.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/AboutSection.png)

---

## ModComponent SDK Assets
This section provides you with information regarding the different assets and what each field does. 

> [!NOTE]
> That all of the below assets will be found within your `Assets/_ModComponent/{YOUR MOD NAME HERE}` folder once you create a new mod through the [ModDefinition Wizard](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace---SDK-Information#new-mod-definition).

### Mod Definition Assets
This asset here is the core of your mod, it's here where you define the various properties of it - including which prefabs and textures are exported along with your mod.

| Property            | Type                  | Description |
|---------------------|-----------------------|-------------|
| _Name_              | `string`              | Identifies the ModComponent by name, serving as the mod's title. |
| _Author_            | `string`              | The creator or team behind the ModComponent, acknowledging authorship. |
| _Version_           | `string`              | Tracks the version of the ModComponent, useful for updates and compatibility checks. |
| _Required Mods_      | `string[]`            | Enumerates other mods needed for this ModComponent to function, ensuring all dependencies are met. |
| _Requires DLC_       | `bool`                | Indicates whether the Tales of The Far Territory (TFTFT) DLC is necessary for the mod's operations. |
| _GEAR Prefabs_             | `GameObject[]`        | Lists the game objects, particularly equipment and items, introduced or modified by this ModComponent. |
| _Inventory, Crafting & Paperdoll Textures_             | `Texture2D[]`         | A collection of texture assets used for UI icons and other graphical representations related to the mod. |

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/ModDefinition.png)

### Mod Gear Spawns Assets
In this asset, you can define different spawn locations for any of your gear prefabs you have created. While it may look confusing for anyone new to Unity, it'll be easy to get the hang off.

> [!Important]
> For grabbing the values for scene spawns or loot table spawns, I highly recommend the [Coordinates Grabber](https://github.com/ds5678/Coordinates-Grabber) mod as it will provide those values for you.

| Class                | Property                  | Type                      | Description |
|----------------------|---------------------------|---------------------------|-------------|
| `Scene Spawn Entries`    | _Scene Name_               | `DataSceneAsset`          | Identifies the scene where items will be spawned, linking spawns to specific locations. |
|                      | _Scene Item Spawns_         | `List<SceneItemSpawn>`    | Lists item spawn configurations for the specified scene, detailing individual spawn points and probabilities. |
| `Scene Item Spawns`     | _Item Name_                | `DataGearAsset`           | The specific item to spawn, directly affecting the game's item landscape. |
|                      | _Position_                | `Vector3`                 | Exact world coordinates for item placement, ensuring precise location control. |
|                      | _Rotation_                | `Vector3`                 | Orientation of the item upon spawn, set by euler angles for intuitive setup. |
|                      | _Spawn Chance_             | `int`                     | Probability that the item will appear, allowing for randomized elements within the environment. |
| `Loot Table Spawn Entries`| _Loot Table Name_           | `DataLootTableAsset`      | Specifies the loot table to be modified or referenced for item spawning, organizing loot distribution. |
|                      | _Loot Table Spawns_         | `List<LootTableSpawn>`    | Contains modifications or additions to the loot table, determining what items can appear and their relative frequencies. |
| `Loot Table Spawns`     | _Item Name_                | `DataGearAsset`           | Designates the item to be included in the loot table, expanding loot options. |
|                      | _Weight_                  | `int`                     | Influences how frequently the item is selected from the loot table, balancing item rarity and availability. |

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/GearSpawns.png)

### Mod Localization Assets
This asset is where you define your localization keys for anything, whether it's components, behaviours or blueprints - you can translate to any of the available languages below.

| Class               | Property            | Type                  | Description |
|---------------------|---------------------|-----------------------|-------------|
| `Localization Entries` | _Localization Key_   | `string`              | The unique identifier used to reference a specific piece of localized text within the game. |
|                     | _Languages_         | `Languages`           | Contains the localized text for each supported language, allowing for internationalization of game content. |
| `Languages`         | _English_           | `string`              | The English localization of the text, serving as the base or default language. |
|                     | _German_            | `string`              | Localization for the German language. |
|                     | _Russian_           | `string`              | Localization for the Russian language. |
|                     | _French_            | `string`              | Localization for the French language. |
|                     | _Japanese_          | `string`              | Localization for the Japanese language. |
|                     | _Korean_            | `string`              | Localization for the Korean language. |
|                     | _SimplifiedChinese_ | `string`              | Localization for Simplified Chinese. |
|                     | _Swedish_           | `string`              | Localization for the Swedish language. |
|                     | _TraditionalChinese_| `string`              | Localization for Traditional Chinese. |
|                     | _Turkish_           | `string`              | Localization for the Turkish language. |
|                     | _Norwegian_         | `string`              | Localization for the Norwegian language. |
|                     | _Spanish_           | `string`              | Localization for the Spanish language. |
|                     | _PortuguesePortugal_| `string`              | Localization for Portuguese (Portugal). |
|                     | _PortugueseBrazil_  | `string`              | Localization for Portuguese (Brazil). |
|                     | _Dutch_             | `string`              | Localization for the Dutch language. |
|                     | _Finnish_           | `string`              | Localization for the Finnish language. |
|                     | _Italian_           | `string`              | Localization for the Italian language. |
|                     | _Polish_            | `string`              | Localization for the Polish language. |
|                     | _Ukrainian_         | `string`              | Localization for the Ukrainian language. |

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSDKInformation/Localizations.png)