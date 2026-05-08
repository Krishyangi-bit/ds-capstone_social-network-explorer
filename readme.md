# 🌐 Social Graph Connect

<div align="center">

### Capstone Project — Data Structures & Algorithms

A Python-based social networking simulator demonstrating graph traversal, hashing, recommendation systems, and relationship discovery.

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://python.org)
[![Project](https://img.shields.io/badge/Capstone-DSA_Project-success.svg)]()
[![CLI](https://img.shields.io/badge/Mode-Command_Line-purple.svg)]()

</div>

---

# 👩‍🎓 Student Details

| Field           | Information      |
| :-------------- | :--------------- |
| **Name**        | Krishyangi Dixit |
| **Roll Number** | 2501010156       |
| **Course**      | B.Tech CSE Core  |
| **Section**     | A                |

---

# 📖 About The Project

Social Graph Connect is a command-line social networking application developed using fundamental Data Structures and Algorithms concepts in Python.

The system allows users to:

* create and manage profiles,
* establish friendships,
* explore relationship networks,
* discover mutual connections,
* and generate smart recommendations.

The project focuses heavily on practical implementation of:

* Hash Tables
* Graphs
* BFS Traversal
* DFS Traversal
* Sorting Algorithms
* Recommendation Logic

---

# 🚀 Main Features

## 👤 User Profile Management

User profiles are stored using Python dictionaries, conceptually representing hash table behavior.

### Supported Functionalities

* Add new users
* Update user information
* Retrieve profile data
* Store interests and location details

### Example User Profile

```python
{
    "name": "Alice",
    "age": 21,
    "interests": ["coding", "music", "movies"],
    "city": "Delhi"
}
```

---

## 🤝 Friendship Network

The friendship system is modeled using an adjacency-list graph representation.

### Features

* Add friendships
* Remove friendships
* View friend lists
* Dynamic graph updates

### Internal Graph Representation

```python
{
    "alice": {"bob", "carol"},
    "bob": {"alice", "dave"}
}
```

This structure provides efficient lookup and scalable relationship management.

---

# 🔍 Graph Traversal Algorithms

## 1️⃣ Breadth First Search (BFS)

Breadth First Search is used to identify the shortest connection path between two users.

### Applications

* Degrees of separation
* Mutual connection discovery
* Shortest relationship path

### Complexity

```text
Time Complexity  : O(V + E)
Space Complexity : O(V)
```

Where:

* `V` = number of vertices/users
* `E` = number of edges/friendships

---

## 2️⃣ Depth First Search (DFS)

Depth First Search recursively explores the network to discover extended friendship chains.

### Applications

* Friends-of-friends discovery
* Deep network traversal
* Community exploration

### Complexity

```text
Time Complexity  : O(V + E)
Space Complexity : O(V)
```

---

# 💡 Recommendation System

The recommendation engine suggests users based on shared interests and network similarity.

## Recommendation Process

1. Ignore already connected users
2. Compare common interests
3. Calculate similarity score
4. Rank users using sorting

### Example

```text
Alice  → [music, coding, gaming]
Carol  → [coding, gaming]

Matched Interests = 2
```

Users with higher similarity scores appear first in recommendations.

---

# 📂 Project Directory

```text
SocialGraphConnect/
│
├── main.py
├── graph.py
├── profiles.py
├── bfs_dfs.py
├── recommendations.py
├── sorting.py
├── test_cases.py
├── output.txt
└── report.md
```

---

# ▶️ Running The Application

## Start the Main Program

```bash
python main.py
```

The command-line interface allows users to:

* create profiles,
* add friendships,
* search paths,
* explore networks,
* and generate recommendations.

---

# 🧪 Testing

Automated test cases are included to verify all major functionalities of the system.

## Execute Tests

```bash
python test_cases.py
```

The tests validate:

* profile creation,
* friendship management,
* BFS traversal,
* DFS traversal,
* and recommendation accuracy.

---

# 📊 Complexity Analysis

| Operation              | Complexity |
| :--------------------- | :--------- |
| Add User               | O(1)       |
| Retrieve User          | O(1)       |
| Add Friendship         | O(1)       |
| Remove Friendship      | O(1)       |
| BFS Traversal          | O(V + E)   |
| DFS Traversal          | O(V + E)   |
| Recommendation Sorting | O(N log N) |

---

# 🧠 Concepts Implemented

* Hash Tables
* Graph Data Structure
* Adjacency List Representation
* Breadth First Search
* Depth First Search
* Sorting Algorithms
* Set Operations
* Recommendation Logic

---

# 🎯 Learning Outcomes

This project demonstrates practical implementation of Data Structures concepts in a real-world inspired application.

Key learnings include:

* efficient data organization,
* graph traversal techniques,
* relationship modeling,
* pathfinding algorithms,
* and modular Python programming.

---

# ✅ Conclusion

Social Graph Connect combines multiple DSA concepts into a single interactive system capable of simulating user relationships and intelligent recommendation behavior.

The project emphasizes clean architecture, scalable graph handling, and algorithm-driven design using Python.

---

<div align="center">

### ⭐ Capstone Project — Social Graph Connect

Python • Graphs • Hashing • BFS • DFS • Recommendations

</div>
