# Quickstart



## Launching AC2

* From source (requires Git, a JDK, and Maven installed):

~~~~
git clone https://github.com/manuel-freire/ac2
cd ac2
mvn clean package
java -jar ac-ui/target/*SNAPSHOT*.jar
~~~~

note that the last line is bash-specific, and may have to be modified for other shells. If `mvn package` succeeds, it will build a file with a name similar to `ac-ui-2.1.3-SNAPSHOT-efb28.jar` in the `ac-ui/target` folder. The exact name depends on the configured version and the git hash of the latest revision.

* From a .jar file (download the [latest release](https://github.com/manuel-freire/ac2/releases/latest), or build it as in the above step): double-click (if java is correctly installed), or execute `java -jar <name-of-jar>` on the command-line.

## Selecting sources to compare

Once you have launched AC2, 