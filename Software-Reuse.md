## External Libraries (Not Original Code)
| Library | Author / Source | How it is used |
|---------|-----------------|----------------|
| **Leaflet.js** | Vladimir Agafonkin, open source (BSD 2-Clause) | Displays the interactive map and draws the route on screen |
| **OSMnx** | Geoff Boeing, open source (MIT) | Downloads the GMU campus road network from OpenStreetMap |
| **NetworkX** | NetworkX developers, open source (BSD 3-Clause) | Stores and traverses the campus graph data structure |
| **FastAPI** | Sebastián Ramírez, open source (MIT) | Runs the backend web server and API |
| **OpenStreetMap data** | OpenStreetMap contributors (ODbL license) | Map tiles and walking path data for the GMU campus |

## Code Reuse

The A\* routing algorithm in our 'routing.py' was an original implementation based off the common algorithm. We did use help from https://www.geeksforgeeks.org/dsa/a-search-algorithm/ to get a foundation of the algorithm and tweaked it to work with our graph and project.

The Haversine formula in 'graph_utils.py' was also based off https://www.geeksforgeeks.org/dsa/haversine-formula-to-find-distance-between-two-points-on-a-sphere/. We modified it to work for our project.

The OSMnx graph loading in 'building_graph.py' used snippets of code and inspiration from https://github.com/gboeing/osmnx-examples.

Overall we think that reuse was beneficial in our case as it allowed us to focus on building our project rather than reinventing a tool that already exists. However, when trying to reuse the code, we found there to be a lot of compatibility issues which needed extensive modifications to work with our project. This challenges the idea that reuse wont be as useful for very specific requirements as off the shelf solutions would not fit.