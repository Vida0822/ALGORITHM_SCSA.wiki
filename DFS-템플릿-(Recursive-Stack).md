### 인접 리스트 (Stack, Recursive) 

```python

# 1. 스택 이용한 풀이
def dfs_stack(s) :
    # 1. 필요한 자료형들 최기화, 생성
    v = [0] * (V + 1)  # 요소를 여러개 복제한 1차원 리스트
    stk = []
    ans = []

    # 2. 첫방문 준비
    v[s] = True
    ans.append(s)
    c = s

    # 3. 방문
    while True:
        # 연결된, 미방문 노드가 잇으면 기준점 이동
        for n in adj[c] :
            if v[n] == 0 :
                stk.append(c)  # 되돌아오기위해 현재 기준점 push

                v[n] = 1 # 방문 표시
                ans.append(n)
                c = n

                break # 새로운 기준점 탐색위해 이전 노드의 인접 리스트 탐색 중지
        else :  # break 안함 = 더이상 갈데없음 = 막다른길
            if stk :
                c = stk.pop()
            else :
                break  # while문 종료
    return ans

# 2. 재귀 이용한 풀이
def dfs_recursive(c) :
    v[c] = 1  # 첫 방문시 해야할 일
    ans.append(c)

    # 4방향/8방향/연결된... 반복처리
    for n in adj[c] :
        # 범위 내, 미방문, 조건에 맞으면(*)
        if v[n] == 0 :
            dfs_recursive(n)

T = int(input())
for t in range(1, T+1):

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

    v = [0] * (V+1)  # 리스트 --> 전역
    ans = []  # 리스트 전역 (일반 변수일 때는 global 써줘야함)
    dfs_recursive(1)


    print(f'#{t}',*ans)
```
<br> 

### 인접 행렬
```python
import sys
sys.setrecursionlimit(10000)

def dfs(r, c):
    # 첫방문때 해야할 일 : 방문 표시 & 정답 로직 
    v[r][c] = 1
    width[-1] += 1

    # 4방향 반복 처리 : 기준 노드 이동 
    for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)) : 
        nr, nc = r+dr, c+dc
        
        # 조건 : 범위, 미방문, 특정 조건(in 문제)
        if 0 <= nr < M and 0 <= nc < N and metrix[nr][nc] == 0 and v[nr][nc] == 0:
                dfs(nr, nc)

# 범위 체크 꿀팁
# def oob(i, j): 
#    return not (0 <= i < N and 0 <= j < M)

# 1. 그래프 만들기 : 1로 표시(0인 부분을 탐색)
M, N, K = map(int, input().split()) # 행, 열 , 직사각형 개수

metrix = [[0]*N for _ in range(M)]
for _ in range(K) :
    c1, r1, c2, r2 = map(int, input().split())
    for r in range(r1, r2) :
        for c in range(c1, c2) :
            metrix[r][c] = 1

# 2. 전체 좌표 탐색 (빈칸찾기)
v = [[0]*N for _ in range(M)]
res = 0
width = []
for r in range(M) : # 이런 인덱싱 부분 손 코딩 꼭 참고해서 실수 ↓
    for c in range(N) :
        if metrix[r][c] == 0 and v[r][c] == 0 :
            res += 1
            width.append(0)
            dfs(r, c)

print(res)
print(*sorted(width))
```

<br> 

### 재귀 주의 사항
Recursive Error : 정해진 재귀 횟수를 초과해서 발생하는 런타임 에러 
- 백준 등 문제 풀이 시 아래 코드로 횟수 늘리기 (이 때 너무 늘리면 메모리 에러 발생하므로 제출하며 적당한 수 찾기) 
```python 
import sys
sys.setrecursionlimit(10000)
```
- 실제 시험에서는 재귀 사용 지양 (+ 필요 시 재귀 횟수 대략 계산 및 로직 점검)

<br> 

### 백트래킹 (**)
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



