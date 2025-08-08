
- 가능한 모든 경우를 처리(무식하게**, 필터링 X) => 정답 (※시간초과 : 15^15 이하) 
- 중간에 정답 나온다고 끝내는거 아님, 무조건 검사 완료 후 정답 처리 (비효율적인게 맞음) 
- 나중에 시간 초과나면 필터링 조건 추가하는 것 ! (처음부터 X) 

1. n을 정의 --> 종료 조건 (반드시 종료되도록)  ex) 주사위를 던진 횟수  
2. tree 설계 : 경우의 수 표현, 구체적인 테스트 케이스가 아닌 일반화 
3. 핵심 코드 손설계 

```python 
def dfs(n, ans):
    # [0] 가지 치기는 제일 위에서 
    # 더 이상 정답을 갱신할 가능성이 없는 경우 중단 
    if sm > M : # 이거 하려면 sum 값을 재귀 호출할 때마다 넘겨야 함 
        return 

    if n == N:  # [1] 종료 조건 : n에 관련되고, 반드시 종료되는 조건
        if sum(ans) == M : # 정답 처리
            print(*ans)
        return  # 종료문 써놓고 시작

    # [2] 하부 함수 호출(재귀) , 필요한 파라미터 추가하면서
    for j in range(i, 7):
        dfs(n+1, j, ans+[j])

#################################################################

T = int(input())
for tc in range(1, T+1):
    N, M = map(int, input().split())

    print(f'#{tc}')
    dfs(0, [])
```

<br>

### 순열 

```python 

```

<br> 

### 조합 


```python 

```

<br> 

### 부분 집합 


### 대표 예제 (N-Queen) 

```python 
def dfs(n):
    global ans

    # [0] 종료 조건
    if n == N:
        ans += 1
        return

    # [1] 재귀 호출
    for j in range(N):
        # if v1[j] == v2[j] == v3[j] == 0: --> 비교 무조건 3번 :시간 낭비
        if v1[j] == 0 and v2[n+j] == 0 and v3[n-j] == 0:
            v1[j] = v2[n+j] = v3[n-j] = 1
            dfs(n+1)
            v1[j] = v2[n+j] = v3[n-j] = 0


N = int(input())

v1 = [0]*N
v2 = [0]*2*N
v3 = [0]*2*N

ans = 0
dfs(0)
print(ans)
```
