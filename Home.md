# Welcome to the Spring MVC Report wiki! <br> By 1392080 최용석


## Controller
<pre>
컨트롤러 부분은 LoginController, CourseController, HomeController가 있습니다.

LoginController는 로그인만을 담당하는 기능을 합니다.

CourseController는 6개의 Request를 처리하는 부분으로 나뉘어 있습니다.

1. showCourseBySemester       : 현재까지의 학기별 이수 총 학점을 담당합니다.
2. showCourseBySemesterDetail : 링크를 타고 넘어가는 상세정보를 담당합니다.
3. showCourseByDivision       : 현재까지의 이수 구분별 학점을 담당합니다.
4. createCourse               : 코스를 등록하는 부분을 담당합니다.
5. doCreateCourse             : 2018년 예상 코스등록 버튼을 누르면 서비스를 통해 dao를 통해 DB에 저장하는 부분을 담당합니다.
6. showCourseByNextSemester   : 2018년 등록 학점을 담당합니다.
</pre>

***

## Model
<pre>
Course, CourseByDivision, CourseBySemester 총 3개의 모델로 구성되어있습니다.

Course는 createCourse와 같이 2018년의 예상 코스를 담당하는 모델입니다.
CourseByDivision는 이수 구분별 학점을 관리하는 모델입니다.
CourseBySemester는 학기별 이수학점을 관리하는 모델입니다.

</pre>

***

## View
<pre>
createCourse.jsp : 2018년 예상 코스 등록부분을 보여주는 View
createdCourse.jsp : 2018년 예상 코스 등록 후 부분을 보여주는 View
createdCourseByDivision.jsp : 이수 구분별 학점을 보여주는 View
createdCourseByNextSemester.jsp : 만들어진 2018년 코스부분을 보여주는 View
createdCourseBySemester.jsp : 학기별 이수학점을 보여주는 View
createdCourseBySemesterDetail.jsp : 링크부분(상세정보) 코스를 보여주는 View
home.jsp : Main화면 보여주는 View
login.jsp : Login을 담당하는 View
</pre>

***

## Dao
<pre>
CourseDao를 통하여 DB에 접근 할 수 있습니다.
getCourseBySemester() 메소드를 통하여 학기별 이수 학점을 List<CourseBySemester>형태로 가져 올 수 있습니다.
getCourseBySemesterDetail(int year, int semester) 메소드를 통하여 학기별 이수 학점 링크를 타고 상세정보(교과목 리스트)를 List<Course>형태로 가져 올 수 있습니다.
getCourseByDivision() 메소드를 이용하여 이수 구분별 학점을 List<CourseByDivision> 형태로 가져 올 수 있습니다.
getCourseByNextSemester() 메소드를 이용하여 2018년도 1학기 예상 코스를 List<Course> 형태로 가져 올 수 있습니다.
insert(Course course) 메소드를 이용하여 등록한 코스를 DB에 넣을 수 있습니다. 리턴값 boolean 형태를 이용해 실패 여부를 알 수 있습니다.
</pre>

***

## Service
<pre>
CourseService는 CourseDao의 직접적인 접근을 대신해 서비스 해주는 역할을 합니다.
</pre>

***

## Filter
<pre>
CourseFilter는 로그인하지 않은 부분을 로그인을 통해 접근 할 수 있도록 도와주는 필터 역할을 합니다.

'<security:intercept-url pattern="/viewCourse/**" access="isAuthenticated()" />'

부분을 이용하여 로그인해야만 접근 가능하도록 작성하였습니다.
</pre>