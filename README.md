# Task-Dependency-Management-System
Task Dependency Management System using directed graphs and DFS-based cycle detection to identify and prevent circular dependencies in task workflows.
# Task Dependency Management System

A Task Dependency Management System that models tasks as a **directed graph** and uses a **DFS-based cycle detection algorithm** to identify and prevent circular dependencies in task workflows.

---

## 🚀 Features
- Represents tasks and dependencies using directed graphs
- Detects both **direct and indirect circular dependencies**
- Ensures valid task execution order
- Efficient and scalable solution
- Clean and modular design

---

## 🧠 Algorithm & Approach
Each task is represented as a node and each dependency as a directed edge.  
To detect circular dependencies, the system uses **Depth-First Search (DFS)** with:
- A **visited set** to track processed tasks
- A **recursion stack** to track the current dependency path

If a task is encountered that already exists in the recursion stack, a **circular dependency is detected**.

### Time Complexity
- **O(V + E)**  
  - `V` = number of tasks  
  - `E` = number of dependencies

### Space Complexity
- **O(V)** due to recursion stack and visited tracking

---

## 📂 Project Structure
