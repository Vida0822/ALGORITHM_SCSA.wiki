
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

<br>
<br>

#### 2차원 배열 백트래킹 
```python
# 입력
n, k, m = map(int, input().split())
arr = [list(map(int, input().split())) for _ in range(k)]

# 전처리
N, M = m, n - 1
board = [[0] * (M + 2) for _ in range(N + 1)]  # 사다리 유무, 열 양쪽 패딩
for i, j in arr:
    board[i][j] = 1

ans = -1


# 함수들
def combi(depth, start):
    if depth == R:  # 종료조건(R개 선택 완료하면)
        return is_ans()  # 사다리 타보고 정답이면

    for i in range(start, N * M):  # 1차원으로 펴서
        r, c = (i // M) + 1, (i % M) + 1  # 1차원 인덱스 2차원으로 바꿔주기

        # 사다리 그려줄 필요 없는 경우들
        if board[r][c]:  # 이미 사다리 있으면
            continue  # 패스
        if board[r][c - 1]:  # 왼쪽에 사다리 있으면
            continue
        if board[r][c + 1]:  # 오른쪽에 사다리 있으면
            continue

        board[r][c] = 1  # 사다리 그려주고
        if combi(depth + 1, i + 1):  # 다음 사다리 선택하러 가기
            return 1  # 정답 있으면(종료이면)
        board[r][c] = 0  # 사다리 지우기


def is_ans():  # 사다리 결과 순서대로인지 확인하기
    for sc in range(1, M + 2):
        cc = sc  # 현재 사다리 위치
        for cr in range(1, N + 1):  # n번 내려감
            if board[cr][cc]:  # 사다리 있으면 ->
                cc += 1
            elif board[cr][cc - 1]:  # 왼쪽에 사다리 있으면 <-
                cc -= 1
        if sc != cc:  # 시작 컬럼이랑 사다리 이동 후 컬럼이 다르면
            return 0  # 결과 순서대로 아님!
    return 1  # 모든 컬럼에서 결과 순서대로임


# 로직
nums = [(100, 100), (100, 100), (100, 100)]  # 인덱스 크게해서 잘못된 접근은 에러 내기ㄴ
for R in range(4):  # 0, 1, 2, 3개 고르는 경우
    if combi(0, 0):  # 남은것 중 R개 고르기
        ans = R  # 정답 구해지면 정답 갱신
        break  # 종료

# 정답출력
print(ans)
```

