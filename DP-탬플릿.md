### 문제 접근 

[1] 규칙성 찾기(diff)  --> 안보이면 시각적으로  <br>
[2] 식/조건으로 표현 (점화식)<br>
[3] dp 테이블 정의 : 채워가기 위한 규칙성 적용 ex) dp[i] : i번째 피보나치 수 <br>
[4] 초기값 채우기<br>
[5] 범위 정해서 dp[] 계산(채우기)<br>
[6] 정답 부분 출력 <br>

### 1. top-down 방식 (참고만)
> 재귀호출 + memo 

```python 
"""
O(N) : 각 n에 대해 최대 한번만 함수가 호출되고, 그 안에서 덧셈 O(1)은 계산 선형
"""
# 1. top-down
N = int(input())
dp1 = [0]*(N+1) # debug: 10번째 피보나치 = 배열상 11번째의 수

def fivo(n) :

    # [0] 종료 조건
    if n == 0 or n == 1 :
        return n
    # else : 
    #     재귀호출
    
    # [1] 재귀 호출
    if dp1[n] == 0:
        dp1[n] = fivo(n-1)+fivo(n-2)

    return dp1[n]

```