###### 사다리타기 결과 : 송희 -> 기범 -> 희수 -> 규원 (서기: 규원)

### 송희   
#### Merge Sort
* Divide and Conquer 는 문제해결 전략의 하나로 분할해서 최소 단위로 쪼개고, 해결하는 과정을 재귀적으로 반복해서 최종적으로는 전체를 정복하는 결과를 얻는 전략입니다.
* <b>Q.</b> 어떤 상황에 Merge sort, Heap sort를 쓸까?
* <b>!.</b>merge sort가 insertion sort보다 빠를 것 같다.
    - 규원 : 일반적으로 입력이 적을 땐 삽입 정렬이, 클 땐 병합 정렬이 빠르다고 합니다.
    - @jwvg0425 : merge sort는 일반적으로 linked list의 정렬에 많이 쓰입니다. linked list의 특성상 random access가 불가능한데, 이 때문에 다른 정렬 방법을 적용하기가 쉽지않기 때문이죠. linked list를 대상으로 빠른 정렬이 필요하다면 merge sort를 쓰는게 좋은 선택이라고 할 수 있습니다(merge sort는 linked list에 대해서도 O(nlog n)이 보장됩니다). [이 링크](http://www.geeksforgeeks.org/merge-sort-for-linked-list/)가 정리가 잘 되어 있으니 참고하시는 것도 좋을 듯.
      - 네 현욱님 코멘트 당연히 됩니다. 오히려 땡큐지!

### 기범
* insertion sort.java 같이 코드리뷰 
* <b>Q.</b> loop invariant를 어떻게 찾으면 좋을지.
* <b>Q.</b> loop invariant를 통해 알고리즘을 증명할 때 에러가 발생했으면, 그게 알고리즘 문제인지, 아니면 loop invariant를 잘못 설정해서 그런건지 어떻게 알까?


### 희수

* <b>!.</b> 앞오로 나오는 정렬들을 분석해봅시다.

### 규원
* Hard problem
    - 계산 복잡도 이론의 연구분야
    - 계산 복잡도 클래스 : 같은 성질을 갖는 문제들을 모아놓은 집합 
    - P문제 : 다항시간 알고리즘이 존재하는 문제들의 집합
    - NP문제 : 답이 주어졌을 때 이것이 정답인지 다항시간 내에 확인 할 수 있는 문제
* Loop invariant
    - 반복문의 내용이 한번 실행될 때마다 중간 결과가 우리가 원하는 답으로 가는 길 위해 잘 있는지 확인.
* Divide and Conquer
    - 알고리즘 설계 전략 중 하나
    - 주어진 문제를 둘 이상의 부분 문제로 나눈 뒤 각 문제에 대한 답을 재귀 호출을 이용해 계산하고, 각 부분의 문제의 답으로부터 전체 문제의 답을 계산 
    - 구성 : Divide , base case, merge
    - 일반적인 재귀와 다른점은 Divide 과정! : base case를 찾아 구조적으로 나눈다.
    - 주목받는 이유는 빠른 알고리즘이기 떄문.

* <b>Q.</b> 희수 : 일반적 재귀와 분할정복을 최소요소의 갯수로 나누는 것은 아닌 것 같다. 요소가 하나인 것도 분할정복일 수 있지 않을까?

### divide and and conquer / mergesort
![default](https://cloud.githubusercontent.com/assets/11879870/10536213/69252eaa-7424-11e5-9fa6-2e558c17b5db.jpg)

## 과제1
* 생각해 볼 문제들
    - loop invariant의 쓰임 : 코드 작성 과정? 코드 증명?
        * (Kate) "...we use loop invariants to help us understand why an algorithm is correct. ..."
        * (Kate) induction can contain it.
    - 알고리즘 설계 전략들의 명확한 구분 : 분할 정복과 점진적 접근의 차이 등등
        * (Kate) compare insertion sort and merge sort.

* 이번주 수업 과제 코드

## 과제2
* 자료의 Merge sort 부분 : 다음시간에 구현, 시간복잡도, 이슈 등등 설명