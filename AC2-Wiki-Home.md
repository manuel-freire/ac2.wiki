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

Once you have launched AC2, you will see a screen similar to the following:

[[/img/choosing-submissions.png]]
*Fig 1.: choosing submissions*

The left-hand side (LHS) panel is the input, where you begin, by clicking the `+...` icon to add folders or zip-files with sources to compare (AC2 supports multiple [archive formats](https://github.com/manuel-freire/ac2/tree/master/ac-core/src/main/java/es/ucm/fdi/util/archive)). 

The right-hand side (RHS) panel contains the output which will later be analysed by AC2, a set of source-code submissions that will be compared. Each submission will have an ID (typically the name of its folder in the left-hand side), and a set of 1 or more files.

The `>>` button in the LHS allows you to "send" everything to the RHS. The `-` button removes selected items, and `Clean` empties the output. You can even double-click them to create temporary edits (which are not persisted to the filesystem: use an external editor if you need those; all operations in this screen are memory-only). 

The center panel allows you specify two filters:
* the top filter controls what gets chosen from the LHS as a "submission folder". In the screenshot, only folders that begin by `p5` are considered actual submission. The search is recursive from each of the roots in the LHS. Once a match is found, it is sent onward, and its contents is no longer searched.
* the bottom filter controls what parts of a "submission" are considered for inclusion in the RHS. In the screenshot, only .c files are being included, and all others are ignored.

In the filter panels, you can specify a whole boolean tree of filters by using the `+` (one condition) and `+...` (a set of conditions that are AND-ed or OR-ed together), remove conditions using `-`, and test them using `?` (which selects matches in the corresponding panel).

Once the LHS contains the submissions and sources that you want to compare, click on `Analyze distances...` to compare them. `Extract ...` simply dumps the contents of the LHS to the folder that you specify; this can save you steps if you need to repeat an analysis or share it with a colleague.

## Comparing sources

[[/img/choosing-test.png]]
*Fig 2.: choosing analysis. The default is a good start*

[[/img/histogram.png]]
*Fig 3.: graph + distance histogram view. Move the slider at the bottom to choose a similarity threshold for the graph*

[[/img/side-by-side.png]]
*Fig 4.: comparing submissions side-by-side. Highlighting large similar runs is a good idea to quickly locate similarities.*
