# Union of Two Arrays (Java)

This project solves the Union of Two Arrays problem using Java and TreeSet.

## 🚀 Problem Statement
Given two arrays a[] and b[], the task is to find the union of both arrays.

The union contains all unique elements from both arrays in sorted order.

## 🔗 Problem Link
https://www.geeksforgeeks.org/problems/union-of-two-arrays3538/1

## 💡 Approach Used
This solution uses:
- TreeSet to store unique elements
- Automatically maintains sorted order
- ArrayList to store final output

## 🧠 Java Solution

```java
import java.util.*;

class Solution {
    public static ArrayList<Integer> findUnion(int[] a, int[] b) {

        TreeSet<Integer> set = new TreeSet<>();

        for(int x : a){
            set.add(x);
        }

        for(int x : b){
            set.add(x);
        }

        ArrayList<Integer> list = new ArrayList<>(set);

        return list;
    }
}
⏱️ Complexity
Time Complexity: O((n + m) log(n + m))
Space Complexity: O(n + m)
🛠️ Technologies Used
Java
Collections Framework
Git & GitHub
📚 Concepts Practiced
Arrays
TreeSet
ArrayList
DSA Problem Solving
🔗 GitHub Repository

https://github.com/chintalaAjay/union

⭐ Practicing DSA problems consistently and uploading solutions to GitHub to improve problem-solving skills.
