# Welcome to the Marula Project wiki !

## Overview
Marula project is a library for the implementation of treenodes in PHP.
This language do NOT provide a build-in solution to create and use treenodes.

## Project's goal
First of all, Marula is for me a project to learn and improve my skill in OOP with PHP.
It is initially made for another of my projects, to provide treenode concept implementation to a parser project.

## API Organization
**Important!** With Marula, there is no differences between tree and node. All nodes are trees, and conversely.
When the coder instanciate a first node instance, he also creates a tree. To get the top of the tree, he can use root() method

* [Nodes]
   * AbstractNode --> _Abstract class for standard node objects_
      * Node --> _Standard node class, directly inherited from AbstractNode_
      * IndexedNode --> _A node class which impose integer for node keys_
      * BinaryNode --> _A particular treenode with only two children : left and right sibling._
         * BinaryIndexedNode --> _IndexedNode + BinaryNode_
            * BSTNode --> _A binary search treenode_
* [Iterators]
   * NodeIterator --> _Standard treenode's iterator class_
      * BinaryNodeIterator --> _Iterator for binaries treenodes (with pre-order, in-order and post-order browse)_

## Use examples ##
1. Basic treenode

`$tableOfContents = new Node('index');
$chapter1 = $tableOfContents->addChild(new Node('chap1', "Chapter 1 : Introduction"));
$chapter2 = $tableOfContents->addChild(new Node('chap2', "Chapter 2 : Let's code"));`