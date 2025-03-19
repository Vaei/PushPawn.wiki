# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> When setting up PushPawn we should add latency to simulate a multiplayer environment closer to real-world
> <br>This guide will simulate **~150ms** latency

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
> If you play in editor and press \` it will open the console, where you can type `stat net` to see your Ping
> <br>\` is the non-shift version of `~` commonly found just above the `TAB` key

The values we chose simulates ~150ms latency

> [!TIP]
> You can use `p.netshowcorrections` to draw visualization capsules when a de-sync occurs

# Two-Player Testing
When testing Push Pawn you will generally want two players.

The three highlighted options are important for getting two players in the same world.

![Photoshop_2024-10-24_16-18-56](https://github.com/user-attachments/assets/f2de6b46-aeca-475f-90da-953589e5b521)

> [!TIP]
> You can make an AI instead, even if they do nothing