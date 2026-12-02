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
# Prepare the disjoint sets
for each vertex in V:
	MakeSet(vertex)
MST_edges = {}
D = []

# Filter out the damaged roads
for i = 1...m:
	if R[i].cost > 0:
		D.append(R[i])
	else:
		(u, v) = R[i].edge
		Union(Find(u), Find(v))
		MST_edges.append((u, v))

# Apply Kruskal's algorithm on the damaged roads
BuildMinHeap(D)
while D is not empty:
	(u, v) = Extract_Min(D)
	r = Find(u)
	s = Find(v)
	if r != s then
		Union(r, s)
		MST_edges.append((u, v))
```
---
4.
It will take $O(\lvert V \rvert)=O(n)$ time to create $n$ singleton sets.

Then, to filter out the damaged roads, a loop will always run $m$ times. Inside of this loop, everything is constant time except for the Union-Find algorithms. Assuming weighted-union path-compression tree structures, the two Find operations will take $O(\log^* n)$ time each. The runtime of this loop will therefore be $m\cdot O(\log^* n)=O(m\log^* n)$ in total.

In the final step, BuildMinHeap($D$) can be done in $O(k)$ time, since $D$ will have at most $k$ elements. Similarly, the following while-loop will iterate $k$ times.

Inside of the while-loop, each Extract_Min operation will take $O(\log k)$ time. The two Find operations will take $O(\log^* k)$ time, and everything inside the if-statement will take constant time. The total runtime for this loop is $k\left( O(\log k)+O(\log^* k) \right)\in O(k\log k)$.

I conclude that the full runtime of this algorithm is:
$$
	O(n) + O(m\log^*n) + O(k) + O(k\log k) \in O(m\log^*n + k\log k)
$$
- I'm not sure how I'm supposed to get $O(m\log^*m+k\log k)$. But isn't $\log^*n$ slightly faster than $\log^*m$?
