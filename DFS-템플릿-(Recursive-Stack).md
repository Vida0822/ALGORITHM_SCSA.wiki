```python
# 1. 재귀 이용한 풀이
def dfs_recursive(c) :
    v[c] = 1  # 첫 방문시 해야할 일
    ans.append(c)

    # 4방향/8방향/연결된... 반복처리
    for n in adj[c] :
        # 범위 내, 미방문, 조건에 맞으면(*)
        if v[n] == 0 :
            dfs_recursive(n)

# 2. 스택 이용한 풀이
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