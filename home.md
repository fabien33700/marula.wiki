# Welcome to the Marula Project wiki !

## Overview
Marula project is a library for the implementation of treenodes in PHP.
Indeed, this language do NOT provide a build-in solution to create and use treenodes.

## Project's goal
First of all, Marula is for me a project to learn and improve my skill in OOP with PHP. It is initially made for another of my projects, to use treenodes for a parser project.

## API Organization
**Important!** With Marula, there is no differences between tree and node. All nodes are trees, and conversely.
When the coder instanciate a first node instance, he also creates a tree. To get the top of the tree, he can use *root()* method.

* **Nodes**
   * AbstractNode --> _Abstract class for standard node objects_
      * Node --> _Standard node class, with add() method_
      * BinaryNode --> _A particular node class with two siblings : left and right._
	     *  BSTNode --> _A binary search tree node_
* **Iterators**
   * NodeIterator --> _Standard treenode's iterator class_
      * BinaryIterator --> _Iterator for binaries treenodes (with pre-order, in-order and post-order browse)_

* **Others**
   * autoload.php (Marula) -> The autoloader class for the library.
   * NodeFactory -> A factory class that provides instances for different Node types.

## Getting started ##
To use Marula treenode's classes, you have to require the autoload in your code, like this :

```php
require("./vendor/marula/autoload.php");
Marula\Autoload::register();
```

Then, use the *NodeFactory* static class to get new *Node instances.

```php
use Marula\NodeFactory;

$tree = NodeFactory::Node(1, "Tree root");
$subitems = $tree->add(NodeFactory::BinaryNode(15));
$bst = NodeFactory::BSTNode(18);
```


## Use examples ##
1. Basic nodes

> Create a tree, add siblings to it, and print the tree dump.

```php  
$tree = Marula\NodeFactory::Node(0, "Table of contents"); 
$tree->add(1, "Chapter 1 : Introduction")->add(1, "Download an IDE");

$tree->add(2, "Chapter 2 : Let's code");
$tree->sibling(2)->add(1, "2.1. With PHP");
$tree->sibling(2)->add(2, "2.2. With C/C++");

echo $tree;
```

Execution of this code shows :

```
[0]: Table of contents
    [1]: Chapter 1 : Introduction
        [1]: Download an IDE
    [2]: Chapter 2 : Let's code
        [1]: 2.1. With PHP
        [2]: 2.2. With C/C++
```

2. Binary nodes

> Create a binary tree, add left and right siblings to it. Then, dump the tree.

```php 
use Marula\NodeFactory;

$tree = NodeFactory::BinaryNode(45);
  
$tree->changeLs(NodeFactory::BinaryNode(33));
$tree->changeRs(NodeFactory::BinaryNode(56));
    
$tree->rs()->changeLs(NodeFactory::BinaryNode(17));

echo $tree;
```

This code give that : 

```
--[45]: 
    <-[33]: 
    ->[56]: 
        <-[17]: 
```

**Note :** By default, in a BinaryNode representation, <- indicates a left sibling and -> a right one.

3. Using the iterators

> Get a node iterator, and browse it with *foreach*. 
> In this example, we browse all tree's nodes and print only their values.

```php
<?php
  // The tree build code
  $tree = Marula\NodeFactory::Node(0, "Table of contents"); 
  $tree->add(1, "Chapter 1 : Introduction")->add(1, "Download an IDE");

  $tree->add(2, "Chapter 2 : Let's code");
  $tree->sibling(2)->add(1, "2.1. With PHP");
  $tree->sibling(2)->add(2, "2.2. With C/C++");
?>
...
<ul>
  <?php foreach($tree->iterator() as $node): ?>
      <li><?=$node->value();?></li>
  <?php endforeach; ?>
</ul>
```

Will shows you : 
<small>
* Table of contents
* Chapter 1 : Introduction
* Download an IDE
* Chapter 2 : Let's code
* 2.1. With PHP
* 2.2. With C/C++
</small>

## Useful links

* **UML class diagram**
* AbstractNode
* Node
* BinaryNode
* BSTNode