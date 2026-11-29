# Question 1
---
a.
- Create a directed graph $G$ with the $n$ nodes, list $L$
	- The direction of the edges will be determined by the content of $L$. So for $x_{i}<x_{j}$, there will be a directed edge pointing from $x_{i}$ to $x_{j}$, to indicate that $x_{i}$ must be less than $x_{j}$
- Complete a DFS on $G$
	- If there is a back edge, there is a cycle, and therefore this $L$ cannot be satisfiable
- Now that we have verified $G$ is a directed acyclic graph, use topological sort to determine the order of the output list

Begin by creating a directed graph $G$ containing the $n$ variables as nodes, and inequalities in $L$ as edges. The direction of the edges $(x_{i}, x_{j})$ should be such that $x_{i}<x_{j}$.

Now, note that if $G$ has a cycle, then $L$ cannot be satisfiable. This is simply because any cycle would imply $x_{i}<x_{j}<\dots<x_{i}$ and so $x_{i}\neq x_{i}$. To verify $G$ is acyclic, run DFS on $G$. By theorem 22.11 (presented in lecture) if there is a back edge in the DFS of $G$, then there is a cycle. Therefore, if a back edge is detected in $G$, $G$ is not satisfiable.

Otherwise, $G$ is a directed acyclic graph, and so I can use topological sort to determine the assignment of $x_{1},x_{2},\dots,x_{n}$.

---
b.
To build a directed graph $G$, it should take $O(n+m)$ time using an adjacency list. Completing a DFS of $G$ will take $O(n+m)$ time. Completing topological sort on $G$ will take $O(n+m)$ time. The worst-case time complexity of this algorithm is therefore:
$$
	3\times O(n+m) \in O(n+m)
$$
# Question 2
---
a.
