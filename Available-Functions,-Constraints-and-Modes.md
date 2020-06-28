<h2>Functions</h2>

<table>
 <tbody>
 <tr><td><b>Name</b></td><td><b>Description</b></td><td><b>Input</b></td><td><b>Output</b></td><td><b>Constraints</b></td><td><b>Requirement</b></td></tr>
 <tr><td>MAX</td><td>Returns the maximum element</td><td>int[]</td><td>int</td><td>Positive, Negative</td><td>-</td></tr>
 <tr><td>MIN</td><td>Returns the minimum element</td><td>int[]</td><td>int</td><td>Positive, Negative</td><td>-</td></tr>
 <tr><td>SUM</td><td>Returns the sum of the elements</td><td>int[]</td><td>int</td><td>Positive, Negative</td><td>-</td></tr>
 <tr><td>UNPAIRED</td><td>Returns the element that has no matching pair</td><td>int[]</td><td>int</td><td>Positive, Negative</td><td>There must be exactly one unpaired element in the array</td></tr>
 <tr><td>COMPLEMENT</td><td>Returns an array with the values not present in the input</td><td>int[]</td><td>int[]</td><td>Positive</td><td>Elements are in the range of -1,000,000 to 1,000,000</td></tr>
<tr><td>CHECK</td><td>Returns 1 if the nested function body was executed, otherwise returns 0</td><td>function(int[])</td><td>int</td><td>-</td><td>Must have a child function</td></tr>
<tr><td>COUNT</td><td>Returns the count of the specified int within the array</td><td>int[], int</td><td>int</td><td>-</td><td>Elements are in the range of -1,000,000 to 1,000,000</td></tr>
 </tbody>
 </table>

<h2>Constraints</h2>

<table>
<tbody>
<tr><td><b>Name</b></td><td><b>Description</b></td><td><b>Input</b></td></tr>
<tr><td>POSITIVE</td><td>Filters the input for positive elements</td><td>int[]</td></tr>
<tr><td>NEGATIVE</td><td>Filters the input for negative elements</td><td>int[]</td></tr>
</tbody>
</table>

<h2>Modes</h2>

<table>
<tbody>
<tr><td><b>Name</b></td><td><b>Description</b></td><td><b>Functions</b></td></tr>
<tr><td>NATURAL</td><td>Conceptually appends the sequence of natural numbers to the input</td><td>Unpaired</td></tr>
<tr><td>NOT</td><td>Flips the returned bit</td><td>Check</td></tr>
</tbody>
</table>