In this lecture we introduce the adversary approach to deriving complexity lower bounds.

We will consider the Min-Max problem as an example. The problem is as follows:
> Find both the Min and Max element of $n$ distinct elements, when $n$ is even

A reasonable algorithm to accomplish this might split $n$ into $n /2$ pairs. We find the max and min of each pair (in $n /2$ comparisons), then scan each pair to find the universal max and min ($n /2-1$ comparisons each). In total this takes $3n /2-2$ comparisons.

Theorem:
> Every comparison based algorithm to solve this problem takes at least $3n /2-2$ comparisons in the worst-case

There is the idea:
- Come up with an algorithm $\mathcal{A}$ to solve the Min-Max problem
- The "adversary" will come up with an input to force your algorithm to take at least $3n /2-2$ comparisons

![[Pasted image 20261202142006.png]]
An overview of the notation used in this problem. At the beginning of the algorithm, there are $n$ un-compared states, and by the end, there is one winner and loser.

The adversary's goal is to try and delay the creation of these $n-2$ mixed states for as long as possible. If each mixed state takes just one comparison, the runtime will be $n-2$. However, if they are highly delayed, then they can increase the total number of comparisons.

![[Pasted image 20261202142219.png]]
This is a list of the possible comparisons that can be made, and their outcomes. Notice that just two of these result in a new mixed element. These are the comparisons the adversary is trying to delay.
## Proof
Beginning with $n$ elements of type $N$, the algorithm must reach a state $(0, 1, 1, n-2)$. To create $n-2$ $M$'s, the algorithm must do one of the marked comparisons. Each comparison generates one $M$, converting a $W$ or $L$ to an $M$. So there are at least $n-2$ of these comparisons.

Furthermore, the algorithm must generate:
- $n-2$ $W$ or $L$ elements to become those $n-2$ $M$'s
- 1 $W$ and 1 $L$ to return as the max and min elements

In addition to the previous step, the algorithm must also create a total of $n$ $W$'s or $L$'s. The best comparison is $(N, N)\to(W, L)$, which generates one $W$ and $L$ each. So the algorithm must also do $n /2$ comparisons to create these $n$ $W$'s or $L$'s.

In total, the algorithm is forced to complete:
$$
	n-2 + \frac{n}{2} = \frac{3n}{2}-2
$$
Comparisons. As needed.
## No Cycles
But what is the adversary creates a cycle following this strategy? This would make it invalid.

Note three facts about the possible comparisons:
- Adding an edge into or out of an $N$ cannot create a cycle
- Adding an edge out of a $W$ cannot create a cycle
- Adding an edge into a $L$ cannot create a cycle

Using this method we validate all comparisons except for $(M, M)\to(M, M)$. We would like to show it is always possible to direct the added edge in a way that does not create a cycle.

Claim: Given a directed acyclic graph (DAG) $G$ and any two nodes with no edges between them, it is always possible to add a directed edge between them such that $G$ remains acyclic.

Proof: Let $u$ and $v$ be any two nodes of $G$ without any edges between them. Suppose for contradiction that adding an edge $(u, v)$ or $(v, u)$ will create a cycle.

Well, this necessarily implies that $G$ already has a path from $u$ to $v$, and a path from $v$ to $u$. Adding this edge results in a cycle, after all. However, this would also necessarily imply that there is a cycle before adding any edge. Since $G$ is a DAG, this is a contradiction.

Because the adversary can maintain (at minimum) $3n /2-2$ comparisons without ever building a cycle, the minimum number of comparisons must be $3n /2-2$.
