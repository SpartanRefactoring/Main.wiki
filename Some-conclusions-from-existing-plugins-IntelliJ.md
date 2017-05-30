# Here are some conclusions from "Identifier Highlighter"

* One can create PsiFile via PsiDocumentMenager:
![](https://cloud.githubusercontent.com/assets/11704810/21042884/ed1d750a-bdfc-11e6-8c3c-be9c367ee7a1.png)

* One can find all references to an object via ReferenceSearch
![](https://cloud.githubusercontent.com/assets/11704810/21042921/214085e8-bdfd-11e6-8b98-49c0c5471395.png)

* This pluging works all the time with "instanceof" instead using visitor because of the reason mentioned in #25

* One can fine PsiIdentifier not by using the Psi tree, but by using string matching:
![](https://cloud.githubusercontent.com/assets/11704810/21042988/6e467fc8-bdfd-11e6-9b1c-216ece81ab4b.png)

* One can find the Psi tree upwards:
![](https://cloud.githubusercontent.com/assets/11704810/21043004/7f35b9b6-bdfd-11e6-9c48-01fb6e3b84cf.png)

One can find initialization of PsiVariable:
![](https://cloud.githubusercontent.com/assets/11704810/21043021/90792e1a-bdfd-11e6-9e3b-dcaa217cdf90.png)


# Here are some conclusions from "Generate toString"
The plugin "Generate toString" has the coolest utils file named: "PsiAdapter". This file gives a similar behaviour to the auxiliary layer in the Eclipse Spartanizer project. We can get inspired by these methods when expanding the Utils functionality.

for example there are methods such as:

* getPsiElementFactory (really useful when trying to change the source code)
* findClass (return the class in which a PsiElement is in)
* findParentMethod
* isPrimitiveType
* and much more
When looking on the implementation of some of the methods (like addImportStatment) I see no explicit change of the source .java file. They change the Psi tree using direct change (like adding elment to import statments list) or by using replace method of PsiElement. So the change of the text in the file is dip inside the replace method.
