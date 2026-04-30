# Technologies Used

## Backend

| Technology | What it does |
|------------|--------------|
| **Python** | The main coding language the project is written in |
| **FastAPI** | Runs the server and handles requests from the frontend |
| **Uvicorn** | Starts up the server so the app can run locally |
| **OSMnx** | Pulls real map data from OpenStreetMap to build the campus walking paths |
| **NetworkX** | Stores the campus map as a grid of points and connections so we can search through it |

## Pathfinding

| Technology | What it does |
|------------|--------------|
| **Custom A\* Algorithm** (`routing.py`) | Finds the shortest walking path between two buildings by making smart guesses about which direction to search first |
| **Haversine Formula** (`graph_utils.py`) | Calculates the straight-line distance between two GPS points on Earth |

## Frontend

| Technology | What it does |
|------------|--------------|
| **HTML / CSS / JavaScript** | Builds and styles the webpage the user sees |
| **Leaflet.js** | Displays the interactive map and draws the route on screen |
| **OpenStreetMap Tiles** | The actual map images that load in the background |

## Data Files

| File | What it stores |
|------|----------------|
| `campus_graph.graphml` | The pre-built map of GMU walking paths — 2,874 points and 7,846 connections |
| `pois.json` | The names and GPS locations of 12 campus buildings |

## Design patterns

1. The campus map is only made once on startup and then reused for every request after that
2. The API endpoints hide the pathfinding logic from the frontend
3. The app loads a saved map file (cached) and only downloads from the internet if it doesn't already exist
4. Each file is separated by one job keeping workspace clean
5. Distance estimation in the A* algorithm is kept in a own function so it can be modified without modifying the rest of the algorithm