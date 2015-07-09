# ADT 얘기해보기
사다리 타기 결과 : 희수 -> 기범 -> 규원

### 희수
정의 : 0개 이상의 유한개의 원소가 후입선출 형식으로 저장되어 있는 순서 리스트.
함수
* 생성자 : createStack
* 기본적인 데이터 삽입.삭제 : push / pop
* '유한' : isFull / isEmpty
* 한계에 다다르면 처리 : stackFull / stackEmpty

-> comment
* top이라는 개념이 빠졌다. '한쪽 끝'등의 단어가 필요.

### 기범
스택은 나중에 들어간 것이 먼저 나오고, 먼저 들어간 것이 나중에 나오는 구조다.
* StackInit: 스택 초기화
* Push: 스택에 넣기
* Pop: 스택에서 빼기
* IsEmpty, IsFull, StackFull, StackEmpty

-> comment
* 후입선출에 너무 집중했다. '유한', '순서가 있다'는 개념이 빠졌다.

### 규원
A stack is a finite ordered list in which insertions and deletions are made at one end called the top.
스택은 삽입과 선출이 탑이라는  한쪽 끝에서 이루어지는, 순서가 있는 유한리스트입니다.

기본적으로 "createStack"을 만듭니다. 스택은 유한 리스트 이므로 삽입인 push를 전에 top이 full인지 확인을 하고 full이면 에러메세지를 보내고, 아니라면 top자리에 데이터를 넣고, top +=1을 합니다. 선출인 pop 전에 top이 음수인지 확인하고, 음수라면 에러메세지를 보내고, 아니라면 top자리의 데이터를 빼고, top -= 1을 합니다.

-> comment
* '한쪽 끝', '유한'의 개념을 잘 살렸다.

### 종합
* keyword : '유한', '순서', '한쪽 끝'->'후입선출'
* object : stack은 한 쪽 끝에서만 삽입/삭제가 일어나는 순서가 있는 유한한 배열이다. 삽입/삭제가 한쪽 끝에서만 이루어지기 때문에, 원소의 순서가 후입선출이라는 특징이 있다.
* function
  * createStack : 유한개의 공간을 만듦(by malloc). top := -1. 
  * push : isFull ? stackFull : stack[++top] = newElement;
  * pop : isEmpty ? stackEmpty : return stack[top--];
  * isFull : return top >= capacity-1;
  * isEmpty : return top <= -1;
  * stackFull : 정적배열 ? 에러("꽉 찼습니다") : realloc(capacity *2);
  * stackEmpty : 에러("더 이상 원소가 없습니다");

# 공유 / 질문
* '유한'??
  * 기범 : element의 개수가 유한개임을 뜻하지 않을까?
  * 희수 : ADT라는 건 추상적인 정의이다. capacity가 유한한지는 구현 방식에 따라 달라지는 문제인데, ADT에서 정의하는 게 맞을까?
  * 규원 : capacity가 유한임을 얘기하지 않을까?
  * 희수 : 책에서는 '유한'이라는 수식어가, '원소'가 아니라 '순서 리스트'를 꾸미고 있으므로, capacity가 유한임을 얘기하지 않을까?
* Array 로 구현하는 것이, Linked list 로 구현하는 것보다 훨씬 유리하다??
  * 규원 : 스택은 한쪽 끝에서만 삽입선출이 되는 구조이기 때문에 끝만 보면 된다. 이런 스펙은 배열로 구현하는 게 더 효율적이다. top이라는 인덱스만 track하면 되기 때문이다. 또한 연결리스트는 next or prevent node 지정해야하는 문제도 있다. 또한 스택에 얼마나 쌓였는지 알고 싶을 때 배열은 top인덱스만 알면 되는데, 연결리스트는 노드를 계산해야 이슈가 따로 있다.
  * 희수 : linked list 에서, head를 관리하듯이 top을 관리하면 되지 않을까?
  * 규원 -> 희수 : 끝 엘리먼트를 삽입/삭제할 때 드는 비용이 큰 것에 비해, linked list 의 장점은 열의 중간에 삽입/삭제가 가능한 것인데, 그 장점이 필요없으므로, Array가 유리한 것이 맞겠다.
* 설명의 흐름에서 '순서'라는 개념을 살릴수는 없을까?
  * 규원 : top 이라는 걸 관리하는 것 자체가, 마지막을 관리하는 개념이다. 주머니였다면 우르르 넣고 순서 없이 꺼낼 수 있었을텐데.
  * 희수 : 원소의 값에 따라 위치가 달라지는 binary search tree 에 비하면, 삽입/삭제의 순서가 중요하다.
  * 기범 : BST와 stack 모두 순서는 중요한데, BST는 값을, stack은 삽입/삭제의 순서를 관리하는 것이다.
  * 희수 : 기수/서수 의 개념으로 얘기할 수 있겠다. BST는 실제 값, 기수를 관리하는 것이고, stack은 서수를 관리하는 것이다.
  * 규원 : BST는 값에 따라 위치를 지정해주는 것. sort의 느낌이다.