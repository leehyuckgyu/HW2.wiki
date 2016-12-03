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

# Service

### CoursesService

* DAO 객체를 참조하며 DAO가 DB로부터 얻어온 데이터를 넘겨준다.

# DAO

### CourseDAO, CourseMapper

* JDBC Template 을 사용하여 sql문을 작성하여 넘겨 DB에 접근하며 DB Server로 부터 얻어온 데이터를 객체에 저장하는 일을 담당한다.