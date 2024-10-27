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

## Potential Calculation Formulas

The following are various calculations regarding the battle system, mostly dealing with damage calculation and hit rate generation:

### Proposed Damage Calculation Formulas

The following are potential damage calculation functions for both physical and magical damage. They essentially perform the same calculation, but with their respective physical and magical values. Each calculation also uses a random factor in which it introduces a variation in possible damage outputs from a multiplier of 1.0 to 1.1. The higher the user's Luck, the higher chance they will have to roll a higher multiplier. The final value is run through a ceiling function so that it always rounds to the highest integer.

The damage calculation formula uses a variation of a common multiplicative damage formula that is used in a lot of games, such as _SMITE_. Defense and Resistance serve as ways to dampen the amount of damage done to the player. This allows for higher damage and HP values when compared to simpler subtractive implementations where the attack is subtracted by defense to get the difference between them.

Type effectiveness could also be applied to this formula via a $1.5x$ multiplier if desired.

$$
Physical \ Damage: DMG = \lceil{(Random(1.0f + (LUK / 100), 1.1f)\ \cdot\ (\frac{(Base Power + STR)^2}{(Base Power + STR) - DEF}))}
$$

$$
Magical \ Damage: DMG = \lceil{Random(1.0f + (LUK / 100), 1.1f)\ \cdot\ (\frac{(Base Power + MAG)^2}{(Base Power + MAG) - RES})}
$$

![image](https://github.com/user-attachments/assets/2d7f4140-1329-486f-b574-5a0a8bd98f0a)
**Figure 1:** Graph model of attack formula with a power level of 200, as specified by $z$.

![image](https://github.com/user-attachments/assets/97e11119-e080-429f-b15b-8f2a2a54d4f2)
**Figure 2:** Graph model of attack formula with a higher power level of 510; serves as a comparison figure to Figure 1.

### Proposed Hit Rate Calculation

The following formulas calculate a multiplier that is applied to the hit rate of a given move, then the actual hit rate using the multiplier as a basis. The multiplier formula was created so that the smallest the multiplier can get is 0.5x, meaning that the hit rate can only be halved, at best, when applying the user and target's agilities together. Conversely, the maximum that the multiplier can go is 2.0x.

This hit rate calculation is loosely based off of the hit rate calculation of Shin Megami Tensei V, which implements a much more in-depth hit rate calculation system based on its stat modification mechanics through passive abilities and active skills. More information on this source can be found here: [Combat Calculation in Shin Megami Tensei V: Vengeance](https://steamcommunity.com/sharedfiles/filedetails/?id=3279836265). This implementation is a much simpler version of the system presented in the source, but is designed to better fit the implementation for this project and its more rudimentary mechanics.

$$
Hit \ Rate \ Multiplier:\ HRM =\ \frac{\left(user_{AGL}\ \right)\ +\ \left(user_{LUK}\ \cdot\ 0.3\right)\ +\ 128.7}{\left(target_{AGL}\right)\ +\ \left(target_{LUK}\cdot\ 0.3\right)+\ 128.7}
$$

$$
Hit \ Rate:\ HitRate = HRM \cdot BaseMoveAccuracy
$$

![image](https://github.com/user-attachments/assets/53f5237b-eff1-4038-a89a-c1e44bb371af)
**Figure 3:** Formula used to calculate the hit rate multiplier set at minimum hit rate

# Representing The Players in The Application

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