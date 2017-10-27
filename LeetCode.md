## LeetCode Problems [Hard Level]

### P1 Median of Two Sorted Arrays
#### 问题描述
```
There are two sorted arrays nums1 and nums2 of size m and n respectively.
Find the median of the two sorted arrays. The overall run time complexity should be O(log (m+n)).

Example 1:
nums1 = [1, 3]
nums2 = [2]

The median is 2.0
Example 2:
nums1 = [1, 2]
nums2 = [3, 4]

The median is (2 + 3)/2 = 2.5
```
#### 解决方案
```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {        
    }
}
```


### P2 Regular Expression Matching
#### 问题描述
```
Implement regular expression matching with support for '.' and '*'.

'.' Matches any single character.
'*' Matches zero or more of the preceding element.

The matching should cover the entire input string (not partial).

The function prototype should be:
bool isMatch(const char *s, const char *p)

Some examples:
isMatch("aa","a") → false
isMatch("aa","aa") → true
isMatch("aaa","aa") → false
isMatch("aa", "a*") → true
isMatch("aa", ".*") → true
isMatch("ab", ".*") → true
isMatch("aab", "c*a*b") → true
```
#### 解决方案
```java
class Solution {
    public boolean isMatch(String s, String p) {
        
    }
}
```

### P3 Merge k Sorted Lists
#### 问题描述
```
Merge k sorted linked lists and return it as one sorted list. Analyze and describe its complexity.
```
#### 解决方案
```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        
    }
}
```

### p4 Reverse Nodes in k-Group
#### 问题描述
```
Given a linked list, reverse the nodes of a linked list k at a time and return its modified list.

k is a positive integer and is less than or equal to the length of the linked list. If the number of nodes is not a multiple of k then left-out nodes in the end should remain as it is.

You may not alter the values in the nodes, only nodes itself may be changed.

Only constant memory is allowed.

For example,
Given this linked list: 1->2->3->4->5

For k = 2, you should return: 2->1->4->3->5

For k = 3, you should return: 3->2->1->4->5
```
#### 解决方案
```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        
    }
}
```

### P5 Substring with Concatenation of All Words
#### 问题描述
```
You are given a string, s, and a list of words, words, that are all of the same length. Find all starting indices of substring(s) in s that is a concatenation of each word in words exactly once and without any intervening characters.

For example, given:
s: "barfoothefoobarman"
words: ["foo", "bar"]

You should return the indices: [0,9].
(order does not matter).
```
#### 解决方案
```java
class Solution {
    public List<Integer> findSubstring(String s, String[] words) {
        
    }
}
```

