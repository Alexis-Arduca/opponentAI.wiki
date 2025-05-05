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

## Notes

* Each test will run for 30 seconds, and the graph will display the amount of time spent in each state.
* Each test will show 2 graphs with their own parameters to explain and compare the result we got.
* The enemy is not controlled by the player and can influence these tests.
* AI can change his current state each 1.20 second.

## Testing: AI with High Aggression Level

### Graph 1:
![High AggressionLevel](https://github.com/user-attachments/assets/2b0f3f2e-330f-47d4-889f-30e15fdd5308)
![Capture d'écran 2025-05-05 113246](https://github.com/user-attachments/assets/b91861dc-8139-4e4a-88fb-afb91f1755f2)

### Graph 2:
![High AggressionLevel (1)](https://github.com/user-attachments/assets/cb0fac72-02ca-4fd2-9984-be99eb9a1186)
![Capture d'écran 2025-05-05 114012](https://github.com/user-attachments/assets/1d9373e7-fa78-4bf1-87db-238af761713c)

### Analysis:

The first graph shows us that with a low tacticalLevel, the AI ​​is more reluctant to change its behavior and will tend to attack much more often than anything else. However, the second graph shows us that by increasing the tacticalLevel, the AI ​​will now change states more often in order to adapt to different behaviors that could be performed by the enemy.

## Testing: AI with Low Aggression Level

### Graph 1:
![Low AggressionLevel](https://github.com/user-attachments/assets/61facb08-da7b-463f-a018-7c1f391806f2)
![Capture d'écran 2025-05-05 114754](https://github.com/user-attachments/assets/0da5a2da-631b-41e6-a87b-93cdb312fc2c)

### Graph 2:
![Low AggressionLevel (1)](https://github.com/user-attachments/assets/ddfbeef6-5814-46e2-89be-d5bcb0d83908)
![Capture d'écran 2025-05-05 120128](https://github.com/user-attachments/assets/05489894-1adf-45d7-8752-048d03d194e1)

### Analysis:

Both test use a tacticalLevel > 5 because it's more relevant for the low aggressionLevel test. These tests show the importance of the tacticalLevel because it allow the AI to switch between the different stats. The first graph shows a balance between attack and defense even if the attack is quite the majority (theoretically the chasing state is an attack but the enemy is not yet in range). But the second graph show a more defensive AI and will more attack when the enemy is close to him and not just chasing him a lot.