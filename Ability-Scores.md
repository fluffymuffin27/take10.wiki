# Ability Scores

Ability score generation should:

* Be the absolute first step in all character generation
* Be consistently random if rolled, and include a toggle for if players want to assign them personally
  * I.e. players can press a button that allows them decide which results to assign to which ability scores
* Accommodate alternate methods of assignment (i.e., standard 3d6, heroic 2d6+6, point buy, elite array, NPC values, etc.)
* Have ways of preventing impossible results 
  * I.e. negative numbers, results higher than 18 for dice rolls, scores lower than 7 for point buy, decimals and fractions, strings
* Properly reset in-between rerolls or point buy tinkering
  * I.e. if a player alters a stat in point buy mode and then decides to change that choice, the point tracker should update accordingly
* Be modular enough to be able to be implemented everywhere necessary, including checking the presence of prerequisite values for the purpose of feat qualification &etc.
* Be alterable in-game from conditions (including ability damage, drain, negative levels, fatigue, exhaustion, etc.), magic items, buffs, etc., while maintaining functionality with implemented instances 
  * I.e., a character’s attack bonus should update properly when they receive a buff or debuff to the associated ability score
* Include a way to manage characters without a particular ability score
  * I.e. undead do not have CON scores and substitute CHA for absolutely everything CON-related. Similarly mindless beings such as oozes or mindless undead do not have INT scores.
