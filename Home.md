# Welcome to the Marula Project wiki !

## Overview
Marula project is a library for the implementation of treenodes in PHP.
This language do NOT provide a build-in solution to create and use treenode.

## Project's goal
First of all, Marula is for me a project to learn and improve my skill in OOP with PHP.
It is initially made for another of my projects, to provide treenode concept implementation to a parser project.

## API Organization
**Important!** With Marula, there is no differences between tree and node. All nodes are trees, and conversely.
When the coder instanciate a first node instance, he also creates a tree.

* [Nodes]
   * AbstractNode
      * Node
      * IndexedNode
      * BinaryNode
         * BinaryIndexedNode
            * BSTNode
* [Iterators]
   * NodeIterator
      * BinaryNodeIterator

*
*