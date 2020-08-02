* [Overview](#overview)
* [PyTK](#pytk)
  * [extra layers](#extra-layers)
  * [Image Layers](#image-layers)
    * [Offsets](#offsets)
    * [AutoScroll](#autoscroll)
    * [Parallax](#parallax)
  * [draw conditions](#draw-conditions)
  * [@WaterColor](#watercolor)
  * [@Color](#color)
  * [Background Color](#background-color)
  * [Opacity](#opacity)
  * [highres textures](#scaleup)
  * [Lua Scripts](#lua-scripts)
* [PyTK + TMXL](pytk-tmxl)
  * [additional tile actions](#additional-tile-actions)
    * [Game](#game)
    * [LoadMap](#loadmap)
    * [Lock](#lock)
    * [Lua](#lua)
    * [Say](#say)
      * [Say Dwarvish](#say-dwarvish)
    * [SwitchLayers](#switchlayers)
      * [SwitchLayers with tile ranges](#switch-layers-with-tile-ranges)
    * [conditional tile actions](#conditional-tile-actions)
    * [custom tile actions](#custom-tile-actions)

## Overview

PyTK and TMXL both offer various passive features for maps, which require only that the mod providing the feature be installed. A "passive" feature here from TMXL could be used in a map loaded by Content Patcher or SMAPI as long as TMXL is installed, for example, and does not need to be in a TMXL pack specifically.

This allows mappers to do things like add additional layers, change the color of water in a location, or use image layers with parallax effects in their maps, while still using their framework of choice for loading their map.

## PyTK
### extra layers
Additional layers you add with a map editor (such as Tiled) are not normally rendered in game. A new layer property is enough to make it appear as long as PyTK is installed, without additional side effects if PyTK is absent.
* [Create your additional layer](https://cdn.discordapp.com/attachments/340622032456777731/735703791990472745/unknown.png). It can be named whatever you like, be in any order, and does not need a corresponding object layer if you don't want to make one.
* [Add a new property to the layer](https://cdn.discordapp.com/attachments/340622032456777731/735705864673165382/unknown.png) called either `DrawAbove` or `DrawBefore`, with the value being the name of the layer you want yours to drawn above or before. 

[Here's an example](https://cdn.discordapp.com/attachments/340622032456777731/735705043222790194/unknown.png) that will be drawn between the Back and Buildings layer. (Remember that this is not because of the position of the layer in the list on the right, which is just for viewing how it will look in-game. The property is what determines the order.)

#### Image Layers

##### Offsets
##### AutoScroll
##### Parallax

#### draw conditions
If you only want your new layer drawn sometimes and not all the time, you can tell PyTK to only render it once certain requirements are met. It just takes one more new property called `DrawConditions`. It accepts all [event preconditions](https://stardewvalleywiki.com/Modding:Event_data#Event_preconditions), and can also use Lua conditions if needed. [Here's an example](https://cdn.discordapp.com/attachments/340622032456777731/735709440929693786/unknown.png) of a layer that's drawn underneath the Back layer, but only if you've married Abigail. See [conditions]() for a more detailed breakdown of possible conditions in PyTK-based mods. (aka TODO)

### @WaterColor
Mappers are not normally able to change the tint of water tiles without editing a water overlay in LooseSprites. Even then, the way they are mixed may give a result you didn't intend and lead to some trial and error. `@WaterColor` is a map property that lets you change the color of all water tiles for a specific map.
* [Add a new map property](https://cdn.discordapp.com/attachments/340622032456777731/735711853904396369/unknown.png) to your map.
* [Name it](https://cdn.discordapp.com/attachments/340622032456777731/735716994594373672/unknown.png) `@WaterColor` and make sure its type is set to `color`<sup>[1](#1)</sup>. The default is `string` which is not what we want, here. You should end up with one that has a value of `Not set`.
* Click the `...` next to `Not set` to pull up a [color picker menu](https://cdn.discordapp.com/attachments/340622032456777731/735717518538309732/unknown.png), and click the color you want, then click OK. 
The result will look different depending on  how it mixes with your underlying water sprites. Check out the difference between [vanilla spring water, light pink tint](https://cdn.discordapp.com/attachments/340622032456777731/735720490181722152/unknown.png) and [vanilla spring water, deep red tint](https://cdn.discordapp.com/attachments/340622032456777731/735720768691765348/unknown.png) for examples. 

### Color
Layers and tiles can be tinted, too. Add a new layer or tile property called `@Color` of the `color` type, then use the color picker to choose how you want it tinted. (todo add screenshots)
### Background Color
[Background Color](https://cdn.discordapp.com/attachments/483783871423315983/734285535786303488/backcolor.JPG) is a standard map property in Tiled that can be read by PyTK. It changes the color you see past map boundaries or under transparent/missing tiles.
### Opacity
### ScaleUp
PyTK allows you to use higher resolution textures for things that would otherwise need to be a fixed size, just by adding a `json` file next to the `png` you want to use. If your `png` is called `mytilesheet.png`, then your `json` file should be named `mytilesheet.pytk.json`. An example:  
```js
{
  "Scale": 4,
  "Animation":
  {
    "FrameWidth":64,
    "FrameHeight":64,
    "FPS":20
  }
}
```
Here's a [sample-pack](https://cdn.discordapp.com/attachments/156109690059751424/721430941674897478/CP_Vanilla_Map_Overrides.7z) that uses Content Patcher to edit the trees in `spring_outdoorsTileSheet` to replace them with higher resolution ones provided. It only uses `Scale` inside the json, because it's not animated.  
(TODO: replace sample pack with one specifically for that)
### Lua Scripts
## PyTK + TMXL
### additional tile actions
TMXL adds several new tile actions you can use in your maps. Unless otherwise specified, they also work as `TouchAction`s.
#### Game
Calls a vanilla tile action. Occasionally useful to make an otherwise vanilla action conditional, which only works with custom actions.
*Usage*: `Action`|`Game Warp 76 9 Mountain`
#### LoadMap
Warp the player to a map at the specified coordinates. NPCs will not use this for pathing.
*Usage* `Action`|`LoadMap Name X Y`
#### Lock
Invokes the tile action specified by a `Success` property if the active object is a specified amount (at minimum) of the specified object ID. Requires further properties on the same tile:  
**Success** Action triggered when using the right object in at least the right amount  
**Failure** Action triggered when using the wrong object or not enough  
**Default** Action triggered when holding no object 

*Usage*:  
`Action`|`Lock 5 388 [persist] [recall]`  
`Default`|`Say Default` (show text 'default' when no object is in hand)  
`Failure`|`Say Failure` (show text 'failure' when either the active object is not the correct item, or there is not enough of it)  
`Success`|`Say Success` (show text 'success' when you're holding at least the required amount of the right item, and remove that number - in this case 5 pieces of wood)  
`recall`|`Say recall` (optional - show text 'recall' every time you click on it after the initial success. persists through game reload)  
(Note that `Say` is used here just as an example - you can trigger any tile action at any stage, including custom ones.)
#### Lua
#### Say
*Usage*: `Action`|`Say your text here`
##### Say Dwarvish
*Usage*: `Action`|`Say Dwarvish your text here`
#### SwitchLayers
*Usage*: `Action`|`SwitchLayers Layer1:Layer2`
##### SwitchLayers with tile ranges
`SwitchLayers Layer1:Layer2:14:17`
Switches only the specified Tile between layers x:y

`SwichLayers Layer1:Layer2:1-5:5-7`
Switches the specified Area between layers x1-x2:y1-y2

SwitchLayers Actions can be combined by just writting them one after the other exp: 
`SwitchLayers Buildings:BuildingsOpen:4:6-9 Buildings:BuildingsOpen:9:5 Front:FrontOpen:4:6-9 AlwaysFront:AlwaysFrontOpen:4:6-9`
#### conditional tile actions
#### custom tile actions
##### 1
*Tiled will not allow you to save your map as a tbin if you use the color property. If for some reason you can't use the more fully featured tmx format, you can instead add this property as a string, then write your color in hex using either #RGB or #ARGB format. (Example: `#86000` or `#C786000` for a red color.)*