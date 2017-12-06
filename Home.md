# Welcome to the Spring MVC Report wiki!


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
createCourse.jsp : 2018년 예상 코스 등록부분

</pre>

***

## Dao
<pre>

</pre>

***

## Service
<pre>

</pre>

***

## Filter
<pre>

</pre>