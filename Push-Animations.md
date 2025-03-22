# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Learn how to play cosmetic animations when pushing

> [!TIP]
> If you want to drive the movement with a montage, [see this section on Custom Action Functionality instead](https://github.com/Vaei/PushPawn/wiki/Custom-Action-Functionality#root-motion-pushed-montage)

> [!WARNING]
> Before continuing you will need a Gameplay Cue setup for [Replicating Visuals](https://github.com/Vaei/PushPawn/wiki/Replicating-Visuals) with both a `Pusher` and `Pushee`

# Setup

Generally you will want a gameplay cue both for getting pushed and for doing the pushing. However, it might not be required, as we pass in both the `Pusher` and `Pushee` to both, it depends if you are OK with playing an animation on a character the Gameplay Cue was _not_ triggered on, and what kind of fidelity you want.

We derive from an existing push ability and trigger the Gameplay Cue like so:

![UnrealEditor-Win64-DebugGame_2025-03-22_18-07-15](https://github.com/user-attachments/assets/cb94f1d0-fa96-4d80-b28b-21c31c773f97)

We create two Gameplay Cues with matching `Gameplay Cue Tag`:

![image](https://github.com/user-attachments/assets/b951746a-96d6-4692-83a8-65d0b7136311)

![UnrealEditor-Win64-DebugGame_2025-03-22_18-08-32](https://github.com/user-attachments/assets/9b037de5-6e91-4a11-ae71-d0496f3f96aa)
