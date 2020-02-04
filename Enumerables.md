# Enumerables

[View file](https://github.com/Dr-Dan/godot-fakeo-db/blob/master/addons/fakeo_db/scripts/Enumerables.gd)

## Overview

All inherit from base Enumerable class
* List - wrap a list with this to use where, project etc.
* Collection - an enumerable with append, erase functions and signals on change
* Where - get all satisfying a condition. 
  * Accepts functions, dictionaries and Operators
  * Works with lists of primitives and objects
* Project - project chosen fields into dictionary
* Take - take first N results
* Skip - skip N items before acting
* Select - apply a function to each item and return the result
* AsArgs - use each element of an item as an argument to an array
  * Items should be arrays. 

* count(), at(index), first/last(pred), exists(pred), foreach() can be called from children of Enumerable class.
  * note that these will cause immediate evaluation
  * like Where; first and exists both accept FuncRef, Dictionary and Operator types as predicates

## About Where

When calling where, exists, first from an Enumerable a number of ; the supplied predicate must match the shape of the data.
funcref and object variations accept all data formats. 

```gdscript

var numbers = fdb.list([1,2,3,4,5])
var employees = fdb.list([{name="Al", age=44, salary=20000}, Item.new("Jackie", 23, 40000)])\

# ---------------------------------------------
# VALID

# fine, single operator expects single argument
numbers.where(ops.and_([ops.gt(1), ops.lt(4)])) # = 1 < n < 4

# employees contains objects
employees.where({age=ops.gt(30)})

# if no operator is provided, the value will be replaced with Operators.Eq (=)
# i.e. name=ops.eq("Al")
employees.where({name="Al", age=ops.gt(30)})

# valid if function takes one argument
func _is_between_1_4(item):
	return item > 1 and item < 4

numbers.where(self, "_is_between_1_4")

# valid if user's class 'IsInRange' extends OperatorBase
numbers.where(IsInRange.new(2,4))

# ---------------------------------------------
# NOT VALID

# will look for 'value' field in an int
numbers.where({value=ops.eq(5)})

# single operator to object, will compare entire entry
# i.e. {age=44, salary=20000} > 30 ??
employees.where(ops.gt(30))
```