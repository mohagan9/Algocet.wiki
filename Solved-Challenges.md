## Unpaired Element
Find the unpaired element in the array.

<h4>Assumptions</h4>

- Array length is an odd number in the range of [1..1,000,000]
- Elements are in the range of [1..1,000,000,000]
- There is exactly one unpaired element

<h4>Examples</h4>

- [2, 3, 4, 3, 2] >> 4
- [9] >> 9

<h4>Solution</h4>

```c#
public class Solution 
{
  int register;
  public int solution(int[] A) 
  {
    register = 0;
    for (int i = 0; i < A.Length; i++) 
      register ^= A[i];

    return register; 
  }
}
```

<h4>Score</h4>
<table>
<tbody>
<tr><td><b>Correctness</b></td><td><b>Performance</b></td></tr>
<tr><td>100%</td><td>100%</td></tr>
</tbody>
</table>

<h4>Console Commands</h4>
<table>
<tbody>
<tr><td><b>Function</b></td><td><b>Constraint</b></td></tr>
<tr><td>unpaired</td></tr>
</tbody>
</table>