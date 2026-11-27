CE101 Assignment – LeetCode Algorithm Analysis and Optimization Using C

Student Name: Hiskil Lawan
Student ID: 220506012
Course: CE101

Problem

LeetCode 121 – Best Time to Buy and Sell Stock

The objective is to find the maximum profit from buying a stock on one day and selling it on a later day.

Files

* original.c – Original starter implementation.
* optimized_time.c – Improved implementation using a single pass.
* optimized_space.c – Implementation using constant auxiliary space.
* report.pdf – Assignment report.
* screenshots/ – Program testing screenshots.

Complexity Analysis

Implementation	Time Complexity	Auxiliary Space
Original	O(n²)	O(n)
Optimized Time	O(n)	O(1)
Optimized Space	O(n)	O(1)

Test Results

Test	Input	Output
Test 1	{7,1,5,3,6,4}	5
Test 2	{7,6,4,3,1}	0
Extra Test 1	{2,4,1}	2
Extra Test 2	{5}	0

All four test cases produced the expected results.

Compilation

Compile using GCC in C99 mode:

gcc -std=c99 -Wall -Wextra original.c -o original
./original

Repeat with optimized_time.c and optimized_space.c.

Conclusion

The optimized implementations reduce the time complexity from O(n²) to O(n) and auxiliary space from O(n) to O(1). Testing confirmed the expected outputs for the four test cases.
