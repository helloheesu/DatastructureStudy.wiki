# ADT 얘기해보기
(이번엔 사다리타기를 하지 않았다)(ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ완전 진지한듯) 

## 희수
### 정의 : Array와 비교.
* 같은 점 : 순서가 있는 리스트라는 점에서는 같다.
* 다른 점 : Array는 물리적 순서(위치)와 논리적 순서가 같다. Linked List는 논리적 순서와 물리적 순서가 같을 필요가 없다.
* -> 추가 : Array에 비해, 접근은 더 어렵고 삽입/삭제가 용이하다는 점이 빠졌다.
* ![](https://cloud.githubusercontent.com/assets/7741862/9377532/e48449f2-4754-11e5-9b9d-a66e7af7d156.png) ![](https://cloud.githubusercontent.com/assets/7741862/9377514/be8896b8-4754-11e5-9dce-147a42c2ade5.png)
**  (규원) 정리 인덱스접근은 배열의 시간복잡도가 효율적이고, 첫번째자리의 추가/삭제는 연결리스트가 효율적이라다.

### 연산
* createList
* insertNodeAt(n)
* deleteNodeAt(n)
* isEmpty / isFull ?

### 질문
* 규원 : isEmpty / isFull 이 필요할까? 책에서는 함수로 따로 빼지 않고, if문 정도로만 다루는 것 같다.
  * 희수 : stack, queue 에서는 '순서'에만 집중하고('맨 끝'에 빼고넣고), 각 원소에게 identity가 없었다면, linked list 에서는 '몇 번째 원소를 삭제하라' 연산이 있는 등, 원소 각각에게 identity 가 좀 더 부여된 느낌이다.
  * -> 스택/큐에서는 비었나/꽉 찼나 등 리스트 전체에 대한 연산이 의미가 컸지만, 연결 리스트에서는 그 의미가 크지 않으므로 필요 없겠다.



## 기범
### 정의 : 
- 데이터를 가진 하나의 노드가 인접한 노드를 가리키는 형태로 구현된 리스트. 
- 물리적으로는 연결되어 있지 않지만, 양 옆의 노드를 가리킬 수 있는 요소(ex. 포인터)를 노드가 가지고 있어서 
논리적으로 연결되어 있다.
- 즉, 첫번째 노드만 알고 있으면 모든 노드에 순차적으로 접근 가능한 구조이며, 
그렇기 때문에 중간에 노드의 삽입 삭제가 용이한 자료구조 형태라고 할 수 있다.
- 링크드 리스트는 그 자체만으로도 자료구조의 역할을 할 수 있지만, 다른 자료구조(스택, 큐 등)를 구현하는데 쓰이는 '도구'의 역할도 하는 것 같다.

### 질문
* 기범: 꼭 1차원 적으로 연결된 것만 링크드 리스트인가? 트리처럼 분기점이 있고, 2차원적으로 연결된 노드도 큰 범위에서 링크드 리스트라고 할 수 있지 않을까? 링크드 리스트의 핵심이 '순서성'과 '연결성' 중에 어디에 있는지 궁금함.
  * 희수 : ordered/unordered, ordered 밑에서 순차/논리, 순으로 구분된다. array(ordered, 순차)와 비교한다면 연결성이, hash(unordered)와 비교한다면 순서성이 중점이다.
* 기범 : 자바에서 ArrayList가 Array랑 List의 장점을 싹 합쳐놓은 것 같은데, 그냥 이거 쓰면 안되나?
  * 희수 : 아니올시다. ArrayList는 내부적으로는 동적 Array를 기반으로 구현 됨. (내부적으로 array를 가지고 관리하고 있다) [참고 링크](https://groups.google.com/forum/#!topic/dbinsightgroup/kZV5Q5NE1-I)

## 규원
### 개괄:
* Array의 단점으로부터 필요에 의해서 생긴 것 같다. Array는 인덱스접근이 쉬운 특성이 있지만, 중간에 원소를 삭제하거나 삽입하고 싶으면 원소들을 이동해야 하는 부담이 있다. Array의 특성에 삽입 삭제를 쉽게 만든게 linked list이다. linked list는 데이터와 레퍼런스(순서유지용)로 이루어진다. 대신  traverse시 시간이 더 오래 걸릴 수 있다.

* 기능구현
-create: Head 같은 레퍼런스를 만든다.

-insert: 특정 위치에 데이터를 넣는다-> 특정 위치 Head : not ? 조건에 따라 다르게 구현해주면 된다.

-delete: 특정 위치에 데이터를 삭제한다-> 특정 위치 Head : not ? 조건에 따라 다르게 구현해주면 된다.  

 스택, 큐와 다르게 데이터가 들어갈 위치를 지정해 주어야 한다. 
[참고][linked list wikipedia](https://en.wikipedia./wiki/Linked_list)


## 문제
* SinglyLinkedList.reverse() 를 구현하시오.
![](https://cloud.githubusercontent.com/assets/7741862/9110266/5903135a-3c77-11e5-9bc6-ef23499d4bf7.jpeg)
![](https://cloud.githubusercontent.com/assets/7741862/9110265/5900dca2-3c77-11e5-9c10-9f994ac8ab3a.jpeg)

* [중복된 요소 제거](http://egloos.zum.com/ryukato/v/948295)
  * 추가적인 (buffer역할의) 공간 사용 없이?
    * 시간복잡도 O(n^2).
    * `for(i=0;i<n;i++) { for(j=i+1;j<n;j++) { 리스트[i]==리스트[j] 라면 리스트[j] 원소를 삭제한다 } }` 
    * (링크드 리스트임을 가정, i++,j++은 다음원소로 traverse하는 연산(`.next()`)을 의미함.)
  * 추가 공간 사용이 허락된다면, 시간 복잡도를 줄일 수 있을까?

규원: [참고][ fastest sorting algorithm for an array of integers ](http://cs.stackexchange.com/questions/18536/what-is-a-the-fastest-sorting-algorithm-for-an-array-of-integers)
![](https://cloud.githubusercontent.com/assets/7741862/9112117/a2fbe08a-3c87-11e5-97b0-2913504f8d69.jpeg)

(다음주는, 책을 마저 읽어와서 토론 뒤에 문제를 좀 더 푸는 걸로 -)