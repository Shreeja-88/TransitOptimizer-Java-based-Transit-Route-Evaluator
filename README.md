# 🚍 TransitOptimizer

A lightweight **Java-based route evaluation tool** that selects optimal transit routes for given origin–destination (OD) passenger requests using a heuristic combining travel time, fare, and segment capacity.

---

## 🔧 Features
- Parses segments, routes, and OD passenger data from input.
- Evaluates all feasible routes connecting the OD pair.
- Scores each route by:
  - total travel time
  - total fare
  - route capacity penalty
- Assigns passengers conservatively based on available capacity.
- Prints chosen route with estimated time, fare, and passengers assigned.

---

## 🧩 Example Input (`sample_input.txt`)
6 2 2
S1 A B 10 50 1.5
S2 B C 12 30 1.0
S3 C D 8 40 0.8
S4 A C 20 60 2.0
S5 C E 15 35 1.2
S6 E D 10 40 1.0
R1 3 S1 S2 S3
R2 4 S4 S5 S6 S3
A D 40
A E 20


---

## ▶️ Run Instructions

### 1️⃣ Compile
```bash
javac -d out src/TransitOptimizer.java

2️⃣ Run with input file
java -cp out TransitOptimizer < sample_input.txt

📊 Sample Output
OD A->D: Route=R1 Time=30min Fare=3.3 Assigned=36/40
OD A->E: Route=R2 Time=45min Fare=4.2 Assigned=31/20

🧠 How it works

Reads all segments (network edges) and routes (list of segments).

For each OD pair:

Finds routes that connect the OD contiguously.

Calculates total time, fare, and average capacity.

Scores and picks the best route.

Applies a conservative 90% capacity rule to assign passengers.

🚀 Future Improvements

Upgrade heuristic → min-cost or multi-commodity flow model.

Add transfer penalties and dynamic pricing.

Integrate with real-time traffic or ridership data.

Build a REST API + frontend visualizer.