# Network Topology & Adjacency Matrix Structural Analyzer

This directory contains a Python framework designed to parse directed graph edges, build dense adjacency matrices, and analyze high-level structural topological properties ($t_1$ through $t_7$).

##  Implemented Methodology
* **Dynamic Adjacency Matrix Construction:** Transforming runtime-entered graph coordinate arrays into structured binary configurations.
* **Topological Vertex Classification:** Categorizing nodes into strict subsets: source nodes (pure outputs), sink nodes (terminal state destinations), and intermediary routing pathways.
* **Matrix Nilpotency Verification:** Elevating the adjacency matrix through iterative powers ($\text{dot}(A, A^k)$) to programmatically test for structural acyclicity (DAG conditions) and evaluate finite step reachability vectors.
* **Metric Multi-stage Integration:** Extracting mathematical metrics from structural matrices across changing loop configurations.

##  Technologies Used
* **Python 3**
* **NumPy:** For matrix transformations, array masking, and matrix dot product powers.
