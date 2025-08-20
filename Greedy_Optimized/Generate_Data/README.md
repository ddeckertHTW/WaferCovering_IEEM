# generate_solutions_Multiprocessing
This file generates multiple solutions at once from one input file. (Can take a library or list of InputFiles )
Runs each one for the desired loop amount (default: 500) with an timeout of 7200 sec. (Values can be changed in the file) and saves the best result. 

# generate_stacked_chain_map
Generates a solution from a Inputfile and then STACKS another solution on TOP of this solution. This attempts to find the optima of stacked maps and the global best solution (of the stacked map) instead of the local one.

# generate_Statistic_Greedy_All
Generate a statistics file by generating a result for a input map (default: 500) times and repeating that loop (default: 5) times. The statistics file will contain all relevant Information like Min, Max, Mean, Median, Range, Variance, std_dev and all Values.
