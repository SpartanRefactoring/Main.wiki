The classes Matcher, TipperFactory and leonidasSays will help you apply some complicated methods for a new tipper. 
The classes can be found at
* il.org.spartan.spartanizer.research.Matcher.java
* il.org.spartan.spartanizer.research.TipperFactory.java
* il.org.spartan.spartanizer.leonidas.leonidasSays.java

## Matcher
**Matcher** is used to match between patterns and nodes, and also to link between variables within the pattern and Performs matching and pairing operations between patterns and ASTNodes.
Patterns are ASTNodes that can contain pattern variables (which are also ASTNodes)
as their descendants. each pattern variable matches a family of ASTNodes.
To specify that a given ASTNode is a pattern variable, it should be of the appropriate
type, and its identifier should start with a special prefix and might continue with a sequence of digits.

Usage example:
```
assertTrue(new Matcher("$X", "").matches((wizard.ast("s"))));
```
matches call returns true because `"s"` matches the pattern `"$X"` ($X means it is a node of type Name)

## TipperFactory
**TipperFactory** is afactory to create tippers out of user strings. Much easier to implement tippers with. This class use patterns to transform from one pattern of code to another patterns.

Usage example:
```
TipperFactory.patternTipper("$X1 ? $X2 : $X1", "$X1");
```
creates a tipper that replaces the pattern `$X1 ? $X2 : $X1` with `$X1`


## leonidasSays
**leonidasSays** is an abstraction layer for the functionality of TipperFactory and Matcher classes.
Allows easy match checking of patterns against strings and creation of tippers from patterns.

Usage example:
```
leonidasSays.that("$X").matches("s");
```
This code is similar to the usage example of Matcher above. 
