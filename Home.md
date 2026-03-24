# Campus Path Optimizer

A web-based application that helps users navigate George Mason University by computing the optimal walking path between two locations using the A* pathfinding algorithm.

---

## Team Members
- Dat Nguyen
- Shaima Tora
- Yusef Musa  
- Al Rahman
- Ryan Chowdhury

---

## Project Overview
The Campus Path Optimizer allows students and visitors to quickly find the most efficient route between two locations on campus. By leveraging OpenStreetMap data and graph-based pathfinding, the system provides accurate and optimized navigation.

Users can select a starting point and destination, and the system will compute and display the best route along with estimated distance and travel time.


Imagine if a student at George Mason University woke up late before heading to class. His usual route from his dorm takes him 30 minutes, so does he know any faster ways to get to the building where his class is held? Well, worry not. GMU Campus PathFinder is a website that calculates a shorter and visualized route from their respective location to their destination shown through the campus map. Instead of taking time to guess what routes to take, you can use PathFinder to find the most efficient paths to your classrooms.

Once the user provides query input of the start building and destination building, React will send query information to the server to pull the shortest path, where OpenStreetMap information is. By using the OpenStreetMap data from the database, the shortest path or distances between buildings will be computed, and this computation will then be pulled into a mapped out display of the route for the user.
![Flow_chart update](https://github.com/user-attachments/assets/c4740a82-dcf8-4412-913c-643dec1542f1)


---

## List of features:
* Directions display for how to input start and end points on map

* Shortest path Display 

* Map Display

* [Selecting specific starting and destination markers on map just by using a mouse/finger](https://github.com/dnguy36/CS321-Project/wiki/User-Story-Boards#selecting-specific-starting-and-destination-markers-on-map-just-by-using-a-mouse-or-finger)

* Dropdown selection of start and destination buildings 

* Hovering over marker points to display what they are

---

## Tech Stack
- Python (FastAPI)
- OpenStreetMap (OSMnx)
- NetworkX (Graph handling)
- Leaflet.js (Map visualization)
- HTML / CSS / JavaScript
- GraphML (graph storage)
- JSON (API responses)

---

## Navigation
- [System Overview](System-Overview)
- [Use Case Diagram](Use-Case-Diagram)
- [Features (Backlog)](Features)
- [User Stories](User-Stories)
- [MVP Plan](MVP-Plan)
- [Architecture / Design](Architecture)
- [Research / References](Research)

---

## Repository
GitHub Repository:  
https://github.com/dnguy36/CS321

---

## Goal
The goal of this project is to build a functional MVP that demonstrates efficient campus navigation using graph-based algorithms, while providing a foundation for future enhancements such as accessibility routing and real-time path optimization.