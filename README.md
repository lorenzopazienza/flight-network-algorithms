# Flight Network Algorithms

Group project for the Algorithms course (BSc in Management and Artificial Intelligence, Luiss Guido Carli, academic year 2024/2025), by Group AA:

- Yara Messina
- Silvia Monteleone
- Riccardo Palleschi
- Lorenzo Pazienza

The project applies sorting, search, tree, and graph algorithms to three flight datasets of increasing size and compares their running times. The final presentation is in [`slides/Group_AA_Final_Submission.pdf`](slides/Group_AA_Final_Submission.pdf).

## What the project does

**Task 1: data and sorting**
- Loads the flight records line by line into dictionaries keyed by a unique ID, for constant-time lookups later.
- Plots every airport on an interactive 3D globe with its departures, arrivals, average delays, and most frequent carrier.
- Races insertion sort, quick sort, and bubble sort on the small, medium, and large datasets. Insertion sort runs in linear time on the large dataset because it is already sorted.

**Task 2: search and trees**
- Times linear search, binary search, dictionary lookup, and a binary search tree (BST) lookup on 100,000 flight records.
- Builds a BST and an AVL tree from the same unsorted records and compares their node-depth distributions.
- Ranks carriers by number of flights, average departure and arrival delay, and total distance, in an interactive bar chart.

**Task 3: network and graphs**
- Builds the airport network with NetworkX: each airport is a node and each route an edge, with edge width for flight volume and edge color for average delay.
- Compares breadth-first and depth-first traversal on a small part of the network.

## Repository contents

```text
notebook.py                          all three tasks (exported from the group's Colab notebook)
Data.zip                             the three flight datasets and the airport code table
slides/Group_AA_Final_Submission.pdf final presentation
LICENSE                              MIT License
```

## Data

`Data.zip` contains the course datasets: `flights_small.txt`, `flights_medium.txt`, and `flights_large.txt` (synthetic flight records), and `airport_codes.txt`.

The 3D globe also uses airport coordinates from two public sources, which are not included here. To run that part, download them into `data/` with these file names:

- `airports.dat.txt`, from [OpenFlights](https://openflights.org/data.php)
- `airports-code@public.csv`, from [Opendatasoft](https://data.opendatasoft.com/explore/dataset/airports-code%40public/table/)

## Running it

```bash
unzip Data.zip                       # creates data/
pip install plotly networkx
python notebook.py
```

The code was written as a Colab notebook, so it is easiest to run cell by cell in Jupyter or Colab. Building the BST on `flights_large.txt` is slow because the tree is unbalanced, so the BST experiments use `flights_medium.txt`.

## License

MIT License, see [`LICENSE`](LICENSE). The course datasets in `Data.zip` are not covered by this license.
