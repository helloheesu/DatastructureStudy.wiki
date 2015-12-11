* 'tree' is a special case of graph, which is acyclic.

* dfs vs. bfs
  * both takes same time complextiy
  * [dfs takes smaller space complexity / bfs can find shortest way](http://forum.falinux.com/zbxe/index.php?document_srl=536248&mid=lecture_tip)
  * use dfs for
    * cycle detection
    * topological sort
    * if tree is too wide
    * if the goal node is deep below (ex - [finding living person in a family tree](http://www.programmerinterview.com/index.php/data-structures/dfs-vs-bfs/) )
  * use bfs for
    * finding shortest path
    * minimum spanning tree
    * if tree is too deep
    * [if the goal node is close from stating node](http://stackoverflow.com/questions/3332947/when-is-it-practical-to-use-dfs-vs-bfs)
  * reference
    * http://forum.falinux.com/zbxe/index.php?document_srl=536248&mid=lecture_tip