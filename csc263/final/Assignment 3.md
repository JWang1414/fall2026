# Question 1
My plan will be to get the height of the left and right subtree. If the difference in their heights is greater than 1, then this is not a valid AVL tree.

LRH(node)
```
if lchild exists:
	L = 1 + max(LRH(lchild))
else:
	L = 0

if rchild exists:
	R = 1 + max(LRH(rchild))
else:
	R = 0

return (L, R)
```
- The purpose of this function is to recursively determine the height of the left and right subtrees of the root.

isAVL(root)
```
L, R = LRH(root)
return abs(L - R) <= 1
```
- If the difference in the heights of the left and right subtrees exceeds 1, then return false.
# Question 2
---
a.
Each node should contain:
1. Its integer key $i$
2. Pointers to its left child, right child, and parent
3. Its balance factor
4. The sum $\Sigma$ of all values in its subtrees, including itself
5. The number $a$ of nodes in its subtrees, including itself

---
b.
To Add($i$), insert a new node with key $i$ into the BST as normal. It should have $\Sigma=i$ and $a=1$, because it will be inserted as a leaf. Maintain a pointer this node. After $i$ has been inserted:
1. Move up the tree, updating the balance factors, and rotating the subtrees as necessary
2. Return to the node $i$, and move up the tree again, this time adjusting $\Sigma$ and $a$ in each node. This can be done by adding $i$ to all existing $\Sigma$ values while moving up the tree, and adding 1 to all existing $a$ values in the same manner.
In the worst-case it will take $O(\log n)$ time to insert $i$, $O(\log n)$ time to adjust the balance factors (and apply rotations), and $O(\log n)$ time to adjust $\Sigma$ and $a$. The total runtime is therefore $3\cdot O(\log n)\in O(\log n)$.

To calculate Average($t$), search for the node with $t$. If $t$ does not exist, then stop searching upon hitting a leaf node. For each node on the route to $t$ there are two cases:
1. Key current node less than $t$. Then add its key and $\Sigma _\text{lchild}$ to the total sum. Count $a_\text{lchild}+1$.
2. If the key of the current node is greater than $t$, then do nothing and continue searching as normal
When a node with $t$ is found, or if a leaf node is hit, repeat the above two cases one last time before computing the average sum/count.

Searching for $t$ will take $O(\log n)$ time. In the worst-case, there will be $O(\log n)$ additions to the sum and counts. The worst-case runtime is therefore $2\cdot O(\log n)\in O(\log n)$.

Very wishy washy pseudocode:

Average(i)
```
sum = 0
count = 0

// Count all values while searching for t
while(current exists, and current.key != t):
	if current.key < t:
		sum += current.lchild.sum + current.key
		total += current.lchild.count + 1
		current = current.rchild
	else:
		current = current.lchild

// Account for the value in the final node
if current.key == t:
	sum += current.lchild.sum + current.key
	total += current.lchild.count + 1

// Return the average value
if count != 0:
	return sum/count
else:
	return 0
```
- Notably, I have always assumed that the left and right children of the current node exist here. If they do not, then the while-loop should be broken out of.
# Question 3
---
a.
Define a (chain) hash table $H$ of size $m$. Use a constant time SUHA hash function.

Hash the values of $B$ into $H$.

Then iterate through all the values in $A$. For each element $e$:
1. Check if $e$ is in $H$
2. If not, then increment a counter. Otherwise, do not increment.

Return the value of the counter.

```
count = 0
Hash values of B into H

for e in A:
	if e is not in chain H[hash(e)]
		count += 1

return count
```
---
b.
I assume a constant time SUHA hash function with $m$ large enough to ensure constant time hashing, and constant time look-ups (on average).

Therefore, to hash all $n$ values in $B$, it will take $O(n)$ time.

The for-loop will take constant time per iteration, because of constant time look-ups. So the running time of the loop is $O(n)$ in total.

I conclude that the total running time is:
$$
	2\cdot O(n)\in O(n)
$$
---
c.
In the worst-case all values of $B$ are hashed into the same slot in $H$. Look-ups become $O(n)$ each. So the worst-case running time is $\Theta(n^{2})$.