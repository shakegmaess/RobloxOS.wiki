# Setting up the environment
All RobloxOS versions come with the Development Environment version that is completely striped out of unnecessary stuff to start developing. <br/>

The DE comes with a template app called "App1" that you can use as base for your apps.

![Location of the App1 app in the Roblox Studio explorer](https://github.com/user-attachments/assets/49e4c8a7-935e-4c54-9564-688498034c28)
> Location of the App1 app in the Roblox Studio explorer

> [!IMPORTANT]
> Using the DE is crucial for starters or just for testing apps,
> and even though DE is made for developing, you still need to prepare a few things to start making your own app. <br/>

You need to move the App1's appFrame to the Desktop frame or the ForegroundApps frame

![image](https://github.com/user-attachments/assets/2d3fa0db-075f-4146-b523-37022311167f) <br/>

> Original App1 location

![image](https://github.com/user-attachments/assets/975217e8-ad10-4ecd-9cb2-18afb6fe6599) <br/>
> New moved App1 location

![image](https://github.com/user-attachments/assets/e3dfc9fa-a1ac-49ca-a05a-25d915844c62)

> App1 appFrame

With all the preparation done, the next thing we need to address is...

# The app's structure
All apps within RobloxOS that use the `UniversalRoxArch` **must** follow a similar structure as this...

![image](https://github.com/user-attachments/assets/2c996489-9225-4c7b-a2aa-4debd06bd0b8)
> App1 file structure

> [!WARNING] 
> You _can_ change this structure but the following ___can't___ be changed:
>
> * AppScript
> * IsFocused
> * AppIcon
> * UIScale
> * SourceFile

The App1 template comes with the `Usable Area` [`Frame`](https://create.roblox.com/docs/reference/engine/classes/Frame) instance but it is completely optional.

With that the environment is completely prepared for developing apps. And now we need to worry about...
# The Scripting
You can script your app how you want but its recommended to use a [`LocalScript`](https://create.roblox.com/docs/reference/engine/classes/LocalScript) that enables other scripts if you have more than one script controlling the app.
How you should do is on the first line of the `AppScript` script, and put `script.Parent.YourScript.Enabled = true` and leave your script disabled by default. This prevents the script from running when the app is on its closed state in the Apps folder

### Using the system's api