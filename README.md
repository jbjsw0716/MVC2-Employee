# 사원 관리 게시판

사원 정보를 등록·조회·수정·삭제하는 MVC2 방식의 웹 게시판입니다. Servlet에서 요청을 받아 처리하고, JSP로 화면을 렌더링하며, DAO를 통해 Oracle 데이터베이스에 접근하는 흐름을 실습했습니다.

| 구분 | 내용 |
| --- | --- |
| 교육기관 | 한국정보교육원 |
| 유형 | 개인 실습 |
| 기간 | 2024.03.11 ~ 2024.03.20 |
| 기술 | Java 11, JSP, Servlet, JSTL·EL, JDBC, Oracle, HTML·CSS, JavaScript |

## 구현 내용

- 사원 목록과 상세 정보를 조회합니다.
- 입력 화면에서 사원을 등록하고, 등록된 사원 정보를 수정하거나 삭제합니다.
- `EmployeeServlet`이 요청의 `command` 값을 읽고, `ActionFactory`가 기능별 Action을 선택합니다. Action은 DAO에서 조회한 데이터를 JSP에 전달하거나 변경 요청을 처리합니다.

## 코드 살펴보기

- 요청 진입점과 Action 선택 — [EmployeeServlet.java](src/main/java/com/keduit/controller/EmployeeServlet.java) · [ActionFactory.java](src/main/java/com/keduit/controller/ActionFactory.java)
- Oracle 데이터 접근과 화면 — [EmployeeDAO.java](src/main/java/com/keduit/dao/EmployeeDAO.java) · [사원 관리 JSP](src/main/webapp/employee)

로컬 실행에는 Java 11, Servlet 4.0 호환 서버, Oracle의 `employees` 테이블과 `jdbc/myoracle` JNDI 데이터 소스가 필요합니다. 목록으로 이동하려면 배포한 웹 애플리케이션의 컨텍스트 경로 뒤에 `/EmployeeServlet?command=employee_list`를 엽니다.
