# Question 1
Freak will run for longest if the inner loop runs to completion such that:
$$
	A[n-j+1] = j-1
$$
For $A[n]$ and $A[1]$ this is:
$$
	A[n-1+1] = 1-1 \implies A[n]=0
$$
$$
	A[n-n+1] = n-1 \implies A[1]=n-1
$$
Therefore,
$$
	A[n] + A[1] = 0+n-1 = n-1
$$
So if the inner loop does not prematurely exit, then the outer loop will always exit after one iteration.

The runtime is $O(n)$

An example of some $A$ where the runtime is $\Omega(n)$ is:
$$
	A=\{ n-1, n-2, \dots, 2, 1, 0 \}
$$
# Question 2
Store the list of input values inside of a min-heap of size $m$.

For each key $k$ input, insert it into the min-heap. Then, remove the largest value from the min-heap (this is the final element in the list representing the heap).
- It will take $O(\log m)$ time to insert a new element into a min-heap, and $O(1)$ to remote the largest element from the heap. Total runtime is therefore $O(\log m)$

The print operation navigates to every element in the min-heap, and prints them out.
- It will take $O(m)$ time to iterate through the entire heap, and print our each value.