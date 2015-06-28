## Deploying the Code (for testing or for real)

1. Navigate into the forge-1.8-11.14.1.1334-src folder in the Minecraft folder

2. On linux, run ./gradlew build

3. Look in the build folder under libs

4. Take the jar file there (which is the mod) and move it to .minecraft/mods

5. Run the game (with your forge profile)!!!!

### Or put these aliases into your ~/.bashrc
***
For the client:

`alias buildMod='cd ~/Desktop/Minecraft/forge-1.8-11.14.1.1334-src;./gradlew build; cd build/libs; mv modid-1.0.jar ~/.minecraft/mods;'`

Relaunch the game and the mod is good to go for the client!
***
For the server:

`alias buildServerMod='cd ~/Desktop/Minecraft/forge-1.8-11.14.1.1334-src;./gradlew build; cd build/libs; mv modid-1.0.jar ~/.minecraft/mods; cd ~/.minecraft; ./start.bat;'`

This will launch the server in the terminal for you after the mod has been rebuilt!

