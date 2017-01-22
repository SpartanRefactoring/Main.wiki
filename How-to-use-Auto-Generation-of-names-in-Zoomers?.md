# What is auto generation of names and when to use it?
In the Athenizer project, we would like to extract expressions into variables. For example:
```
int pow(int x) {
    return x*x;
}
int y = f(pow(x));
```
Should become to:
```
int pow(int x) {
    return x*x;
}
int i1 = pow(x);
int y = f(i1);
```

But, without name generation, we could have never know that `i1` is a free identifier. 
So, whenever we need to create a new variable, we will use the name generation first, get a new free identifier which its name related to the type of the new variable, and then create that variable.

# How to use auto generation
Let us denote the ASTNode we are working on by ¢.

1. Import `il.org.spartan.spartanizer.java.namespace`

2. Assign your wanted type into `Type` instance, denoted by `t`. For example, if I want to create a new variable for `new Integer(5)` expression, then I have to consider it as `ClassInstanceCreation` (use `az`) and then I extract the wanted type with `step.type(...)`.

3. `String newName = scope.newName(¢, t);`

Note that in the current implementation it is possible for a Zoomer to generate only one name.