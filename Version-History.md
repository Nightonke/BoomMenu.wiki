What's more for every version?

#### V2.1.1
1. Add an exception-protect to the bug [issue 134](https://github.com/Nightonke/BoomMenu/issues/134).
2. Expose the 'button' layout of boom-button for [issue 117](https://github.com/Nightonke/BoomMenu/issues/117).
3. Boom-button is able to access from builder.
4. Orientation-adaptable for [issue 147](https://github.com/Nightonke/BoomMenu/issues/147).

#### V2.1.0

1. Support [customize numbers and positions](https://github.com/Nightonke/BoomMenu/wiki/Custom-Position) of pieces and boom-buttons.
2. Support [draggable](https://github.com/Nightonke/BoomMenu/wiki/Attributes-for-BMB-or-Pieces-on-BMB#for-draggable-bmb).
3. Support [fade-views](https://github.com/Nightonke/BoomMenu/wiki/Fade-Views) on BMB.
4. Support [3D animations](https://github.com/Nightonke/BoomMenu/wiki/Other-Animations-Attributes-for-Buttons#3d-animation) of boom-buttons.
5. Correct some orders of piece-placing and button-placing. Now pieces and boom-buttons are placed from left-top to right-bottom.
6. Support [auto-boom and auto-boom-immediately](https://github.com/Nightonke/BoomMenu/wiki/Control-BMB) of BMB, which is helpful when BMB is supposed to boom at start-up.

#### V2.0.9
1. Now BMB supports to dynamically change contents in boom-button even when they're already boomed out.
2. Optimize the structure of builder with generic types.
3. Add methods to set text color with resource of color.

#### V2.0.8
1. Delete the blank after the enum of button place enum of ham button.
2. Fix a little bug of inclined distance of pieces.
3. Add a toolbar example of BMB.
4. Support square buttons base on the simple circle/text inside circle/text outside button.  
 [Square Simple Circle Button](https://github.com/Nightonke/BoomMenu/wiki/Simple-Circle-Button#square-button)  
 [Square Text Inside Circle Button](https://github.com/Nightonke/BoomMenu/wiki/Text-Inside-Circle-Button#square-button)  
 [Square Text Outside Button](https://github.com/Nightonke/BoomMenu/wiki/Text-Outside-Circle-Button#square-button)  
5. Support piece corner radius.
6. Support change boom buttons' content(image, text and sub-text) dynamically.  
 [Change Boom Button Dynamically](https://github.com/Nightonke/BoomMenu/wiki/Change-Boom-Buttons-Dynamically)

#### V2.0.7
1. Now BMB is able to work in battery saver mode(duration of animations is set to zero).

#### V2.0.6
1. delete allowBackup attribute in AndroidManifest.xml of BMB module.

#### V2.0.5
1. Update build sdk version to 25.
2. Try to fix bug "Different effects by the HamButton".
3. Try to fix bug "App Crashes on click".

#### V2.0.4
1. Optimize some animations.
2. Add some methods for builder to set color by resource. Check the wiki of boom-buttons for details.
3. [Now you can re-boom BMB by clicking back-button](https://github.com/Nightonke/BoomMenu/wiki/Click-Event-and-Listener#re-boom-bmb-when-back-button-is-clicked).
4. Adjust some default values.

#### V2.0.3
1. Fix some bugs in low android system.

#### V2.0.2
1. Now the colors of boom-buttons and pieces are able to be different. Use `builder.pieceColor(Color.WHITE)` to set the color of piece. BMB will do a color-transform animation for every boom-button whose piece-color and button-color are different. Check the [Action Bar Gif](https://github.com/Nightonke/BoomMenu/blob/master/Pictures/actionbar-example.gif) and [Share Gif](https://github.com/Nightonke/BoomMenu/blob/master/Pictures/share-example.gif) in README and first page of wiki to see the effect.
2. Fix some bugs.

#### V2.0.1
1. [State-getter](https://github.com/Nightonke/BoomMenu/wiki/Click-Event-and-Listener#state-of-bmb) for BMB.
2. Now BMB has click-effect in action-bar/list-view/recycler-view.
3. Now boom-buttons of BMB are not able to click at the same time.

#### V2.0.0
The whole start.