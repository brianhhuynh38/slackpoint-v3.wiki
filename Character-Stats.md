# Character Stats and Stat Calculation Formulas

The following is a basic rundown and definition of a potential system that can be used to gamify the system. This section will deal with the character stats and formulas and will document the inner workings of each stat and each formula within the system.

## Character Stats

These stats split the different types of attacks into two different types of attacks: Magic and Physical. Strength and Defense primarily deal with physical attacks while Magic and Resistance represent the more ethereal aspects of the proposed battle system. Agility and Luck apply to both types of attacks, not in terms of damage, but in terms of the chance of the attack hitting. The maximum value of each stat should be 99.

| Stat | Description |
|-------------|--------------|
| Health Points (HP) | The amount of health that the player has |
| Mana Points (MP) | The amount of magic points that the player has to expend. This is used to cast magical attacks. |
| **Strength (STR)** | The amount of strength a character has represents the amount of physical strength they have, and is applied to any physical-based move that may be in the game |
| **Magic (MAG)** | The amount of magic prowess a character has, is determinate of the amount of damage done by magic-based and non-physical attacks |
| **Defense (DEF)** | A value used to reduce the amount of damage done by physical attacks |
| **Resistance (RES)** | A value used to reduce the amount of damage done by magical attacks |
| **Agility (AGL)** | A value used to determine the hit rate and dodge rate of the character. Additionally, whoever has more agility will get the first turn in battle. |
| **Luck (LUK)** | A value used to slightly influence the chance to hit and dodge on a small scale. Additionally, it should also factor into any RNG-based decisions that may occur during battle |



## Representing The Players in The Application

Player representation in the database and overall application also need to be considered when creating this. The player model can be represented inside of the already-existing `User` model in `models.py`. Here, I will present the current representation of the `User` model and how it may change with the introduction of the player system:

Original:
```
User: {
    user_id: int,
    slack_user_id: string
}
```

Proposed New Model:
```
User: {
    user_id: int,
    slack_user_id: string,
    max_hp: int,
    max_mp: int,
    str: int,
    mag: int,
    def: int,
    res: int,
    agl: int,
    luk: int,
    points_to_allocate: int
}
```

This is a basic model that just holds character data; it should be updated to include other attributes, such as moves. These stats can probably be initialized to default values of 5 in everything when using some kind of `/create_character` command. The menu from this command should take inspiration from the `/create_task` command used to initialize tasks. From there, players can allocate any points they get to their stats as a means to make themselves stronger.