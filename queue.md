#ADT 이야기해보기 -> 스스로 정리한 것 남기기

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

### 규원
* A queue is FIFO data structure in which insertions and deletions take place at different two ends, respectively rear and front.
* 큐는 삽입과 선출이 각각 리어와 프런트라는 자리에서 일어나는 선입선출 자료구조 입니다.
* 배열로 구현한다고 가정합니다. 먼저, 최대변수갯수를 인자로 받아 큐를 생성하는 함수가 있습니다. 인큐시에 가득찼는지 확인하고, 아닐 경우 (++리어)자리에 데이터를 넣어줍니다. 가득찼을 때는 오류메세지를 보내거나, 메모리 공간을 늘일 수 있습니다. 디큐시에 엠티인지 확인하고, 아닐 경우 프런트데이터를 빼고 프런트++ 해줍니다.
* 선형리스트로 구현할 경우, 각 인덱스는 한번씩밖에 사용하지 못합니다. 메모리 낭비가 될 수 있죠. 낭비문제를 해결하기 위해, 큐를 연결리스트로 구현하거나  circular queue로 구현할 수 있습니다.
* circular queue는 논리적으로 원형이며, 물리적으로는 1차원 배열 메모리를 사용합니다. 리어와 프런트의 (맥스인덱스-1) 다음 값은 인덱스0이 됩니다. 이때 배열 요소 한 곳은 데이터를 넣지 않습니다.
* [ * ] ?? 왜 배열 요소 한 곳은 데이터 넣지 않지?? 
-> 구현하면서 깨달았다. 내가 정의한 front 자리는 dequeue한 마지막 곳이다. 한 곳을 남겨 놓지 않으면, front는 낙동강 오리알이 된다.
* 연결리스트로 큐를 구현하면, 헤드와 테일 포인터로 디큐, 인큐할 곳을 저장합니다.

# 문제
* 조세푸스 문제(규원)
  * 1세기에 살던 역사학자 조세푸스는 로마와의 전쟁에서 패해 N - 1명의 동료 병사들과 함께 출구가 없는 동굴에 포위당했다고 합니다. 동료 병사들은 로마에 항복하느니 차라리 자살하자고 결의했고, 포위당한 N명의 사람들이 모두 원형으로 둘러선 뒤 순서대로 자살하기로 했습니다. 한 사람이 자살하면, 다음에는 그 사람으로부터 시계 방향으로 K번째 살아 있는 사람이 자살하는 것입니다. 조세푸스의 책에 따르면 조세푸스와 다른 병사 하나만이 살아남았을 때 이들은 마음을 바꿔 로마에 항복해서 살아남았다고 합니다. 마지막 두 명 중 하나가 되기 위해서는 조세푸스는 첫 번째 병사로부터 몇 자리 떨어진 곳에 있어야 했을까요?
![](https://cloud.githubusercontent.com/assets/7741862/9110265/5900dca2-3c77-11e5-9c10-9f994ac8ab3a.jpeg)
* [printing tasks](http://interactivepython.org/runestone/static/pythonds/BasicDS/queues.html#simulation-printing-tasks)

* prime factor
![](https://cloud.githubusercontent.com/assets/7741862/9110264/58fc28d8-3c77-11e5-8ce1-a5c9c8eab2ad.jpeg)