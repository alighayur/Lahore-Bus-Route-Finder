# Lahore Bus Route Finder

A web-based bus route finder for Lahore, built as a **Data Structures** semester project at The University of Lahore. It models the city's bus network as a weighted graph and finds the shortest-distance route (Dijkstra) or the fewest-stops route (BFS) between any two stops.

---

## Group Members

| Name | Roll No. |
|---|---|
| Zain Ul Abidin | 70180810 |
| Abdul Basit | 70181091 |
| Ali Ghayur | 70181098 |

**Department:** Computer Science, The University of Lahore
**Section:** 4E
**Submitted to:** Prof. Nimra Muhammad Iqbal

---

## Features

- **Shortest Distance**: finds the route with the fewest kilometres using Dijkstra's algorithm.
- **Least Stops**: finds the route through the fewest stops using Breadth First Search.
- **Search Stop**: finds a stop by name (case-insensitive) and lists its neighbours and road distances.
- **Explore**: lists every reachable stop in Depth First Search order.
- **Add New Road**: adds a road (and new stops) while the program is running.
- **Search History**: shows the last five routes searched.
- **All Routes**: prints the complete adjacency list of the network.

The network has **23 stops** and **30 roads**. Distances are approximate values chosen for academic purposes.

---

## Data Structures and Algorithms

All data structures are written by hand as JavaScript classes (no built-in libraries).

| Concept | Used for |
|---|---|
| Graph (adjacency list) | Stores stops and roads |
| Hash map (`stopIndex`) | Converts a stop name to its number in O(1) |
| Queue | BFS (Least Stops) |
| Stack | Rebuilding the final route from the parent array |
| Priority queue | Dijkstra (Shortest Distance) |
| Singly linked list | Search history (last 5) |
| Bubble sort | Alphabetical order of stop names |
| Binary search | Finding a stop by name |
| DFS (recursion) | Explore feature |

---

## Tech Stack

- HTML5, CSS3, JavaScript (ES6)
- Single-file web app (about 20 KB), no server, database or installation needed

---

## How to Run

**Requirements:** any modern web browser (Chrome, Edge, Firefox) on a computer or phone. No internet is needed to run the project.

1. Clone or download the repository:
   ```bash
   git clone https://github.com/alighayur/Lahore-Bus-Route-Finder.git
   ```
   Or click **Code → Download ZIP** on GitHub and extract it.
2. Open the project folder.
3. Double-click **`index.html`** (the main HTML file) to open it in your browser.
4. Choose a **From** stop and a **To** stop, then click **Shortest Distance** or **Least Stops**.

---

## Demo / Test Inputs

Use these inputs to see the project working:

| Test | Input | Expected result |
|---|---|---|
| Shortest distance | Shahdara to Airport | Shahdara, Azadi Chowk, Data Darbar, Bhati Gate, Anarkali, Mall Road, Cantt, Airport. 23 km, 7 stops |
| Least stops | Shahdara to Airport | Shahdara, Azadi Chowk, Railway Station, Lakshmi Chowk, Mall Road, Cantt, Airport. 24 km, 6 stops |
| Short trip | Liberty to Model Town | Liberty, Kalma Chowk, Model Town. 6 km, 2 stops |
| Same stop | Gulberg to Gulberg | Error: Please select different stops |
| Search (lowercase) | `kalma chowk` | Found. Ichhra 3 km, Liberty 2 km, Model Town 4 km, Garden Town 2 km |
| Unknown stop | `Gulshan` | Stop not found |
| Explore | `Shahdara` | All 23 stops listed in DFS order |
| Invalid road | Distance `0` | Error: Please fill all fields correctly |
| Add road | Mall Road to Airport, 5 km | Road added. Shahdara to Airport now 15 km, 6 stops |
| No route | Stop X to Stop Y, then Shahdara to Stop X | No route found |
| History limit | Six searches in a row | Only the latest five are shown |

Note how the same trip (Shahdara to Airport) gives different routes: Dijkstra saves distance, BFS saves stops.

---

## Demo Video

[Watch the demo video](ADD-YOUR-VIDEO-LINK-HERE)

---

## Limitations

- Distances are approximate, not from an official survey.
- Roads added at run time are lost when the page is refreshed.
- Adding the same road twice creates a duplicate edge.
- No option to delete a road or stop.
- Bus numbers, fares and timings are not included.

## Future Enhancements

- Replace the sorted-array priority queue with a binary min heap.
- Save the network in local storage or an online database.
- Show routes on a real map of Lahore.
- Add Metro Bus, Orange Line and Speedo feeder routes with fares and timings.
- Add delete/update options for roads and stops.
- Build a mobile app version.

---

## Links

- Group repository: https://github.com/zainilyas262/Data_structures_Based_bus_route_FInder
- This repository: https://github.com/alighayur/Lahore-Bus-Route-Finder
