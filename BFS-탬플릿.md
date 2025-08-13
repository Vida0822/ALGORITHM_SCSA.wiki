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

### 다익스트라 (Dijkstra) 

간선의 가중치가 다른 그래프에서의 최단 거리 

> 우선순위큐'를 활용해 '비용을 반영한 가장 가까운' 노드를 조회

```python
from heapq import heappush, heappop

def dijkstra(s, e):
    # [1] 필요한 자료형
    D = [INF]*(N+1)
    hq = []

    # [2] 첫 방문
    D[s] = 0
    heappush(hq, (0, s))

    # [3] 순회
    while hq:
        # [1] 최소 비용노드 선택
        dist, cur = heappop(hq)

        # 가지치기
        if dist > D[cur] :  # 이미 cur 노드까지의 거리로 더 좋은 결과가 저장되 있다면 (더 좋은 경로를 이미 검사했다면)
            continue    # cur 기준으로 D[] 갱신되지 않음 (이미 더 낮은 값으로 갱신ㄴ완료)

        # [2] 인접 노드 갱신
        for nxt, dist in adj[cur]:
            if D[nxt] > D[cur]+dist:   # dist: cur->nxt 비용
                D[nxt] = D[cur]+dist
                heappush(hq, (D[nxt], nxt)) # nxt가 변하면 또 다시 갱신될 최소값 있을 수 있음 (중복해서 넣어줘야함)

    return D[E]



INF = int(1e9)
N = int(input())
E = int(input())

adj = [[] for _ in range(N+1)]
for _ in range(E):
    s, e, w = map(int, input().split())
    adj[s].append((e,w))
S, E = map(int, input().split())

```








