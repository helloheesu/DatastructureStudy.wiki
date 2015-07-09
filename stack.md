# ADT 얘기해보기
사다리 타기 결과 : 희수 -> 기범 -> 규원

### 희수
정의 : 0개 이상의 유한개의 원소가 후입선출 형식으로 저장되어 있는 순서 리스트.
함수
* createStack
* push / pop
* isFull / isEmpty
* stackFull / stackEmpty

### 기범
스택은 나중에 들어간 것이 먼저 나오고, 먼저 들어간 것이 나중에 나오는 구조다.
* StackInit: 스택 초기화
* Push: 스택에 넣기
* Pop: 스택에서 빼기
* IsEmpty, IsFull, StackFull, StackEmpty

### 규원

A stack is a finite ordered list in which insertions and deletions are made at one end called the top.
스택은 삽입과 선출이 탑이라는  한쪽 끝에서 이루어지는, 순서가 있는 유한리스트입니다.

기본적으로 "createStack"을 만듭니다. 스택은 유한 리스트 이므로 삽입인 push를 전에 top이 full인지 확인을 하고 full이면 에러메세지를 보내고, 아니라면 top자리에 데이터를 넣고, top +=1을 합니다. 선출인 pop 전에 top이 음수인지 확인하고, 음수라면 에러메세지를 보내고, 아니라면 top자리의 데이터를 빼고, top -= 1을 합니다.

# 공유 / 질문
* '유한'??
  * 기범 : element의 개수가 유한개임을 뜻하지 않을까?
  * 희수 : ADT라는 건 추상적인 정의이다. capacity가 유한한지는 구현 방식에 따라 달라지는 문제인데, ADT에서 정의하는 게 맞을까?
  * 규원 : capacity가 유한임을 얘기하지 않을까?
  * 희수 : 책에서는 '유한'이라는 수식어가, '원소'가 아니라 '순서 리스트'를 꾸미고 있으므로, capacity가 유한임을 얘기하지 않을까?
* Array 로 구현하는 것이, Linked list 로 구현하는 것보다 훨씬 유리하다??
  * 규원 : 스택은 한쪽 끝에서만 삽입선출이 되는 구조이기 때문에 끝만 보면 된다. 이런 스펙은 배열로 구현하는 게 더 효율적이다. top이라는 인덱스만 track하면 되기 때문이다. 또한 연결리스트는 next or prevent node 지정해야하는 문제도 있다. 또한 스택에 얼마나 쌓였는지 알고 싶을 때 배열은 top인덱스만 알면 되는데, 연결리스트는 노드를 계산해야 이슈가 따로 있다.
  * 