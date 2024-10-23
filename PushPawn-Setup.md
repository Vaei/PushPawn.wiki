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