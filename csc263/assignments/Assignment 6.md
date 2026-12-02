# Question 1
---
a.
- Create a directed graph $G$ with the $n$ nodes, list $L$
	- The direction of the edges will be determined by the content of $L$. So for $x_{i}<x_{j}$, there will be a directed edge pointing from $x_{i}$ to $x_{j}$, to indicate that $x_{i}$ must be less than $x_{j}$
- Complete a DFS on $G$
	- If there is a back edge, there is a cycle, and therefore this $L$ cannot be satisfiable
- Now that we have verified $G$ is a directed acyclic graph, use topological sort to determine the order of the output list

Begin by creating a directed graph $G$ containing the $n$ variables as nodes, and inequalities in $L$ as edges. The direction of the edges $(x_{i}, x_{j})$ should be such that $x_{i}<x_{j}$.

Now, note that if $G$ has a cycle, then $L$ cannot be satisfiable. This is simply because any cycle would imply $x_{i}<x_{j}<\dots<x_{i}$ and so $x_{i}\neq x_{i}$. To verify $G$ is acyclic, run DFS on $G$. By theorem 22.11 (presented in lecture) if there is a back edge in the DFS of $G$, then there is a cycle. Therefore, if a back edge is detected in $G$, $G$ is not satisfiable, and so return "NS".

Otherwise, $G$ is a directed acyclic graph, and so I can use topological sort to determine the assignment of $x_{1},x_{2},\dots,x_{n}$. Where each $x_{i}$ is assigned its position in topological order, from smallest to largest.

---
b.
To build a directed graph $G$ using an adjacency list $A$, each of the $n$ nodes and $m$ edges in $L$ must be added to $A$. This should take $O(n+m)$ time. Completing a DFS of $G$ will take $O(n+m)$ time. Completing topological sort on $G$ will take $O(n+m)$ time. The worst-case time complexity of this algorithm is therefore:
$$
	3 \cdot O(n+m) \in  O(n+m)
$$
# Question 2
---
a.
Define some non-empty acyclic digraph $G$. For contradiction, suppose $G$ has no sources. Then, for every node $v\in G$, there exists some edge $(u, v)$.

Pick some node $v_{1}\in G$. Then there must necessarily be some edge $(v_{2}, v_{1})$. The same must be true for $v_{2}$. Repeating this pattern yields:
$$
	\dots\to v_{i-1}\to v_{i}\to v_{i+1}\to\dots\to v_{2}\to v_{1}
$$
Since there must be a finite number of nodes in $G$, one of the nodes must eventually repeat. A repeated node would, however, result in a cycle, revealing a contradiction.

---
b.
$\implies$: Assume that a digraph is acyclic. Show that the repeated source-removal operation results in an empty graph.

Beginning with an acyclic digraph $G$, there must be at least one source (from part a). Remove that source. The resulting graph $G'$ must also be an acyclic digraph since any cycle in the smaller graph would be a cycle in the original. Part a guarantees a source as long as $G'$ is non-empty, and so this process can be repeated until an empty graph is left.

$\impliedby$: Assume the repeated source-removal operation results in an empty graph. Show that $G$ is an acyclic digraph.

Notice that if a source-removal operation results in an empty graph, then $G$ can be reconstructed exclusively by adding progressively more sources. Call this reconstructed version of $G$ $R$.

Proof by induction.

Base case: $R$ is a single node with no edges. So $R$ is trivially an acyclic digraph. As needed.

Inductive step: Suppose that $R$ is an acyclic digraph and a source $s$ is added to it. A cycle avoiding $s$ would have already existed in the old, acyclic graph, so any new cycle in the graph must pass through $s$. However, $s$ has no incoming edges, and so this isn't possible.

---
c.
- Go through the adjacency list to compute the in-degrees
	- This amounts to saving a direct access array $A$, of the $n$ nodes, and incrementing them by 1 each time $v$ shows up in an edge $(u, v)$
	- Should take $O(n+m)$ time
- Loop through $A$, add all nodes $v$ with $\text{in-degree}(v)=0$ into $S$
	- This creates a set $S$ of nodes with in-degree 0
	- Takes $O(n)$ time
- Remove the first node $u$ from $S$. Subtract the in-degree of all nodes in the adjacency list entry for $u$ by 1.
	- Should adjust the in-degree for all nodes with edges $(u, v)$
	- If one of the nodes in the list is updated to have in-degree 0, then add it to $S$
	- On the first run, this takes $n$ time at worst, then $n-1$, and so on
- Repeat these steps until $S$ is empty. If $G$ is not empty (the values of $A$ are not all zero) then $G$ has a cycle. Otherwise, $G$ does not have a cycle

