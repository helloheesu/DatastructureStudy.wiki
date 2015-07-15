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
