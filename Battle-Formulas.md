# Potential Calculation Formulas

The following are various calculations regarding the battle system, mostly dealing with damage calculation and hit rate generation:

## Proposed Damage Calculation Formulas

The following are potential damage calculation functions for both physical and magical damage. They essentially perform the same calculation, but with their respective physical and magical values. Each calculation also uses a random factor in which it introduces a variation in possible damage outputs from a multiplier of 1.0 to 1.1. The higher the user's Luck, the higher chance they will have to roll a higher multiplier. The final value is run through a floor function so that it always rounds to the lower integer.

The damage calculation formula uses a variation of a common multiplicative damage formula that is used in a lot of games, such as _SMITE_. Defense and Resistance serve as ways to dampen the amount of damage done to the player. This allows for higher damage and HP values when compared to simpler subtractive implementations where the attack is subtracted by defense to get the difference between them.

Type effectiveness could also be applied to this formula via a $1.5x$ multiplier if desired.

### Physical Damage:

$$
DMG = \Biggl\lfloor{Random\bigl(1.0f + (LUK / 1000), 1.1f\bigr)\ \cdot\ \biggl(\frac{(Base Power + 2STR)^2}{(Base Power + 2STR) - 5DEF}\biggr)}\Biggr\rfloor
$$

### Magical Damage:

$$
DMG = \Biggl\lfloor{Random\bigl(1.0f + (LUK / 1000), 1.1f\bigr)\ \cdot\ \biggl(\frac{(Base Power + 2MAG)^2}{(Base Power + 2MAG) - 5RES}\biggr)}\Biggr\rfloor
$$

Of course, the formula here does not account for everything as the denominator could be 0 or be presented with negative values, which would apply negative damage to the opponent. The code employs several checks in order to ensure that the minimum damage that can be done is 1, as well as taking the absolute value of the damage if the target's defense happens to be negative. This ensures that the damage done to the opponent isn't calculated as being very little despite their severely reduced defense.

![image](https://github.com/user-attachments/assets/2d7f4140-1329-486f-b574-5a0a8bd98f0a)

**Figure 1:** Graph model of attack formula with a defense level of 200, as specified by $z$.

![image](https://github.com/user-attachments/assets/97e11119-e080-429f-b15b-8f2a2a54d4f2)

**Figure 2:** Graph model of attack formula with a higher defense level of 510; serves as a comparison figure to Figure 1.

## Proposed Hit Rate Calculation

The following formulas calculate a multiplier that is applied to the hit rate of a given move, then the actual hit rate using the multiplier as a basis. The multiplier formula was created so that the smallest the multiplier can get is 0.5x, meaning that the hit rate can only be halved, at best, when applying the user and target's agilities together. Conversely, the maximum that the multiplier can go is 2.0x.

This hit rate calculation is loosely based off of the hit rate calculation of Shin Megami Tensei V<sup> <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3279836265">[1]</a></sup>, which implements a much more in-depth hit rate calculation system based on its stat modification mechanics through passive abilities and active skills. This implementation is a much simpler version of the system presented in the source, but is designed to better fit the implementation for this project and its more rudimentary mechanics.

Like the calculation for damage, the hit rate function also employs several checks in order to avoid 0 denominators, setting it equal to 1 in the event that would happen. Additionally, though the function supports the use of negative stats, the minimum it can handle is -99 in both agility and luck since the 128.7 comes from the addition of the max normal values of agility and luck at their respective base max values.

### Hit Rate Multiplier:

$$
HRM =\ \frac{\left(user_{AGL}\ \right)\ +\ \left(user_{LUK}\ \cdot\ 0.3\right)\ +\ 128.7}{\left(target_{AGL}\right)\ +\ \left(target_{LUK}\cdot\ 0.3\right)+\ 128.7}
$$

### Hit Rate:

$$
HitRate = \bigl\lceil HRM \cdot BaseMoveAccuracy\bigr\rceil
$$

<img src="https://github.com/user-attachments/assets/53f5237b-eff1-4038-a89a-c1e44bb371af">

**Figure 3:** Formula used to calculate the hit rate multiplier set at minimum hit rate

Feel free to experiment and play with the models [here](https://www.desmos.com/calculator/mxy1gv0vzm).

## Healing Calculation Formula

Any healing moves will be very simple in nature. Each healing move is still represented the same way in which all other moves are, but will always heal a specific percentage of health rather than undergo any complex calculation:

$$
HealPower = (BasePower / 100) * user_{MAXHP}
$$