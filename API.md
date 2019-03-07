API.  
일단 가천대학교의 수강신청 시스템은 요렇게 생겨먹었습니다. (언제 만들었는지도 모르겠음, 경원대 때꺼 재탕한건가)  
  
![1](https://user-images.githubusercontent.com/27724108/53931728-be855200-40d9-11e9-80ab-b189d25c291e.jpg)  
  
우리가 관심 있는 부분은 수강신청을 해주는 로직이니까, 수강신청쪽 로직을 찾아보죠.    
![image](https://user-images.githubusercontent.com/27724108/53931776-fab8b280-40d9-11e9-828a-2a6ce8bb10b0.png)

함수 `save_it2` 를 호출하네요. 그러면 `save_it2` 를 찾아봅시다.  
![image](https://user-images.githubusercontent.com/27724108/53931820-2fc50500-40da-11e9-8ab1-424c13405b85.png)
![image](https://user-images.githubusercontent.com/27724108/53931843-51be8780-40da-11e9-9611-397640fde86a.png)
  
찾았- 습니다.-  
신청 구조를 더 자세히 보도록 하죠.  
  
![image](https://user-images.githubusercontent.com/27724108/53931946-a82bc600-40da-11e9-9e69-7e8d2e8539aa.png)
보내는 정보는 다음과 같았습니다.
  
```
POST Request

url: http://203.249.127.98:9090/servlets/stud/sugang?attribute=sugang_save
application/x-form-urlencoded

fake = new Date()
subject_cd = 학수번호
save_gbn = "N"
je_gbn = "N"
```
  
그래서 API GET!!