# key() method #

## Description ##

Marula\Core\AbstractNode::key() — _Get the key of the current node_.

```php
int key ( )
```

key() returns the key of the current node as an integer.


## Return Values ##

The key() method returns the current node's value as an integer.

## Examples ##

Example #1 key() example

```php
use Marula\NodeFactory;

$node = NodeFactory::Node(12, "twelfth item");
$sibl = $node->add(13, "thirteenth item");

echo "The key of the \"thirteenth item\" is " . $sibl->key();
```

The above example will output:

```
The key of the "thirteenth item" is 13
```

## See Also ##

    value() - Get the value of the current node
