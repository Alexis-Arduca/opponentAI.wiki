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

## AI Decision comparaison