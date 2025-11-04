# Degrees of Separation — CS50 AI

This project implements a search algorithm to determine the shortest path between two actors based on shared movie appearances. It is part of Harvard’s CS50’s Introduction to Artificial Intelligence with Python.

Given two actor names, the program constructs a graph from IMDb-style CSV data and uses Breadth-First Search (BFS) to find the minimum number of connections linking them.

## Features

Loads data on people, movies, and cast lists from CSV files.

Builds a graph where actors are nodes and shared movies form edges.

Uses BFS to guarantee the shortest path.

Displays each step in the chain as a (movie_id, person_id) pair and prints the movies connecting each actor.

## How to Run

Ensure Python 3 is installed.

Place the provided CSV files (people.csv, movies.csv, stars.csv) in a directory such as large/ or small/.

Run the program:
``` bash
python degrees.py large
```

Enter two actor names when prompted.

Example Output
3 degrees of separation.
1: Actor A and Actor B starred in Movie X
2: Actor B and Actor C starred in Movie Y
3: Actor C and Actor D starred in Movie Z

### Academic Note

This repository includes my own implementation and is shared after course completion in accordance with CS50’s academic honesty policy.

License

MIT License.
