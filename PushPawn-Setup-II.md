# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This section involves setting up the abilities
> <br>The final step!

> [!NOTE]
> If you were to PIE now, PushPawn would run if setup correctly
> <br>But... nothing would happen! Because it will be looking for the wrong trace channel

# Plugin Content
Open your content browser, if you can see "Plugins" folder then move onto the next step.

In the far right corner click "Settings" and then enable "Show Plugin Content"

![UnrealEditor-Win64-DebugGame_2024-10-24_16-01-55](https://github.com/user-attachments/assets/80def6d2-a904-4dae-9bd2-1b058a03d3e5)

Now you should see the "Plugins" folder and can also select the "PushPawn Content" folder.

> [!TIP]
> If you can see "Plugins" folder but not "PushPawn Content" folder, then the plugin has probably been installed to engine
> <br>Back in the "Settings" menu, also enable "Show Engine Content", and now "PushPawn Content" should show appropriately under "Plugins"

# Scan Ability
You have a choice to make, you can either modify `GA_PushPawn_Scan` directly, and ensure that you will have to discard your changes any time you update PushPawn, or you can take the _highly recommended_ step and subclass it. This guide assumes you will subclass it.

Right-Click on `GA_PushPawn_Scan` and select "Create Child Blueprint Class". Rename it what you like. I will name it `GA_PushPawn_Scan_Example`.

![UnrealEditor-Win64-DebugGame_2024-10-24_16-04-45](https://github.com/user-attachments/assets/cc521ec7-0d2f-44ec-8620-4ccd6ac9550a)

Move it out of the "PushPawn Content" folder to an appropriate folder in your own project.

Open `GA_PushPawn_Scan_Example`, expand `ScanParams` and change `TraceChannel` to `PushPawn`.

# Push Ability
Deriving the `GA_PushPawn_Action` ability is entirely optional.

For the purpose of this guide, we will derive it as `GA_PushPawn_Action_Example` for consistency with the Scan ability, but not change any properties.

> [!TIP]
> This can be derived to add further functionality or change parameters.

## Assign New Abilities
Open your Character Blueprint

Assign `GA_PushPawn_Scan_Example` to `PushPawnScanAbility`

Assign `GA_PushPawn_Action_Example` to `PushAbilityToGrant`

# Success!
You're all done! Try it out.

> [!TIP]
> And see the next guide if it doesn't work...