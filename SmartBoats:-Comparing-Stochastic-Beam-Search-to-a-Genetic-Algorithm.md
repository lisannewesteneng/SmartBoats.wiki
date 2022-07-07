## Introduction
For this comparison, I have used the SmartBoats project by Yvens Rebouças Serpa. In SmartBoats, there are boats, pirates and boxes. The goal of the boats is to collect points by collecting boxes, and the goal of the pirates is to collect points by destroying boats and collecting boxes. Boats and pirates both have genes that will influence their ability to collect points. To find the best genes, only the boats and pirates that have the most points are cloned to the new generation, and they are mutated to create some randomness. This is a stochastic beam search: the reproduction is asexual (only one parent) and some randomness is involved.

I want to compare this algorithm to a genetic algorithm. A genetic algorithm (GA) is a search algorithm inspired by evolution. Through selection, crossover (creating offspring by combining genes of two parents) and mutation the best solution to a problem is approached. Genetic algorithms are used in a wide range of fields. For example, NASA has used a genetic algorithm to find the best shape for a spacecraft antenna, which was the first evolved (created with a genetic algorithm) piece of hardware in space (Hornby et al., 2006). Another example of using a GA is finding the solution to sudoku puzzles (Gerges et al., 2018). By treating a filled-in sudoku grid as a chromosome, and letting the chromosomes undergo selection, crossover and mutation, the solution to the puzzle could be found.

I will implement a genetic algorithm in SmartBoats, so I can compare it to the stochastic beam search to see which of the two algorithms will find the best genes.

## Implementation
A genetic algorithm consists of selection, crossover and mutation. The stochastic beam search already has selection and mutation, so I only need to implement crossover to create a genetic algorithm.

There are different types of crossover, for example One-point crossover and Uniform crossover.

One-point crossover means that the parent genes are split in half at a point. The parts after the crossover point are swapped, to create a new chromosome with genes of both parents.

Uniform crossover means that for every gene individually it is decided if the child chromosome will get it or not. It is like a coin toss (‘Crossover (Genetic Algorithm)’, 2022).


_Image 1: One-point crossover and Uniform crossover (GeeksforGeeks, 2019)_

