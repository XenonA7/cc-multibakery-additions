## 0.16.0 (12/17/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw10
### Changes
- Changed door d6 in map g.room-nw9 to use unlock condition maps.coOpDng/nw/g/roomNw10.doorUnlock

## 0.15.1 (12/07/2026)
### New Content
- Completed functionality for map co-op-dng/nw/g/room-nw9 (not decorated)
### Changes
- Deleted maps room-nw1-OLD.json and room-nw4-OLD.json
- The DynamicPlatform in map g.room-nw8 now moves slightly faster
- Added a ScalableProp test to the MBA dev room

## 0.15.0 (12/05/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw8
- Added map: co-op-dng/nw/g/room-nw9 (incomplete)
### Changes
- Overhauled AntiCompressor layout in map g.room-nw7
- Changed door d3 in map g.room-nw4 to use unlock condition maps.coOpDng/nw/g/roomNw5.d2Unlock
- Fixed door unlock WAIT delay in map g.room-nw7 event bounceDone
### Fixes
- Fixed a GlowingLine being on a wrong elevation level in maps g.room-nw2 and g.room-nw3

## 0.14.0 (12/01/2026)
### New Content
- Completed map: co-op-dng/nw/g/room-nw7
- Added ability to sit on table in mba-lobby if XPC is installed and if playing as Triblader2/3/4/5 (singleplayer only)
### Changes
- Deleted unused file "mba-lobby - Copy.json"
- Added BounceBlock base tiles to map tileset co-op-dungeon-outer
- Desaturated the WavePushPullBlock sprite in map style co-op-outer
- Added moving shadow under extendable OLP in map intro-rooms.room-2
- Added jump platform on the left side of g.room-nw2 to handle unintended method of passing through a moving SlidingP
### Fixes
- Fixed missing water tiles behind chest platform in map g.room-nw4
- Fixed missing collision for d1 building in map g.room-nw5
- Fixed layering issues on backside of d1 building in map g.room-nw5

## 0.13.2 (11/21/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw7 (incomplete)

## 0.13.1 (11/18/2026)
### Fixes
- Fixed a missing water tile behind a cliff in map g.room-nw6

## 0.13.0 (11/18/2026)
### General
- Bumped multibakery minimum dependency version to 0.8.12
- Updated mod description in ccmod.json
### New Content
- Added map: co-op-dng/nw/g/room-nw6
- Added effects mba-custom.earthquakeNW6 and mba-custom.hillkatBurrow
- Patched enemies/rhombus/meerkat-car to add a new state and behaviors in which it acts like a proper enemy
### Changes
- Additional decoration for map g.room-nw5
  * Added extra cliff details
  * Added extra ball plants
  * Added stone detailing to left-1 exit
- Added option to spawn rhombus/meerkat-car enemies in map mba-testing

## 0.12.0 (11/14/2026)
### New Content
- Added pvp map: multibakery.pvp.co-op-room-3
- Added map: co-op-dng/nw/g/room-nw5
- Added map editor support for co-op-outer style: \map-editor\map-styles.json
- Added co-op-outer files for fence props and fence scale-props
### Changes
- Added moving shadows under the northeast platforms in map g.room-nw11
- Adjusted door sprites in co-op-outer style to match the back wall color of the co-op-fungeon-outer tileset
- Unified south-facing doorframe sprite color to use dark variant for co-op-outer style
### Fixes
- Added tile gap in wall behind door d2 in map g.room-nw11
- Changed wallY from 0 to 1 for short stone walls in map mba-outdoors (fixes layering issue when player intersects while pulling block)

## 0.11.0 (11/11/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw11
### Changes
- Increased falling platform window from 15 seconds to 30 seconds in map multibakery.pvp.vt-f99
- Improved fire prop alignment in map intro-rooms.room-1
### Fixes
- Fixed glow layering issue on map g.room-nw4

