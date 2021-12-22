sys.stdin
input으로 입력받을때 시간초과가 뜸 readline으로 입력받으면 빨라짐


```
import sys

N = int(sys.stdin.readline())
for _ in range(N):
    L = list(map(int, sys.stdin.readline().split()))
    m = max(L)
    print((sum(L)- m) **2 + m ** 2)
```