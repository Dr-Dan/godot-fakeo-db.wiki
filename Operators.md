# Operators
[View in File](https://github.com/Dr-Dan/godot-fakeo-db/blob/master/addons/fakeo_db/scripts/Operators.gd)

## Overview
Operators take a single value (in 'eval(item)') and return a boolean

* HasField
  * {name="xxx"} has field "name"
  * works with objects also

* And
* Or

* Not

* LT (<),  LTE (<=)
* GT (>), GTE (>=)
* Eq (=)

* In 
  * {name=ops.in_(names_list)}
* Contains (target must be iterator)
  * {names=ops.contains(name_to_find)}

* FuncOp
* FuncOpArgs
