* 'tree' is a special case of graph, which is acyclic.

### dfs vs. bfs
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

### study
* 희수 - 공부해온 것 공유.
  * DFS vs. BFS - 오늘 공부해오기로 한 topological sort는 DFS, minimum spanning tee는 BFS.
  * topological sort
    * DFS에서 나온 parenthesis therem 리마인드 : (starting time v (starting time u, finishing time u) finishing time v)라면 v가 u의 조상. 즉 finishing time이 먼저인 게 자손.
    * topology는 위상 수학을 뜻하는 데, 왜 나온건지 잘 모르겠다.
      * 위상 수학이란 기하학의 부분집합으로, [연결성이나 연속성 등, 작은 변환에 의존하지 않는 기하학적 성질들을 다루는 수학의 한 분야이다.](https://ko.wikipedia.org/wiki/위상수학)
      * 아마, 여러개의 해에서 개별 순서는 바뀔 수 있지만 ancestor -> descendent 의 순서는 보장되니까, 작은 변환은 있어도 큰 원칙은 보장된다는 의미일 것으로 추측.
    * 의문
      * BFS로는 안 될까??
      * DFS의 결과가 finishing time 순으로 정렬되어 나오는 것인가?????
      * DFS의 반환값이 아예 정렬되어 있는 것은 아닌 것 같다. finishing time이 결정되는 순간에 결과배열(linked list)에 집어넣는다면, 자동으로 정렬되는 셈 아닐까? 그렇게 치면 BFS보단 DFS가 적합하다.
  * spanning tree가 무엇인지 정의에 대해서만 살짝 공유.
* 다음 주 월요일엔 : BFS, DFS를 구현해와서 리뷰하자.
  * topological sort에 대해서 나눌때, DFS의 반환값이 무엇인지 헷갈렸다. 직접 구현해보면 잘 알지 않을까?


### 12 .21 계획

- 알고리즘 입문 책 챕터 22 공부
- 설명하고 싶은 부분 준비