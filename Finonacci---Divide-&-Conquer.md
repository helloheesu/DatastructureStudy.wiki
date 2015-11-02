## [희수]
Merge Sort Time Complexity explain.
![](https://github.com/helloheesu/DatastructureStudy/blob/master/season2/dj/image/KakaoTalk_Photo_2015-11-02-21-05-46_70.jpeg?raw=true)

## [동준]
Fibonacci Explain but It was’t completed
So I write again.
![](https://github.com/helloheesu/DatastructureStudy/blob/master/season2/dj/image/KakaoTalk_Photo_2015-11-02-21-05-40_65.jpeg?raw=true)

<AS by Dongjun>

int Fibonacci(int n){

    int result;
    int i;
    int * FiboArr=(int*)malloc(sizeof(int)*n); //malloc된 free값은 main에서 해제합니다!

    FiboArr[0]=0;
    FiboArr[1]=1;

    for(i=2; i<=n; i++)
    {
        result=FiboArr[i-1]+FiboArr[i-2];
        FiboArr[i-1]=result;
    }
    return FiboArr[i];

}

## [기범]
![](https://github.com/helloheesu/DatastructureStudy/blob/master/season2/dj/image/KakaoTalk_Photo_2015-11-02-21-05-45_53.jpeg?raw=true)

<AS by Dongjun>

int Fibonacci(int n){

    if (n == 0)
        return 0;
    if (n == 1)
        return 1;

    int result=0;
    int prevPrev=0;
    int prev=1;

    for(int i=2; i<=n; i++)
    {
        result = prev + prevPrev;
        prevPrev = prev;
        prev = result;
    }

    return result;

}

## [희수]
Divide & Conquer
![](https://github.com/helloheesu/DatastructureStudy/blob/master/season2/dj/image/KakaoTalk_Photo_2015-11-02-21-05-41_50.jpeg?raw=true)

## [규원]
Divide & Conquer
![](https://github.com/helloheesu/DatastructureStudy/blob/master/season2/dj/image/KakaoTalk_Photo_2015-11-02-21-05-44_80.jpeg?raw=true)

## NEXT Plan
수업이후 계획 조정