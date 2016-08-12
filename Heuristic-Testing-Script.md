Introduction:
The purpose of the heuristic testing script is to test an algorithm that attempts to find the optimal order in which edge binomials should be multiplied. This is compared with a randomized ordering to determine if the algorithm is effective.

Operation:
The script and all the files it uses are stored in a folder called "testing". This contains a Python script, along with a modified version of the PReach software and a Makefile. Instead of a single "Cut.cpp" file, there is are "CutRandom.cpp" and "CutOptimized.cpp". These are used to build two separate executable files. The Python script runs each of these a certain number of times (stored in a configuration file), and records the average running time and standard deviation (used to distinguish improvement from random fluctuations). It is important to note that only the time used to multiply polynomials is recorded. The script starts a process for each of the system's cores and divides the tasks between them, and the results are written to a shared file.

Usage:
To build the necessary executable files, navigate to the /testing directory and type "make". Run the testing script using a version of Python 3 (developed with version 3.4). The results will be written to a file in the main project directory titled "heuristicResults.txt".