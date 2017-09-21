# Good Practices

## Meaningful Names

The name of a variable, function, or class, should answer why it exists, what it does, and how it is used. If something requires a comment, then (*maybe*, in my oppinion) the name does not reveal its intente.
<table>
    <tr>
         <td>
               <b>Bad examples</b>
         </td>
         <td>
               <b>Good examples</b>
         </td>
    </tr>
    <tr>
         <td>
               int d; // elapsed time in days
         </td>
         <td>
                int elapsedTimeInDays;<br/>
                int daysSinceCreation;<br/>
                int daysSinceModification;<br/>
                int fileAgeInDays;<br/>
         </td>
    </tr>
<tr>
         <td>
               public List<int[]> getThem() {<br/>
               &nbsp;&nbsp;&nbsp;&nbsp;List<int[]> list1 = new ArrayList<int[]>();<br/>
               &nbsp;&nbsp;&nbsp;&nbsp;for (int[] x : theList)<br/>
               &nbsp;&nbsp;&nbsp;&nbsp;if (x[0] == 4)<br/>
               &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;list1.add(x);<br/>
               &nbsp;&nbsp;&nbsp;&nbsp;return list1;<br/>
                }
         </td>
         <td>
              public List<int[]> getFlaggedCells() {<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;List<int[]> flaggedCells = new ArrayList<int[]>();<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;for (int[] cell : gameBoard)<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (cell[STATUS_VALUE] == FLAGGED)<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;flaggedCells.add(cell);<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;return flaggedCells;<br/>
              }
         </td>
    </tr>
<tr>
         <td></td>
         <td>
              public List<Cell> getFlaggedCells() {<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;List<Cell> flaggedCells = new ArrayList<Cell>();<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;for (Cell cell : gameBoard)<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (cell.isFlagged())<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;flaggedCells.add(cell);<br/>
              &nbsp;&nbsp;&nbsp;&nbsp;return flaggedCells;<br/>
              }
         </td>
    </tr>
</table>
Choosing names that reveal intent can make it much easier to understand and change code.

## Avoid Disinformation

Avoid leaving false clues that obscure the meaning of code. We should avoid words whose entrenched meanings vary from our intended meaning. 
- Bad examples: hp, aix, sco, ... They are the names of Unix platforms or variants. Even if you are coding a hypotenuse and hp looks like a good abbreviation, it could be disinformative.
- Beware of using names which vary in small ways. How long does it take to spot the subtle difference between a ```XYZControllerForEfficientHandlingOfStrings``` in one module and, somewhere a little more distant, ```XYZControllerForEfficientStorageOfStrings```? The words have frightfully similar shapes.
