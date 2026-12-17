# Lab 6: Algorithm Analyses and Recursive Algorithms

**Name:** Fatma Kübra Sağlam  
**Student ID:** 250444023
---

## Exercise 1 - Part D: Analysis

### 1. Current Page After Each Operation
| Operation | Current page |
| :--- | :--- |
| Initial state | `null` |
| Visit Google | `google.com` |
| Visit YouTube | `youtube.com` |
| Go back | `google.com` |
| Visit Facebook | `Facebook.com` |
| Go back | `google.com` |
| Go forward | `Facebook.com` |
| Visit StackOverflow | `stackoverflow.com` |

### 2. What happens to the forward stack when a new page is visited?
All elements in `forwardStack` are cleared (popped repeatedly until empty) because visiting a new webpage starts a new forward navigation path and invalidates the previous forward history.

### 3. Why are stacks appropriate for this problem?
Browser navigation follows a **LIFO (Last-In, First-Out)** structure: the most recently visited page is the first page returned to when pressing "Back", and the most recently backed-out page is the first page restored when pressing "Forward".

### 4. Time Complexity of Each Method
| Method | Time Complexity | Explanation |
| :--- | :--- | :--- |
| `push()` | $O(1)$ | Creates a new node and updates `top` in constant time without traversal. |
| `pop()` | $O(1)$ | Removes the node at `top` and moves `top` to `top.next` in constant time. |
| `peek()` | $O(1)$ | Directly returns `top.data` without modifying or traversing the stack. |
| `visit()` (worst case) | $O(k)$ / $O(n)$ | Pushing to `backStack` takes $O(1)$, but `clearStack(forwardStack)` pops all $k$ elements in `forwardStack` (up to $n$ visited pages in the worst case). |
| `goBack()` | $O(1)$ | Performs one `push` onto `forwardStack` and one `pop` from `backStack`, both in constant time. |
| `goForward()` | $O(1)$ | Performs one `push` onto `backStack` and one `pop` from `forwardStack`, both in constant time. |

---

## Exercise 2 - Time Complexity Analysis

| Measurement | Complexity | Explanation |
| :--- | :--- | :--- |
| Time complexity | $O(n)$ | Each recursive call swaps two symmetric elements in $O(1)$ time and moves `left` and `right` inward by 1. For an array of $n$ elements, $n/2$ recursive calls are executed, resulting in $O(n)$ linear time. |

---

## HOMEWORK

### A. Operation Complexity Analysis
| Operation | Singly Linked List | Doubly Linked List | Stack | Queue |
| :--- | :---: | :---: | :---: | :---: |
| Insert at beginning | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ |
| Insert at end | $O(n)$ | $O(1)$ | $O(n)$ | $O(1)$ |
| Delete from beginning | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ |
| Delete from end | $O(n)$ | $O(1)$ | $O(n)$ | $O(n)$ |
| Access the middle element | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |
| Search for a value | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |
| Peek at first/top element | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ |

### B. Scenario Analysis

**Scenario 1:**
- **Chosen Data Structure:** **Stack** (a Singly Linked List also achieves the same complexity at `head`, but Stack is specifically designed for insertions and deletions at one end).
- **Complexity of Both Operations:** **$O(1)$** for insertion (`push`) and **$O(1)$** for deletion (`pop`).

**Scenario 2:**
- **Chosen Data Structure:** **Doubly Linked List**.
- **Why it is more suitable than a Singly Linked List:** Each node holds both `next` and `prev` references, enabling bidirectional traversal (forward and backward through songs). Moreover, maintaining a `tail` reference with `prev` pointers allows direct removal of the last song without scanning the whole list.
- **Complexity of deleting the last element:** **$O(1)$** in a Doubly Linked List (with `tail`), compared to **$O(n)$** in a Singly Linked List (which requires traversing from `head` to the second-to-last node).

**Scenario 3:**
- **Chosen Data Structure:** **Queue**.
- **Complexities of Insertion and Deletion:** **$O(1)$** for insertion (`enqueue` at `rear`) and **$O(1)$** for deletion (`dequeue` from `front`).
- **Why a Stack would be inappropriate:** A Stack operates on **LIFO (Last-In, First-Out)** order, which would print the newest document first and delay earlier requests, violating the required **FIFO (First-In, First-Out)** order.

### C. Sequence Analysis
Given: `(Head) 10 -> 20 -> 30 -> 40 -> 50 -> null` (no `tail` pointer).

- **a. Time complexity of each operation:**
    1. Insert `5` at the beginning: **$O(1)$**
    2. Insert `60` at the end: **$O(n)$**
    3. Delete the node containing `30`: **$O(n)$**
    4. Search for `40`: **$O(n)$**
    5. Delete the last node: **$O(n)$**
    6. Access the middle element: **$O(n)$**

- **b. Which operations require traversing the list?**
  Operations **2, 3, 4, 5, and 6** require traversing the list from `head`. Only Operation **1** (inserting at the beginning) does not require traversal.

- **c. How would the complexity of deleting the last node change in a Doubly Linked List with `head` and `tail`?**
  The time complexity would improve from **$O(n)$** to **$O(1)$**, because `tail` points directly to the last node and `tail.prev` gives immediate access to the preceding node without traversing from `head`.

- **d. If the list contains 10,000 elements instead of 5, which operations become significantly more expensive?**
  All **$O(n)$** operations—**2 (Insert at end), 3 (Delete 30), 4 (Search for 40), 5 (Delete last node), and 6 (Access middle element)**—become significantly more expensive because their runtime scales linearly with $n = 10,000$. Operation **1 (Insert at beginning)** remains **$O(1)$** and takes the same constant time.