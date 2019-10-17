## Description
Finally we decided to use Approximate Q-Funcation as the main structure for both of our agents. Using a group of pre-studied weights is very efficient to calculate the Q value for actions attached state.
## Feature Selection
9 features were selected for calculating the Q valuer of each state which are:
1. Target Food Distance
2. Food Carrying Number
3. Nearest Capsule Distance
4. Distance to Initial Position
5. Enemy No1 Distance
6. Enemy No2 Distance
7. Number of Legal Actions for This Position
8. Distance to Team Mate
9. Distance to Defend Target
Specially we will switch the target of food offense and food defence based on the real time game state. In that case our strategy would be difficult to learn and analyse. 
## Learning Process
At first we give some initial values for weights of each feature and use a file to save and load the weights modified by each game. Because different weights hold different significance under different conditions, we decided to classify the agents' behaviour into 8 categories based on the game state: **Scoring**, **Chasing**, **Escaping**, **Teammate Saving**, **Eating**, **Food Searching**, **Defending** and **Returning**. We choose different features for each behaviour and calculate the successor's Q-value to decide which direction is better under that condition. We implemented our strategy using the feature groups mentioned above. The concrete strategies will be introduced in the later chapter.

## Strengths:
- Less calculation time using counter of weights and features to calculate.
- Easy to implement.
- Very flexible for weights to be modified and learned after the first implementation


## Weaknesses:
- Hard to converge a set of weights that suitable for all conditions.
- Initialise very slowly at the beginning.
- Learning process would be very long without reward shaping.
- Feature selection would have significant influence on the performance and it is always very hard to decide what features to choose.

*  [Home Page](Home)
*  [Previous Page]()
*  [Next Page](approximate-q-function)