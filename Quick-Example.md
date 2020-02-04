# Quick Example

```gdscript
const fdb = preload("res://addons/fakeo_db/scripts/FakeoDB.gd")
const ops = FakeoDB.OperatorFactory

# Combine objects and dictionaries
var data = [
	Weapon.new("Wooden Sword", "melee", "sword", 2, 1.2),
	...
	Weapon.new("Bone Hammer", "melee", "blunt", 30, 1.3),
	{name="John's Rock", type="ranged", subtype="thrown", dmg=21, atk_range=10.0, firing_rate=0.5},
	...
	{name="Glass Bow", type="ranged", subtype="bow", dmg=7, atk_range=20.0, firing_rate=1.7},
	{name="Ancient Bow", type="ranged", subtype="bow", dmg=10, atk_range=30.0, firing_rate=1.0},
]

# find all where subtype is 'bow' and dmg >=7. 
# Project to dictionary with {"name", "dmg", "atk_range"} as fields.
var query = fdb.list(data)\
	.where({subtype=ops.eq("bow"), dmg=ops.gteq(7)})\
	.project(["name", "dmg", "atk_range"])

func _run():
	print(query.to_array()) 
	# OR
  	for i in query: # in a for loop
		  print(i)
```

## And...

```gdscript
# this
var result = fdb.list(data).where(comparers).project(fields)
```

```gdscript
# is the same as
var query = fdb.QueryBuilder.new().where(comparers).project(fields)
var result = query.eval(data)
```

```gdscript
# which is the same as
var list = fdb.list(data)
var where = fdb.Enumerables.Where.new(list, comparers)
var result = fdb.Enumerables.Project.new(where, fields)
```

## Also...

```gdscript
var query = fdb.list(data)\
	.first({subtype=ops.eq("bow"), dmg=ops.gteq(7)})
```

```gdscript
# is the same as
func _bow_condition(item):
	return item.subtype == "bow" and item.dmg >= 7

var query = fdb.list(data)\
	.first(funcref(self, "_bow_condition"))
```
