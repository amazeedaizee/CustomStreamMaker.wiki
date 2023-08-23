**This section will focus on importing already-made custom animations and sprites for the program. This is for those who haven't really used Unity before.** 

Before you start this section you will need:

- Sprites for your animation **(they have to be 348x227 or a size using that same ratio)**
- [Unity 2021.2.1f1](https://unity.com/releases/editor/whats-new/2021.2.1) currently installed
- Knowing how to click buttons
- Knowing how to drag things using the mouse cursor

## Opening Unity

First, open up a new project in Unity using the 2D Core on version 2021.2.1f1 (or open a pre-existing one if you have it already).

![image](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/670e1860-f8ff-49d3-917e-a7b1cde3083a)

Your starting window should be this:

![2023-08-22 (4)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/20be83f3-b37a-453b-87c7-4c563ab9c7f7)

## Creating The Animation Clip

After creating the project, go to the Game Object section on the Menu Strip, and click on UI > Image. A white square with a Canvas should now spawn on the hierarchy and in the scene. The game uses Images for its Animation Clips, so that's why we have to use an Image object rather than with something like Sprites.

**(Note: The Image object would appear bigger than the screen, so either use the middle-wheel scroll or hold Alt & Right-click drag the mouse to zoom out the scene, or edit the Image object's width and height in the Properties menu.)**

![2023-08-22 (5)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/aa9697ea-87b1-41c0-9256-3e0fd2fc31d4)

Next, right-click on the Assets area and click Create > Animation. An animation clip should now be included in your Assets. Turn on "Loop Time" if your animation is meant to be looped over and over.

![2023-08-22 (6)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/67695418-9321-4021-bbcb-72800659c360)

Then, drag the Animation Clip asset to either the Image object on the scene or in the hierarchy, now when this happens, an Animation Controller will also spawn into your Assets, and the Animator property is added to your Image under Properties.

![2023-08-22 (7)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/b1d901f3-8d4e-47d9-8926-1c51075a3e23)

When double-clicking on the Animation Clip asset, it won't be editable until the Image object is also selected. Then, add a new property to the Animation: Image > Image.Sprite. You can add keyframes by inputting the frame number and pressing "Add Keyframe" (the diamond with the plus sign)

![2023-08-22 (8)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/3480ff5e-38f2-48ce-b45a-1982a7b9c5e7)

You now have a proper Animation Clip attached to the Image. Though, it's pretty useless without any Sprites attached to it.

## Importing Sprites

Place the new Animation Clip (and the Controller if you want) in a new Folder, named the same as the name of your animation. Then rename the animation clip to the name of your animation. You can then drag your individual Sprite images (pngs, jpgs, etc) from the File Explorer into the Assets area, right into your newly created folder.

![2023-08-22 (9)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/661a0fdc-a09d-4b7c-ac09-77bdfd3c12e7)

The properties of each sprite should match this: 

![2023-08-22 (11)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/9cd0d915-4410-45b7-83fc-6b294be61432)

### Important

**Make sure your Sprites contain the name of the Animation Clip, and does not contain the name of any existing animations in the game.** This is important since the program searches for previews based on the Sprite's name in relation to the Animation Clip name. (i.e. Clip name: "stream_ame_dance", Sprite name: "stream_ame_dance1" or "stream_ame_dance_1").

## Using Sprites In The Clip

You can now either edit existing keyframes or add new ones by dragging the selected sprite into the Keyframe Timeline. Now, when moving the timeline around, you might notice the image stretching the sprite. You can fix this by enabling "Preserve Aspect" in the Image's properties.

![2023-08-22 (12)](https://github.com/amazeedaizee/CustomStreamMaker/assets/131136866/90c18cdf-a91f-4c09-aac4-7d155232b4db)

To preview your animation, press the Play button in the Animation window. Make sure to save when you feel like your animation is done!

## Conclusion

This section only offers how to create animation clips in Unity for the purpose of using them to make custom streams in the Custom Stream Maker.

You can click [here](https://github.com/amazeedaizee/CustomStreamMaker/wiki/Exporting-Custom-Animations-from-Unity) to know how to export them out of Unity.