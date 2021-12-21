### 버블정렬
*
> 처음배우는py 6-3<
버블정렬을 만들어봄

```
def bubblesort(a):
    sort = False
    while not sort:
        sort = True
        for i in range(1,len(a)):
            if a[i-1] > a[i]:
                a[i-1],a[i] = a[i],a[i-1]
                sort = False
```
