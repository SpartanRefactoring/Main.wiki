1. Create a `Namespace` object that describes your working scope, denoted by `n`.
2. Assign your wanted type into `Type` instance, denoted by `t`. For example, if I want to create a new variable for `new Integer(5)` expression, then I have to consider it as `ClassInstanceCreation` (use `az`) and then I extract the wanted type with `step.type(...)`.
3. `String newName = n.generateName(t);`