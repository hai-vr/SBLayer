# SBLayer

*SBLayer* is an experimental editor-only package that can be used in [*Basis Framework*](http://basisvr.org/) projects that allows executing Soba and *UdonSharp* scripts (including *UdonSharp 1.2*) inside the *Basis Framework*, without any modification to the *Basis Framework*, meaning the worlds or props can run on the Steam version of *Basis Labs* too.

## How does it work?

*SBLayer* does not know anything about *Udon assembly* nor whatever *Soba* produces, and it does not need to. Instead, during builds, it looks at the CIL bytecode produced by the regular (non-UdonSharp non-Soba) compilation process that Unity normally does, and then edits that CIL bytecode to target Basis functions and components instead.

This results in Cilbox-compatible CIL bytecode that is then passed to the Cilbox component, which then runs in the Cilbox VM which is shipped in the *Basis Framework* by default.

Materials are also converted from BIRP to URP as part of that build process.

Application-specific components are converted to Basis at build time; *SBLayer* does not require any modification to the Basis client to function, as those application-specific components do not exist in the built BEE file nor at runtime.

## Current props being tested

The following props are currently being used for testing:

- [**Another Goban** by bdunderscore](https://bdunderscore.booth.pm/items/8935685) (MIT)
  - Current issues:
    - Raycast UI interaction is conflicting with the interaction with the tablet itself.
    - Due to a possible oversight in Cilbox itself, *OnTriggerStay* is executed millions of times during the first frame, despite *Another Goban* not declaring any *OnTriggerStay* method.
- [**EmyChess** by emymin](https://github.com/emymin/EmyChess) (GPL-3.0)
  - Current issues: The function of desktop mode looks suspicious, but has not been verified for parity with VRC.
- [**BigDeckIsBackInTown** by MMMaellon](https://github.com/MMMaellon/BigDeckIsBackInTown) (MIT)
  - Current issues:
    - **UdonTask** cannot be cleanly ported to Basis as it relies on a *OnAudioFilterRead* hack. Implementation is replaced by the CIL editing process.
    - At this time of writing, the *Basis Framework* provides no built-in way to know which hand is grabbing which item.
    - Cards cannot be dropped.
- [**UShogi** by jiray-yay](https://github.com/jiray-yay/UShogi) (GPL-3.0)
  - Current issues: Shader fails to convert due to SPS-I issue (draws on only one eye).
- [**Luminous Oasis** by LuRa/QuickBrown Design Studio)](https://lura.booth.pm/items/8148275) (Proprietary)
  - Current issues:
    - Host can get stuck at spawn if the VIP card was left inside the restricted room after leaving.
    - UI interaction panel sliders are not cleanly interactable.
    - Transparent mirror behavior does not match the original.
    - Underwater swimming crashes due to AudioFilter called being marked as "contraband" by Cilbox.
- **VRWare** by Haï~ (Proprietary)
  - Current issues:
    - "Climb" minigame is not functional.

## Important note about licensing

Many UdonSharp items created by the community explicitly state in its license terms that the item cannot be used outside of the platform it was originally designed for. Before importing a prop to Basis, please make sure you check the licensing terms of the items themselves.

For example, many implementations of Riichi mahjong tables happen to contain such a restriction.

### Compliance with GPL-licensed items

If you use this system on a non-Basis prefab that is released under a GPL license (for example, *EmyChess*), and you redistribute it, due to the terms of the GPL, you are probably required to provide the source code of *SBLayer* itself, as parts of *SBLayer*'s compatibility layer end up bundled with the compiled CIL bytecode.

## Usage

### Adding the item to the scene

- Add your non-Basis prefab to your scene.
- Your non-Basis prefab will appear pink due to missing shaders. At this stage, **this is normal**, do not attempt to fix this yourself for the time being.
- If you haven't done it already, add a floor to your scene at Y=0, so that you don't fall off the world when you spawn.
- Enter Play Mode, see instructions below.

### Entering Play Mode

By default, when you start Basis, you spawn in singleplayer mode. Network initializes when you join a server, after which point you are in multiplayer mode.

Items that use *SBLayer* **cannot execute in singleplayer mode**.

In order to test items that use *SBLayer*, you need to start Local Hosting after you spawn; because of this *SBLayer* provides a way for you to automatically enter Local Hosting when you enter *Play mode*.

### Destructive edits

If you have followed this guide until now, you have done a **non-destructive** prefab insertion into the scene. This means that you are able to update the prefab to a new version of that prefab without needing to modify anything after it updates.

However, that method leaves the prefab ugly in the scene as it is pink with a broken shader.

You can destructively edit the prefab in the following way:
- Add a **SBLayer** component to the root of the prefab.

Except for "Edit materials", it is not recommended to do the other actions.

#### Edit materials

Materials in the scene are pink because the BIRP shaders do not work in URP. By default, they are replaced when entering Play Mode or when building.

Click the **Convert materials** to permanently replace the existing materials with URP versions of them.

Doing this will prevent *SBLayer* from converting the materials next time on that prefab.

#### Edit GameObject layers

When you insert a prefab in the scene, the GameObject layers still use the ones from the source application, which are not Basis layers. By default, they are swapped when entering Play Mode or when building.

It is recommended to keep them that way. However, if you really want to, click the **Convert layers** to permanently replace the layers with Basis layers.

Doing this will prevent *SBLayer* from converting the layers next time on that prefab.

#### Edit Animation Clips

If your prefab uses Animators, they may target components or animate material properties that will not exist in the converted version. By default, they are replaced when entering Play Mode or when building.

It is recommended to keep them that way. However, if you really want to, click the **Convert animator clips** to permanently retarget Basis components and URP material properties.

Doing this will prevent *SBLayer* from converting the animations next time on that prefab.
