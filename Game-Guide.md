# Shards of the Grid

### Table of Contents
- [Introduction](#introduction)
- [Game Components](#game-components)
- [Setup](#setup)
- [Game Mechanics](#game-mechanics)
  - [Action Points (AP)](#action-points-ap)
  - [Actions and Costs](#actions-and-costs)
  - [Items and Treasures](#items-and-treasures)
    - [Items](#items)
    - [Treasures](#treasures)
- [Turn Structure](#turn-structure)
- [Game End Conditions](#game-end-conditions)
- [Winning the Game](#winning-the-game)
- [Example Gameplay](#example-gameplay)
- [Glossary](#glossary)
- [Conclusion](#conclusion)

---

## Introduction
**Dominion of Shards** is a strategic, turn-based board game where 2 to 6 players compete to control the most territory on a 6x6 grid. Players manage resources, utilize items and treasures, and strategically plan their moves to outmaneuver opponents. The game combines territory expansion, resource management, and tactical decision-making.

---

## Game Components
- **Game Board**: A 6x6 grid representing the play area.
- **Player Tokens**: Unique symbols or colors representing each player (e.g., '🧍').
- **Shards**: In-game currency used to purchase items and as an entry fee.
- **Action Points (AP)**: Points spent to perform actions during the game.
- **Items**: Purchased tools that provide strategic advantages.
- **Treasures**: Found on the grid, offering immediate benefits.
- **Obstacles**: Cells that block movement unless removed.

---

## Setup

### Entry Fee and Resources
- Each player contributes **200 Shards** as an entry fee to the game pot.
- Players start with a total of **200 Action Points (AP)** for the entire game.
- Players may optionally bring up to **5 items** purchased from the Shop before the game begins.

### Player Representation
- Each player is assigned a unique color or symbol (e.g., '🧍') randomly.
- The game randomly determines the turn order.

### Starting Positions
- Players choose or are assigned starting positions on the grid.
- **Rules for Starting Positions**:
  - Players cannot start on the same cell.
  - Players cannot start on adjacent cells, including diagonals.
  - If an invalid position is selected, the player is prompted to choose a different cell.

### Game Board Setup
- The grid is populated with a random distribution of treasures and obstacles.
- Treasures are hidden until discovered by a player moving onto their cell.

---

## Game Mechanics

### Action Points (AP)
- **Total AP**: Each player has **200 AP** for the entire game.
- **Per Turn AP**: Players have **2 AP** to spend on their turn.
- **AP Usage**: AP are deducted from the player's total AP when used.
- **AP Management**: Players must strategically manage their AP over the course of the game.

### Actions and Costs
#### Available Actions and Their AP Costs
- **Move to Adjacent Cell**: **1 AP**  
  Move to any orthogonally adjacent unoccupied cell (up, down, left, right).
- **Occupy Current Unoccupied Cell**: **1 AP**  
  Claim control of the cell you are currently on.
- **Capture Adjacent Opponent's Cell**: **3 AP**  
  Capture an opponent's occupied cell that is adjacent to your current position.  
  *Condition*: At the start of the game, players must be at least **3 cells apart** to prevent immediate capturing.
- **Use an Item**: **10 AP** (unless specified otherwise)  
  Utilize an item from your inventory.  
  Items provide various strategic advantages.
- **Use a Treasure**: **0 AP**  
  Activate a treasure found during gameplay.  
  Treasures offer immediate benefits and do not consume AP.
- **Purchase an Item from the Shop**: **No AP Cost**  
  Items can be purchased during your turn using Shards.

#### Special Moves
- **Diagonal Movement**:  
  Only possible using specific items or treasures.  
  - **Cost**: **10 AP** if using an item (included in the item's usage cost).  
  - Treasures allow diagonal movement without AP cost.
- **Teleportation and Other Special Actions**:  
  Some items or treasures allow teleportation or other unique abilities governed by the item's or treasure's rules.

---

## Items and Treasures

### Items
Purchased from the Shop using Shards. Usage typically costs **10 AP** unless specified otherwise.

- **Teleportation Scroll**  
  - **Price**: 25 Shards  
  - **Effect**: Move to any unoccupied cell on the grid.  
  - **Usage Cost**: 10 AP  
  - **Description**: Instantaneous movement across the grid.

- **Time Skip Device**  
  - **Price**: 25 Shards  
  - **Effect**: Skip the next player's turn.  
  - **Usage Cost**: 10 AP  
  - **Description**: Delay an opponent's turn.

- **AP Booster**  
  - **Price**: 25 Shards  
  - **Effect**: Gain an immediate bonus of **20 AP** added to your total AP pool.  
  - **Usage Cost**: 10 AP  
  - **Description**: Increase your total AP for the game.

... *(Continue listing all items and their details in the same format)*

### Treasures
Found on the grid during exploration. Treasures do **not require AP** to use and provide immediate benefits.

- **Winged Amulet**  
  - **Effect**: Allows one diagonal move without AP cost.  
  - **Usage Cost**: 0 AP  
  - **Description**: One-time diagonal movement.

- **Golden Key**  
  - **Effect**: Occupy any unoccupied cell without moving.  
  - **Usage Cost**: 0 AP  
  - **Description**: Expand territory instantly.

... *(Continue listing all treasures and their details in the same format)*

---

## Turn Structure

1. **Start of Turn**:
   - Player's **2 AP** are available for the turn.
   - Total AP and Shard Balance are displayed.
2. **Action Phase**:
   - Perform actions in any order.
   - AP are deducted accordingly.
3. **End of Turn**:
   - Unused turn AP are forfeited.
   - Play passes to the next player.

---

## Game End Conditions
- **All Cells Occupied**: The game ends when every cell on the grid is occupied.
- **Maximum Turns Reached**: The game ends when each player has completed **100 turns**.
- **Single Player Remaining**: The game ends immediately if only one player remains active.

---

## Winning the Game
- **Primary Objective**: The player controlling the most cells at the end of the game wins.
- **Tie-Breakers**:
  1. Most Shards Remaining.
  2. Most Opponent Cells Captured.
  3. Random Selection.
- **Bounty Distribution**:  
  The winner receives the entire game pot (sum of all players' entry fees).  
  Losing players forfeit their entry fee.

---

## Example Gameplay

### Players
- **Alice** ('🟢')
- **Bob** ('🔴')
- **Carol** ('🔵')
- **Dave** ('🟡')

### Starting Resources
- **Shards**: 200 each
- **Total AP**: 200 each
- **Items (optional)**: Players may have purchased items before the game.

### Game Start
- Players choose starting positions, ensuring no adjacent placements.
- Turn order is randomly determined: Alice, Bob, Carol, Dave.

### Sample Turns

#### Turn 1: Alice
- **Current Turn AP**: 2  
- **Total AP Remaining**: 200  
- **Shard Balance**: 200  

**Action 1**:  
- Move to an adjacent unoccupied cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 1  

**Action 2**:  
- Occupy the current cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 0  

**End of Turn**:  
- **Total AP Remaining**: 198  
- **Shard Balance**: No change.

---

#### Turn 2: Bob
- **Current Turn AP**: 2  
- **Total AP Remaining**: 200  
- **Shard Balance**: 200  

**Action 1**:  
- Purchase AP Stealer from the Shop.  
  - **Shard Cost**: 20 Shards  
  - **Shard Balance**: 180  

**Action 2**:  
- Use AP Stealer to steal 10 AP from Alice.  
  - **Usage AP Cost**: 10 AP (from total AP)  
  - **Total AP Remaining**: 190  
  - **Alice's Total AP Reduced By**: 10 (now 188)  

**Action 3**:  
- Move to an adjacent unoccupied cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 1  

**Action 4**:  
- Occupy the current cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 0  

**End of Turn**:  
- **Total AP Remaining**: 188  
- **Shard Balance**: 180  

---

#### Turn 3: Carol
- **Current Turn AP**: 2  
- **Total AP Remaining**: 200  
- **Shard Balance**: 200  

**Action 1**:  
- Move to a cell containing a treasure.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 1  

**Action 2**:  
- Discover Treasure: *Time Crystal*  
  - **Effect**: Gain 2 extra AP this turn.  
  - **Turn AP Remaining**: 3  

**Action 3**:  
- Use Winged Amulet (found in a previous turn) to make a diagonal move.  
  - **Usage Cost**: 0 AP  

**Action 4**:  
- Occupy the current cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 2  

**Action 5**:  
- Purchase Energy Drink from the Shop.  
  - **Shard Cost**: 15 Shards  
  - **Shard Balance**: 185  

**End of Turn**:  
- **Total AP Remaining**: 198  
- **Turn AP Remaining**: 2 (unused, forfeited)

---

#### Turn 4: Dave
- **Current Turn AP**: 2  
- **Total AP Remaining**: 200  
- **Shard Balance**: 200  

**Action 1**:  
- Move to an adjacent unoccupied cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 1  

**Action 2**:  
- Occupy the current cell.  
  - **AP Cost**: 1 AP  
  - **Turn AP Remaining**: 0  

**End of Turn**:  
- **Total AP Remaining**: 198  
- **Shard Balance**: 200  

---

### Mid-Game Scenario
Players continue to expand, manage AP, use items, and discover treasures.

**Strategic Moves**:  
- Alice uses an *Energy Drink* to gain extra AP and capture an adjacent cell.  
- Bob uses a *Teleportation Scroll* to reach a strategic position.  
- Carol uses *Diagonal Boots* to outmaneuver opponents.  
- Dave fortifies his cells with a *Fortification Kit*.

---

### Game End
- **All Cells Occupied**: After several turns, the grid is fully occupied.

**Final Tally**:  
- **Alice**: Controls 10 cells.  
- **Bob**: Controls 8 cells.  
- **Carol**: Controls 9 cells.  
- **Dave**: Controls 9 cells.

**Determining the Winner**:  
- **Winner**: *Alice* with the most occupied cells.  
- **Bounty Awarded**: Alice receives the total game pot of **800 Shards**.  
- **Losers**: Bob, Carol, and Dave forfeit their entry fees.

---

## Glossary
- **Action Points (AP)**: Points used to perform actions. Each player has 200 total AP and 2 AP per turn.
- **Shards**: In-game currency used for purchasing items and as the entry fee.
- **Occupied Cell**: A cell claimed by a player.
- **Adjacent Cell**: A cell next to another, either orthogonally (up, down, left, right) or diagonally (with items/treasures).
- **Item**: Purchased tool providing strategic advantages, costing Shards and AP to use.
- **Treasure**: Discovered on the grid, providing immediate benefits without AP cost.
- **Shop**: In-game store where players can purchase items using Shards.
- **Fortify**: Protect a cell from being captured by opponents.
- **Obstacle**: A cell that blocks movement unless removed.

---

## Conclusion
**Dominion of Shards** offers a rich strategic experience, requiring players to manage resources, plan their moves, and adapt to the evolving game state. With careful AP management, smart use of items and treasures, and tactical positioning, players can outmaneuver opponents and claim victory.
