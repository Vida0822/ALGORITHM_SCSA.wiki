
- 가능한 모든 경우를 처리(무식하게**, 필터링 X) => 정답 (※시간초과 : 15^15 이하) 
- 중간에 정답 나온다고 끝내는거 아님, 무조건 검사 완료 후 정답 처리 (비효율적인게 맞음) 
- 나중에 시간 초과나면 필터링 조건 추가하는 것 ! (처음부터 X) 

1. n을 정의 --> 종료 조건 (반드시 종료되도록)  ex) 주사위를 던진 횟수  
2. tree 설계 : 경우의 수 표현, 구체적인 테스트 케이스가 아닌 일반화 
3. 핵심 코드 손설계 
4. N 최대는 16(N^N), 그 이상은 가지치기 필수 (or 다른 알고리즘)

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

> 핵심 : v(방문 배열) 

```python 
def dfs(n, mul): # 레벨, 누적곱, 방문 배열
    global ANS
 
    # 가지치기** : 확률이 무조건 1 이하이므로 곱할수록 작아짐, 이미 ANS값 보다 작다면 가망 X
    if mul <= ANS :
        return
 
    # [0] 종료 조건
    if n == N:
        # ANS = max(ANS, mul)
         # ANS < mul :  
        if ANS <= mul : 
            # debug(극단적 edgecase): 모든 작업 확률이 100%이라면, 16명을 특정 조합으로 작업했을 때 100%, 
            # 그리고 그 이후 어떤 작업자가 와도 100%를 넘지 않는데 작을 때만 검사를 종료하면 결국 모든 직원 조합에 대해 검사하게 됨 --> 16^16 
            # => 작거나 같을때를 가지치기 조건으로! 
            ANS = mul 
        return
 
    # [1] 재귀 호출
    for j in range(N):
        if v[j] == 0:
            v[j] = 1
            dfs(n+1, mul*per[n][j])
            v[j] = 0
 
T = int(input())
for t in range(1, T+1):
    N = int(input())
    per = [list(map(lambda x: x/100, map(int, input().split()))) for _ in range(N)]
    # 암기!! 입력받은 값을 map(lambda~, ) 를 통해 한번에 변환하는 방법 ! (정수 퍼센트 --> 소수 로 변환)
 
    ANS = -1
    v = [0]*N
    dfs(0, 1)
#    print(f'#{t}', "{:f}".format(round(ANS*100, 7)))
    print(f'#{t} {ANS*100:.6f}') # 암기 : 소수점 포맷팅 출력 -> [값:.출력할자리수f]
```

<br> 

### 조합 

> 핵심 : i (이전 선택)

```python 
def dfs(m, i ,ans): 
    global cnt
 
    # [0] 종료 조건
    if m == M:
        # [0-1] 정답 조건
        if sum(ans) == K:
            # [0-2] 정답 처리
            cnt += 1
        return
 
    # [1] 재귀 호출
    for j in range(i+1, N+1): ※ 이전 선택과 현재 선택 인덱스 주의
        dfs(m+1, j, ans+[lst[j]])
 
T = int(input())
 
for t in range(1, T+1):
    N, M, K = map(int, input().split())
    lst = [0]+list(map(int, input().split()))
 
    cnt = 0
    dfs(0, 0, [])  # 시작 인덱스(none) , ans 배열
    print(f'#{t} {cnt}')
```

<br> 

### 부분 집합 

> 반복문이 아닌 재귀 2개(선택/선택X) --> 골라야 하는 개수가 정해져있지 않을 때 유리 

```python
"""
선택/선택 X로 풀어봄
"""
def dfs(n, sm): # n = n번째 직원
    # [0] 종료 조건
    global S
 
    if n == N:  # 직원 전원을 다 검사했을 때
        if sm >= B: # 정답 조건
            S = min(S, sm)
        return
 
    # [1] 재귀 호출
    dfs(n+1, sm+H[n]) # 해당 직원을 포함한 조합 만들기
    dfs(n+1, sm) # 해당 직원을 포함하지 않은 조합 만들기 (어쨌든 검사 위치는 다음 직원으로 이동)
 
 
T = int(input())
for t in range(1, T+1):
    N, B = map(int, input().split())
    H = list(map(int, input().split()))
 
    S = 10000*20
    dfs(0, 0)
 
    print(f'#{t} {S-B}')
```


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
