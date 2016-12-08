Our _Project Standard and Quality Assurance_ includes the following rules:
* NO @Ignore on single tests. 
* Using library iz/az/lisp/step
* Apply spartanization on itself. 
* Cleanup and Format the project. 
* Suppress only on bugs with issues. 
* Link to classes that create tests. 
* @author/@since for each new class. 
* One sentence doc to each new class. 
* No commented out Tippers in the Toolbox (an issue instead)
* For each tipper, mention as part of the documentation the Issue it solves and the name of the test class of the tipper. 
* Whenever the spartanizer fails on project:
  - An issue is created, with correct labels/milestones/etc.
  - An issue test class is created, with at least one test. 
  - This class is marked @Ignore
  - You use @orimarco code for creating tests.