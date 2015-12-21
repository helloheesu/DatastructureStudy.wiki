### Introduction to Algorithm Ch22. Elementary Graphalgorithms

### 규원
* 그래프는 vertex와 edge로 구성됩니다. 여러기준에 따라 다양한 그래프 형태가 있습니다. 방향, 무게, degree갯수, 루트존재여부 등등
*  DFS, BFS
    - BFS : 다리,연결이라는 의미에 맞게 "breadth" 탐색은 같은 다리의 레벨을 가지는 vertex들을 우선으로 순차적으로 방문합니다.
        - BFS 결과는 하나의 트리를 구성하며, 한 점으로부터 다른 점까지의 최단거리를 구할 수 있습니다.
        - 코드내 색 이용
        - 최단거리가 된다는 정리 
    - DFS : 깊이라는 의미인 "depth"에 맞게 한 vertex가 reach가능한 깊이을 우선으로 vertex들을 방문합니다.
        - DFS 결과는 하나이상의 트리를 구성하며, 다양한 용도로 사용됩니다.
        - 코드 내 색과 타임스탬프 이용
        - parenthesis theorem, white path theorem, only tree-back edge where DFS of undirected tree
 
![kakaotalk_photo_2015-12-21-21-31-57_31](https://cloud.githubusercontent.com/assets/11879870/11930834/4b648b9c-a82a-11e5-921f-239911a2c55d.jpeg)
![kakaotalk_photo_2015-12-21-21-31-59_16](https://cloud.githubusercontent.com/assets/11879870/11930835/4b709bd0-a82a-11e5-84d6-33e7fe2e65ab.jpeg)
![kakaotalk_photo_2015-12-21-21-32-01_27](https://cloud.githubusercontent.com/assets/11879870/11930836/4b739b82-a82a-11e5-97f5-2f8680d2b985.jpeg)