### 프로그램 전체 구조
![ossLAB13](https://user-images.githubusercontent.com/63580888/80564012-a849fc00-8a27-11ea-9531-5527f3c0a550.jpg)
다음과 같은 구조로 프로그램이 이루어진다.  
이때 각 각의 역할은  
임연규: manage.h,show.h,show.c등  
황수환:wiki,readme,manage.c  
를 맡기로 하였다.  

이후 제작 과정에서 헤더파일을 기반으로 하여 내용이 변화하였는데 특히 헤더파일은 다음과 같다.  
manage.h  
-addProduct: 새로운 상품을 저장소에추가시키는 함수이다.  
-updateProduct:기존에 있는 상품의 정보를 갱신하는함수이다.  
-deleteProduct:기존의 상품중 특정 상품을 삭제하는 함수이다.  
-menu: 메뉴를 출력하는 함수이다.  
-saveData:가지고있는 상품의 목록을 텍스트 파일로서 저장하는 함수이다.  
-loadData:저장소에 있는 상품목록 텍스트를 읽어와서 이를 다시 프로그램 저장소에 옮겨넣는 함수이다.  
-sellProduct: 현재있는 재고의 물건중 일부 재고를 줄이고 대신 돈을 받아오는 함수이다.  
-upateQuantity: 현제 있는 물품중 재고만을 수정하는 함수이다.  

show.h  
-readProduct:한줄씩 상품의 정보를 출력하는함수이다.  
-listProduct:전체 상품의 정보를 출력하는 함수이다.  
-searchMenu:검색을 하기전 검색 메뉴를 출력하는 함수이다.  
-searchName:이름을 검색하는 함수이다.  
-searchPrice:상품의 가격을 입력받아 그 가격보다 저렴한 상품들을 출력하는 함수이다.  
-searchQuantity:상품의 재고를 입력받아 이를 기준으로 검색하는 함수이다.  
-searchCategory:상품의 분류를 입력받아 이를 검색하는 함수이다.  
-lineMenu:상품을 정렬하는 함수들의 메뉴이다  
-lineName:상품을 이름을 알파벳순으로 정렬하는 함수이다  
-lineQuantity:상품의 재고순으로 정렬하는 함수이다.  
-lineCategory:상품의 분류별로 정렬하는 함수이다.  
-swapList: 상품의 정렬에서 상품의 순서를 바꾸는 과정에서 사용되는 함수이다.  