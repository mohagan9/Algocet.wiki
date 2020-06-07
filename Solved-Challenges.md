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

## Smallest Positive Missing Integer
Find the smallest positive integer that is not in the array.

<h4>Assumptions</h4>

- Array length is in the range of [1..100,000]
- Elements are in the range of [-1,000,000..1,000,000]

<h4>Examples</h4>

- [1, 3, 4, 3, 2] >> 5
- [-1, -3] >> 1

<h4>Solution</h4>

```c#
public class Solution 
{
  int registerMin;
  public int solution(int[] A) 
  {
    A = Complement(A);registerMin = A[0];
    for (int i = 0; i < A.Length; i++) 
      if (A[i] < registerMin) 
      {
        registerMin = A[i]; 
      }
    return registerMin; 
  }
  
  int registerComplement;
  bool[] flagsComplement;
  int[] registersComplement;
  public int[] Complement(int[] A) 
  {
    registerComplement = 0;flagsComplement = new bool[2000001];
    for (int i = 0; i < A.Length; i++) 
    {
      if (A[i] > 0 && !flagsComplement[A[i]+1000000]) 
      {
        registerComplement++; 
      }
      flagsComplement[A[i]+1000000] = true; 
    }
    registersComplement = new int[1000000 - registerComplement];
    registerComplement = 0;
    for (int i = 1000001; i < flagsComplement.Length && registerComplement < registersComplement.Length; i++) 
      if (!flagsComplement[i]) 
      {
        registersComplement[registerComplement] = i-1000000; registerComplement++; 
      }
    return registersComplement; 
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
<tr><td><b>Functions</b></td><td><b>Constraint</b></td></tr>
<tr><td>min complement</td><td>positive</td></tr>
</tbody>
</table>

## Is the Array a Permutation?
Determine whether or not the input array is a permutation.

A <i>permutation</i> is defined as a sequence containing the distinct elements from 1 to N. 

<h4>Assumptions</h4>

- Array length (N) is in the range of [1..100,000]
- Elements are in the range of [1..1,000,000,000]
- Return 1 for yes, 0 for no

<h4>Examples</h4>

- [1, 3, 4, 3, 2] >> 0 (5 is missing)
- [1, 2, 3] >> 1

<h4>Solution</h4>

```c#
public class Solution 
{
  int registerCheck;
  public int solution(int[] A) 
  {
    registerCheck = A.Length + 1;
    return Unpaired (A) == registerCheck ? 1 : 0; 
  }

  int registerUnpaired;
  public int Unpaired(int[] A) 
  {
    registerUnpaired = A.Length + 1;
    for (int i = 0; i < A.Length; i++) 
      registerUnpaired ^= (A[i] ^ (i+1));
    return registerUnpaired; 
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
<tr><td>not_check natural_unpaired</td></tr>
</tbody>
</table>