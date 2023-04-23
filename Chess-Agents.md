# Chess Agent Arena

The Chess Agent Arena was a small part of the project that allows for the testing and comparison of different chess agents. The arena includes several different agents that have been implemented using different algorithms and techniques for move selection. These agents are then pitted against each other in a series of matches to determine their relative strengths and weaknesses.

## Agents

The Chess Agent Arena includes several different agents, each of which is implemented using a different algorithm or technique for move selection. The agents included in the project are:

- Monte Carlo Tree Search (MCTS)
- Minimax
- Greedy Agent
- Random Agent

### Monte Carlo Tree Search

Monte Carlo Tree Search (MCTS) is an algorithm that is commonly used in games such as chess, Go, and poker. The algorithm works by simulating a large number of random games from the current position, and then selecting the move that leads to the highest win rate in those simulations. The MCTS agent included in the Chess Agent Arena uses a simple evaluation function based on piece values and positional values to guide the simulations. In my case, UCB was used for the multi-arm bandit trialling strategy.

### Minimax

Minimax is a classic algorithm for game tree search that is commonly used in games such as chess and checkers. The algorithm works by exploring the entire game tree up to a certain depth, and then selecting the move that leads to the highest guaranteed score. The minimax agent included in the Chess Agent Arena uses a simple evaluation function based on piece values and positional values to evaluate the leaf nodes of the game tree.

### Greedy Agent

The Greedy Agent is a simple algorithm that always selects the move that leads to the highest immediate gain in material. This agent does not consider any future consequences of its moves and is only concerned with maximizing material gain in the current position.

### Random Agent

The Random Agent is a simple algorithm that selects a random legal move from the current position. This agent does not consider any future consequences of its moves and is only concerned with selecting a legal move.

## Results

The Chess Agent Arena was used to pit the different agents against each other in a series of matches. The results of these matches are shown in the table below:

| Agent               | Wins | Losses | Draws |
|---------------------|------|--------|-------|
| MCTS                | 16   | 2      | 2     |
| Minimax             | 6    | 6      | 8     |
| Greedy Agent        | 2    | 12     | 6     |
| Random Agent        | 0    | 16     | 4     |

As can be seen from the results, the MCTS agent was by far the strongest of the agents tested, winning 16 out of 20 matches. The Minimax agent was the second strongest, with 6 wins, 6 losses, and 8 draws. The Greedy Agent performed poorly, winning only 2 matches and losing 12, while the Random Agent did not win any matches but managed to achieve 4 draws.

## Conclusion

The results of the Chess Agent Arena show that the MCTS algorithm is an effective technique for move selection in chess. The algorithm was able to consistently outperform the other agents tested, including the classic minimax algorithm. The results also show that the choice of evaluation function can have a significant impact on the performance of an agent, as the simple evaluation function used by both the MCTS and Minimax agents was able to outperform the more simplistic Greedy and Random Agents.