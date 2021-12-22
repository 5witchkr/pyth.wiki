## 리스트와 집합의 속도차이


>1~10000000 까지 비교하는 내용에서 list보다 set이 800배정도 빠르다.

```
import time

large_list = list(range(10000000))
large_set = set(large_list)

st = time.time()
for num in range(100000):
    if num not in large_list:
        print("What?!")
print("Running time for list: %f sec" % (time.time() - st))

st = time.time()
for num in range(100000):
    if num not in large_set:
        print("What?!")
print("Running time for set: %f sec" % (time.time() - st))
```