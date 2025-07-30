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

    while q :
        c = q.pop(0) # 디버깅 포인트 : pop() 으로 씀 --> 헷갈리면 popleft()

        # 4/ 8 방향, 연결... 반복처리(범위내), 미방문, 조건
        for n in adj[c] :
            if v[n] == 0 :
                q.append(n)
                v[n] = 1 # v[c]+1 : 뻗어간 거리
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