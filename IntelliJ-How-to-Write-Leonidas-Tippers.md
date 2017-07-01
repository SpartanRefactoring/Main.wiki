## The Leonidas Language Definition 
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