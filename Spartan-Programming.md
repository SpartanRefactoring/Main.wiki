Spartan programming gathers many techniques discussed in the literature, adding some of its own, into a unique coding style whose main objective is minimal use of various elements of the programming language which may contribute to complexity. This programming style relies on strict self-discipline, avoiding some of the opportunities offered by the underlying language, geared at achieving the programming equivalent of laconic speech.

Spartan programming is not directly concerned with [readability](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Readability), at least not in its subjective and cultural-dependent sense. In fact, spartan programs will bring much misery to anyone preferring long, verbose programs.

In certain ways, spartan programming is a coding style, just like [the Linux kernel style guide](http://kernel.org/doc/Documentation/CodingStyle). But, spartan programming is more than just a technical coding style, in that is has a single underlying, unifying principle---minimalism and simplicity taken to extremes.

1. [History] (#history)
2. [Metrics] (#metrics)
3. [Rationale] (#rationale)
4. [Techniques] (#techniques)
  1. [Frugal use of variables] (#frugal-use-of-variables)
  2. [Small interfaces] (#small-interfaces)
  3. [Minimal use of control] (#minimal-use-of-control)
  4. [Careful use of screen space] (#careful-use-of-screen-space)
5. [Worked out examples] (#worked-out-examples)
6. [Related guidelines] (#related-guidelines)
7. [Java examples] (#java-examples)
  1. [Instantiable classes] (#instantiable-classes)
  2. [Utility classes] (#utility-classes)
  3. [Classical data structures] (#classical-data-structures)
  4. [Graph algorithms] (#graph-algorithms)
  5. [Small applications] (#small-applications)
8. [Library Classes] (#library-classes)
  1. [Classes reifying conditionals] (#classes-reifying-conditionals)
  2. [Iteration and visitation classes] (#iteration-and-visitation-classes)


## History ##
The coding guidelines began with a dozen or so printed pages, "a little book of style", which the author handed out to computer science students in the Hebrew university of Jerusalem. The term "Spartan Programming" was coined in 1996, when the author gave a tutorial on "Spartan C++" at the TOOLS (Techniques of Object Oriented Languages and Systems) scientific conference, held in Santa Barbara, CA USA. The guidelines were taught under this name in numerous Technion courses since then.

## Metrics ##
Spartan programming strives for simultaneous minimization of all of the following measures of code complexity:

* [Horizontal complexity](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Horizontal-complexity), that is, the depth of nesting of control structures, just as the total line length.
* [Vertical complexity](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Vertical-complexity), that is, module length in lines.
* [Token count](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Number-of-Tokens)
* [Character count](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Character-count)
* [Parameters](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Parameters), that is the number of parameters to a routine or a generic structure.
* [Variables](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Variable-elimination)
* loops, that is the number of iterative instructions and their nesting level.
* conditionals, that is the number of `if` and multiple branch `switch` statements.

The latter two are related to, but not the same as cycolomatic complexity

## Rationale ##
On the one hand, the [Babylonian Tower principle](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/The-Babylonian-Tower-principle) states that there is a limit to the number of abstraction levels that a software system may have. On the other hand, the [seven plus minus one or two principle](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/%22Seven-plus-minus-one-or-two%22-principle) sets a limit on the number of subcomponents that may constitute a super component. The spartan programming approach makes it possible to erect slightly higher software towers, by stretching the capabilities of basic modules further. Simple, spartan like modules, make a stronger foundation.

## Techniques ##
The main techniques offered by the discipline are:

### Frugal use of variables ###
1. Minimizing the _number_ of variables, by inlining variables which are used only once, grouping related variables in a common data structure, and by using advanced programming constructs such as foreach loops (`for (Variable in Collection)`), and **`WITH`** and other chaining constructs in supporting languages
2. Minimizing the _visibility_ of variables and other identifiers. That is to say, defining these at the smallest possible scope.
  * In C++ one would thus prefer variables defined in a block to those defined in a function scope; function scoped variables are better than class scoped variables, i. e., fields; and fields are not as desirable as variables defined in the file scope. Further, variables defined in the file scope are better made `static` so that they are not visible in other files.
3. Minimizing the _accessibility_ of variables, by preferring greater encapsulation, e.g., `private` variables, to `public` variables.
4. Minimizing the _variability_ of variables, that is striving to make variables `final` in Java, `const` in C++, etc., and by using `@NonNull` annotations or restrictions, whenever the development environment or programming language supports it.
5. Minimizing variables' name length, by applying the generic names technique.
6. Minimizing variables life time, by preferring ephemeral variables to longer lived ones, and by avoiding, as much as possible, persistent variables (i. e., files and the such).
  * Thus, in C, one should prefer `auto` (that is stack) variables to `static` variables. Heap storage on the other hand, although potentially shorter lived than `static` data, is considered inferior, since heap management requires extra code.
7. Minimizing the use of arrays, and replacing these by collections provided by standard and of-the-shelf libraries.

### Small interfaces ###
1. Minimizing the number of parameters each modules takes
2. Minimizing the interaction possible through these parameters, by preferring input parameters to output parameters, output parameters to input-output parameters, input-output parameters to parameters passed by reference, and parameters passed by reference to parameters passed by name

### Minimal use of control ###
1. Minimizing the use of conditionals by using specialized constructs such [ternarization](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Ternarization), inheritance, and classes such as [Class Defaults](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Defaults), [Class Once](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Once) and [Class Separator](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Separator)
2. Simplifying conditionals with early `return`.
3. Minimizing the use of looping constructs, by using action applicator classes such as [Class Separate](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Separate) and [Class FileSystemVisitor](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-FileSystemVisitor).
4. Simplifying logic of iteration with early exits (via `return`, `continue` and `break` statements).

### Careful use of screen space ###
1. Applying K&R Formatting Style for making an efficient use of screen space.
2. Removing unnecessary parenthesis and braces
3. Keeping routines short by appropriate modular decomposition

## Worked out examples ##
1. Applying spartan programming techniques to a [C File](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Spartan-programming---C-example)
2. Applying spartan programming techniques to a [Java function](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Spartan-programming---Java-example)
3. Applying spartan programming techniques to a yet another Java function

## Related guidelines ##
1. Guidelines for variable naming
2. The generic names technique

## Java examples ##
The following represents a not-so-small sample of spartan programming code in Java.

### Instantiable classes ###
* [Class Position](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Position)
* [Class Tag](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Tag)
* [Class Stopper](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Stopper)
* [Class CSVLine](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-CSVLine)
* [Class CSVWriter](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-CSVWriter)
* [Class MultiMap](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-MultiMap)
* [Class Statistics](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Statistics)
* [Class Graph](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Graph)
* [Class Tab](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Tab)

### Utility classes ###
* [Class Box](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Box)
* [Class Unbox](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Unbox)
* [Class DBC](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-DBC)
* [Class Permutation](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Permutation)

### Classical data structures ###
* [Class AVLTree](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-AVLTree)
* [Class Graph](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Graph)

### Graph algorithms ###
* [Class LongestWalkProcessor](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-LongestWalkProcessor)
* [Class StrongComponentProcessor](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-StrongComponentProcessor)

### Small applications ###
* [Class MedianExperimentor](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-MedianExperimentor)
* [Class ExploreClass](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-ExploreClass)
* [Class FindClassFile](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-FindClassFile)

## Library classes ##
Spartan programming suggests encapsulating control with appropriate abstraction mechanisms. The following Java classes:

* demonstrate spartan programming,
* demonstrate how control can be encapsulated in classes, and
* are useful to anyone practicing spartan programming

### Classes reifying conditionals ###
* [Class All](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-All)
* [Class Once](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Once)
* [Class Separator](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-Separator)
* [Class STOP](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Stop)
* [Class Defaults](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Defaults)
* [Class On](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-On)

### Iteration and visitation classes ###
* [Class DFS](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-DepthFirstSearch)
* [Class FileSystemVisitor](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-FileSystemVisitor)
* [Class Separate](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Enum-Separate)

### Reifying algorithms ###
* [Class ApproximateMedian](https://github.com/SpartanRefactoring/spartan-refactoring/wiki/Class-ApproximateMedian)