# Pre-Planning Tool (PPT)

On player (TAB).button_up the PPT tells PPT.ui to become visible (entering incognita mode in invisible inc, snappy to minimize time waste) and creates a new instance of CharacterData to modify so that the old version is safe and can be accessed if player decides to take no action.  


- Any character during battle: Node2D, if TAB_already_pressed = false, on button_up from TAB, activate PPT_ui. Each player can access the PPT individually. 
- while in the PPT cards can be dragged from the player hand's into an action_queue:VBoxContainer, in the order of the player's choosing.
- PPT.ui includes a display of estimated produced effects of the current action_queue. 
- activating PPT action_queue does not end the turn however neither player can play a card or change the current PPT while action_queue is active.

- cards dragged into the PPT action_queue are displayed as an icon in action_queue. By default cards are displayed in the order they were dragged into the action_queue however cards can be moved around freely along the action_queue, back to card_pile or into hand before the action_queue is active.
- as cards or effects are dragged into the action_queue, PPT calculates and subtracts needed resource costs from a new instance of player's current resources and displays the result as an overlay ontop of battle.ui via PPT.UI 
- a "Strike" card that costs 20 gold to play is placed into the action_queue -> PPT or battle creates var character_data = CharacterData.new, subtracts 20 from CharacterData.new Gold, reparents this instance of "Strike" from hand to the action_queue, adds the damage of "Strike" before modifiers to PPT_damage_estimate.    

## PPT.UI
PPT emits signal Update, overlays battle.ui and connects to PPT.ui parameters to update them @ runtime via input from the PPT_action_queue

**PPT.ui Parameters**: 
* energy / action points
* cards in hand
* cards in discard
* block (ENEMY, PLAYER)
* HP (ENEMY, PLAYER)
* PPT_damage_estimate
* exhausted cards
* relics
* items
* activate action_queue button

PPT creates an estimate of how much damage the current action queue will do to each enemy it targets

PPT_ui appears over the current battle scene and applies a filter to the current scene
PPT_ui filter includes green coloring visual artifacting like older computer monitors. green retro computer targeting. Battle scene is still visible underneath but may warp with artificating. - 

_Fallout 1: Targeted Shot_

![Fallout 1: Targeted Shot](https://www.fallout.one/pictures/fallout-1-targeting.webp)

_Fallout 3: V.A.T.S._

![Fallout 3: V.A.T.S.](https://www.wikihow.com/images/thumb/d/d5/Use-V.A.T.S-in-Fallout-3-Step-2-Version-2.jpg/v4-460px-Use-V.A.T.S-in-Fallout-3-Step-2-Version-2.jpg.webp)

## Character Specific Interactions



KEY FEATURES
DATA PRODUCED
DATA NEEDED
LINES OF COMMUNICATION
PAIN POINTS
