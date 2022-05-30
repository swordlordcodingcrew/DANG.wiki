# Tiled Project
Most game-design in combination with DANG can be done in [Tiled](https://www.mapeditor.org/). The layers in Tiled are exported with the DANG exporter plugin [blit32_exporter.js](https://github.com/swordlordcodingcrew/DANG/blob/master/tools/blit32_exporter.js) to a c++ .h-file. This file should be included in the game project and read / interpreted by the [TmxExtruder-class](https://github.com/swordlordcodingcrew/DANG/blob/master/src/TmxExtruder.hpp) of DANG.

# Layer conventions
The following types of layer are supported in DANG. So as DANG can export the layers according to its type, layer-name convention as follows is used.

Name-property of layers ending with
* "bg" results in a background tile-layer
* "mood" -> background object-layer
* "obj" -> object-layer used for collision detection
* "fg -> foreground object-layer
* "hud" -> HUD
* "paths" -> Path definitions. This layer is not exported as a layer but into the waypoint-structure of DANG
* "waves" -> Wave definitions. This layer is not exported as a layer but into the wavepoint-structure of DANG
* "zones" -> Zone definitions. This layer is not exported as a layer but into the zone-structure of DANG

_Example: property name of layer is **"lvl_1_mood"**. THe layer is exported as a mood-layer._

## Background (tile) layer
### Properties
Type: Tile Layer

Name: your preferred name, ending with "bg"

Visible: True. If false, the layer will not be drawn. The flag can be changed in the code.

## Mood layer

## Object layer

## Foreground layer (optional)

## HUD layer (optional)

## Paths layer (optional)

## Waves layer (optional)

## Dimensions layer (optional)