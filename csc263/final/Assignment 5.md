# Question 1
---
a.
I will charge $2\alpha$ on Add, and 0 on Reduce.

---
b.
Would like to prove that:
1. Each element in $S$ has $2\alpha$ credit
2. Total charge $\geq$ total cost

I would like to prove the credit invariant for an arbitrary list of $m$ operations. This may contain a mixture of Add and Reduce operations. Proof by induction.

Base case: $m=0$
- There are no operations, and no elements have been added to $S$
- The credit invariant is trivially proven

Inductive step: Assume the credit invariant holds after $m$ steps. I would like to show it holds after $m+1$ steps.

Case 1: Next operation is an Add.
- Then the new element is charged $2\alpha$ credit
- The total cost of an Add is 0, so the total charge is trivially greater than the total cost
- The new element has $2\alpha$ credit, and (by the inductive hypothesis) all previous elements also had $2\alpha$ credit. So all elements have $2\alpha$ credit
- Credit invariant is proven

Case 2: Next operation is Reduce.
- This operation will cost $\alpha n$. I will pay the cost for this with the $\lceil n /2 \rceil$ removed elements.
$$
	2\alpha \left\lceil  \frac{n}{2}  \right\rceil \geq  2\alpha\left( \frac{n}{2} \right) = \alpha n
$$
- So the removed $\lceil n /2 \rceil$ elements can pay for the cost without touching the remaining $\lfloor n /2 \rfloor$ elements.
- Total charge $\geq$ total cost, as needed.
- By the inductive hypothesis, all the elements in $S$ have $2\alpha$ credit, so all the remaining elements in $S$ still have $2\alpha$ credit. As needed.

In all cases, the credit invariant is upheld.

---
c.
The amortized cost is therefore,
$$
	\frac{2\alpha m}{m} =2\alpha \in O(1)
$$
# Question 3
---
a.
Maintain a direct access list $L$ of potential leader nodes.

Iterate through $A$, row by row, going over the elements on the diagonal (since they are all trivially 0). Denote the current edge in $A$ as $(u, v)$.
1. If $(u, v)=0$, then remove $v$ from $L$.
2. If $(u, v)=1$, then remove $u$ from $L$.
After going through all the edges in $A$, the only element still in $L$ will be the leader node (if there is one).

---
b.
In the worst-case, my algorithm will check all values in $A$ that are not on the diagonal (in fact, it does this every time). The number of elements in $A$ is $\lvert V \rvert^{2}$. The number of elements along the diagonal is $\lvert V \rvert$. So the worst-case running time is:
$$
	\lvert V \rvert ^{2} - \lvert V \rvert = n^{2}-n\in \Theta(n^{2})
$$
---
c.
For the adjacency list, do the same thing. Name the list of potential leader nodes $C$ this time.

For all edges $(u, v)\in L$,
1. If $(u, v)$ is found in $L$, then remove $u$ from the list of candidates
2. If $(u, v)$ is not found in $L$, then remove $v$ from the list of candidates

For example, if $\lvert V \rvert=4$, and there is some element of $L$ like: $1\to 2, 4$. Then 1 and 3 are both removed from the list of leader candidates. Something like $1\to$, however, would preserve 1's spot in $C$, because there are no outgoing edges.

This just goes through all edges in $L$ at least one time. So the runtime is $O(m)$.