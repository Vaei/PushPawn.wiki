# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This section is required prior to both C++ and BP setup guides
> <br>Ensure you have completed [Setup New Project](https://github.com/Vaei/PushPawn/wiki/Setup-New-Project)

# Install PushPawn
TODO

# Trace Channel
Open Project Settings: Edit ➜ Project Settings

Navigate to: Engine ➜ Collision

Add a New Trace Channel named `PushPawn`, set the `Default Response` to `Ignore`

> [!WARNING]
> Ensure you add a `Trace Channel` and don't accidentally add an `Object Channel` instead

Expand the `Preset` category and double click the `Pawn` preset to change settings.

Change `Pawn` to `Ignore` and change `PushPawn` to `Block`.

> [!IMPORTANT]
> This setting expects all Pawns to use PushPawn
> <br>Otherwise, you may want to change these settings on the Character's Collision Capsule instead
> <br>Or, add an additional preset for them to use

## Optional Camera Channel
> [!TIP]
> For the purpose of this tutorial, I shall also modify the `CharacterMesh` preset to `Ignore` the `Camera` channel
> <br>This stops the mesh blocking the camera

# Network Testing Settings
When setting up PushPawn its important to use latency to simulate a multiplayer environment, if you are making a multiplayer game.

Open the play settings like so:

![UnrealEditor-Win64-DebugGame_2024-10-24_12-54-22](https://github.com/user-attachments/assets/cade9709-99da-4a1e-bd63-582a40a50494)

Scroll down.

Change `Play Net Mode` to `Play As Client`

Check `Enable Network Emulation`

Change `Minimum Latency` and `Maximum Latency` to `60` for both `Incoming Traffic` and `Outgoing Traffic`

> [!TIP]
> This simulates a stable connection far from the server
> <br>While testing with packet loss can be important to ensure corrections are handled appropriately, it would not be suitable while setting up

![UnrealEditor-Win64-DebugGame_2024-10-24_12-57-35](https://github.com/user-attachments/assets/e166d945-42e2-49f2-a2d2-a3b1472855f4)

> [!TIP]
> If you play in editor and press `\` it will open the console, where you can type `stat net` to see your Ping
> <br>The values we chose simulates ~150ms latency

> [!TIP]
> You can use `p.netshowcorrections` to draw visualization capsules when a de-sync occurs