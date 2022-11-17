Installing Ultimate on Mac OS:

Following the step in the page [Ultimate Installation](https://github.com/ultimate-pa/ultimate/wiki/Installation)

Ultimate contains a collection of projects; these projects may depend on:
* other projects in Ultimate,
* **external libraries**.

**External libraries** are loaded by the configuration file: `Ultimate_E4.17_JAVA11_*.target` (* denotes the corresponding platform: Windows, Linux, and OSX) in the project **BA_SiteRepository**. 
Therefore, you must load the target platform before compiling all the projects.


During the compilation, you may encounter the following problems:

### Incompatible java version.

The error messages could be:
> `class file has the wrong version 55.0, should be 52.0`
> Some data types are not supported by Java *.*

The reason for these errors is probably the inconsistency of java versions in different projects. 
You may find that in some projects' MANIFEST.MF, the value of JavaSE is set to 1.8 instead of 11.
In my case, eclipse automatically selects Java 1.8 Compiler instead of Java 11 compiler.
The best way to to check all the projects whether they are compiled under Java 11 compiler.







(1) some compiling configurations are out of date, e.g., some projects’ configuration still use jre 1.8 (see MANIFEST.IF). In my computer eclipse selects by default java compiler 1.8 for these projects, even though I globally change to use Java 11. But other projects use jdk 11. This lead to the compiled projects are incompatible because of different java version.
(2) there are several projects, in which, Lexer.java and Parser.java are automatically generated for their purpose (Maybe for different input languages). Some projects fail to generated Lexer or Parser and therefore fail to compile the project. Refresh these projects can solve the problem. These projects usually have a *.flex file.
(3) For mac platform, if you want to load GUI environment of automizer, there is an additional plug-in specific to osx. It must be selected manually. I guess Automizer team didn’t configure this.
Anyway, in order to compile these projects of Automizer, if one is good at java and eclipse, it could easier to do it. I spend some time to figure out the root cause of error messages  to finally make it work.