Intellij IDEA (latest tested `2017.3.2`) uses an internal maven based project loader that is not compatible with [jgtiver-maven-plugin]().

In order to allow correct loading of projects without errors, including in the _'Maven projects'_ view, you have to tell Intellij IDEA to deactivate [jgitver]() during load.

For that, open IDEA settings:
- menu File > Settings
- got to entry __Build, Execution, Deployment__ > Build Tools > Maven > Importing
- add `-Djgitver.skip=true` in the VM options for importer textfield

![IDEA maven import settings](https://user-images.githubusercontent.com/1119553/34964233-6542cc92-fa01-11e7-933e-232753e84f53.png)