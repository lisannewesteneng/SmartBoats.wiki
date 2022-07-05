## Introduction
For this comparison, I have used the SmartBoats project by Yvens Reboucas Serpa. In SmartBoats, there are boats, pirates and boxes. The goal of the boats is to collect points by collecting boxes, and the goal of the pirates is to collect points by destroying boats and collecting boxes. Boats and pirates both have genes that will influence their ability to collect points. To find the best genes, only the boats and pirates that have the most points are cloned to the new generation, and they are mutated to create some randomness. This is a stochastic beam search: the reproduction is asexual (only one parent) and some randomness is involved.

I want to compare this algorithm to a genetic algorithm. A genetic algorithm (GA) is a search algorithm inspired by evolution. Through selection, crossover (creating offspring by combining genes of two parents) and mutation the best solution to a problem is approached. Genetic algorithms are used in a wide range of fields. For example, NASA has used a genetic algorithm to find the best shape for a spacecraft antenna, which was the first evolved (created with a genetic algorithm) piece of hardware in space (Hornby et al., 2006). Another example of using a GA is finding the solution to sudoku puzzles (Gerges et al., 2018). By treating a filled-in sudoku grid as a chromosome, and letting the chromosomes undergo selection, crossover and mutation, the solution to the puzzle could be found.

I will implement a genetic algorithm in SmartBoats, so I can compare it to the stochastic beam search to see which of the two algorithms will find the best genes.

## Implementation
A genetic algorithm consists of selection, crossover and mutation. The stochastic beam search already has selection and mutation, so I only need to implement crossover to create a genetic algorithm.

There are different types of crossover, for example One-point crossover and Uniform crossover.

One-point crossover means that the parent genes are split in half at a point. The parts after the crossover point are swapped, to create a new chromosome with genes of both parents.

Uniform crossover means that for every gene individually is decided if the child chromosome will get it or not. It is like a coin toss (‘Crossover (Genetic Algorithm)’, 2022).

<p float="left">
  <img src="https://user-images.githubusercontent.com/74499375/177399004-da34f9ab-9b83-43c1-8ea6-6c91d5da1e8a.png" width="500" />
  <img src="https://user-images.githubusercontent.com/74499375/177404021-102bff68-f7a8-4bd7-a482-f52f969362b6.png" width="500" /> 
</p>

## Testing
Test conditions

## Results
Graphs here

## Conclusion
Evaluation of the graphs

## Resources
Hornby, G., Globus, A., Linden, D., & Lohn, J. (2006). Automated Antenna Design with Evolutionary Algorithms. Space 2006. https://doi.org/10.2514/6.2006-7242

Gerges, F., Zouein, G., & Azar, D. (2018). Genetic Algorithms with Local Optima Handling to Solve Sudoku Puzzles. Proceedings of the 2018 International Conference on Computing and Artificial Intelligence - ICCAI 2018. https://doi.org/10.1145/3194452.3194463

Crossover (genetic algorithm). (2022, May 3). In Wikipedia. https://en.wikipedia.org/wiki/Crossover_(genetic_algorithm)#:%7E:text=In%20genetic%20algorithms%20and%20evolutionary,parents%20to%20generate%20new%20offspring.