Begin by computing a list $A$ of in-degrees. This can be accomplished by going through each entry of the adjacency list for $G$, and saving the data into $A$. $A$ should be a direct access array of length $n$. Each time a node $v$ shows up in an edge $(u, v)$, increment the element $A[v]$ by 1.

Construct a list of sources $S$ by searching through $A$, and appending any nodes $v$ with $\text{in-degree}(v)=0$.

Now, remove the first node $u$ in $S$. Then, subtract 1 from the in-degrees of all nodes $v$ in the adjacency list entry for $u$. If one of the nodes in $A$ is updated such that $\text{in-degree}(v)=0$, then append it to $S$. Repeat this step until $S$ is empty.

When $S$ is empty, check if $G$ is empty. That is, if the values of $A$ are not all zero, then $G$ has a cycle, otherwise, $G$ is acyclic.

```
# Compute the in-degrees
A = direct access list of length n
for edge (u, v) in G:
	A[v] += 1

# Create the set S
S = []
for i = 0 ... len(A):
	if A[i] == 0: S.append(i)

# Source-removal
while S is not empty:
	source = S.pop()
	for node in G[source]:
		A[node] -= 1
		if A[node] == 0: S.append(node)

# Output
for degree in A:
	if degree > 0: return "Has cycle"
return "Does not have cycle"
```

This algorithm maintains a set $S$ of every source in $G$, and processes them exactly once, when their in-degree is 0. When the loop ends, the nodes with a non-zero in-degree in $A$ are the nodes that haven't been removed from $G$. This implies that the remaining graph has no source, but is non-empty, and so by part b must have a cycle.

---
d.
Searching through the adjacency list to initialize $A$ takes $O(n+m)$ time. Then, going through $A$ and building the set $S$ of sources takes at most $O(n)$ time.

When a source $s$ is removed from $G$, it costs $O(1+\text{out-degree}(s))$. That is, constant work to remove the node itself, and plus one to decrement every outgoing edge. When all $s \in G$ have been removed, it will take overall $O(n+m)$ time to remove the nodes, and adjust the in-degree for each edge. This is because each edge is checked at most one time before its removal.

To verify if $G$ is indeed empty at the termination of the algorithm, it will take $O(n)$ time. The total running time is therefore:
$$
	O(n+m) + O(n) + O(n+m) + O(n) \in O(n+m)
$$
# Question 3
---
1.
I will solve this problem using a modified version of Kruskal's algorithm. The vertices will be represented with a tree/disjoint set structure, and the damaged roads sorted inside of a min-heap.
- Note: assume the tree structure is using the weighted union heuristic and path compression

Begin by building a spanning forest containing all the undamaged roads, and a list of the damaged roads $D$. This can be done by searching through every edge in $R$. If some edge $(u, v)$ has zero cost, then union $u$ and $v$, and add $(u, v)$ to the list of MST edges. Otherwise, add the road to $D$.

$D$ should now contain all $k$ of the damaged roads. Build a min heap out of $D$, and extract the roads out of $D$ until it is empty. This can be done identically to Kruskal's algorithm. Using disjoint sets, a damaged road $(u, v)$ is checked if it connects two unconnected cities. If not, then reject the change, otherwise, accept it.

---
2.
```
# A simple in-line function to insert a new edge without creating a cycle
func insert_edge((u, v), edges):
	r = Find(u)
	s = Find(v)
	if r != s then
		Union(r, s)
		edges.add((u, v))

# Prepare the disjoint sets
for each vertex in V:
	MakeSet(vertex)
zero_cost_edges = {}
D = []

# Filter out the damaged roads
for i = 1...m:
	if R[i].cost == 0:
		insert_edge(R[i].edge, zero_cost_edges)
	else:
		D.append(R[i])

# Apply Kruskal's algorithm on the damaged roads
BuildMinHeap(D)
repaired_roads = {}
while D is not empty:
	insert_edge(Extract_Min(D), repaired_roads)

return repaired_roads
```
---
4.
It will take $O(\lvert V \rvert)=O(n)$ time to create $n$ singleton sets.

Then, to filter out the damaged roads, a loop will always run $m$ times. Inside of this loop, everything is constant time except for the Union-Find algorithms. Assuming weighted-union path-compression tree structures, the two Find operations will take $O(\log^* n)$ time each. The runtime of this loop will therefore be $m\cdot O(\log^* n)=O(m\log^* n)$ in total.

In the final step, BuildMinHeap($D$) can be done in $O(k)$ time, since $D$ will have at most $k$ elements. Similarly, the following while-loop will iterate $k$ times.

