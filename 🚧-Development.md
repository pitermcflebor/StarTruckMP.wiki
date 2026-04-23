# How to start developing this mod

I'm using JetBrains Rider as IDE, probably everything will work on any other IDE like VS Community or VS Code. I fully recommend using Rider as it has a built-in dll decompiler which has helped me a lot on the development.

1. Clone this repository.
1. Open the .sln with your preferred IDE.

> [!NOTE]
> To fix the references missing, I've created a user environment variable named `StarTruckBepInEx` pointing to `[root_game]/BepInEx/`.<br/>
> I referenced some DLLs that are 'decompiled' inside the interop folder.