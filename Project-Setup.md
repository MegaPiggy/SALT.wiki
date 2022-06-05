# Introduction
Once you have an IDE setup, and SALT installed on an instance of Smol Ame, you're ready to create your first mod!

## Creating the project
**If you already have a project you can skip to the section [Setting up the project](https://github.com/MegaPiggy/SALT/wiki/Project-Setup#setting-up-the-project)**

The first step in creating a mod is creating a **.NET Framework Class Library for C#** Project

![.NET Framework Class Library](https://camo.githubusercontent.com/a1364e56f282b127fa2259f22d1ee6cf02515a2b93098bcade96152b30166718/68747470733a2f2f692e696d6775722e636f6d2f735a4d306b41772e706e67)

Next, give your project a name and set it to target **.NET Framework 4.8** (if this option is not present, make sure you selected .NET Framework Class Library for C# when creating your library, and not .NET Core or .NET Standard, and not for Visual Basic)

![.NET Framework 3.5](https://i.imgur.com/cizcYkk.png)

## Setting up the project
Once you have your class library project targeting .NET 4.8 you can start setting it up for modding.

### Importing the references
The first step is importing all the DLLs that are required for mod development In the solution explorer on the right side of the screen, you'll find an option called References

![References](https://camo.githubusercontent.com/591476de39efb442c655725effe8cd67e7c5cb37b370f7f64ab95b8ba954d107/68747470733a2f2f696d6775722e636f6d2f656c764168716f2e706e67)

Right click on this option and click Add Reference...

![Right click on references](https://camo.githubusercontent.com/4564f525b9748c006a68dbeb57f09d8c7a696fe3df32f8d8563b9b62c423b387/68747470733a2f2f696d6775722e636f6d2f79537a416e55722e706e67)

Once you get to this menu select the Browse... option in the bottom right corner

![Browse](https://camo.githubusercontent.com/0e05a5696c8b1163cdfbdc35b360efa403adc8851b13df6b6f662104ebb21c60/68747470733a2f2f696d6775722e636f6d2f6a5048556c51462e706e67)

The DLLs you will need are located in <smol ame game folder>/SlimeRancher_Data/Managed as well as <smol ame game folder>/SALT/Libs and they include, Assembly-CSharp_old.dll (NOT Assembly-CSharp-firstpass.dll or Assembly-CSharp.dll), SALT.dll (Don't mind the old photos, SAL was the old name for the loader), 0Harmony.dll and any UnityEngine DLLs you'll need for your mod (We'll start with UnityEngine.CoreModule.dll for now)

![Managed](https://i.imgur.com/ZFdEKSQ.png)

![Libs](https://i.imgur.com/1Q2xFBy.png)

### Setting up the modinfo.json
Now that you have the correct DLLs imported it's time to make the file that allows SALT to recognize your mod as a mod. This file is known as the **modinfo.json**

To create a modinfo.json, right click on your project in the solution explorer and select **Add->New Item...**

![Add Item](https://i.imgur.com/YfWnDFW.png)

Next, it'll ask you for the name and type of your new item. Make sure you select Text File and set the name to modinfo.json (make sure the extension is .json and not .txt)

![Create New File](https://camo.githubusercontent.com/0798f49312f124af5b06fc62573b69ae94b4044773da3feee50ac4190c070bc0/68747470733a2f2f696d6775722e636f6d2f736f4e6d6638612e706e67)

As evidenced by it's name, the modinfo.json uses the **JSON File Format** which means you need to use JSON syntax when filling it out Here's a sample modinfo.json: ![Sample modinfo](https://i.imgur.com/HlETkKD.png)

If you'd like to copy and paste it as a template, it can be found right here (NOTE: DO **NOT** PUT COMMENTS IN YOUR FINAL MODINFO.JSON (comments are the // prefixed strings after each entry)):
```json
{
  "id": "myfirstmod",
  "name": "My First Mod", 
  "author": "MegaPiggy", 
  "description": "This is the first mod I have ever made!", 
  "version":  "1.0" 
}
```
After you've filled out your modinfo.json to your liking, save it, and select it in your solution explorer. At the bottom of the solution explorer, you'll find a bunch of information about the file, as well as an option that reads, **Build Action**, click on it and select **Embedded Resource**. This will make the C# compiler include your modinfo.json in your mods final .dll, and allow it to be recognized by SALT

![Setting modinfo Build Action](https://i.imgur.com/A7hkUaV.png)

Creating the ModEntryPoint
Your first mod is almost ready to run! But first you need to create an entry point for your mod to start execution at. SALT provides an abstract class for this called ModEntryPoint in the SALT namespace. SALT will auto-detect a class extending ModEntryPoint and run the code found in certain methods inside it, PreLoad, Load, and PostLoad

![PreLoad](https://i.imgur.com/rumaRYJ.png) ![Load](https://i.imgur.com/dFpEiU0.png) ![PostLoad](https://camo.githubusercontent.com/8236cf1a806b165a1d152adc2fb42f4da279dec765e77defe94a98dc1caeeb1a/68747470733a2f2f696d6775722e636f6d2f306e70316f344e2e706e67)

The sample mods ModEntryPoint code can be found here:

```csharp
using SALT;
using HarmonyLib;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;
using UnityEngine;

namespace MyFirstMod
{
    public class Main : ModEntryPoint
    {
        // THE EXECUTING ASSEMBLY
        public static Assembly execAssembly;

        // Called before MainScript.Awake
        // You want to register new things and enum values here, as well as do all your harmony patching
        public override void PreLoad()
        {
            // Gets the Assembly being executed
            execAssembly = Assembly.GetExecutingAssembly();
            HarmonyInstance.PatchAll(execAssembly);
        }


        // Called before MainScript.Start
        // Used for registering things that require a loaded gamecontext
        public override void Load()
        {

        }

        // Called after all mods Load's have been called
        // Used for editing existing assets in the game, not a registry step
        public override void PostLoad()
        {

        }

        // Called when the reload command/button is used
        // Configs are reloaded right before this.
        public override void ReLoad()
        {

        }

        // Called when the game is exited
        public override void UnLoad()
        {

        }

        // Called every frame, if ModLoader.CurrentLoadingStep equals LoadingStep.FINISHED
        public override void Update()
        {

        }

        // Called every fixed frame-rate frame, if ModLoader.CurrentLoadingStep equals LoadingStep.FINISHED
        public override void FixedUpdate()
        {

        }

        // Called every frame after all mods' Update functions have been called, if ModLoader.CurrentLoadingStep equals LoadingStep.FINISHED
        public override void LateUpdate()
        {

        }
    }
}
```
You can use it as a template for your ModEntryPoints (completely replace the text in Class1 with this, and rename Class1.cs to Main.cs)

### Building and Testing
Once you have your modinfo.json and your ModEntryPoint, it's time to build and test your mod! To build a project in visual studio you can click on the Build tab at the top of the screen and select **Build Solution**

![Build Solution](https://camo.githubusercontent.com/da0b26e7d1acec539f4ad9f62321ea0a53b3f0031c6117911a253e4d4e51bf41/68747470733a2f2f696d6775722e636f6d2f54464e4b756c692e706e67)

If you did everything correctly, you should see **Build Succeeded** at the bottom of your screen

![Build Succeeded](https://i.imgur.com/8JMLK4r.png)

To access the results of your build, right click on the project, select **Open Folder** in **File Explorer**

![Open Folder](https://camo.githubusercontent.com/8e925de6bc62eff272ee035763518b1aa7632c6ea9f1047ea59ed579d66d3801/68747470733a2f2f696d6775722e636f6d2f594737705944392e706e67)

and navigate to ``bin/Debug`` In there, you should see your compiled mods DLL, in this case called MyFirstMod.dll as by default the output DLL has the same name as the name of your mod project.

Now, to test your mod, simply drag and drop the dll into your ``SALT/Mods`` folder, and start the game.

Then congratulations! You just made your first mod for SALT! To make it do something, read the rest of this wiki.

Happy modding