# Player Interactions

Players should be able to interact with each other through battles. Promoting team camaraderie and communication is the express goal in the creation of this application, and a team activity like this may be able to help facilitate that. As of right now, battles should occur primarily in PvP environments where players will be able to initiate battles with each other, possibly through a `/battle [player_name]` command that allows a user to request and initiate battles that are remembered by the system.

# Battle Mechanics

The battle system, for the time being, is planned to be a simple turn-based implementation. This serves as more of a "proof of concept" implementation that can be made extensible to include more mechanics as this project evolves.

## Simple Turn-Based Battle System

As the name suggests, this is a simple battle system in which players take turns choosing moves to use on each other. Moves will have to consist of a name, type, base power, and base hit rate. In this system, each move can have two possible types: physical and magic. Each of these types will use a different damage calculation method (which can be seen [here](https://github.com/brianhhuynh38/slackpoint-v3/wiki/Battle-Formulas)), using STR/DEF and MAG/RES respectively in the formulas.

### Battle Data Representation

Battles need to retain references to both the Slack clients that are participating in it, as well as the current stats of all the parties involved in the battle:

```
Battle: {
    battle_id: int,
    client_id_l: string,
    hp_remaining_l: int,
    mp_remaining_l: int,
    client_id_r: string,
    hp_remaining_r: int,
    mp_remaining_r: int,
    turn_status: string
}
```

#### **Fields Explanation:**

- `battle_id` (int): Unique identifier for the battle.
- `client_id_l` (string): Identifier for the left-side player.
- `hp_remaining_l` (int): Remaining health points for the left-side player.
- `mp_remaining_l` (int): Remaining mana points for the left-side player.
- `client_id_r` (string): Identifier for the right-side player.
- `hp_remaining_r` (int): Remaining health points for the right-side player.
- `mp_remaining_r` (int): Remaining mana points for the right-side player.
- `turn_status` (string): Indicates whose turn it is. Possible values could be:
  - `"left"`: It's the left-side player's turn.
  - `"right"`: It's the right-side player's turn.
  - Additional statuses can be added as needed (e.g., `"waiting"`, `"ended"`).

#### **Example:**

```
{
    "battle_id": 101,
    "client_id_l": "playerA",
    "hp_remaining_l": 150,
    "mp_remaining_l": 50,
    "client_id_r": "playerB",
    "hp_remaining_r": 120,
    "mp_remaining_r": 70,
    "turn_status": "left"
}
```

### Managing Turn Order

With the `turn_status` field in place, the system can effectively manage and track whose turn it is during the battle. Here's how it can be utilized:

1. **Initiating a Battle:**
   - When a battle is initiated, decide randomly or based on predefined criteria who takes the first turn.
   - Set the `turn_status` accordingly (`"left"` or `"right"`).

2. **Processing a Turn:**
   - The system checks the `turn_status` to determine which player can make a move.
   - After the player makes a move, update the `turn_status` to the other player.

3. **Ending a Battle:**
   - If a player's `hp_remaining` drops to 0 or below, set the `turn_status` to `"ended"` or another appropriate status to indicate the battle has concluded.

### Extensibility

The current model is simplistic and serves as a foundation. Future iterations can expand the `Battle` object to include more complex mechanics, such as:

- **Statuses and Effects:**
  - Add fields to track status conditions (e.g., `"stunned"`, `"poisoned"`) for each player.
  
  ```
  Battle: {
      ...
      status_l: string,
      status_r: string
  }
  ```
  
- **Stat Modifications:**
  - Track temporary stat changes (e.g., buffs, debuffs).

- **Move History:**
  - Keep a log of moves used during the battle for reference or replay.

- **Advanced Turn Management:**
  - Implement turn queues or priority systems for more dynamic turn order management.

### Database Storage

This data can be stored in the database with a unique numeric identifier (`battle_id`) that allows it to be accessed and updated as needed. Ensure that the `turn_status` is consistently updated after each action to maintain the integrity of the battle flow.

---

By incorporating the `turn_status` field, the battle system gains a crucial mechanism for managing turn-based interactions, paving the way for more sophisticated features and smoother gameplay experiences.