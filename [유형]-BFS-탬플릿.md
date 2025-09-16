### 인접 리스트 
```python 
def bfs(s) :

    # [1] q,v 등 필요한 자료형 생성
    q = []
    v = [0]*(V+1)
    ans = []

    # [2] q에 초기데이터 삽입, 자료형 초기값
    q.append(s)
    v[s] = 1
    ans.append(s)

    # [3] q에 데이터 있는동안 반복처리 
    while q :
        c = q.pop(0) # 디버깅 포인트 : pop() 으로 씀 --> 헷갈리면 popleft()

        # 종료 조건


        # 4/ 8 방향, 연결된 노드 방문
        for n in adj[c] :

            # 범위 내, 미방문, 조건 맞으면 
            if v[n] == 0 :
                q.append(n)
                v[n] = 1 # v[c]+1 : 뻗어간 거리

                # 정답 처리 
                ans.append(n)

    return ans



T = int(input())
for t in range(1, T + 1):
    # 1. 그래프 만들기
    # adj = [[]*8] --> 이거 안됨 : 빈 리스트는 몇번을 곱해도 빈 리스트
    V, E = map(int, input().split())
    adj = [[] for _ in range(V+1)] # 리스트 컴프리헨션 이용해서 빈 리스트 8개 각각 독립적으로

    for _ in range(E) :
        st, end = map(int,input().split())
        adj[st].append(end)
        adj[end].append(st)

    for lst in adj : # call by Address
        lst.sort() # 엣지 케이스 고려 : 동일한 수준의 요소라면 낮은 번호가 우선

    print(f'#{t}',*bfs(1))

```
<br>

### 인접 행렬 
```python 
def bfs(i, j) :
    # 초기화 (시작지점)
    v = [[0] * N for _ in range(N)]
    v[i][j] = 1
    q = [(i, j)]
 
    while q :
        i, j = q.pop(0)
 
        for di, dj in ((-1, 0) , (1, 0), (0, -1), (0, 1)) :
 
            ni, nj = i+di, j+dj
            if not (0 <= ni < N and 0 <= nj < N) :
                continue
 
            if adj[ni][nj] != 1: # 벽이 아니면
                if adj[ni][nj] == 3: # 목적지이면
                    return v[i][j] # 지금까지의 이동 칸 수 반환
                elif adj[ni][nj] == 0 : # 갈수 있는 통로면(=2가 아니면)
                    if v[ni][nj] == 0:
                        v[ni][nj] = v[i][j] + 1 # 지나간 칸 수를 더해야하므로 +1 
                        q.append((ni, nj))
    return 1
 
 
T = int(input())
for tc in range(1, T+1) :
 
    # 1. 그래프 만들기
    N = int(input())
    adj = [list(map(int, input())) for _ in range(N)]
 
    # 2. 출발점 탐색
    for i in range(N) :
        for j in range(N) :
            if adj[i][j] == 2: # 출발점 발견시
                print(f'#{tc} {bfs(i, j)-1}') # bfs 호출

```

<br>

### 방문 배열 관리 (노드 수가 동적) 
```python
from collections import deque

def bfs(s, e) :
    q = deque() # 시간 up !
#    v = [0]*(e+1) -- > 메모리 초과
#    v = []  # 리스트 방문 표시(동적), 체크 O(N) --> 시간 초과
    v = set() # set 방문 표시, 체크 O(1)

    # 초기값
    q.append((s, 1))
    v.add(s) # set으로 방문 표시

    while q:
        c, dist = q.popleft()
        if c == e :
            return dist

        for n in ((c*2, c*10+1)) :
            # 범위내 미방문 (조건)
            if n <= e and n not in v: # visited 확인 : O(N) => set 사용
                # v[n] = v[c]+1
                q.append((n, dist+1))
                v.add(n)
    else :
        return -1

A, B = map(int, input().split())
print(bfs(A, B))

``` 

<br> <br>

### 재방문 가능한 BFS 
> 특정 조건을 만족하기 위해 동일한 노드를 여러 번 다른 경로로 방문할 수 있기 때문

1. 비용(가중치)이나 상태가 다를 수 있어서 
: 같은 노드라도 경로에 따라 의미가 달라질 수 있음.  <br> 
ex) 최단 시간, 최소 비용, 상태 변화가 있는 문제 등  <br> 
 
2. 최적 해를 찾기 위해 필요한 경우
: 이미 방문한 노드라도 더 좋은 조건(더 짧은 거리, 더 적은 비용 등)으로 다시 방문할 수 있음.  <br> 

