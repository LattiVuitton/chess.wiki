# Evaluation Functions for Chess Agents

Evaluation functions are a critical component of chess agents, as they are used to evaluate the quality of a position and guide the search for the best move. In my trialling, several different evaluation functions were tested and compared to determine their effectiveness in guiding the search for the best move.

## Tradeoffs

There are several tradeoffs to consider when designing an evaluation function for a chess agent. These tradeoffs include the number of nodes generated during the search, the quality of the board evaluation, and the depth of the search tree.

### Nodes Generated

The number of nodes generated during the search is an important consideration when designing an evaluation function. A more complex evaluation function may result in a smaller search tree, as fewer moves need to be explored to find the best move. However, a more complex evaluation function may also be more time-consuming to compute, resulting in a longer search time.

### Quality of Board Evaluation

The quality of the board evaluation is another important consideration when designing an evaluation function. A high-quality evaluation function will be able to accurately assess the strengths and weaknesses of a position, allowing the agent to make more informed decisions. However, a high-quality evaluation function may also be more complex, making it more time-consuming to compute.

### Depth of the Search Tree

The depth of the search tree is also an important consideration when designing an evaluation function. A deeper search tree will allow the agent to consider more potential moves and anticipate more future consequences, resulting in better overall performance. However, a deeper search tree may also be more time-consuming to compute, resulting in a longer search time.

## Efficiency-Focused Evaluation Function

After testing several different evaluation functions, it was found that an efficiency-focused evaluation function was the most rewarding. This evaluation function focused on generating a large number of nodes during the search, even at the expense of a less complex evaluation function.

The efficiency-focused evaluation function used in the project was a simple evaluation function that only considered piece values and positional values. The evaluation function did not consider any advanced strategic concepts, such as pawn structure, king safety, or piece mobility. However, by focusing on generating a large number of nodes during the search, the evaluation function was able to guide the search to a good move quickly and efficiently.

## Neural Networks

In addition to testing traditional evaluation functions based on heuristics, neural networks were also attempted in the testing. However, it was found that neural networks were not accurate enough to provide useful evaluation, especially when sacrificing the efficiency required for this.

Neural networks require significant training data to be accurate, and even then, they may struggle to accurately assess the strengths and weaknesses of a position. Additionally, neural networks are much more computationally expensive than traditional evaluation functions, which can make them impractical for use in chess agents.

In the diagram here, it is clear why the neural nets were quite poor; the trends were simply too weak to give a really accurate overview. As below, the net was trained on stockfish data from kaggle (See acknowledgements), for supervised learning. However, it is clear the clustering based on piece value dominates the evaluation, especially given the low number of cores available to me (and no GPU!).

<img width="472" alt="image" src="https://user-images.githubusercontent.com/111042692/233843941-add38ccd-cf91-4295-ac3c-5ab6c1fa8d24.png">
<img width="418" alt="image" src="https://user-images.githubusercontent.com/111042692/233843960-15ba1404-e139-4759-b398-4a9e10b23cca.png">

Even a component as seemingly simple as pawn structure was very hard to find accurate trends in, with the weights of piece count dominated the evaluation (see large cluster).

<img width="338" alt="image" src="https://user-images.githubusercontent.com/111042692/233843989-74be8174-9a56-4a2e-b315-5a70f269f19d.png">

## Conclusion

The evaluation function is a critical component of a chess agent, as it is used to guide the search for the best move. my comparison testing trialled several different evaluation functions and found that an efficiency-focused evaluation function that generates a large number of nodes during the search is the most rewarding. Neural networks were also tested but were found to have too little accuracy for useful evaluation, especially when sacrificing the efficiency required for this.