This guide is dedicated to walking you through the myriad of features available in Unity once you've installed the ModComponent SDK. The SDK introduces a new suite of tools into Unity's toolbar, designed to streamline the modding process and enhance your productivity.

## Navigating the ModComponent SDK Features in Unity

With the ModComponent SDK installed, Unity's toolbar is enriched with a new set of tools. These tools are meticulously organized into sections, making it easier for you to navigate and utilize them efficiently.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ModComponentSDKDropdownToolbar.png)

---

### Mod Manager
The Mod Manager acts as the central hub for managing the mods you're working on. It's advisable to dock this window within your Unity Workspace for easy access, as you'll frequently need to refer to it.

- **Layout:** The window is divided into three main sections:
  - **Top:** Features three buttons - Refresh (reloads the tree view), Docs (opens the SDK's wiki page in a browser), and Export (exports the selected mod).
  - **Middle:** A tree view displaying your mods, subdivided by prefabs and textures, allowing you to expand each section to view the gear items and textures added to your mod.
  - **Bottom:** Includes "Expand All" and "Collapse All" buttons for quality of life improvements, especially useful when the Unity Workspace refreshes during mod exportation.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ModManager.png)

---

### New Mod Definition
Creating a new mod is streamlined with a Wizard menu, guiding you through the process of defining your mod's metadata.

- **Process:** Upon opting to create a new mod, you're prompted to enter the `Mod Name` and `Mod Author`. After creation, a new ModDefinition ScriptableObject is generated in `Assets/_ModComponent/{YOUR MOD NAME HERE}`, where you can further edit details like `Version`, `Required Mods`, and `Requires DLC`.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ModDefinitionWizard.png)

### Validate GEAR Prefab
This feature allows for a quick review of your GEAR prefabs for any potential errors, ensuring compatibility with ModComponent upon game load.

- **Layout:** Similar to the Mod Manager, it comprises three sections - top (prefab selection), middle (displays checks and outcomes), and bottom (validation process initiation and results summary).

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ValidatePrefab.png)
![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ValidatePrefabAfter.png)

> [!Important]
> While optional, validating GEAR prefabs is a recommended practice to save time and avoid issues.

---

### Validate Project
Validation is crucial for new SDK installations, ensuring your project's compatibility with ModComponent.

- **Checks:** The validation process includes verifying the optional installation of the Example Mod and the mandatory presence of Data Assets, which are vital for integrating both vanilla and modded items, sounds, scenes, and more into your project.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/ProjectValidator.png)

### Check for Updates
This function performs version checks for both the Example Mod and the ModComponent SDK against their latest versions on GitHub, facilitating easy updates directly from the interface.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/UpdateChecker.png)

---

### About
The About section provides quick access to various information sources, including the current SDK version, supported The Long Dark version, and acknowledgments to contributors. It serves as a gateway to further resources and community connections.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/WorkspaceSetup/AboutSection.png)