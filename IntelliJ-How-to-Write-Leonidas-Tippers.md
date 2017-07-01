# Leonidas Language Definition 
The Leonidas Language defines a way of representing tippers.
Each tipper is created by specifying a legal Java 8 compilable Class.

To better understand the language and how it works, lets start by seeing an example of an empty tipper template:

```java
/**
 * Some description
 */
public class AnExampleTipper implements LeonidasTipperDefinition {
    @Override
    public void constraints() {
        element(0).asBooleanExpression.mustBeLiteral();
    }

    @Override
    public void matcher() {
        new Template(() -> {
            /* start */
            if (booleanExpression(0))
                ;
            else
                statement(1);
            /* end */
        });
    }

    @Override
    public void replacer() {
        new Template(() -> {
            /* start */
            if (!(booleanExpression(0)))
                statement(1);
            /* end */
        });
    }

    @Override
    public void replacingRules() {

    }

    @Override
    public Map<String, String> getExamples() {
        return new ExampleMapFactory()
                .put("if(true)\n;\nelse\nreturn false;", "if(!true)\nreturn false;")
                .map();
    }
}
```

Let us have a look at the different parts of what makes a leonidas tipper, a leonidas tipper:

* To have a class be recognized as a leonidas tipper, it must implement the `LeonidasTipperDefinition` interface.
* The tipper's name is defined as the class name, while description is taken from the class Javadoc, in our example:
    * Tipper's name is `AnExampleTipper`
    * Tipper's description is `Some description`
* `Matcher` and `Replacer` methods:
    * `Matcher` - this method defines the structure of a piece of code that will be spartanized by this tipper. In our case, we are searching for `if - else` code blocks that contain no statements in the `if` block.
    * `Replacer` - this method defines the structure of the code that will be put when this tipper activates. In our example, the result will be an `if` block with a `!` appended to the original boolean expression, and moving the `else` code block from the original piece of code, to the `if` code block.
* The `constraints` method contains logical constraints the code must meet in order to be spartanized. Logical constraints are constraints that don't depend on the structure of the code. In our example, we require the boolean expression of the `if` statement to be a literal boolean (that is, `false` or `true`).
* The `replacingRules` method specifies how the replacer should work in certain cases.
* Lastly, the `getExamples` method returns a mapping from pieces of code to how they should look if they were to be spartanized using this tipper.

## Basic Blocks

As was displayed in the example tipper, we can use generalized blocks to represent arbitary pieces of code. That is, if want to represent any type of statement in the tipper, we can simply write `statmenet(0)`, instead of thinking of all the possible statements. If we want to represent some type of boolean expression, we can use the `booleanExpression(1)` basic block.

To be able to reference the same basic block in the matcher and the replacer, and put constraints on them, each block has an ID attached to it. Basic blocks that are defined by functions (i.e. `statement(0)`, `booleanExpression(1)`, `expression(2)`, etc...) have their ID as the first parameter, basic blocks that are defined as identifiers have their id appended at the end of the name: `identifier3`, `method4`, etc...

Currently the Leonidas language supports the following basic blocks:

* 

## Logical Constraints

While the `matcher` and `replacer` methods specify the structure of the code, the logical constraints specify what attributes that code must have to be spartanized. For example, if we have a tipper that contains some identifier using the identifier basic block `identifier1` for example and we want to make sure the identifier starts with the word `temp`, we write the following line in the `constraints` method:

```java
element(1).asIdentifier.startsWith("temp");
```

This makes sure only code blocks that contain an identifier starting with "temp" will be spartanized using this tipper.