=> 3차원 v 배열 or set에 좌표 외 ㅁ### 인접 리스트 
```python 
def bfs(s) :

    # [1] q,v 등 필요한 자료형 생성
    q = []
    v = [0]*(V+1)
    ans = []

    # [2] q에 초기데이터 삽입, 자료형 초기값
    q.append(s)
    v[s] = 1
    ans.append(s)

    # [3] q에 데이터 있는동안 반복처리 
    while q :
        c = q.pop(0) # 디버깅 포인트 : pop() 으로 씀 --> 헷갈리면 popleft()

        # 종료 조건


        # 4/ 8 방향, 연결된 노드 방문
        for n in adj[c] :

            # 범위 내, 미방문, 조건 맞으면 
            if v[n] == 0 :
                q.append(n)
                v[n] = 1 # v[c]+1 : 뻗어간 거리

                # 정답 처리 
                ans.append(n)

    return ans



T = int(input())
for t in range(1, T + 1):
    # 1. 그래프 만들기
    # adj = [[]*8] --> 이거 안됨 : 빈 리스트는 몇번을 곱해도 빈 리스트
    V, E = map(int, input().split())
    adj = [[] for _ in range(V+1)] # 리스트 컴프리헨션 이용해서 빈 리스트 8개 각각 독립적으로

    for _ in range(E) :
        st, end = map(int,input().split())
        adj[st].append(end)
        adj[end].append(st)

    for lst in adj : # call by Address
        lst.sort() # 엣지 케이스 고려 : 동일한 수준의 요소라면 낮은 번호가 우선

    print(f'#{t}',*bfs(1))

```
<br>

### 인접 행렬 
```python 
def bfs(i, j) :
    # 초기화 (시작지점)
    v = [[0] * N for _ in range(N)]
    v[i][j] = 1
    q = [(i, j)]
 
    while q :
        i, j = q.pop(0)
 
        for di, dj in ((-1, 0) , (1, 0), (0, -1), (0, 1)) :
 
            ni, nj = i+di, j+dj
            if not (0 <= ni < N and 0 <= nj < N) :
                continue
 
            if adj[ni][nj] != 1: # 벽이 아니면
                if adj[ni][nj] == 3: # 목적지이면
                    return v[i][j] # 지금까지의 이동 칸 수 반환
                elif adj[ni][nj] == 0 : # 갈수 있는 통로면(=2가 아니면)
                    if v[ni][nj] == 0:
                        v[ni][nj] = v[i][j] + 1 # 지나간 칸 수를 더해야하므로 +1 
                        q.append((ni, nj))
    return 1
 
 
T = int(input())
for tc in range(1, T+1) :
 
    # 1. 그래프 만들기
    N = int(input())
    adj = [list(map(int, input())) for _ in range(N)]
 
    # 2. 출발점 탐색
    for i in range(N) :
        for j in range(N) :
            if adj[i][j] == 2: # 출발점 발견시
                print(f'#{tc} {bfs(i, j)-1}') # bfs 호출

```

<br>

### 방문 배열 관리 (노드 수가 동적) 
```python
from collections import deque

def bfs(s, e) :
    q = deque() # 시간 up !
#    v = [0]*(e+1) -- > 메모리 초과
#    v = []  # 리스트 방문 표시(동적), 체크 O(N) --> 시간 초과
    v = set() # set 방문 표시, 체크 O(1)

    # 초기값
    q.append((s, 1))
    v.add(s) # set으로 방문 표시

    while q:
        c, dist = q.popleft()
        if c == e :
            return dist

        for n in ((c*2, c*10+1)) :
            # 범위내 미방문 (조건)
            if n <= e and n not in v: # visited 확인 : O(N) => set 사용
                # v[n] = v[c]+1
                q.append((n, dist+1))
                v.add(n)
    else :
        return -1

A, B = map(int, input().split())
print(bfs(A, B))

``` 

<br> <br>

### 재방문 가능한 BFS 
> 특정 조건을 만족하기 위해 동일한 노드를 여러 번 다른 경로로 방문할 수 있기 때문

1. 비용(가중치)이나 상태가 다른 경우
: 같은 노드라도 경로에 따라 의미가 달라질 수 있음.  <br> 
ex) 최단 시간, 최소 비용, 상태 변화가 있는 문제 등  <br> 
 
2. 최적 해를 찾기 위해 필요한 경우
: 이미 방문한 노드라도 더 좋은 조건(더 짧은 거리, 더 적은 비용 등)으로 다시 방문할 수 있음.  <br> 

**=> 3차원 v 배열 or set에 좌표 외 +a 정보 같이 저장**

