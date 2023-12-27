
### 시간 기록
---
- URL
  
  `record`

- Method
  
  `POST`
  
- Request
  ```
  {
	  "date": "2023-12-01",
	  "hour": "22"
	  "sequence": "3"   #0 ~ 5 까지 존재
	  "category": "수행한 동작 카테고리",
	  "action": "수행한 동작 상세 내용"
  }
  ```

> 10분마다 무엇을 했는지 기록한다.



### 카테고리 생성
---

- URL 
  
  `record/category`
  
- Method
  
  `POST`
  
- Request
  ```
  {
     category: 카테고리 이름
  }
  ```


### 현재 생성된 카테고리 목록 검색
---

- URL
  
  `record/category/list`
  
  
- Method
  
  `GET`
  
- Response
    ```
  {
     category_list_num: 10
     category_list: [
       {
	       id: 1
	       name: 카테고리1
       },
       {
	       id: 2
	       name: 카테고리2
       },
	  {
	       id: 3
	       name: 카테고리3
       }, 
       ...
	  {
	       id: 10
	       name: 카테고리10
       }
     ]
  }
  ```


### 카테고리 수정
---

- URL
  
 `record/category`
 
- Method
  
  `PATCH`
  
- Request
    ```
  {
	  id: 1,
	  name: 새로운 이름
  }
  ```

### 카테고리 삭제
---

- URL
  
 `record/category`
 
- Method
  
  `DELETE`
  
- Request body
    ```
  {
	  id: 1
  }
  ```




### 특정 카테고리의 기록 검색
---

- URL
  
  `record/category ? start_date=시작 & end_date=종료 & category=카테고리`

- Method
  
  `GET`
  
- Response body
    ```
  {
     category_name: 카테고리 이름
     [
       {
         date : "2023-12-01"
         time : "4시간 10분"
       },
	   {
         date : "2023-12-02"
         time : "3시간 20분"
       },
	   {
         date : "2023-12-03"
         time : "1시간 00분"
       }
     ]
  }
  ```

> 해당 기간 동안 특정 카테고리에 얼마나 많은 시간을 소모했는지 파악할 수 있다.
> 예를 들면, 일주일 동안 수면 시간 기록을 확인할 수 있다.



### 하루 기록 검색
---

- URL
 ` record/day?date=날짜

- Method
  `GET`
- Response body
    ```
  {
     date: 날짜
     [
       {
         hour : "00",
         min : "0-10",
         category : 수면
         action : 수면
       },
	  {
         hour : "00",
         min : "10-20",
         category : 수면
         action : 수면
       },
	  {
         hour : "00",
         min : "20-30",
         category : 수면
         action : 수면
       },
       ...
       
	  {
         hour : "23",
         min : "50-60",
         category : 수면
         action : 수면
       },
     ]
  }
  ```

> 특정 날짜를 어떻게 보냈는지 확인할 수 있다.



### 회원 가입
---

- URL
  
  `user`

- Method
  
  `POST`
  
- Request
    ```
  {
     email:
     name: 
     password:
  }
  ```

> 특정 날짜를 어떻게 보냈는지 확인할 수 있다.


### 로그인
---

- URL
  
  `user/login`

- Method
  
  `POST`
  
- Request
    ```
  {
     email:
     password:
  }
  ```

> 특정 날짜를 어떻게 보냈는지 확인할 수 있다.
