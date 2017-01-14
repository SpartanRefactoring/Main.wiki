Let us denote the ASTNode we are working on by ¢.

1. Import `il.org.spartan.spartanizer.java.namespace`

2. Assign your wanted type into `Type` instance, denoted by `t`. For example, if I want to create a new variable for `new Integer(5)` expression, then I have to consider it as `ClassInstanceCreation` (use `az`) and then I extract the wanted type with `step.type(...)`.

3. `String newName = scope.newName(¢, t);`

Note that in the current implementation it is possible for a Zoomer to generate only one name.