## 0.10.2 (11/10/2026)
### General
- Bumped multibakery minimum dependency version to 0.8.11
### New Content
- Added an interaction to sit on the couch in mba-lobby (thanks to QuieType for the initial concept)
- Implemented platform collapse feature (each one has 1 in 5 chance each pvpBrake) for map multibakery.pvp.vt-f99
### Changes
- Finalized map g.room-nw4
- Updated fence layout in g.room-nw2
- Removed debug switches in map multibakery.pvp.vt-f99
### Fixes
- Fixed OLP1 fire prop alignment in g.room-nw4

## 0.10.1 (11/02/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw4 (unfinished)
### Changes
- Updated README.md section on how to access maps in-game
- Added "red wall" scalableprops to co-op-dng.template
- Deleted map "template - Copy.json"
- Reduced octopus enemy count from 3 to 2 in final wave of g.room-nw3
- Minor decoration adjustment in g.room-nw1

## 0.10.0 (10/27/2026)
### New Content
- Added map: co-op-dng/nw/g/room-nw3
### Changes
- New ice layout for g.room-nw2
- Added reset switch to g.room-nw2
- Reverted room-3 event FightStart to not use "runType" argument
- Tweaked enemy spawn pacing in room-3
### Fixes
- Fixed incorrect X size for AutumnBack layers in map room-nw2
- Deleted unused WaterShadow layer in map room-nw2
- Fixed room-3 event FightCantStart able to trigger when map.counterPost is true

## 0.9.0 (10/24/2026)
### General
- Bumped multibakery minimum dependency version to 0.8.10
### New Content
- Added map: co-op-dng/nw/g/room-nw1
- Added map: co-op-dng/nw/g/room-nw2
### Changes
- Experimental: Added "runType": "CUTSCENE" to FOR_EACH_PLAYER in room-3 event FightStart
- Removed teleporter to Multibakery dev room from Rookie Harbor, moved to MBA dev room
- Disabled the debug WatterBubblePanel in room-3
- Set cameraInBounds true for room-4
- Added a COLD symbol to one of the ground positions in room-4

## 0.8.1 (10/20/2026)
### Changes
- room-3
  * Completed fight functionality, the map is now complete
  * Implemented a safety check for all players being in the arena before the fight can start
  * Added a camera focus event when standing on raised OLP1
  * Changed tmp.fightLevel to map.fightLevel (it now sets this permanently upon first room entry)
  * The "Absent players!" SHOW_AR_MSG is now inside FOR_EACH_PLAYER
  * Added a vanilla-style EnemySpawner to re-populate the arena with enemies after the scripted fight is over
### Fixes
- Fixed Collision(5) layer for west exit in autumn/path-7-1
- Fixed a shadow tiling issue in mba-testing

## 0.8.0 (09/01/2026)
### General
- Added dependency for New Home DLC
- Bumped multibakery minimum dependency version to 0.8.5
### New Content
- Added 10 new PVP maps accessible from mba-pvp
  * multibakery/pvp/vt-f99
  * multibakery/pvp/space
  * multibakery/pvp/beach-ape
  * multibakery/pvp/beach-temple
  * multibakery/pvp/gynthar
  * multibakery/pvp/tree-midboss
  * multibakery/pvp/hideout-hexa
  * multibakery/pvp/tri-league
  * multibakery/pvp/tri-ice
  * multibakery/pvp/ultimate-pvp