### P6 Longest Valid Parentheses
#### 问题描述
```
Given a string containing just the characters '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

For "(()", the longest valid parentheses substring is "()", which has length = 2.

Another example is ")()())", where the longest valid parentheses substring is "()()", which has length = 4.
```
#### 解决方案
```java
class Solution {
    public int longestValidParentheses(String s) {
        
    }
}
```
### P7 Sudoku Solver
#### 问题描述
```
Write a program to solve a Sudoku puzzle by filling the empty cells.

Empty cells are indicated by the character '.'.

You may assume that there will be only one unique solution.
```
#### 解决方案
```java
class Solution {
    public void solveSudoku(char[][] board) {
        
    }
}
```
### P8 First Missing Positive
#### 问题描述
```
Given an unsorted integer array, find the first missing positive integer.

For example,
Given [1,2,0] return 3,
and [3,4,-1,1] return 2.

Your algorithm should run in O(n) time and uses constant space.
```
#### 解决方案
```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        
    }
}
```
### P9 Trapping Rain Water
#### 问题描述
```
Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it is able to trap after raining.

For example, 
Given [0,1,0,2,1,0,1,3,2,1,2,1], return 6.
```
#### 解决方案
```java
class Solution {
    public int trap(int[] height) {
        
    }
}
```
### P10 Wildcard Matching
#### 问题描述
```
Implement wildcard pattern matching with support for '?' and '*'.

'?' Matches any single character.
'*' Matches any sequence of characters (including the empty sequence).

The matching should cover the entire input string (not partial).

The function prototype should be:
bool isMatch(const char *s, const char *p)

Some examples:
isMatch("aa","a") → false
isMatch("aa","aa") → true
isMatch("aaa","aa") → false
isMatch("aa", "*") → true
isMatch("aa", "a*") → true
isMatch("ab", "?*") → true
isMatch("aab", "c*a*b") → false
```
#### 解决方案
```java
class Solution {
    public boolean isMatch(String s, String p) {
        
    }
}
```
### P11 Jump Game II
#### 问题描述
```
iven an array of non-negative integers, you are initially positioned at the first index of the array.

Each element in the array represents your maximum jump length at that position.

Your goal is to reach the last index in the minimum number of jumps.

For example:
Given array A = [2,3,1,1,4]

The minimum number of jumps to reach the last index is 2. (Jump 1 step from index 0 to 1, then 3 steps to the last index.)

Note:
You can assume that you can always reach the last index.
```
#### 解决方案
```java
class Solution {
    public int jump(int[] nums) {
        
    }
}
```
### P12 N-Queens
#### 问题描述
```
The n-queens puzzle is the problem of placing n queens on an n×n chessboard such that no two queens attack each other.
Given an integer n, return all distinct solutions to the n-queens puzzle.

Each solution contains a distinct board configuration of the n-queens' placement, where 'Q' and '.' both indicate a queen and an empty space respectively.

For example,
There exist two distinct solutions to the 4-queens puzzle:

[
 [".Q..",  // Solution 1
  "...Q",
  "Q...",
  "..Q."],

 ["..Q.",  // Solution 2
  "Q...",
  "...Q",
  ".Q.."]
]
```
![](https://leetcode.com/static/images/problemset/8-queens.png)
#### 解决方案
```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        
    }
}
```

### P13 N-Queens II
#### 问题描述
```
Follow up for N-Queens problem.

Now, instead outputting board configurations, return the total number of distinct solutions.
```
#### 解决方案
```java
class Solution {
    public int totalNQueens(int n) {
        
        int r = 1;
        for(int i=1; i<=n;i++){
            r = i * r;
        }
        return r;        
    }
}
```
### P14 Insert Interval
#### 问题描述
```
Given a set of non-overlapping intervals, insert a new interval into the intervals (merge if necessary).

You may assume that the intervals were initially sorted according to their start times.

Example 1:
Given intervals [1,3],[6,9], insert and merge [2,5] in as [1,5],[6,9].

Example 2:
Given [1,2],[3,5],[6,7],[8,10],[12,16], insert and merge [4,9] in as [1,2],[3,10],[12,16].

This is because the new interval [4,9] overlaps with [3,5],[6,7],[8,10].
```
#### 解决方案
```java
/**
 * Definition for an interval.
 * public class Interval {
 *     int start;
 *     int end;
 *     Interval() { start = 0; end = 0; }
 *     Interval(int s, int e) { start = s; end = e; }
 * }
 */
class Solution {
    public List<Interval> insert(List<Interval> intervals, Interval newInterval) {
        
    }
}
```
### P15 Valid Number
#### 问题描述
```
Validate if a given string is numeric.

Some examples:
"0" => true
" 0.1 " => true
"abc" => false
"1 a" => false
"2e10" => true
Note: It is intended for the problem statement to be ambiguous. You should gather all requirements up front before implementing one.

Update (2015-02-10):
The signature of the C++ function had been updated. If you still see your function signature accepts a const char * argument, please click the reload button  to reset your code definition.
```
#### 解决方案
```java
class Solution {
    public boolean isNumber(String s) {
        
    }
}
```
### P16 Text Justification
#### 问题描述
```
Given an array of words and a length L, format the text such that each line has exactly L characters and is fully (left and right) justified.

You should pack your words in a greedy approach; that is, pack as many words as you can in each line. Pad extra spaces ' ' when necessary so that each line has exactly L characters.

Extra spaces between words should be distributed as evenly as possible. If the number of spaces on a line do not divide evenly between words, the empty slots on the left will be assigned more spaces than the slots on the right.

For the last line of text, it should be left justified and no extra space is inserted between words.

For example,
words: ["This", "is", "an", "example", "of", "text", "justification."]
L: 16.

Return the formatted lines as:
[
   "This    is    an",
   "example  of text",
   "justification.  "
]
Note: Each word is guaranteed not to exceed L in length.
```
#### 解决方案
```java
class Solution {
    public List<String> fullJustify(String[] words, int maxWidth) {
        
    }
}
```
### P17 Edit Distance
#### 问题描述
```
Given two words word1 and word2, find the minimum number of steps required to convert word1 to word2. (each operation is counted as 1 step.)

You have the following 3 operations permitted on a word:

a) Insert a character
b) Delete a character
c) Replace a character
```
#### 解决方案
```java
class Solution {
    public int minDistance(String word1, String word2) {
        
    }
}
```
### P18 Minimum Window Substring
#### 问题描述
```
Given a string S and a string T, find the minimum window in S which will contain all the characters in T in complexity O(n).

For example,
S = "ADOBECODEBANC"
T = "ABC"
Minimum window is "BANC".

Note:
If there is no such window in S that covers all characters in T, return the empty string "".

If there are multiple such windows, you are guaranteed that there will always be only one unique minimum window in S.
```
#### 解决方案
```java
class Solution {
    public String minWindow(String s, String t) {
        
    }
}
```
### P19 Largest Rectangle in Histogram
#### 问题描述
```
Given n non-negative integers representing the histogram's bar height where the width of each bar is 1, find the area of largest rectangle in the histogram.
```
#### 解决方案
```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        
    }
}
```
### P20 Maximal Rectangle
#### 问题描述
```
Given a 2D binary matrix filled with 0's and 1's, find the largest rectangle containing only 1's and return its area.

For example, given the following matrix:

1 0 1 0 0
1 0 1 1 1
1 1 1 1 1
1 0 0 1 0
Return 6.
```
#### 解决方案
```java
class Solution {
    public int maximalRectangle(char[][] matrix) {
        
    }
}
```
