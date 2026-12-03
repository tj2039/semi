# Semi — JSP / Servlet 실습 프로젝트

백엔드 과정에서 **프레임워크 없이 JSP와 Servlet으로 MVC 구조를 직접 구현하며** 만든 실습 프로젝트 모음입니다.

| 폴더 | 내용 |
| --- | --- |
| `herbmall` | 회원, 게시판, 답변형 게시판, 자료실(pds), 우편번호 검색이 있는 쇼핑몰 |
| `myMVC` | `DispatcherServlet`과 컨트롤러 매핑을 직접 만든 MVC 예제 (게시판 · 상품 · 추천 코너) |
| `mybook` | Oracle DB를 사용하는 도서 쇼핑몰 |

## 공통 사항

- Java · JSP · Servlet, Oracle(XE), `WEB-INF/lib`에 라이브러리 jar 포함
- 서블릿 매핑은 각 프로젝트의 `src/main/webapp/WEB-INF/web.xml`에서 확인할 수 있습니다.
- DB 연결은 각 프로젝트의 `db` 패키지(`ConnectionPoolMgr` 등)에서 `DriverManager`로 직접 처리합니다.

## 실행 전에

- 각 프로젝트는 Eclipse Dynamic Web Project 기준이며, 별도의 빌드 도구 설정은 없습니다.
- DB 접속 정보는 학습 당시의 로컬 환경 값이 들어 있으므로, 실행할 때는 본인 환경 값으로 바꿔 주세요.
- `herbmall`의 `dbsql` 폴더에 테이블 생성 스크립트가 있습니다.
