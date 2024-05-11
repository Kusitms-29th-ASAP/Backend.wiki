## 전제
서울 초등학교 수는 610개,  
반 수는 16,611개,  
하루 당 전체 시간표의 수는 87,526개 이다  
이처럼 매년, 매주 변화하는 데이터를 어떤 방식으로 불러오고 저장하면  
더 빠르고 정확하게 가져올 수 있는 지 최적화 한 과정을 적어보고자 한다.

## schedular 사용  
서울시 교육청과 나이스에서 제공하는 open api를 사용하였다.
  
-학교 정보  
https://data.seoul.go.kr/dataList/OA-20555/S/1/datasetView.do  
-학급 정보  
https://open.neis.go.kr/portal/data/service/selectServicePage.do?page=1&rows=10&sortColumn=&sortDirection=&infId=OPEN15320190408174919197546&infSeq=1  
-시간표  
https://open.neis.go.kr/portal/data/service/selectServicePage.do?page=1&rows=10&sortColumn=&sortDirection=&infId=OPEN15020190408160341416743&infSeq=1  
-급식 정보  
https://open.neis.go.kr/portal/data/service/selectServicePage.do?page=1&rows=10&sortColumn=&sortDirection=&infId=OPEN17320190722180924242823&infSeq=2  
  
초등학교 정보와 반의 정보는 1년의 한번씩 변동의 주기를 가지고 있으므로 1년에 한번,  
시간표의 경우 임시 시간표, 공휴일, 학교 재량휴업일 등을 고려하기위해 1주일에 한번,  
급식의 경우 1달에 한번 openapi에서 정보를 불러오고 DB에 저장하였다.

### 기존 코드  

### schedular를 적용한 코드  


## batch 사용
### 기존 코드  

### batch를 적용한 코드  


## cache 사용
### 기존 코드  

### cache를 적용한 코드  


## DB findBy~In, saveAll  

### 기존 코드  

### batch 단위로 한번에 조회하고 한번에 저장하기  


## webClient 동기식 -> 비동기식  

### 기존 코드  

### async 코드  


