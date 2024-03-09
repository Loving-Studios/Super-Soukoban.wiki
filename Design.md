# Narrative structure

The goal of Super Soukoban is to push crates onto designated spots within a warehouse without getting stuck or creating an unsolvable situation. The protagonist, represented by a character sprite, navigates through various levels filled with crates and obstacles. The player's task is to strategically maneuver these crates around the level to solve the puzzle and achieve the desired configuration where all crates are placed on the designated spots.

The character makes every move to complete each level because that's the premise of the game. The player controls the character to push the crates into the correct positions. The challenge lies in the limited space within the warehouse and the need to think several steps ahead to avoid creating impassable blockades. Each level presents increasingly complex arrangements of crates and obstacles, requiring careful planning and problem-solving skills to progress.

The simplicity of the plot in Super Soukoban allows the game to focus entirely on its core gameplay mechanics, providing players with engaging and challenging puzzles to solve. It's a classic example of a puzzle game where the enjoyment comes from the mental exercise of figuring out the solutions rather than following a narrative-driven storyline.

<img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level1.png" width="600" height="300">

# Analysis of each level

| Image   | Name | Description  | Highscore | Number of crates to move |
| ------------- |:-------:| :---------------:|:-----: |-------:|
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level1.png" width="600" height="300">   | `1`. Beginner's Warehouse | A simple introduction to the game mechanics, designed to familiarize players with moving crates. | `1000` points | `3` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level2.png" width="600" height="300">   | `2`. Simple Storage | A slightly more complex layout than the first level, requiring players to navigate obstacles. | `1500` points | `4` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level3.png" width="600" height="300">   | `3`. Boxer's Haven | Introduces tighter spaces and strategic crate placement. | `2000` points | `5` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level4.png" width="600" height="300">   | `4`. Crate Chaos | A more challenging level with multiple paths and potential blockages. | `2500` points | `6` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level5.png" width="600" height="300">   | `5`. Basic Blockade | Incorporates blockades and dead ends, requiring careful planning. | `3000` points | `7` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level6.png" width="600" height="300">   | `6`. Pallet Playground | Introduces the concept of moving crates onto pallets for stacking. | `3500` points | `8` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level7.png" width="600" height="300">   | `7`. Carton Corner | A level featuring corners and narrow pathways, testing precision. | `4000` points | `9` |
| <img src="https://raw.githubusercontent.com/Loving-Studios/Super-Soukoban/main/Docs/Screenshots/Levels/Level8.png" width="600" height="300">   | `8`. Cargo Challenge | Presents a challenging layout with limited space for movement. | `4500` points | `10` |

# Controls

The original controls for Super Soukoban on the SNES:

| key | Desciprion |
| ------------- |-------------:|
| `D-pad`| Moves you character, navigates menus |
| `A` | Confirm menu selection, access menu during game |
| `B` | Acts as "back" button on menus, resets puzzle in 2 player mode |
| `Y` | Hides the step counter/limit display |
| `X` | Changes the light level, navigate puzzle editor |
| `L` | Undo recent moves, navigates puzzle selection menu |
| `R` | Redo undone moves, navigates puzzle selection menu |
| `Select` | Navigates menus |
| `Start` | Confirms menu selections |

# Gameplay

### 1 PLAYER GAME

In the game, players assume the role of a warehouse porter tasked with maneuvering large crates within intricate stock rooms. The primary objective entails pushing these crates onto designated target spaces, visually denoted by small red circles. Control over the porter is facilitated through the D-pad, whereby pushing boxes is achieved by direct contact in the desired direction. Notably, any box is freely positionable atop any target space.

Strategic navigation is imperative, as boxes can only be propelled from the side opposite to the desired direction of travel. Prudent maneuvering is necessary to prevent boxes from becoming immobilized, a predicament commonly referred to as "deadlock," which renders the puzzle unsolvable. Detailed strategies addressing deadlock scenarios will be expounded upon in the subsequent sections of this FAQ.

Upon successfully positioning all boxes atop the red circles, the puzzle is deemed solved. A menu prompt emerges, offering options to proceed to the subsequent puzzle or to retry the current one. The former choice is executed by pressing A, while the latter necessitates selecting the second option followed by the A button, or alternatively, pressing B to advance to the subsequent puzzle.

Moreover, a step limit is enforced, denoting each movement of the player across a single space as a step. Surpassing this limit mandates a restart. Step efficiency will be further delineated within the strategies section.

For user convenience, the display indicating step count and limit may be toggled with the Y button, albeit temporarily, as it reappears upon the next movement. The X button serves to toggle between low light and normal settings, although its practical influence on gameplay remains indeterminate. Activation of the in-game menu is achieved by pressing the A button, a feature subject to comprehensive elucidation later on.

At any juncture, players possess the ability to retract recent movements by holding the L button, effectively facilitating a "rewind" function that restores the puzzle to a prior state. Concurrently, the step counter regresses correspondingly. Conversely, the R button enables the redoing of previously undone moves. While it is feasible to rewind to the puzzle's inception, a more expedient approach is to press A twice to achieve the same effect.

### 2 PLAYER GAME

Both players start by choosing their sprite. You are each given an
identical puzzle to solve. The winner is the person who does so first.
Be warned, however, that every now and then, the computer will randomly
rotate your puzzle by 90 degrees. A point is awarded to the player who
solves his/her puzzle first, and the winner is the first player to get
3 points. After a winner is decided, you will have the choice to either
keep playing with same sprites, or with different ones.

Be warned, however, that you cannot rewind the puzzle in this mode, so
if you accidentally end up in a deadlock, you must press B button and
reset the puzzle back to it's original state. There is a display at the
top of the screen showing each players progress, as well as a porter
running back and forth with a box in hand. He will randomly fall over
and whichever half of the display he lands on will determine which
player is about to have their puzzle rotated.

Since the name of the game is speed, these puzzles tend to be a little
more open in their design, and can be solves more than one way.


