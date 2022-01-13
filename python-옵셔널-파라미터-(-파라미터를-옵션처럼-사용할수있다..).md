* 두번째 myself 함수에는 국적 파라미터를 넣지 않았지만 자동으로 한국으로 되어 출력이된다. 
> 주의사항 : 옵셔널 파라미터는 꼭 마지막에 존재해야하고 중간에 넣으면 오류가 발생한다.
```
def myself(name, age, nationality = "한국"):
    print("이름 : %s" %(name))
    print("나이 : {}살".format(age))
    print(f"국적 : {nationality}")

myself("홍길동", 100, "미국")            #옵셔널 파라미터를 제공하는 경우
print()
myself("아무개", 50)                       #옵셔널 파라미터를 제공하지 않는 경우
```