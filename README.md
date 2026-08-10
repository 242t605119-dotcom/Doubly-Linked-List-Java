# Doubly Linked List - Java

## Description

This program implements a Doubly Linked List using Java. Each node contains data along with two references: one pointing to the previous node and another pointing to the next node.

## Features

- Insert at beginning
- Insert at end
- Delete an element
- Search an element
- Display forward
- Display backward
- Menu-driven program

## Data Structure Used

Doubly Linked List

## Concepts Used

- Java
- Classes and Objects
- Nodes
- References
- Linked List
- Insertion
- Deletion
- Searching
- Forward Traversal
- Backward Traversal

## How It Works

Each node has three parts:

- Data
- Previous reference
- Next reference

This allows the list to be traversed in both forward and backward directions.

## Operations

### Insert at Beginning
Adds a new node before the current first node.

### Insert at End
Adds a new node after the current last node.

### Delete
Removes the node containing the given value.

### Search
Finds the position of an element in the list.

### Display Forward
Traverses the list from head to tail.

### Display Backward
Traverses the list from tail to head.

## Time Complexity

Insert at Beginning: O(1)

Insert at End: O(1)

Delete: O(n)

Search: O(n)

Forward Display: O(n)

Backward Display: O(n)

## Space Complexity

O(n)

## Sample Output

Forward direction:

5 <-> 10 <-> 20 <-> NULL

Backward direction:

20 <-> 10 <-> 5 <-> NULL

## How to Run

Compile:

javac DoublyLinkedList.java

Run:

java DoublyLinkedList

## Learning Outcome

This program helps in understanding doubly linked lists, node connections, bidirectional traversal and basic linked list operations.

## Author

T.Nandhini
