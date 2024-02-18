This beginner's guide will introduce you with the general process into creating new GEAR items through the ModComponent SDK. This guide will only go through the basics of creating a prefab and exporting you mod so it's fully functional.

This guide however will not cover more 'advanced' components such as [Blueprints](https://github.com/Deaadman/ModComponentSDK/wiki/API#blueprints) or [Gear Spawns](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-gear-spawns-assets) - however they are quite easy to understand and pick without a tutorial.

> [!Important]
> Before proceeding, please make sure that you have setup everything from the [Unity Setup](https://github.com/Deaadman/ModComponentSDK/wiki/Unity-Setup) guide.

> [!Important]
> This tutorial also assumes that you have a basic understanding of [Unity](https://docs.unity3d.com/2021.3/Documentation/Manual/index.html).

## Creating a New Mod

### Step 1: Validating Project
- This is a cruical step as this mod heavily depends on all the assets generated. Navigate to the ModComponentSDK --> [Validate Project](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#validate-project) option, and import all the Data Assets if you haven't done so already.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ValidatingProject.png)

### Step 2: Creating a New ModDefintion
- Now navigate to ModComponentSDK --> [New ModDefinition](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#new-mod-definition). Then enter in the name of your mod and the author. This will then create a new folder at `Assets/_ModComponent/{YOUR MOD NAME HERE}`.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/CreateModDefinition.png)

### Step 3: Adjusting ModDefinition Fields
- From here you can navigate to your newly created `ModDefinition` asset file. You can then manipulate the other fields provided to you. You will also notice a [Localization](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-localization-assets) asset file, we will come back to this later.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ModDefinitionManipulate.png)

---

## Creating a New GEAR Item

### Step 1: Creating Workspace Folder
- Now we can actually move onto creating a new GEAR item. First we need to define a new folder to put all of our stuff, this includes Meshs, Textures, Materials, Prefabs, etc. For this tutorial we will be putting everything within a new folder created at the `Assets` root folder. So at `Assets/TutorialMod`.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/FolderStructure.png)

> [!Note]
> While organising everything within your assets folder is optional, it's recommended for an easier workflow process. You could copy the image above as an example.

> [!Warning]
> The assets for this mod cannot be in the same folder in which the ModDefinition was created.

### Step 2: Importing Assets
- Once you have created your workspace folder and it's layout. Import any assets you will be using for your GEAR item, this includes any meshes or textures.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ImportedAssets.png)

### Step 3: Creating a new Prefab
- Now that all the assets are imported, we can get to the good stuff - actually creating the GEAR prefab item. To begin, right-click in your `Prefabs` folder (or however you've setup your workspace) and select Create --> Prefab. From here, name it according to what the item is. In my case it'll be called `GEAR_Cube`. From here, double-click the prefab - this will bring you into the prefabs workspace.

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/NewPrefab.png)
![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/PrefabWorkspace.png)

> [!Important]
> It's crucial that you have the prefab named with the prefix of `GEAR_`.

### Step 4: Adding the Mesh & Textures
- Once you have opened up the workspace for your prefab by double-clicking on it, navigate back to where you imported your mesh. Once you have, drag and drop it onto your prefabs parent object. In my case it'll be `GEAR_Cube` that I'm dropping my mesh onto.
- After doing so, you'll notice that your mesh has no textures. Navigate to where you imported your texture, then drag and drop it onto the mesh you just dragged in. It should then create a new `Material` for you somewhere in your workspace. Navigate to it and bring down the `Smoothness` slider down to **0**.

![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/NewGearItem.png)

### Step 5: Adding colliders.
- From the hierarchy panel, select the root of your prefab again. In my case it's `GEAR_Cube`, then on your Inspector panel on the right, select the `Add Component` button and search for `collider`. Select any collider which will suit the shape of your item the best and apply it. Resize the collider appropriately.

![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/GearItemCollider.png)

> [!Warning]
> Make sure that the collider is on the root GameObject which for me is `GEAR_Cube` and **NOT** the mesh GameObject.

### Step 6: Adding functionality.
- Now onto the fun stuff. On the same root GameObject, select the `Add Component` again and search for `Mod`. This will bring up every [Components](https://github.com/Deaadman/ModComponentSDK/wiki/API#components), [Behaviours](https://github.com/Deaadman/ModComponentSDK/wiki/API#behaviours) and [Blueprints](https://github.com/Deaadman/ModComponentSDK/wiki/API#blueprints) available to use on your new GEAR item. For this example, we will only be attaching the [ModGenericComponent](https://github.com/Deaadman/ModComponentSDK/wiki/API#modgenericcomponent) to our prefab. 
- Adjust the different fields to your liking, so go crazy! You can view what I have set my fields to under each category below.
- After doing all that, make sure to have your prefab by holding `CTRL` + `S`.

![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/PrefabCommonFields.png)
![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/PrefabAudioFields.png)
![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/PrefabInspectFields.png)

> [!Note]
> Do not copy the values above as they are simply for visual representation, they will not apply to your custom GEAR Prefab.

---

## Exporting

### Step 1: Adding Prefabs and Texture to the ModDefinition
- Now you have officially created your first GEAR item! Now navigate back to your [ModDefinition](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-definition-assets) asset that was created at the beginning. Notice the two fields `GEAR Prefabs` and `Inventory, Crafting & Paperdoll Textures`. Now we need to expand those fields and add our new prefab and inventory texture which we created and imported eariler.

![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ModDefinitionCompleted.png)

### Step 2: Opening Mod Manager
- Now we need to open the [Mod Manager](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-manager) so we can view the contents of our mod and so we can export it. Navigate to ModComponentSDK --> [Mod Manager](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-manager) and dock it somewhere in your project as you will use it quite often. From there you should see your newly created [ModDefinition](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-definition-assets) and the prefabs and textures which we recently attached to the [ModDefinition](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-definition-assets).

![](https://github.com/Deaadman/ModComponentSDK/blob/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ModManagerExportReady.png)

> [!Note]
> If you don't see anything, click the refresh button - otherwise you must've misfollowed a step.

### Step 3: Exporting Mod
- One all of that has been done, select your [ModDefinition](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-definition-assets) within the [Mod Manager](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information#mod-manager). This will allow you to export your selected mod by clicking the export mod button. From there choose a location to save your `.modcomponent` and launch The Long Dark!

![](https://raw.githubusercontent.com/Deaadman/ModComponentSDK/release/ModComponent/Assets/Graphics/Wiki/BeginnersGuide/ExportingMod.png)

## Conclusion
You have now created your very first GEAR item with the ModComponent SDK! How easy was that?

Make sure to test everything in-game beforehand, but apart from that - happy adding new items to the game!

## Additional Resources
For more information regarding different [Components](https://github.com/Deaadman/ModComponentSDK/wiki/API#components), [Behaviours](https://github.com/Deaadman/ModComponentSDK/wiki/API#behaviours) and [Blueprints](https://github.com/Deaadman/ModComponentSDK/wiki/API#blueprints) - other anything else in this mod. Please visit the links below.

- [**Workspace Information**](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information): An information guide which introduces you to the various assets and tools that come along with the ModComponent SDK.
- [**Unity Tips**](https://github.com/Deaadman/ModComponentSDK/wiki/Unity-Tips): General purpose tips that will be useful for any unity project.
- [**API**](https://github.com/Deaadman/ModComponentSDK/wiki/API): Detailed documentation of the various components, behaviours and blueprints.