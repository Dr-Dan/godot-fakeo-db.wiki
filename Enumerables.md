# Enumerables

[View file](../../blob/master/addons/fakeo_db/scripts/Enumerables.gd)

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