Inside of the while-loop, each Extract_Min operation will take $O(\log k)$ time. The two Find operations will take $O(\log^* n)$ time, and everything inside the if-statement will take constant time. The total runtime for this loop is $k\left( O(\log k)+O(\log^* n) \right)\in O(k\log k)+O(k\log^* n)$.

I conclude that the full runtime of this algorithm is:
$$
	O(n) + O(m\log^*n) + O(k) + O(k\log k) +O(k\log^*n)
$$
Notice $n\leq m$ and $k\leq m$, $O(n)$ and $O(k)$ are the smallest terms. And $O(k\log^*n)$ is absorbed by the larger $O(m\log^*n)$. The overall runtime simplifies into:
$$
	O(m\log^*n) + O(k\log k) = O(m\log^*n+k\log k)
$$
Which is a slightly tighter bound than the requested $O(m\log^*m+k\log k)$.

---
3.
Define $G=(V, E)=(V, R)$ as a connected graph. My algorithm should output a spanning tree $T$ whose set of roads has minimum total cost. Since the undamaged roads have zero cost, this is functionally equivalent to finding an MST of $G$.

This proof will be split into two parts. One detailing the first loop, which constructs a forest $F$ of zero-cost edges, and a second part going over the use of Kruskal's algorithm in constructing an MST of $G$ out of $F$.

To show that the first loop constructs a forest $F$ of zero-cost edges, I maintain the following loop invariant after $i$ iterations:
1. The edges in `zero_cost_edges` form a forest $F_{i}$ whose edges have zero cost
2. The disjoint sets correspond exactly with the connected components of $F_{i}$
3. $D$ contains the edges of $R[1\dots i]$ with positive cost

Proof:

When $i=0$, there are $n$ singleton sets. $F_{0}$ and $D$ are both empty, and so the invariant trivially holds. For each subsequent iteration, an edge $(u, v)$ is inspected such that:
1. If $R[i].\text{cost}>0$ then it is appended to $D$. The first conditions 1-2 are unaffected, and condition 3 is satisfied.
2. If $R[i].\text{cost}=0$ then, under the condition that $\text{Find}(u)\neq\text{Find}(v)$, $u$ and $v$ are joined into the same set. $F_{i}$ is acyclic, and so remains a valid forest with the disjoint sets corresponding with its connected components. Conditions 1-2 are maintained, and condition 3 is unaffected.

At the termination of the first loop, $F=F_{m}$ is a forest of zero-cost edges, and $D$ is the list of all damaged roads in $R$.

Since $F$ has zero-cost, it is necessarily part of the MST of $G$. That, or some variation of $F$ that connects the same cities. Briefly, this can be shown by considering any MST $T$ of $G$. Suppose there is some edge $e\in F$ but $e\not\in T$. Then, add $e$ to $T$, creating a cycle. Removing the heaviest edge from that cycle will result in another MST. Repeat this for all such edges $e$, and the resulting MST will contain $F$.

Recall that the second loop is responsible for creating an MST out of $F$. Let $A$ be the set of edges added to `repaired_roads`. I maintain the following invariant,
1. $A\cup F$ is a forest
2. The disjoint sets correspond with the connected components of $A\cup F$
3. $A\cup F$ is contained in some MST of $G$
4. Every edge in $D$ that has been extracted and rejected closes a cycle whose edges are in $A\cup F$.

Proof:

Before the loop $A=\emptyset$. Conditions 1-3 carry over from the properties of $F$. Condition 4 is trivially true, because no edges have been extracted. Let $e=(u, v)$ be the next edge extracted from $D$. $e$ must be among the cheapest edges, because $D$ is a min-heap. If there is a tie, then the edges are picked in some arbitrary order. $e$ is inspected such that:
1. $e$ has $\text{Find}(u)\neq\text{Find}(v)$ and is accepted by joining $u$ and $v$ into the same set. By the MST construction theorem, the two components joined by $e$ is valid because $e$ is of minimum weight. $A\cup F$ remains contained in some MST of $G$. Conditions 1-3 are maintained, and condition 4 is unaffected.
2. $e$ has $\text{Find}(u)=\text{Find}(v)$ and is rejected. Conditions 1-3 are unaffected, since $A\cup F$ validated them before this step. Condition 4 is maintained, as this edge would have closed a cycle in $A\cup F$.

At the conclusion of the second loop, every damaged road has been accepted or rejected. Since $G$ is connected, $A\cup F$ connects all cities, and so is an MST of $G$. I conclude the output nodes in $A$ contains the minimum total cost of damaged roads that should be repaired.