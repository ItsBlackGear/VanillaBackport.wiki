![image](https://github.com/user-attachments/assets/43e2e3cc-2fcb-4944-9e2d-20d80b16c027)

<div align="center">
  
  # Vanilla Backport: Chase the Skies
  
</div>

***

<div align="center">
  
| Supported Versions | 1.16.5 | 1.18.2 | 1.19.2 | 1.20.1 | 1.21.1 | 1.21.4 |
| ------------------ | ------ | ------ | ------ | ------ | ------ | ------ |
| Chase the Skies | ❌      | ❌      | ❌      | ✔      | ✔      | ❌      |

✔ - Ported || ✖ - In Development || ❌ - Yet to be Ported || 〰 - Not Planned
  
</div>


***

## Implemented Features

- Added Happy Ghast mob
- Added Dried Ghast block
- Added Harness items
- Added the Locator Bar, a new HUD element that shows the direction of other Players in multiplayer
- Added a new Music Disc with the track "Tears" by Amos Roddy
- Added 5 new music tracks by Amos Roddy
- Added new advancements
- Added Old Spelling Indonesian (Indonesian pre-reform) and Cantabrian language support

### Happy Ghast

The Happy Ghast is a new mountable flying mob.

#### Dried Ghast Block

- The Dried Ghast block is found in Nether Fossil structures and is the first stage of the Happy Ghast mob
- Can be crafted with 1 Soul Sand block and 8 Ghast Tears
- When waterlogged, it undergoes 3 hydration level changes over approximately 20 minutes until it spawns a Ghastling mob
- The hydration level decreases when it is no longer waterlogged, using the same timescale
- The hydration level is not preserved when mined
- Makes sounds and shows particles depending on its hydration level
- The Dried Ghast block emits a vibration frequency of 11 when its block state changes

#### Ghastling Mob

- The Ghastling is a young version of the Happy Ghast mob
- Spawns from a Dried Ghast block that has continuously been waterlogged for about 20 minutes
- After spawning, the Ghastling will try and follow:
    - Players within a 16-block radius or
    - An adult, non-aquatic passive mob or some of the neutral mobs within a 16-block radius
- If no player or suitable mob is close around, the Ghastling will idle around within 32 blocks from its home position where it spawned or was last interacted with
    - It will reset its home position if it is moved more than 16 blocks away from the border of its home position
- Can be tempted and fed using Snowballs
- Will grow up into a Happy Ghast after about 20 minutes, or faster if fed Snowballs

#### Happy Ghast Mob

- Can be equipped with a Harness and then be mounted by up to four players
- Tempted by Snowballs and Harness
    - The Happy Ghast can only be tempted with a Harness when it has no harness equipped
- Slowly regenerates health, with regeneration speeding up during rain, snow or when flying at the same height as clouds
- The first player that mounts the Happy Ghast will control it, sitting above it in the front seat
    - When controlled, the goggles of the Happy Ghast flip down to cover its eyes
- Players mounting after the first player are placed in slots on each side of it, starting clockwise from the first player
- Pressing the sneak key dismounts the player on top of the Happy Ghast
- If the Happy Ghast detects players standing on top of it, it ceases all movement and rotates to the closest cardinal direction
    - This happens regardless of whether it has a Harness equipped or not
- When mounted on the Happy Ghast, the third-person camera is further away from the player
- When there are no players mounted or walking on the Happy Ghast, it starts its roaming behavior
    - If players dismount midair, the Happy Ghast will descend towards the ground before it starts roaming
    - The roaming behavior is similar to the Ghastling, except for the radius being 64 blocks
    - When wearing a Harness, the Happy Ghast roams closer to the home position, within a 32 block radius
    - When leashed, the Happy Ghast has a roaming distance of 10 blocks
    - The Happy Ghast will try to stay close to blocks when roaming
- Cannot be bred
- Cannot enter boats
- Has no panic behavior when taking damage

#### Harness Item

- The Harness is a new item that can be equipped on a Happy Ghast to allow players to ride it
- The Harness comes in 16 different colors
- Can be crafted out of 3 Leather, 2 Glass blocks and 1 Wool block
    - The Harness will have the same color as the Wool block used when crafting
- Can be re-dyed in the crafting grid
- Can only be equipped on a Happy Ghast
- Allows up to 4 players to mount the Happy Ghast
- Can be removed from the Happy Ghast using Shears when no players are mounted

### Music

- Added a new music disc:
    - "Tears" by Amos Roddy
        - Can be obtained by killing a Ghast with a Fireball deflected by a Player
        - Has a comparator output of 10 when played in a Jukebox
## Changes

- Changed leash mechanics and updated recipe for Lead
- Saddles are now craftable and shearable
- Updated Ghast texture
- Piglins can now give Dried Ghast blocks when bartered with
- Changed Elytra so that while gliding, using a Firework Rocket will only be used as a boost even if it could be placed on a block (toggleable)
- Updated the pattern of clouds in the sky
- Removed Herobrine

### Leash Changes

- The Slime Ball in the Lead recipe has been replaced with a String
- Improved leash mechanics, with reworked leash physics, allowing for more stable leash connection, especially when leashed entities are not on ground
    - When dragged on the leash, leashed objects will now orient themselves towards the entity holding the leash
    - Using a Firework Rocket when flying with leashed entities will now break the leash connections
- Leashes are now rendered twice as thick, matching Minecraft: Bedrock Edition
- Leashes can now be used to leash two mobs together
    - Sneak-interact on any mob while holding leashed mobs will leash these mobs to the entity interacted with
    - Re-leashing an entity is prevented if the re-leashing would result in immediate leash snapping due to distance
- Leashes can be snipped from an entity when interacting with them using Shears
    - This applies to its own leash connection as well as all entities attached to it
    - Dispensers can now snip leashes from entities in front of them when they are equipped with Shears
- When leashing an already leashed mob, their previous leash snaps
- You cannot steal leashed entities from other players
- Interactions with a Leash Knot/Fences:
    - Fails for entities that are not in range of the Leash Knot/Fence
    - All entities leashed to the player will be leashed to the Leash Knot/Fence
    - Transfers all its leashed entities to the player if the player has no entities leashed
    - Sneak-interact only ever attaches leashes
    - Shearing or punching the Leash Knot will result in all current connections to be broken
- A Leash Knot requires at least one connection to exist
- Boats and large mobs that can be leashed but cannot fit in a Boat (Horses, Donkey, Mule, Camel and Sniffer) can be leashed in a special quad connection to the Happy Ghast
    - Happy Ghast will also show a custom layer when it's leashing something using a quad connection
    - Entities leashed in quad connection are now rendered without slack
- Leash snapping distance has been changed from 10 to 12 blocks
    - Happy Ghast has a leash snapping distance of 16 blocks
    - The distance between two leashed entities is determined based on the center of their bounding boxes, rather than their feet

### Saddle Changes

#### Crafting Saddles

- Saddles can now be crafted with 3 Leather and 1 Iron Ingot
- The recipe is unlocked when a player picks up their first Leather

***

# Yet to implement

- Advancements
- Atmospheric fog
- Clouds extending all the way to the horizon
- New background music
- New sounds for leashing and shearing
- Locator Bar
- Add carrots to the horse diet
- Loot lable changes
- Removing saddles and equipment using shears
- Data driven harnesses
