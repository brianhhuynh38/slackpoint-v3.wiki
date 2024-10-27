# Player Interactions

Players should be able to interact with each other through battles. Promoting team camaraderie and communication is the express goal in the creation of this application, and a team activity like this may be able to help facilitate that. As of right now, battles should occur primarily in PvP environments where players will be able to initiate battles with each other, possibly through a `/battle [player_name]` command that allows a user to request and initiate battles that are remembered by the system.

# Battle Mechanics

The battle system, for the time being, is planned to be a simple turn-based implementation. This serves as more of a "proof of concept" implementation that can be made extensible to include more mechanics as this project evolves.

## Simple Turn-Based Battle System

As the name suggests, this is a simple battle system in which players take turns choosing moves to use on each other. Moves will have to consist of a name, type, base power, and base hit rate. In this system, each move can have two possible types: physical and magic. Each of these types will use a different damage calculation method (which can be seen [here](https://github.com/brianhhuynh38/slackpoint-v3/wiki/Battle-Formulas)), using STR/DEF and MAG/RES respectively in the formulas.

### Battle Data Representation

Battles need to retain references to both the slack clients that are participating in it, as well as the current stats of all the parties involved in the battle:

```
Battle: {
    battle_id: int,
    client_id_l: string,
    hp_remaining_l: int,
    mp_remaining_l,
    client_id_r: string,
    hp_remaining_r: int,
    mp_remaining_r
}
```

This maintains all the stats that can change, as planned by this current iteration. This is a simplistic model that represents a snapshot of the current state of the battle. Additional factors can also be tracked by simply adding them to the model. For example, if a future iteration intended to add statuses and stat manipulation, the states of the player character can simply be stored within the battle to be accessed during the battle. This data can be stored in the database with a numeric identifier that allows it to be accessed at any time whenever the battle needs to continue.