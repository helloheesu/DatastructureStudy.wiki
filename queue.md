#ADT 이야기해보기

### 초대손님 경륜
* 라이브 코딩은 나에게 맞겨라~

```java
class queue{

    int frontPoint =0;
    int endPoint =0;

    LinkedList list;

    void input(T){
        list.add(T);
        endPoint++;
    }

    T output(){
        list.get(endPoint);
        frontPoint++;
    }
}
```
### 태호
* 선입선출 특징을 가진 자료구조
* front와 rear라는 포인터를 이용하여 데이터의 시작점과 끝점을 관리
* 값을 입력하고 삭제하는 함수를 enqueue, dequeue라고 하는데
* enqueue를 하고나서 rear 포인터를 방금 입력한 값을 가리키도록 변경해주고
* dequeue를 하고 나서 front 포인터를 방금 뺀 값의 다음 데이터를 가리키도록 변경해 줍니다

### 예슬
* FIFO 구조. 먼저 들어온 것이 먼저 나오는 자료구조
* init을 통해 초기화 하고, enqueue통해 자료를 넣고,  dequeue를 통해 자료를 뺀다.

### 기붐
* 후입선출...이 아닌 선입선출!!
* 들어가는 곳(rear)과 나가는 곳(front)이 서로 다른 리스트!
* 배열로도 구현 가능하고, 링크드리스트로도 구현 가능함. 
* 각각의 경우 front와 rear를 인덱스와 포인터로 구현!
* 배열로 구현하는 경우 대개 '원형큐'로 만듬! (공간 활용 때문에!)
* enqueue 할 때는 rear++하고 삽입! dequeue 할 때는 front 출력하고 front++! 
* 원형큐에서 주의할 점: 큐가 비었을 때랑 꽉 찼을 때 모두 front==rear일 수 있으므로! 꽉 차겠다 싶으면 미리 늘려주기! 
* 링크드리스트로 구현하는 경우, 태호처럼 하면 됨..