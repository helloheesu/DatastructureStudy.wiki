#Heap and Quick 예습내용 공유

###송희 Heap Sort

<BR> ![](https://upload.wikimedia.org/wikipedia/commons/6/69/Min-heap.png)
![](https://cloud.githubusercontent.com/assets/12539719/10989937/09ec4626-8491-11e5-9b4c-f7a3479f346e.jpeg)

- 규원 질문 : 루트 노드를 때면 서브트리를 병합해야하는데, 이 과정이 단순할 것 같지 않다.. 루트가 없어진 자리에 그 다음 큰 서브트리가 자리를 차지하면 이진트리 모양이 깨지지 않을까?
    - 힙에서 노드 삭제하는 과정을 적용하면 되겠다!
- 기범 질문 : merge할 때 서브트리를 굳이 병합할 필요가 있나? 그냥 트리를 순회하면서 순서대로 배열에 넣어주면 안되나?
- 기범 질문 : Heap Tree랑 Binary Search Tree랑 다른건가? (-> ㅇㅇ) 

###기범 Quick Sort

![](https://cloud.githubusercontent.com/assets/12539719/10989938/0a34b140-8491-11e5-86a8-ab7c6cb4445c.jpeg)

- 규원 질문 : quick sort 종료 조건이 뭘까? 
    * high < low 일 때 체크해볼까?
    * -> 희수 : 배열의 크기를 확인하는 방법이 더 효율적일 것 같다.
    * -> 송희, 규원 : 이 방식으로 하면 정복 과정과 일관성이 생긴다.
- 규원 질문 : low랑 high 대신 'smallerFinder', 'biggerFinder'라고 표현하는 것이 더 의미상 맞지 않을까?
- 희수 질문 : quick sort에서 종료 조건을 배열의 길이로 두는 것이 더 낫지 않을까?

#다음 시간에는
- HW#C.3 과제 코드 리뷰
- Substitution, Recursion Tree, Master Method 복습 및 정리하는 시간. (이거 배운 날 수업에 못들어 오신 분들도 있으니, 그날 수업 들었던 분들이 복습할겸 설명해주는 식으로!) 


# Quick Sort
![img_1017](https://cloud.githubusercontent.com/assets/5011544/11180429/17bd83a4-8c9e-11e5-83ec-c2fdcc8ad59b.jpg)
![img_1018](https://cloud.githubusercontent.com/assets/5011544/11180430/17e0c224-8c9e-11e5-90a5-867966f69619.jpg)
![img_1019](https://cloud.githubusercontent.com/assets/5011544/11180431/17e9a754-8c9e-11e5-96a5-f2198e0e782b.jpg)
