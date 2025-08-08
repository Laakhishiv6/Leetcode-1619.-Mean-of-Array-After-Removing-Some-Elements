# Leetcode-1619.-Mean-of-Array-After-Removing-Some-Elements
# Description
Given an integer array arr, return the mean of the remaining integers after removing the smallest 5% and the largest 5% of the elements.

Answers within 10-5 of the actual answer will be considered accepted.
# Solution
In the give problem statement we have been given an array arr which contains int numbers. We need to find the mean after removing some of the elements from the array.

This will be done by calculating 5% of the total number of elements .Now remove that number of largest and smallest number of elements from the array.

Example:
Step 1 – Initial array

arr = [6,0,7,0,7,5,7,8,3,4,0,7,8,1,6,8,1,1,2,4,8,1,9,5,4,3,8,5,10,8,6,6,1,0,6,10,8,2,3,4]

n = len(arr) = 40

Step 2 – Sort the array

Sorted arr:

[0,0,0,0,1,1,1,1,1,2,2,3,3,3,4,4,4,4,5,5,5,5,6,6,6,6,6,7,7,7,7,8,8,8,8,8,8,9,10,10]

Step 3 – Calculate trim

trim = int(0.05 * n) = int(0.05 * 40) = int(2) = 2

So we remove 2 smallest and 2 largest.

Step 4 – Slice the array


res = arr[2 : n - trim]  

= arr[2 : 40 - 2]  
    
 = arr[2 : 38]
 
This removes the first 2 and last 2 elements:

Remaining:

arr = [6,0,7,0,7,5,7,8,3,4,0,7,8,1,6,8,1,1,2,4,8,1,9,5,4,3,8,5,10,8,6,6,1,0,6,10,8,2,3,4]

n = len(arr) = 40

[0,0,1,1,1,1,1,2,2,3,3,3,4,4,4,4,5,5,5,5,6,6,6,6,6,7,7,7,7,8,8,8,8,8,8,9]

Step 5 – Calculate the mean

Sum of res = 172

Count = 36

Mean:

172 / 36 = 4.777777...

Final Output:

4.77778
# Algorithm
1. Find the length of the array and store it in a variable n.
2. Now sort the array.
3. Lets find the number of elements which has to be trimmed from the array by calculating : 5% of n(length of the array).
4. Once the trimmed number of elements is found we have to subtract that much number of elements from the start and end of the array.
5. Now calculate the mean by finding the sum of the remaining elements and the length of those elements .
6. Return the mean.
# Code
class Solution:

    def trimMean(self, arr: List[int]) -> float:
        n=len(arr)
        arr.sort()
        trim=int(0.05*n)
        
        res=arr[trim:n-trim]
        final=sum(res)/len(res)
        return final
# Complexity
Time Complexity:

O(n log n) 

The sorting step takes the most time, while summing and slicing are linear.

Space Complexity: 

O(n) 

Slicing creates a separate list of nearly the same size as the input.
