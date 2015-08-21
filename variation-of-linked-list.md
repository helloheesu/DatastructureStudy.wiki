# Circular Singly Linked List
* Pool을 구현하는 데 좋다.
  * 책에 나온 예제(다항식을 연결리스트로 표현하기)에서 새로운 노드를 만들어야할 때 new 연산을 아끼기 위해서 썼다.
  * 필요 없어진 노드를 delete하지 않고, pool에서 가지고 있다가 내 주는 방식. pool이 empty일 때만 새로운 노드를 new한다.

- 마지막 노드의 포인터가 첫번째 노드를 가리킨다.
- 운영체제가 timesharing fashion으로 다중사용자를 지원할 때 사용된다
    - 시스템이 한 사용자를 뽑아 cpu를 할당한 후, 다음 사용자로 넘어가는 방식
# Doubly Linked List

- 한 포인터는 이전 노드를, 다른 포인터는 다음 노드를 가리키는 연결리스트

# Circular Doubly Linked List

- Doubly Linked List에서 마지막 노드의 포인터가 첫 노드를 가리키는 연결리스트


# 응용 문제
- 소수 찾기
- ![](http://i60.tinypic.com/33beg7n.jpg)

- [O(n)만에 링크드리스트 소팅하기](http://www.crazyforcode.com/sort-linked-list-0s-1s-2s/)
- ![](http://i57.tinypic.com/euee1l.jpg)