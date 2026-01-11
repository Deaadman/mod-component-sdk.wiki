This beginner's guide will introduce you with the general process into creating new GEAR items through the ModComponent SDK. This guide will only go through the basics of creating a prefab and exporting you mod so it's fully functional.

This guide however will not cover more 'advanced' components such as [Blueprints](https://github.com/Deaadman/mod-component-sdk/wiki/API#blueprints) or [Gear Spawns](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-gear-spawns-assets) - however they are quite easy to understand and pick up without a tutorial.

> [!Important]
> Before proceeding, please make sure that you have set up everything from the [Unity Setup](https://github.com/Deaadman/mod-component-sdk/wiki/Unity-Setup) guide. <br><br> This tutorial also assumes that you grasped the basics of [Unity](https://docs.unity3d.com/2021.3/Documentation/Manual/index.html).

## Creating a New Mod

### Step 1: Validating Project
- This is a crucial step as this mod heavily depends on all the assets generated. To ensure this step has been completed, navigate to `ModComponentSDK > Validate Project`, and import all the Data Assets if you haven't done so already.

<img alt="ValidatingProject" src="https://github.com/user-attachments/assets/4b6e7b00-af80-48a3-b6b9-64c2c07ff2a7" />

### Step 2: Creating a New ModDefinition
- Now navigate to `ModComponentSDK > New Mod Definition`. Then enter in the name of your mod and the author. This will then create a new folder at `Assets/_ModComponent/{YOUR MOD NAME HERE}`.

<img alt="CreateModDefinition" src="https://github.com/user-attachments/assets/413a16c5-215f-4251-9099-6d368b19b16c" />

### Step 3: Adjusting ModDefinition Fields
- From here you can navigate to your newly created `ModDefinition` asset file. You can then manipulate the other fields provided to you. You will also notice a [Localization](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-localization-assets) asset file, we will come back to this later.

<img alt="ModDefinitionManipulate" src="https://github.com/user-attachments/assets/aec7ba51-728d-4c2b-8037-61e4e6b344f8" />

---

## Creating a New GEAR Item

### Step 4: Creating Workspace Folder
- Now we can actually move onto creating a new GEAR item. First we need to define a new folder to put all of our stuff, this includes Meshes, Textures, Materials, Prefabs, etc. For this tutorial we will be putting everything within a new folder created at the `Assets` root folder. So at `Assets/TutorialMod`.

<img alt="FolderStructure" src="https://github.com/user-attachments/assets/ec74e554-836c-47cf-974c-e2d0b450580d" />

> [!Note]
> While organising everything within your assets folder is optional, it's recommended for an easier workflow process. You could copy the image above as an example.

> [!Important]
> **DO NOT** put your assets for this mod within the same folder in which the ModDefinition was created.

### Step 5: Importing Assets
- Once you have created your workspace folder and it's layout. Import any assets you will be using for your GEAR item, this includes any meshes or textures.

<img alt="ImportedAssets" src="https://github.com/user-attachments/assets/b8f60d1b-6d64-43f8-820b-89c782b293fa" />

### Step 6: Creating a new Prefab
- Now that all the assets are imported, we can get to the good stuff - actually creating the GEAR prefab item. To begin, right-click in your `Prefabs` folder (or however you've set up your workspace) and select `Create > Prefab`. From here, name it according to what the item is. In my case it'll be called `GEAR_Cube`. From here, double-click the prefab - this will bring you into the prefabs' workspace.

<img alt="NewPrefab" src="https://github.com/user-attachments/assets/502be451-cf03-42c9-889c-2e3128eb49ba" />
<img alt="PrefabWorkspace" src="https://github.com/user-attachments/assets/5f9d412f-bf2c-4692-b98a-6926f3a26174" />

> [!Important]
> It's crucial that you have the prefab named with the prefix of `GEAR_`.

### Step 7: Adding the Mesh & Textures
- Once you have opened up the workspace for your prefab by double-clicking on it, navigate back to where you imported your mesh. Once you have, drag and drop it onto your prefabs parent object. In my case it'll be `GEAR_Cube` that I'm dropping my mesh onto.
- After doing so, you'll notice that your mesh has no textures. Navigate to where you imported your texture, then drag and drop it onto the mesh you just dragged in. It should then create a new `Material` for you somewhere in your workspace. Navigate to it and bring down the `Smoothness` slider down to **0**.

<img alt="NewGearItem" src="https://github.com/user-attachments/assets/fe62bc06-6a88-4ba2-a35a-bb02218c3d85" />

### Step 8: Adding colliders.
- From the hierarchy panel, select the root of your prefab again. In my case it's `GEAR_Cube`, then on your Inspector panel on the right, select the `Add Component` button and search for `collider`. Select any collider which will suit the shape of your item the best and apply it. Resize the collider appropriately.

<img alt="GearItemCollider" src="https://github.com/user-attachments/assets/2bd883fc-9cd9-43c8-bdd4-bc55b8baa1f7" />

> [!Warning]
> Make sure that the collider is on the root GameObject which for me is `GEAR_Cube` and **NOT** the mesh GameObject.

### Step 9: Adding functionality.
- Now onto the fun stuff. On the same root GameObject, select the `Add Component` again and search for `Mod`. This will bring up every [Component](https://github.com/Deaadman/mod-component-sdk/wiki/API#components), [Behaviours](https://github.com/Deaadman/mod-component-sdk/wiki/API#behaviours) and [Blueprints](https://github.com/Deaadman/mod-component-sdk/wiki/API#blueprints) available to use on your new GEAR item. For this example, we will only be attaching the [ModGenericComponent](https://github.com/Deaadman/mod-component-sdk/wiki/API#modgenericcomponent) to our prefab.
- Adjust the different fields to your liking, so go crazy! You can view what I have set my fields to under each category below.
- After doing all that, make sure to have your prefab by holding `CTRL` + `S`.

<img alt="PrefabCommonFields" src="https://github.com/user-attachments/assets/8950753e-6c93-413d-93b3-767113e9040d" />
<img alt="PrefabAudioFields" src="https://github.com/user-attachments/assets/8ae43b68-8ed5-4f87-ad7d-a02ae2f04771" />
<img alt="PrefabInspectFields" src="https://github.com/user-attachments/assets/1009bcdb-3107-4bea-9cc5-6b03055e217b" />

---

## Exporting

### Step 10: Adding Prefabs and Texture to the ModDefinition
- Now you have officially created your first GEAR item! Now navigate back to your [Mod Definition](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-definition-assets) asset that was created at the beginning. Notice the two fields `GEAR Prefabs` and `Inventory, Crafting & Paperdoll Textures`. Now we need to expand those fields and add our new prefab and inventory texture which we created and imported earlier.

<img alt="ModDefinitionCompleted" src="https://github.com/user-attachments/assets/0869319d-aec7-4c07-9091-966a0d2f8ec7" />

### Step 11: Opening Mod Manager
- Now we need to open the [Mod Manager](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-manager) so we can view the contents of our mod, and so we can export it. Navigate to `ModComponentSDK > Mod Manager` and dock it somewhere in your project as you will use it quite often. From there you should see your newly created [Mod Definition](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-definition-assets) and the prefabs and textures which we recently attached to the [Mod Definition](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-definition-assets).

<img alt="ModManagerExportReady" src="https://github.com/user-attachments/assets/a04e06da-72b2-4279-b9ca-8516619dad99" />

> [!Note]
> If you don't see anything, click the refresh button - otherwise you must've screwed up a step.

### Step 12: Exporting Mod
- One all of that has been done, select your [Mod Definition](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-definition-assets) within the [Mod Manager](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information#mod-manager). This will allow you to export your selected mod by clicking the export mod button. From there choose a location to save your `.modcomponent` and launch The Long Dark!

<img alt="ExportingMod" src="https://github.com/user-attachments/assets/e2064a48-c1cc-4c56-a32e-a88d83781841" />

## Conclusion
You have now created your very first GEAR item with the ModComponent SDK! How easy was that?

Make sure to test everything in-game beforehand, but apart from that - happy adding new items to the game!

## Additional Resources
For more information regarding different [Components](https://github.com/Deaadman/mod-component-sdk/wiki/API#components), [Behaviours](https://github.com/Deaadman/mod-component-sdk/wiki/API#behaviours) and [Blueprints](https://github.com/Deaadman/mod-component-sdk/wiki/API#blueprints) - other anything else in this mod. Please visit the links below.

- [**Workspace Information**](https://github.com/Deaadman/mod-component-sdk/wiki/Workspace-Information): An information guide which introduces you to the various assets and tools that come along with the ModComponent SDK.
- [**Unity Tips**](https://github.com/Deaadman/mod-component-sdk/wiki/Unity-Tips): General purpose tips that will be useful for any unity project.
- [**API**](https://github.com/Deaadman/mod-component-sdk/wiki/API): Detailed documentation of the various components, behaviours and blueprints.