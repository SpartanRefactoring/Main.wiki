## The Language definition 
The Leonidas Language defines a way of representing tippers.
Each tipper is created by specifying a legal Java 8 compilable Class:
**`class`** `TipperName` **`extends`** `GenericPsiElementStub`
In this class resides two methods:
* `from()` - representing a general structure of a code that **should be replaced**.
* `to()`   - representing a general structure of a code that **should be replaced to**.
Each of the two should always be annotated with the **`@Leonidas(value)`** annotation, where `value` is the class object (of type `Class<? extends PsiElement>`) of the root `PsiElement` that the tipper refers to.
This is essential as sometimes, we want to capture a structure that its definition requires some extra not-interesting code. For example, if we wish to capture an access to an array as the root element of the tipper, we need to define it first, but the definition itself is irrelevant to the tipper.

### The Stub Methods
Most of the tippers defines a generic way of dealing with any instance of a certain type. For example, if we wish to eliminate the redundant braces `{ }` from a single-then statemented if statement, we would like a way to represent a statement, regardless of its content. We use **Stub Method Based Architecture** to represent such generic elements. Each of a generic element is represented as a method call. For Example: `statement(order)` for a statement, `booleanExpression(order)` for an expression evauated to either **`true`** or **`false`** and so on. Each method call holds an Integer named order. The order is crucial for the matching of the two trees. If two stub method calls, each in a different tree, are specified with the same order, the two elements are identical in the two trees and the matcher should refer them as identical.  

## The Tree Builder
Once a tipper class is created, Psi creates an AST (Abstract Syntax Tree) of PsiElements. The tree builder takes the complete Class's AST and returns the relevant part of the tree (specified by the `@Leonidas(value)` annotation) for each of the two `from()` and `to() methods. 

### Stub Pruning 
After the trees are created, the irrelevant parts of the trees are "cut off" by removing the contents of the Inner `PsiElement`s held by the stub methods calls. The stub method call is replaced with GenericPsiElement that represents the generic Psi element. For example, "statement()" will be replaced with GenericPsiStatement. Notice there is a need to prun the tree upwards as the PsiMethodCallExpression might be included in more irrelevant elemnts such as PsiExpressionStatement.

## The Matcher
The `PsiTreeMatcher` class has the `match` method. It gets two `PsiElement`s that represent the partial tree that we want to match from the user and the generic template we are trying to match to, which is called the `fromTree`. The matcher basically traverses the trees simultaneously and checks that the structure is the same, i.e they are the same type, they have the same type of children and more. Using the `putUserData` and the `getUserData` methods we can check other constrains (for example number of statements in block).

If `match` returns `true` for those trees it means we can apply the tip the `fromTree` represents on this partial tree in the user's source.

## The Replacer
After checking if the user's tree matches the template using `PsiTreeMatcher` if the answer was `true`we can apply the tip, which means we should replace the partial tree from the user's source with a new partial tree as defined in the tip, this is done with the `Replacer` class.

The main method in this class is `replace` which gets the user's partial tree that matched the `fromTree` of the current tip, a builder that includes the `fromTree` and a generic template tree that represents the structure of the specific part of code we apply the tip on after the we apply it, this tree is called `toTree`. This method also gets a `PsiRewrite` as a parameter.
We traverse the `fromTree` and the user's tree and create mapping from the id's of elements in the template tree to the corresponding element in the user's tree. Afterwards we traverse the `toTree` and change it so that instead of having generic elements it will have the user's corresponding elements (this is determined by the mapping we created before). After we finished creating a new partial tree that represents the user's part of source after we applied the tip, we replace the user's tree with the new tree we created.

**important note:** the corresponding elements in the `fromTree` and the `toTree` have the same ids, this what makes the algorithm work.