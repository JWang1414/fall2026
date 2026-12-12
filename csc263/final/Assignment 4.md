# Question 3
---
a.
Initialize $n$ singleton sets to represent $x_{1},x_{2},\dots x_{n}$.

Iterate through $L$:
1. Upon encountering an equality constraint, Union $x_{i}$ and $x_{j}$
2. Save the inequality constraints into another list

Go through the list of inequality constraints. If $x_{i}$ and $x_{j}$ are in the same set, then $L$ is not satisfiable. Otherwise, it is satisfiable.

---
b.
```
Define n singleton sets
inequality_list = []

for constraint in L:
	if equality constraint:
		Union(Find(xi), Find(xj))
	else:
		inequality_list.append(inequality constraint)

for constraint in inequality_list:
	if Find(xi) == Find(xj):
		return nil

Set all the values in each set to the same number
Return a list of all the values
```
---
c.
Assuming the tree structure used to solve this problem implements the weighted-union heuristic and path compression, then Union operates take constant time, and Find operations take $O(\log^*n)$ time.

The first loop will therefore take $O(m\log^*n)$ time in the worst-case. The second loop will also take $O(m\log*n)$ time in the worst-case. Assuming the output can be done in $O(m\log*m)$ time in the worst-case, the total runtime will be:
$$
	3\cdot O(m\log^*n)\in O(m\log^* n)
$$
