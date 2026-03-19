# 875_Koko_Eating_Bananas
Koko loves to eat bananas. There are n piles of bananas, the ith pile has piles[i] bananas. The guards have gone and will come back in h hours.
Koko can decide her bananas-per-hour eating speed of k. Each hour, she chooses some pile of bananas and eats k bananas from that pile. If the pile has less than k bananas, she eats all of them instead and will not eat any more bananas during this hour.

Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.

Return the minimum integer k such that she can eat all the bananas within h hours.

 

Example 1:

Input: piles = [3,6,7,11], h = 8
Output: 4
Example 2:

Input: piles = [30,11,23,4,20], h = 5
Output: 30
Example 3:

Input: piles = [30,11,23,4,20], h = 6
Output: 23
 

Constraints:

1 <= piles.length <= 104
piles.length <= h <= 109
1 <= piles[i] <= 109
 
// here we using binary search and our mid will be k
//     Example with piles = [3,6,7,11], h = 8
// Let’s test k = 4:
// - Pile with 3 bananas: 3/4=0.75. Round up → 1 hour.
// - Pile with 6 bananas: 6/4=1.5. Round up → 2 hours.
// - Pile with 7 bananas: 7/4=1.75. Round up → 2 hours.
// - Pile with 11 bananas: 11/4=2.75. Round up → 3 hours.
// Now add them: 1+2+2+3=8 hours.
// That fits exactly into the allowed time (h = 8)
