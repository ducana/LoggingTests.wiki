The state of the art in nowadays software development projects is to use continuous integration systems or at least to have IDE indepentent builds.

In the Java area, three major players have evolved over the past years:
* Ant (http://ant.apache.org/)
* Maven (https://maven.apache.org/
* Gradle (http://gradle.org/)

While Ant was the first one to leverage IDE independent builds, Maven introduced a more sophisticated dependency management with its repositories. But Maven also has some disadvantages: if you want to achieve something that does not exactly follow the Maven way of doing things it is pretty awkward to build own plugins for Maven.
While both Ant and Maven use xml-Files for the Build-Configuration, Gradle uses Groovy scripts.

Since Gradle also uses the repositories from Maven and Ivy and allows easy development of own plugins, it combines some of the advantages of Ant and Maven.
It also allows some integration with IDEs by generating project setups for eclipse and Idea IntelliJ.
Furthermore it can be used in current continuous integration systems. 

Therefore we have chosen to use gradle for our builds.