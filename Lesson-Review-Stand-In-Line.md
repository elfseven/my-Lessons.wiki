## 55.Lesson Review Stand In Line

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
`function queue(arr, item) {`
  `// Your code here`
  `arr.push(item);`
  `return arr.shift();;  // Change this line`
`}`