[[https://user-images.githubusercontent.com/74499375/177746147-dbdf5702-fa04-46b3-9020-def6384281fa.png|width=600px]]

I implemented both types of crossover in SmartBoats, they can be toggled using a boolean. The only difference with the images above is that one set of parents does not necessarily create two children. For each child, two parents get randomly picked from the parent list, and their genes get copied to the child using the specified type of crossover. There is a method that makes sure that parent 1 is not the same as parent 2. It is possible that a set of parents has only one child, or two or more children (with each a different crossover point/coin toss).


## Testing
Besided comparing the two algorithms, I was also curious what influence the lifetime of a generation would have on the points. I could imagine that a longer lifetime would give the boats and pirates more time to show how good their genes are.

I conducted tests while varying the following variables:
* Search algorithm: Stochastic Beam Search, Genetic Algorithm with One-point crossover or Genetic Algorithm with Uniform crossover
* Simulation timer (lifetime of a generation): 5 second or 10 seconds

These are the values of the variables I kept the same:
* Amount of generations: 101 (0 to 100)
* Mutation Factor: 3.5
* Mutation Chance: 35
* Boat Parent Size: 5
* Pirate Parent Size: 2
* Random seed: 6

## Results
### Stochastic Beam Search vs Genetic Algorithm
Graph 1 and 2 are the results of three tests: Stochastic Beam Search, Genetic Algorithm with one-point crossover and Genetic Algorithm with uniform crossover. Graph 1 shows the results for the boats and graph 2 for the pirates. The tests have been conducted with a generation lifetime of 5 seconds.

![Graph_1_2](https://user-images.githubusercontent.com/74499375/177753656-187749e6-70c1-487f-a2e0-c0554daed0be.png)

In Graph 1, GA with one-point crossover clearly comes out on top. GA with uniform crossover performs slightly worse and the SBS has the lowest amount of points. In Graph 2 it is the other way around, the SBS has the most points, while both GA's perform worse but both types of crossover have similar results.

### Generation Lifetime
In graphs 3, 4, 5, and 6 the influence of the generation lifetime is measured for the Stochastic Beam Search and the Genetic Algorithm with one-point crossover, for both the boats and the pirates.

#### Boats

[[https://user-images.githubusercontent.com/74499375/177757853-7835e22b-7b93-4dba-af5e-a3f5cff48a6f.png|width=800px]]

For the boats, the generation lifetime of 10 seconds clearly improves the performance of the Stochastic Beam Search, as the points are significantly higher. The performance of the Genetic Algorithm is improved as well, but not as much. The points are only slightly higher and start to decrease towards the 100th generation.

#### Pirates

[[https://user-images.githubusercontent.com/74499375/177757871-258e6106-3c03-485e-ae63-9ac8d27331f8.png|width=800px]]

For the pirates, the generation lifetime of 10 seconds barely changes the performance of the Stochastic Beam Search. The amount of points is very similar to those of the 5 second lifetime. The Genetic Algorithm on the other hand performs much better with 10 seconds, as the points are much higher, especially towards the end.


## Conclusion

#### Boats
For the boats, the Genetic Algorithm performs better than the Stochastic Beam Search. Within the Genetic Algorithm, the one-point crossover performs better than the uniform crossover.

The generation lifetime of 10 seconds improves the performance of both the Stochastic Beam Search and the Genetic Algorithm with one-point crossover, compared to the lifetime of 5 seconds. However, the 10-second GA graph is very similar to the 10-second SBS graph, which would imply that the GA is not performing better than the SBS when the generation lifetime is 10 seconds.

Conclusion: To get the best results for the boats, the Genetic Algorithm with one-point crossover should be used. More testing is needed to determine the best generation lifetime.

#### Pirates
For the pirates, the Genetic Algorithm performs worse than the Stochastic Beam Search. Within the Genetic Algorithm, the one-point crossover and uniform crossover have very similar results.

The generation lifetime of 10 seconds does not improve the performance of the Stochastic Beam Search, but it significantly improves the Genetic Algorithm with one-point crossover.

Conclusion: To get the best results for the boats, the Genetic Algorithm with one-point crossover and a generation lifetime of 10 seconds should be used.

#### Discussion

It is interesting that the boats and pirates have such different reactions to the different algorithms and generation lifetimes. This might be because of their different goals (pirates want boxes and boats, boats only want boxes) or the different parent size. Further testing would be needed to confirm that, so for now it is not fair to compare boats and pirates.

Other improvements for further testing are that the Genetic Algorithm with uniform crossover should also have been tested for a 10-second generation lifetime, and all tests should be conducted with more generations to get more reliable results.


## Resources
Hornby, G., Globus, A., Linden, D., & Lohn, J. (2006). Automated Antenna Design with Evolutionary Algorithms. Space 2006. https://doi.org/10.2514/6.2006-7242

Gerges, F., Zouein, G., & Azar, D. (2018). Genetic Algorithms with Local Optima Handling to Solve Sudoku Puzzles. Proceedings of the 2018 International Conference on Computing and Artificial Intelligence - ICCAI 2018. https://doi.org/10.1145/3194452.3194463

Crossover (genetic algorithm). (2022, May 3). In Wikipedia. https://en.wikipedia.org/wiki/Crossover_(genetic_algorithm)#:%7E:text=In%20genetic%20algorithms%20and%20evolutionary,parents%20to%20generate%20new%20offspring.

GeeksforGeeks. (2019, June 21). Crossover [Illustration]. Geeksforgeeks.Org. https://www.geeksforgeeks.org/crossover-in-genetic-algorithm/