```python
from collections import deque

def bfs(si, sj):
    # [0] 필요한 자료형
    q = deque()
    v = set()
    ans = int(1e9)

    # [1] 첫방문
    q.append((si, sj, K, 0))
    v.add((si, sj, K))

    # [2] 순회
    while q:
        ci, cj, k, cnt = q.popleft()

        # 종료 조건
        if ci == N-1 and cj == M-1:
            ans = min(ans, cnt)

        # 인접 조회
        if k > 0:
            for di, dj in ((-1, -2), (-2, -1), (-1, 2), (-2, 1),
                           (1, -2), (2, -1), (1, 2), (2, 1)) :
                ni, nj = ci+di, cj+dj

                # 범위
                if not (0 <= ni < N and 0 <= nj < M):
                    continue

                if arr[ni][nj] == 1:
                    continue

                # 미방문, 조건
                if (ni, nj, k-1) not in v:
                    v.add((ni, nj, k-1))
                    q.append((ni, nj, k-1, cnt+1))

        for di, dj in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            ni, nj = ci+di, cj+dj

            # 범위
            if not (0 <= ni < N and 0 <= nj < M):
                continue

            if arr[ni][nj] == 1:
                continue

            # 미방문, 조건
            if (ni, nj, k) not in v:
                v.add((ni, nj, k))
                q.append((ni, nj, k, cnt+1))

    # for vv in v :
    #     print(*vv)
    return ans if ans != int(1e9) else -1


### MAIN
K = int(input())
M, N = map(int, input().split())
arr = [list(map(int, input().split())) for _ in range(N)]


ANS = bfs(0, 0)
if arr[N-1][M-1] == 1 :
    print(-1)
else :
    print(ANS)


"""
✅ 왜 BFS에서 재방문이 필요한가?

**같은 위치 (x, y)**라도 **말처럼 이동한 횟수(k)**가 다르면
그 상태는 완전히 다른 상태야.

예를 들어:

(3, 4) 위치에 도달했을 때,

말 점프를 0번 사용한 경우와

말 점프를 1번 사용한 경우는
→ 앞으로의 이동 가능성이 다르다!

그래서 (x, y, k) 를 하나의 상태로 보고,
(x, y)만 방문 체크하면 안 되고
(x, y, k) 조합으로 방문 여부를 따로 관리해야 해.
"""

```


### 응용: 출발지를 찾기 위해 목적지로부터 거리 역계산 

```python 
from collections import deque

# [0]
N, M = map(int, input().split())

# 격자 정보: 0:빈공간, 1:베이스캠프, 2:이동불가
arr = [list(map(int, input().split())) for _ in range(N)]

# 편의점 위치
goals = [tuple(map(lambda x: int(x)-1, input().split())) for _ in range(M)]

# 사람 위치
humans = []

# 방향 (상, 좌, 우, 하)
delta = [(-1, 0), (0, -1), (0, 1), (1, 0)]

def oob(i, j):
    return not (0 <= i < N and 0 <= j < N)

def bfs(start):
    q = deque()
    v = [[False]*N for _ in range(N)]
    dist = [[N*N]*N for _ in range(N)]

    si, sj = start
    q.append((si, sj))
    v[si][sj] = True
    dist[si][sj] = 0

    while q:
        ci, cj = q.popleft()
        for di, dj in delta:
            ni, nj = ci + di, cj + dj
            if not oob(ni, nj) and not v[ni][nj] and arr[ni][nj] != 2:
                v[ni][nj] = True
                dist[ni][nj] = dist[ci][cj] + 1
                q.append((ni, nj))
    return dist

def move_human(goal, human):
    dist = bfs(goal)

    min_dist = N*N
    min_pos = human  # 기본은 제자리

    for di, dj in delta:
        ni, nj = human[0] + di, human[1] + dj
        if not oob(ni, nj) and arr[ni][nj] != 2 and dist[ni][nj] < min_dist:
            min_dist = dist[ni][nj]
            min_pos = (ni, nj)

    return min_pos

def move_all_humans():
    for idx in range(len(humans)):
        if humans[idx] != goals[idx]:
            humans[idx] = move_human(goals[idx], humans[idx])

def start_new_human(turn):
    goal = goals[turn]
    dist = bfs(goal)

    min_dist = N*N
    min_pos = (-1, -1)

    for i in range(N):
        for j in range(N):
            if arr[i][j] == 1 and dist[i][j] < min_dist:
                min_dist = dist[i][j]
                min_pos = (i, j)

    humans.append(min_pos)
    arr[min_pos[0]][min_pos[1]] = 2  # 베이스캠프는 이후 이동 불가

def check_arrived():
    for idx in range(len(humans)):
        if humans[idx] == goals[idx]:
            i, j = humans[idx]
            arr[i][j] = 2

def is_end():
    if len(humans) < M:
        return False
    for i in range(M):
        if humans[i] != goals[i]:
            return False
    return True

# MAIN LOOP
t = 1
while True:
    move_all_humans()
    check_arrived()
    if t <= M:
        start_new_human(t-1)

    if is_end():
        break

    t += 1

print(t)

``` 