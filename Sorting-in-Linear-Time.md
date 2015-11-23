- 사다리타기결과 : 동준 -> 기범 -> 규원 -> 송희

## 동준
- ()
    - Q. 오더오브 nlgn이 아니라 오메가 nlgn 아닐까요?

## 기범
- ()
    - Q. 강의자료 '주어진 자리의 수 기준으로 정렬한 상태에서 하위 자리의 수를 추가 비교하기 위해서 자리의 수가 같은 값끼리 취합해야 함.'의 의미가 무엇인가?
        - 규원: 두번째 자리부터 첫번째 자리값이 같은 애들끼리 같은 알고리즘을 적용하기 때문이 아닐까요? 

## 송희
- Q. decision tree의 용도
    - comparisons 방식 정렬 알고리즘을 증명하는 데 사용.

## 규원
* Comparison Sort VS Sorting in Linear time
- comparison
    - 예시로 merge, heap, quick, insert, select이 있엇습니다.
    - 오메가 오프 nlgn입니다. -> decision tree로 증명
* Sorting in Linear time : tradeoff! 메모리를 좀 쓰는 대신 시간이 빨라집니다.
    * counting sort: 서로 구별되는 값들이 몇개 있는지 세는 아이디어
        - ! [Stable Algorithm](http://stackoverflow.com/questions/1517793/stability-in-sorting-algorithms) 특성 
    * radix sort: counting sort를 기준에 따라 여러번 시행하는 아이디어
    * Bucket sort: input을 특정 수식에 따라 몇개의 묶음으로 나누는 아이디어
        - 각 묶음 별로 새로운 원소가 들어오면 insertion 정렬이 사용되는데, 이 수행을 최소화 해야한다.

### 참고 사진
![](https://cloud.githubusercontent.com/assets/7741862/11336215/b3aa70dc-9226-11e5-8a85-1258f47dae26.jpeg)
![](https://cloud.githubusercontent.com/assets/7741862/11336218/bbf8c25c-9226-11e5-81c9-b006452bd7bb.jpeg)


### 다음 과제
- 이번주차 강의자료 내 리뷰 받고 싶은 코드 올리기
