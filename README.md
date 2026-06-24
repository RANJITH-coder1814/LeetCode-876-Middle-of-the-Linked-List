# LeetCode-876-Middle-of-the-Linked-List
Efficient C++ solution for LeetCode 876 (Middle of the Linked List) using the Fast and Slow Pointer technique with O(n) time complexity and O(1) space complexity.

Problem Statement

Given the head of a singly linked list, return the middle node of the linked list.

If there are two middle nodes, return the second middle node.

LeetCode Link: https://leetcode.com/problems/middle-of-the-linked-list/

Approach

This problem can be solved efficiently using the Fast and Slow Pointer technique.

Initialize two pointers, slow and fast, at the head.
Move slow one step at a time.
Move fast two steps at a time.
When fast reaches the end of the list, slow will be pointing to the middle node.

If the list has an even number of nodes, the algorithm automatically returns the second middle node.
