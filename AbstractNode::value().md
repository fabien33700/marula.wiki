# value() method #

## Description ##

Marula\Core\AbstractNode::value() — _Get the value of the current node_.

```php
mixed value ( )
```

## Return Values ##
value() returns the value of the current node.

## Examples ##

Example #1 value() example

```php
use Marula\NodeFactory;

$tree = NodeFactory::Node(0, "Table of contents");
    
$tree->add(1, "Chapter 1 : Introduction")->add(1, "Download an IDE");
$tree->add(2, "Chapter 2 : Let's code");
$section = $tree->sibling(2)->add(1, "2.1. With PHP");

echo "Section 2.1 title is '" . $section->value() . "'.";
```

The above example will output:

```
Section 2.1 title is '2.1. With PHP'.
```

## See Also ##

key() - Get the key of the current node
