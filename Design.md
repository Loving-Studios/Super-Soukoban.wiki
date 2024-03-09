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


# Gameplay

### 1 PLAYER GAME

You will be controlling a warehouse porter as he moves large crates around
in various, labyrinthine stock rooms. The object of the game is to push
said boxes over target spaces, which are shown to have small red circles
over them. You control the porter using the D-pad, and push the boxes by
simply walking up against them in the desired direction. Any box may be 
placed over any target space.

The thing to keep in mind is that, since a box can only be pushed from
the side opposite to the direction you wish to travel, you will need to
move each box around the room strategically in order to prevent them from
getting stuck, thus rendering the puzzle unsolvable. This is usually
referred to as "deadlock" and I will speak about it more in the strategies
section of this FAQ.

Once all the boxes have been pushed over the red circles, the puzzle has been
solved. A menu will come up asking if you wish to move on to the next puzzle
or try again. Choose the first option and press A to retry the current puzzle,
choose the second option and press A, or simply press B to move on to the next
puzzle.

There is also a step limit in place, meaning that every time the player
moves one space (each space is roughly the size of a box) it is counted
as a step. If the player exceeds the step limit, he/she must must start
over. Step efficiency will also be discussed in strategies.

If the display showing the step count and limit is in your way, you may 
press Y to hide it, however, as soon as you make your next move, it will
reappear. Pressing X toggles between low light and normal. As far as I
can tell, this function has no effect on the gameplay. Pressing A brings
up an in-game menu, which I'll discuss in greater detail later.

If, any any point, you wish to take back one or more recent moves, you
may do so by holding down the L button. This will act as a kind of
"rewind" and allow you to return the puzzle to a previous state. The step
counter will also roll back when you do this. If you wish to redo one or
more moves that you have recently undone, you may do so by holding down
R button. It is possible to rewind all the way back to the beginning of
the puzzle, but it would be more convenient to simply press A twice for
the same effect.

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
