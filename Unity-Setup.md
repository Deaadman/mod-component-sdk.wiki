This guide is designed to assist you with the setup of the ModComponent SDK in your Unity environment, enabling you to create `.modcomponent` mods efficiently.

## Preparing Unity Environment
To ensure a smooth setup, begin by preparing your Unity environment as follows:

### Step 1: Pre-Requisites
You need to ensure the following below are installed before launching Unity.
1. **Installing Git**:
   - **Download**: Go to [Git download page](https://git-scm.com/downloads) and download the latest release of git.
   - **Install**: Execute the installer and follow the on-screen instructions.
   - **Reboot**: After installing, you _must_ reboot your computer in order for Unity to recognise Git's path.

### Step 2: Setting up Unity
You need to download and install specific versions of Unity and its Hub.
1. **Unity Hub**:
   - **Download**: Go to [Unity Hub download page](https://unity.com/download) and download the Unity Hub installer.
   - **Install**: Execute the installer and follow the on-screen instructions.
2. **Unity Version**:
   - **Install Unity 2021.3.16f1**: Use this link `unityhub://2021.3.16f1/40eb3a945986` in a new browser tab, which will prompt Unity Hub to install this specific version.

### Step 3: Creating a New Unity Project
With the correct Unity version installed, proceed to create a new project.
1. **Initiate Project**:
   - **Access Unity Hub**: Open Unity Hub and click the 'New Project' button.
   - **Project Details**: Select the `3D (Core)` template ensuring the version is set to `2021.3.16f1`.
   - **Finalize**: Name your project, choose its location, and hit 'Create project'.

## Installing ModComponent SDK

### Step 4: Package Installation and Configuration
The ModComponent SDK requires specific packages to function correctly.
1. **Accessing Package Manager**:
   - Navigate in Unity to "Window" > "Package Manager".
2. **Installing Required Package**:
   - Change to 'Packages: Unity Registry' in the Package Manager.
   - Search for "Addressables" and click "Install".
3. **Setting Up Addressables**:
   - Go to "Window" > "Asset Management" > "Addressables" > "Groups".
   - Click "Create Addressables Settings".
4. **Importing SDK Package**:
   - Return to "Window" > "Package Manager", click the plus icon, then 'Add package from git URL'.
   - Input `https://github.com/Deaadman/ModComponentSDK.git` and select 'Add'.

> [!NOTE]
> Follow these steps carefully to ensure a successful setup of the ModComponent SDK in your Unity environment.

## What Next?

### Step 5: Workspace Information & Unity Tips
Below are some resources you can refer to for setting up your Unity environment for modding, or tips which may be useful while modding.
- [**Workspace Information**](https://github.com/Deaadman/ModComponentSDK/wiki/Workspace-Information): An information guide which introduces you to the various assets and tools that come along with the ModComponent SDK.
- [**Unity Tips**](https://github.com/Deaadman/ModComponentSDK/wiki/Unity-Tips): General purpose tips that will be useful for any unity project.