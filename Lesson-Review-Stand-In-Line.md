55.Lesson Review Stand In Line

### Details
In Computer Science a queue is an abstract Data Structure where items are kept in order. New items can be added at the back of the queue and old items are taken off from the front of the queue.

_**Instructions**_

Write a function queue which takes an "array" and an "item" as arguments.

Add the item onto the end of the array, then remove the first element of the array.

The queue function should return the element that was removed.

### Problem Explanation:

Change the code below //Your Code here and up to //Change this line
Take note that you are editing the inside of the queue function
Use an array function you learned to add the item to the end of the array arr
Use an array function you learned to remove the first element from array arr
Return the element removed

Code Solution:

    function queue(arr, item) { 
      // Your code here  
      arr.push(item);  
    return arr.shift();  // Change this line
    }


### Code Explanation:
Pushes item at the end of arr
Calls shift on arr to get the first item and stores it in removed
Returns removed
### Example Run

* Test queue([2], 1); runs
* The queue function is called. arr becomes [2]. item becomes 1.
* arr.push(item); Pushes 1 to [2]. So arr is now [2,1]
* var removed = arr.shift(); Removes the first element. So arr is now [1]. 2 has been removed and is stored in removed
* return removed; 2 is returned