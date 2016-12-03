![](https://github.com/leehyuckgyu/HW2/blob/master/image/1.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/2.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/3.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/4.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/5.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/6.PNG)
![](https://github.com/leehyuckgyu/HW2/blob/master/image/7.PNG)

# Model

### Course

* 기본적인 수강 정보를 담고 있는 클래스

# View

### Home

* 기본 메뉴 : 학기별 이수 총 학점 / 이수 구분별 학점 / 수강 신청 / 수강 신청 조회

### SumCreditBySemester, SumCreditByCategory

* 각 Page에 해당하는 Method를 수행하고 결과 모델을 받아(items) JSTL로 화면에 출력한다.

* BySemetser는 각 1~8학기에 취득한 학점 정보를 담고 있고 ByCategory는 교과 구분에 따라 취득한 학점 정보를 담는다.

### NewCource

* 수강신청 Page로 사용자가 입력한 Form Data를 Post Method로 전달한다.

* Model에서 정한 제약사항으로 위반했을 시 Error Message를 출력하는 라이브러리를 추가했지만 오류가 많이나 변수에 따로 Validation을 설정하지 못했습니다.

### NewCourceInfo

* 사용자가 입력한 Data를 DB Server에 저장하며 내부적으로 쿼리문을 처리하여 저장된 Data를 불러와 화면에 출력한다. (역시 itmes="Model")


# Controller

### CourseController, HomeController

* Root Context는 Homework2으로 home.jsp를 호출한다.

* CourseController에 있는 각 Method들은 @RequestMapping에 따라 해당하는 URL에 요청이 들어오면 Method를 수행하고 JSP로 이동한다.

* 대부분의 Method 들은 DAO, Service로 부터 얻은 데이터를 Model에 name, 객체(data)형식으로 저장하여 JSP가 사용할 수 있다.

### DoRegister, DoLogin

* Post method 방식을 사용하여 Request에 따른 Business Logic, CustomerService를 수행한다.

* Tomcat은 Cutomer객체를 생성하고 결과 값을 Bean에 저장하여 View를 통해 반환한다.

### CustomerService

* DoLogin, DoRegister 에서 접근해야 하므로 하나의 객체를 생성하여 공유한다. (외부에서는 Static Instance로 접근해야 한다.)

* 일반적인 경우라면 사용자의 Login 정보를 DB에서 조회하여야 하지만 Map을 사용하여 Customer 정보를 저장하고 조회한다.

* Customer Login Method 는 DoLogin에서 받은 ID와 Password를 확인하여 Map에 존재하는지 확인한다.
