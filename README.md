
# Assignment 4 – Smart City / Campus Scheduling

## Features

- ✅ Strongly Connected Components (Tarjan's algorithm)
- ✅ Condensation DAG
- ✅ Topological Sort (Kahn's algorithm)
- ✅ Shortest & Longest Paths in DAG
- ✅ Metrics collection (timing, DFS calls, relaxations, pops)
- ✅ JSON input parsing via Jackson

---

## Project Structure

```
src/
├── main/java
│   ├── graph/scc/           # SCC (Tarjan)
│   ├── graph/topo/          # Topological Sort
│   ├── graph/dagsp/         # DAG Shortest Paths
│   ├── utils/               # Metrics
│   └── main/                # Main.java
├── test/java                # JUnit tests
data/                        # Input datasets (tasks.json)
```

---

## How to Run

```bash
mvn clean compile
mvn exec:java -Dexec.mainClass="main.Main"
```

---

## Input Format – `tasks.json`

```json
{
  "graphs": [
    {
      "directed": true,
      "n": 6,
      "edges": [
        {"u": 0, "v": 1, "w": 2},
        {"u": 1, "v": 2, "w": 3}
      ],
      "source": 0,
      "weight_model": "edge"
    }
  ]
}
```

---

## Notes

- Weight model: **edge weights**
- SCC and DAG-SP are modular and tested.
- Metrics printed per graph.

---

## Authors

- Generated with ❤️ by AI assistant
# Assignment4_DAA
