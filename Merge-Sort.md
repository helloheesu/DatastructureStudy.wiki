# 사다리타기 결과
-> 규원 - 희수 - 기범 - 송희
-> 기록: 희수

# 규원
- merge sort / quick sort 는 추상적으로는 같은 개념이다. 자세한 차이점은 더 공부해야겠다.
  - quick은 divide에 공을 더 들인다.

# 희수
- merge sort에서 combine 과정을 설명.
- conquer / combine 개념적으로 구분이 잘 안 된다
  - 희수 : subsequences를 combine하는 것이 나를 conquer하는 것이다.
  - 규원 : 시간복잡도에서 단계를 나누고 계산하는 수식을 보았을 때, 단계 구분 기준이 조금 다른 것 같다.
  - 규원 : 
- 시간복잡도에 대한 설명에서, 각 단계가 가리키는 수식이 잘 이해가 안 된다.

# 송희
- 강의자료에 나온 pseudo code에서 인자가 의미하는 바를 잘 모르겠다. p 값은 ++이 되지 않는데 p < r이 되는 경우가 발생하는가?

# 기범
- merge sort를 직접 설명.
  - 희수 : '첫 번째 인덱스' 대신 더 적절한 단어가 있지 않을까?
  - 송희 : `result array` 대신 `merged array`을 쓰고, `the first of unmerged elements`로 쓰면 되겠다.
- combine 단계에서, 두 subsequences 중 앞 sub-의 모든 원소가 뒤 sub-의 모든 원소보다 작아서, 뒤 sub-가 비교 대상을 잃을 때는 어떻게 하면 좋을까?
  - 규원 : 그런 코드를 넣으면 되지 않을까?
  - 기범 : 더 일반화하면 ~~~

# 다음 시간에는
- merge sort 직접 구현해보면 좀 더 (모두가 완벽히 이해하지는 못 한 ㅜㅜ) 시간복잡도를 이해할 수 있지 않을까?
- merge sort 코드 리뷰 & 시간복잡도 토론.