### Changes
- Added notes on BarrierConfig settings in mba-pvp map file
- Temporary WavePushPullBlock added to template map
### Fixes
- Fixed d2 destination marker in mba-lobby
- Fixed PVP damage factor update AR_MSG not showing for all players in pvp maps
- Fixed pvp centerpoint position in mba-pvp
- Manually merged Krypek fix for CLEAR_AR_MSG issue in mba-testing (https://github.com/XenonA7/cc-multibakery-additions/pull/9)

## 0.7.4 (08/16/2026)
### Changes
- Updated room-4 parallax distance to be 1.05 instead of 0.95

## 0.7.3 (08/16/2026)
### Changes
- Updated mod description and tag list
- room-1
  * Moved up platform1's fire prop by 2
- room-2
  * Moved up platform1's fire prop by 2
  * Added a NPBLOCK HiddenBlock to fill the turret alcove
  * Added a camera focus event when standing on the NW switch
- room-3
  * Moved up OLP fire props by 2
- room-4
  * Completed decorations and puzzle
  * Deleted dev reset TeleportGround
  * Replaced the switch3 OLPlatforms with JumpPanelFar for visual clarity
  * Added NPFENCE HiddenBlock on the south WaterBubblePanel to prevent jumping on that pillar
  * Added NPBLOCK WallHorizontal on Upper(2) below the SW ElementPole to prevent jumping down
  * Added fence above SE ElementPole to prevent using it to hit south WaterBubblePanel
  * Moved up the RESET_SPEED BallChanger and corresponding wall to make the timing more generous
  * Shrunk the ice area by 1 tile off the top
  * Added final OLPlatform at the end of the puzzle
  * Added border fences on west and north upper raised areas
  * Added FOR_EACH_PLAYER camera cutscene when bounce puzzle is complete

## 0.7.2 (08/16/2026)
### Changes
- Replaced tmp.xpcDisableHoming instances in mba-pvp with new name tmp.xpcMultiplayerAdjustment

## 0.7.1 (07/31/2026)
### Changes
- Overhauled the boss/enemy spawn dialogue menu in mba-testing
- Added options to spawn heat golem and slimes to mba-testing
- Added Z=-96 elevation level to mba-dev
- Moved the super-meat test setup from mba-testing to mba-dev
- Added hack effect when selecting "Fill SP bar" in mba-lobby and mba-testing
### Fixes
- Fixed Coll(2) in mba-testing
- Fixed a tile layering issue in mba-outdoors

## 0.7.0 (07/03/2026)
### New Content
- Added map co-op-dng/intro-rooms/room-4 (WIP, untested)
### Changes
- Turned off cameraInBounds for room-1, room-2, room-3

## 0.6.1 (07/02/2026)
### Changes
- Updated the XPC character selection sign in mba-lobby to support hexacast-lea

## 0.6.0 (07/02/2026)
### New Content
- Added map co-op-dng/intro-rooms/room-3 (WIP)
- Added effect file \assets\data\effects\mba-custom.json
### Changes
- Added fire props to all co-op dungeon OLPlatforms when extended
- In mba-pvp, increased pvpBrake wait duration from 0.4 to 0.8 after hide effects
- Added multibakery GODMODE option to mba-lobby cheat menu
- mba-south:
  * Added a menu option to set the minigame duration
  * Added a menu option to set the enemy level
  * Renamed tmp.radfish.duration to tmp.minigameDuration
  * Added "forceRunOnMap": true to events Fishing Game and Fishing Done
  * Moved minigame initialization steps out of menu event and into Fishing Game event
  * Added "targetOnSpawn": true to the spawner enemy
### Fixes
- Made OLPs 1 tile taller (extended below) in room-1 and room-2 to fix the 1-pixel gap at the bottom when extended
- Details tile fix in room-2
- Fixed a CHANGE_VAR_NUMBER that should have been a CHANGE_VAR_BOOL in mba-pvp event pvpStart

## 0.5.4 (06/06/2026)
### General
- Multibakery dependency version increased to 0.8.0
### Fixes
- Changed pvpBrake timings to the XPC standard (0.4s initial wait)
- Added the "forceRunOnMap": true setting to "lights" EventTrigger in mba-pvp to fix dance floor post-duel (Krypek PR)
- Fixed prop level in mba-lobby

## 0.5.3 (06/04/2026)
### Issues
- [0.5.3] PVP victory animation crash
  * https://github.com/XenonA7/cc-multibakery-additions/issues/7
### Changes
- Restored the pvp victory animation steps to mba-pvp (see issue)
- Deleted placeholder file mba-pvp - Copy.json

## 0.5.2 (06/04/2026)
### Changes
- Added Krypek to author list in ccmod.json
### Fixes
- Merged PR from krypek: https://github.com/XenonA7/cc-multibakery-additions/pull/6
  * Took CHANGE_VAR_BOOL steps out of FOR_EACH_PLAYER in mba-pvp
  * Added delay to pvpBrake DO_ACTION steps to fix aim animation not playing due to damage stun
  * Updated pvp logic FOR_EACH_PLAYER steps to only affect duel participants via "players": {"varName": "pvp.players"}

## 0.5.1 (06/04/2026)
### Fixes
- Minor tile improvements to room-2

## 0.5.0 (05/25/2026)
### New Content
- Added map co-op-dng/intro-rooms/room-2
- Patched in the LINE_SHADOW option for element-turret enemies in which they shoot proxies containing shadows
### Changes
- Renamed prd-blank32x32.png to mba-blank32x32.png
### Fixes
- Various tile fixes for room-1
- SHOW_CHOICE in dev room sign now uses 1 column
- Fixed map path typo in dev room TELEPORT step

## 0.4.1 (05/25/2026)
### Fixes
- Minor tile fixes to room-1

## 0.4.0 (05/25/2026)
### New Content
- Added map co-op-dng/intro-rooms/room-1
- Added WaterBlock support to the final-dng-inner map style using unknown-interior style spritesheet
- Added animation for water bubble tiles in final-dungeon-inner tileset via tile-infos.json patch
- Added water terrain property to water tiles in final-dungeon-inner tileset via terrain.json patch
### Changes
- TEMPORARY: Renamed mba-pvp.json to mba-pvp - Copy.json, created a new placeholder mba-pvp.json that does not have the victory animation
- Standardized " ' syntax in custom-map-styles.js

## 0.3.3 (05/23/2026)
### New Content
- PVP winners now do a short victory animation after winning
### Changes
- Teleporter to dungeon template map moved from mba-outdoors to mba-dev
- Teleporters between mba-lobby and mba-dev changed to wave visualType
### Fixes
- Updated SHOW_OBJECT_SLIDER_DIALOG steps in mba-pvp to use `declined` instead of `rejected`

## 0.3.2 (05/22/2026)
### Issues
- [0.3.2] Dev room unlock broken while server is running
  * https://github.com/XenonA7/cc-multibakery-additions/issues/3
- [0.3.2] SHOW_ANIMATION inconsistency in pvpBrake
  * https://github.com/XenonA7/cc-multibakery-additions/issues/4
- [0.3.2] Host player double BGM tracks after pvp
  * https://github.com/XenonA7/cc-multibakery-additions/issues/5
### General
- Merged mba-pvp and mba-south edits from Krypek: https://github.com/XenonA7/cc-multibakery-additions/pull/2
- Multibakery dependency version increased to 0.7.9
### New Content
- Added new dev room unlocked by renaming the building to "mbaDev" (currently empty)
### Changes
- mba-pvp:
  * Moved tmp.xpcDisableHoming out of mapInitOnce and into the pvpStart and pvpEnd events, with FOR_EACH_PLAYER
  * Players now show the "aim" animation during pvpBrake
  * Added teleport show/hide effects to players when positions are reset between rounds
  * Players now properly face towards the center of the arena between rounds
  * Deleted the action teleporting players back to the center in pvpEnd
  * Added an in-game SHOW_OBJECT_SLIDER_DIALOG to set tmp.pvpDamageFactor in the arena config sign
  * Event mapInitOnce renamed to mapInit and changed to ONCE_PER_ENTRY instead of ONCE
  * Added default tmp.pvpDamageFactor setting in mapInit as 0.2

## 0.3.1 (03/22/2026)
### Issues
- [0.3.1] Assertion error on pvp start
  * https://github.com/XenonA7/cc-multibakery-additions/issues/1
### General
- Multibakery dependency version increased to 0.7.5
### New Content
- Added prestart.js
- Added recolored tileset \assets\media\map\co-op-dungeon-outer.png
- Added the co-op-outer map style
- Added map co-op-dng/template
- Added TeleportField to template from mba-outdoors
- Defined new 48x48 DynamicPlatform stylekey dynPlatformLarge
### Changes
- Changed mba-outdoors to use co-op-dungeon-outer.png instead of final-dungeon-outer
- Added AR_MSG when pvp cannot start due to insufficient parties
  * Doesn't run FOR_EACH_PLAYER due to assertion error
- All AR_MSG steps in mba-pvp map now execute via FOR_EACH_PLAYER
- Set cameraInBounds to false for map mba-south
- Added missing concrete floor details in mba-south
- Darkened co-op dungeon entrance ground tiles
### Fixes
- Changed variable condition pvp.active to pvp.multiActive in mba-pvp
- Fixed changelog dates
- Changed "fishing" NPC reactType to FIXED_FACE in mba-outdoors

## 0.3.0 (03/07/2026)
### General
* Multibakery dependency version increased to 0.7.5
### New Content
* Added map multibakery/mba-outdoors
* Added map multibakery/mba-south
* Added "fishing" game test
* Added replacement vanilla map autumn/path-7-1 that contains a west exit
* Added a custom sign prop at \assets\data\props\multibakery.json
* Added option to rename the MBA building using the sign to the left of the pvp room door in mba-lobby
### Changes
* Updated mba-lobby to use new 0.7.5 variables
* Set "tmp.xpcDisableHoming" to true in event mapInitOnce on pvp map
* Replaced s_startMultiPvp with a OneTimeSwitch that is closer to the dance floor and disappears during pvp duels in pvp map
* Deleted prop palettes from mba-lobby and mba-testing
* Added hitInvincible to all attacks in meat-saw enemy
* Updated fall-detector event in mba-testing to use FOR_EACH_PLAYER
* Updated playBattleMusic event in mba-pvp to use FOR_EACH_PLAYER

## 0.2.2 (01/24/2026)
* Added map multibakery/mba-testing.json
* Added super-meat mechanics, assets, files from Project Red to MBA testing room
* Added a prop to spawn bosses in MBA testing room
* Added XPC character select sign (including Buggy) to mba-lobby with Alybox conditional patching
* Fixed a typo in pvp map howToPlay text

## 0.2.1 (01/21/2026)
* Enabled outer barriers in pvp map when map.barrierConfig == 2 (due to switch)
* Changed pvpBrake and pvpEnd from PARALLEL to CUTSCENE in pvp map

## 0.2.0 (01/21/2026)
* Created github repo: https://github.com/XenonA7/cc-multibakery-additions
* Support for cc-multibakery 0.7.3
* Stored old versions of map files in \assets\data\maps\multibakery\old-versions
* Created map multibakery.mba-lobby
* PVP map is now known as multibakery.mba-pvp
* Disabled for now: \maps\rookie-harbor\starcaller2-lobby.json.patch
* Disabled for now: other mod content patches such as XPC character change signs

## 0.1.3 (11/27/2025)
* PVP test map:
  * Added missing RESUME_DEFAULT_BGM steps to pvpEnd
  * Added SHOW_AR_MSG step to BGM sign
  * Added multi.active required condition for pvpStart to run
  * Fixed broken TeleportField graphic for starcaller2 lobby
* Started adding unimplemented team banner scale-props (json file does not exist yet)

## 0.1.2 (11/17/2025)
* PVP test map:
  * Merged "not nice" all-in-1 cheat sign into new option for main sign
  * Re-worded random number text
  * Added XPC-style BGM selection sign for duels containing vanilla BGM options
  * Set map BGM to rookieHarbor
  * Added a SHOW_AR_MSG warning if you hit the s_startMultiPvp switch without at least 2 valid teams
  * Moved groundProjector tiles from GroundDetails to Object1 layer
  * Added new debug sign for circuit resets and SP refills

## 0.1.1 (11/01/2025)
* PVP test map:
  * Fixed collision layer (1)
  * Added a navmap
  * Added dummy labels to the "obtain gear" event steps
  * Added sign/teleporter for Starcaller support (via conditional patch)
  * Added sign for LPC support (via conditional patch)
  * Added random number test
  * Minor adjustments to groundDetails floor lines
* Patched in teleporter to multibakery.pvp-test from Starcaller2 lobby (via conditional patch)

## 0.1.0 (11/01/2025)
* Patched in teleporter to multibakery.dev from rookie-harbor.center
* Created map multibakery.pvp-test
* Patched in teleporter to multibakery.pvp-test from multibakery.dev
* Added dependency on alybox for logic steps
