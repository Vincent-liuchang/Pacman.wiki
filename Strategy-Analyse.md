
# Strategy Analyse
* [1. Attacking Together](#attacking-together)
* [2. Border Strategy](#border-strategy)
* [3. Cooperation and Work Division Between Attackers](#cooperation-and-work-division-between-attackers)

    * [3.1 Cooperation](#cooperation)
    * [3.2 Work Division](#work-division)
* [4. Back to Defence](#back-to-defence)

## Attacking Together
The rules of pacman game say that the time of the whole game is limited to 1200 steps for all agents and the first team which goes back home with more than 28 food wins. Our thought is that if two agents could cooperate pretty well, two offensive agents would be more powerful than one defensive agent and one offensive agent. So, our agents will put the offensive behaviour high on the priority list. But it doesn’t mean there is no defensive behaviour. The agents will turn into defensive status after detecting the enemy entering our territory. Also, the agents will defend at the border after eating most of the food on the other side.
## Border Strategy
Our agents will try to create advantages at the borderlines. The first strategy is **Seperating**. We choose two different targets that are closest to the upper bound and lower bound of the layout for agents to chase before they entering the other side. And rewarding a lower value of the feature "distance to a teammate", pacmans would choose different ways even for one single target which may decrease the opportunity of two Pac Man's being stuck by one single ghost. And if the agents spot the enemy at the borderline, they will try to stop it becoming a pacman. This works especially well when our enemy is a single attacker team because if one agent of our side can prevent the only attacker of the other side from crossing the borderline, the other team will be impossible to eat our food but the other agent of our team still have the chance to score.

However, if the opponents succeded in trapping our agents at the border, our agents would try to run away from the enemy ghost and randomly select a new way to the food on the other side.
![ectangle](https://github.com/Vincent-liuchang/Pacman/blob/master/aisource/ectangle.gif)

Another strategy is **Eating Back**. Even after the agents have crossed the border, they will still pay attention to if there are enemies near the borderline that could be eaten if going back. This strategy could sometimes create huge advantages.
![EatingBack](https://github.com/Vincent-liuchang/Pacman/blob/master/aisource/EatingBack.gif)

## Cooperation and Work Division Between Attackers
#### Cooperation
Strategic cooperation gives us a big advantage over the other team. There are two attacking modes in our system. One is **single attacker mode** and the other is **double offensive agents mode**. In **single attacker mode**, the agents will eat food while being chased, and try to eat all safe food that judged in the game initial period. But in **double offensive agents mode**, the attackers will go back while being chased and create space for the team mate. In other words, the agents will try to attract the enemies’ attention and tangle with the ghost at the border.

Also, we have a **saving strategy** that guides our agents to eat the capsule first if there are any capsules left. While chasing the capsule, the agents will avoid going into the area that traps teammates. 
![Friend-Saving](https://github.com/Vincent-liuchang/Pacman/blob/master/aisource/Friend-Saving.gif)

Since the vision of the map is sharing between agents, once an agent spots the enemy, it will tell the other one to perceive the enemies and their surrounding girds as walls and find a new route.

#### Work Division
**Target Food Selection**

For two attackers, efficiency is the most important. We will recreate the food distribution map every time the elements (food and capsule) disappear on the other side. The agents will select the food closest to itself after crossing the border. If there are two targets of food in one circle with a radius of 5 grid, the agent that is further from this circle will change its target by randomly picking one target of food outside the circle. 

The basic idea is to make sure that the attackers will not chase the same group of food. We also adopt manhattan distance and maze distance to see which has the better performance.

**Food Safety**

We classified food into two categories, **safe food** and **dangerous food**. Safe food is for the agent which is the only attacker and is being chasen by the enemy. 

So what is safe food? We perceive the food as walls and see if there are two opposite ways out. If there are, we name this kind of food as **safe food**. Therefore, food in the dead end and corners is defined as **dangerous food**:

![foodSafety](https://github.com/Vincent-liuchang/Pacman/blob/master/aisource/foodsafety.png)

## Back to Defence
Sometimes the food is not equally distributed within the layout. When the number of food is decreasing, there is no need for two agents chasing the rest of food together. One agent can go back to home territory and try to trap the opponents. This strategy holds significant influence on the final sprint, and reduces the risk of both agents being trapped on the way home.
![GobackFirst](https://github.com/Vincent-liuchang/Pacman/blob/master/aisource/GobackFirst.gif)


*  [Home Page](Home)
*  [Previous Page](approximate-q-function)
*  [Next Page]()