![Capture d'écran 2025-05-05 121233](https://github.com/user-attachments/assets/f80331d2-fb39-44fa-a659-3b03512dc683)

## Introduction

Artificial Intelligence (AI) is the simulation of human intelligence processes by machines, especially computer systems. For my project, I worked on a 2D Unity game inspired by old Zelda games such as A Link to the Past. The AI is divided into three main states:
* Patrol State – simulates the time when the mob is patrolling before detecting an enemy within its range.
* Chasing State – simulates the time when an enemy is within detection range but still too far to engage in combat.
* Attack State – simulates the time when an enemy is in range and can be attacked.

The main goal of this project is to have two enemies fight each other, with different parameters influencing their decisions, and to compare the time they spend in each state.

The main scene will simply place two enemies in a room and let them fight for a certain amount of time. Various parameters can be adjusted, such as their stats, attacks, and pause settings. However, the most important parameter is their **Personality**, which defines their AI behavior. There are also some prefabs that can be used to modify the test environment and conditions.

**Evaluation Proposal:** Implement a new IA for my mobs in my Zelda like 2D game in Unity and compare their actions, decisions by using differents parameters to see how they evolve during a fight.

**Relevance:** AI will play an important role in the world of tomorrow, so it's both important and exciting to understand how it works and how to use it. Since my game is a single-player, offline experience, having different enemies with unique AI and decision-making patterns can make the gameplay much more engaging and meaningful.

Some sources are documented in the **Sources** part.

## AI Parameters Overview

Each AI character can be customized using three parameters that influence its behavior during combat:
* AggressionLevel (range: 0 to 1): This controls how likely the AI is to attack the enemy. A higher value makes the AI more aggressive, increasing its tendency to engage in offensive actions.
* CourageLevel (range: 0 to 1): This determines the AI’s willingness to stay in a fight when its health is low. A higher value means the AI is braver and more likely to keep fighting despite low health. A lower value makes the AI more cautious, increasing the chance it will retreat to avoid defeat.
* TacticalLevel (range: 0 to 1): This defines how smartly the AI switches between offense and defense. A higher value means the AI is more tactical, frequently adapting its strategy based on the situation — switching between attacking and defending as needed.
* CoordinationLevel (range: 0 to 1): This determines how effectively the AI collaborates with nearby allies. A higher value increases the AI's tendency to coordinate movements and attacks with other enemies, such as flanking or supporting allies in combat.

## Notes

* Each test will run until one enemy is dead.
* The enemy is not controlled by the player and can influence these tests.
* AI can change his current state each 1.20 second.

## States Explanation:

* **Chasing**: The `Chasing` state represents the Bokoblin actively pursuing its target, moving toward the enemy at a set speed (`moveSpeed`) while adjusting its path to avoid obstacles or flank strategically if allies are nearby and the `coordinationLevel` is high, ensuring it closes the distance to engage in combat or transition to the `Attacking` state when within range.

* **Attacking**: In the `Attacking` state, the Bokoblin engages the target directly by selecting and performing one of three attack types (`QuickAttack`, `HeavyAttack`, or `ChargeAttack`) based on its `aggressionLevel`, `tacticalLevel`, and attack cooldowns, aiming to deal damage while risking exposure to counters or stuns, especially if it overcommits to aggressive actions.

* **Defensive**: The `Defensive` state reflects the Bokoblin adopting a cautious approach, either retreating to maintain a safe distance (`safeDistance`), dodging incoming attacks with a chance based on its `tacticalLevel`, or attempting a feint to lure the enemy, reducing incoming damage by half and increasing survivability through strategic positioning and blocking.

* **Recovering**: During the `Recovering` state, the Bokoblin pauses briefly after executing a heavy or charge attack, remaining stationary for a short duration (`recoveryTime`) to regain composure, leaving it temporarily vulnerable but allowing it to reassess its strategy and transition back to another state like `Chasing` or `Defensive` once recovered.

## Testing 1: AI with High Aggression Level vs AI with low Aggression Level

The first test compares a highly aggressive Bokoblin with a high `aggressionLevel` and moderate `tacticalLevel` against a more defensive Bokoblin with lower `aggressionLevel` and higher `tacticalLevel`, aiming to assess how aggressive tendencies and strategic adaptability impact combat performance in a one-on-one scenario.

### Graph:
![image](https://github.com/user-attachments/assets/ae76a732-d03e-4cff-b42b-8f3e529202c9)

### Stats:
![image](https://github.com/user-attachments/assets/b564d86e-1d6f-4974-94eb-98c5acb57b73)
![image](https://github.com/user-attachments/assets/1c675aac-6056-46de-bb83-269dd1ccdc51)

### Analysis:

The bar graph comparing the time spent in each state by the two Bokoblins reveals that the winning Bokoblin, characterized by a high `aggressionLevel`, predominantly occupied the `Attacking` and `Chasing` states, enabling it to relentlessly pursue and deal consistent damage to its opponent, while its moderate `tacticalLevel` allowed occasional shifts to `Defensive` to mitigate critical hits, resulting in lower `timeInStunned` and sustained health throughout the combat. Conversely, the losing Bokoblin on the right, with a lower `aggressionLevel` and likely higher `tacticalLevel`, spent significant time in the `Defensive` and `Recovering` states, attempting to adapt to the aggressive onslaught but failing to capitalize on offensive opportunities, as evidenced by its higher `timeInStunned` due to frequent interruptions from the winner’s heavy or charge attacks, ultimately leading to its defeat.

## Testing 2: AI with max Tactical Level and min Aggresion Level VS AI with min Tactical Level and Max Aggresion Level

This test pits a highly aggressive Bokoblin with an `aggressionLevel` of 1 and a `tacticalLevel` of 0 against a purely defensive Bokoblin with an `aggressionLevel` of 0 and a `tacticalLevel` of 1, designed to evaluate how extreme tactical adaptability influences combat outcomes compared to unrelenting offensive behavior.

### Graph:
![image](https://github.com/user-attachments/assets/57a3526c-15d2-44fb-a9eb-848458de8a92)

### Stats:
![image](https://github.com/user-attachments/assets/987b08ba-693b-4b19-a3d5-ffd99edd2f1c)
![image](https://github.com/user-attachments/assets/0f7370ea-93fe-42e7-9d2d-3ecaa9d8c746)

### Analysis:

The bar graph comparing the time spent in each state by the two Bokoblins in this test clearly demonstrates that the defensive Bokoblin, configured with an `aggressionLevel` of 0 and a `tacticalLevel` of 1, overwhelmingly secured victory by spending significant time in the `Defensive` state, effectively utilizing its high tactical adaptability to block and dodge attacks, resulting in minimal `timeInStunned` and sustained health. In contrast, the aggressive Bokoblin, with an `aggressionLevel` of 1 and a `tacticalLevel` of 0, focused almost exclusively on the `Attacking` and `Chasing` states, leaving it vulnerable to counters and frequent stuns, which ultimately led to its rapid defeat despite its relentless offensive approach.