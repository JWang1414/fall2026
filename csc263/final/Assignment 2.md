# Question 2
Find the maximum value in $B_{1}$, and the minimum value in $B_{2}$, whichever one can be found first. Call this node $m$.

Disconnect $m$ from $B_{1}$ or $B_{2}$, whichever tree it was originally in. Connect $b_{1}$ to $m$ as its left child, and $b_{2}$ to $m$ as its right child.
- If $m$ is found in $B_{1}$, then $m$ is the greatest value in $B_{1}$. $B_{1}$ is connected to its left side, so this is valid, and $B_{2}$ is connected to its right, which is also valid (because all values in $B_{2}$ are greater than $m$)
- Vice versa if $m$ is found in $B_{2}$ instead

It will take $O(\min\{ h_{1},h_{2} \})$ time to find $m$, and it still take $O(1)$ time to merge $B_{1}$ and $B_{2}$ into $T$.
- Worst-case running time is $O(\min\{ h_{1},h_{2} \})$ as needed.

The height of the merged tree is at most $\max\{ h_{1},h_{2} \}+1$. The $+1$ arises because $m$ has been moved to the top.
# Question 3
---
a.
Maintain a counter variables $c$. Beginning at the root $c=0$. If $k<\text{key}(\text{root})$ then move to the left, otherwise go to the right. Basically, search for $k$ in the BST. After navigating to the child, increment the counter by 1.

PathLengthFromRoot(root, k)
```
if k < key(root):
	return 1 + PathLengthFromtRoot(lchild(root), k)
else:
	return 1 + PathLengthFromtRoot(rchild(root), k)
```

---
b.
The FCP is the first node in the BST where $k<\text{key}(\text{FCP})<m$.

The FCP can be searched for like any typical node. If $\text{key}(FCP)<k$ then move to the right child. If $\text{key}(FCP)>m$, then move to the left child. Otherwise, the FCP has been found.

FCP(root, k, m)
```
if key(root) < k:
	return FCP(rchild(root), k, m)
elif m < key(root):
	return FCP(lchild(root), k, m)
else:
	return root
```

---
c.
Find the first common parent of $k$ and $m$, call this node $p$. Then the path length between $k$ and $m$ is:
$$
	(L_{k} - L_{p}) + (L_{m} - L_{p}) = L_{k} + L_{m} - 2L_{p}
$$
Where $L_{k}$, $L_{m}$, and $L_{p}$ are the path lengths (from root) for $k$, $m$, and $p$.

PathLength(root, k, m)
```
return PathLengthFromRoot(root, k) + PathLengthFromRoot(root, m) - 2 * PathLengthFromRoot(root, FCP(root, k, m))
```
- Always so tempting to put everything on just one line