# ADT 얘기해보기
(이번엔 사다리타기를 하지 않았다)

## 희수
### 정의 : Array와 비교.
* 같은 점 : 순서가 있는 리스트라는 점에서는 같다.
* 다른 점 : Array는 물리적 순서(위치)와 논리적 순서가 같다. Linked List는 논리적 순서와 물리적 순서가 같을 필요가 없다.
-> 추가 : Array에 비해, 접근은 더 어렵고 삽입/삭제가 용이하다는 점이 빠졌다.

### 연산
* createList
* insertNode
* deleteNode
* isEmpty / isFull ?

### 질문
* 규원 : isEmpty / isFull 이 필요할까? 책에서는 함수로 따로 빼지 않고, if문 정도로만 다루는 것 같다.
  * 희수 : stack, queue 에서는 '순서'에만 집중하고('맨 끝'에 빼고넣고), 각 원소에게 identity가 없었다면, linked list 에서는 '몇 번째 원소를 삭제하라' 연산이 있는 등, 원소 각각에게 identity 가 좀 더 부여된 느낌이다.

### 문제
* SinglyLinkedList.reverse() 를 구현하시오.

![](https://cloud.githubusercontent.com/assets/7741862/9110266/5903135a-3c77-11e5-9bc6-ef23499d4bf7.jpeg)
![](https://cloud.githubusercontent.com/assets/7741862/9110265/5900dca2-3c77-11e5-9c10-9f994ac8ab3a.jpeg)