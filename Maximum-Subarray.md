# [Problem](https://leetcode.com/problems/maximum-subarray/)

Given an integer array nums, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

A subarray is a contiguous part of an array.

## My solution

Because the subarray is contiguous in this case, so the key question when looping will be: To start a new list here or to add this number to the current list? 

The factor to decide whether to start a new list is: if the number is >= the current sum + num. 

The reason is because if the number is larger or equal to current sum + num, it means that current sum is pulling the value of num down (e.g. has negatives).

If array starts from num, then there is no loss to max_sum regardless since num >= current sum + num 

E.g. [-2,1,-3,4]  

-2: subarr = [-2] curr_sum = -2 max_sum = -2

1: subarr = [1] 
- list start from 1 because 1 > curr_sum + 1 = -1
- curr_sum = 1
- max_sum = 1

-3: subarr = [1] max_sum = 1
- -3 < curr_sum + -3 = -2 so subarr_sum = -2
- max_sum = 1
 
4: subarr = [4] max_sum = 4
- list starts from 4 because 4 > curr_sum + 4 = -2 + 4 = 2 
- curr_sum = 4
- max_sum = 4

```python
import math
class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        subarr_sum = 0
        max_sum =  -math.inf 
        for num in nums:
            subarr_sum = max(num, subarr_sum + num)
            max_sum = max(subarr_sum, max_sum)
        return max_sum
```
      
      
## Other solutions in Python