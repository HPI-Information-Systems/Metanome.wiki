We collect our profiling algorithms in an internal repository. Only those algorithms that deliver reliable functionality should be added. All algorithms in this repository are continuously maintained and upgraded to newer versions with every release of the Metanome framework.
To add an existing algorithm project to the repository the following steps should be followed:

1. Copy the maven project into a subdirectory of the algorithms repository.
1. Use the following pattern for the naming of your algorithm artifact:

    ```
      <groupId>de.metanome.algorithms.[algorithm-name-lowercase]</groupId>
      <artifactId>[algorithm-name]</artifactId>
      <packaging>jar</packaging>
      <name>[algorithm-name]</name>
    ```
1. Add the algorithm project as a module to the root pom of the reposotory.
1. Set the parent pom to the root pom using the root's current version:

    ```
      <parent>
        <groupId>de.metanome.algorithms</groupId>
        <artifactId>algorithms</artifactId>
        <version>1.1-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
      </parent>
    ```
1. Remove the version tags of your project and all dependencies to Metanome subprojects; these versions are inherited from the root pom.
1. Remove unnecessary repository information, e.g., all repositories that are defined in root/parent should not be duplicated.
1. Add the jar file of the new algorithm to the collect.bat and collect.sh files.