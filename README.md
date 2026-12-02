# Spring Board — 회원 기반 게시판

Spring Boot로 만든 회원가입/로그인 기능이 있는 게시판 학습 프로젝트입니다.
(개발 기간: 2025.12.19 ~ 12.26)

## 주요 기능
- 회원: 가입 / 로그인 / 로그아웃 / 마이페이지 / 정보 수정 / 탈퇴
- 게시판: 글 작성·조회·수정·삭제, 내 게시글 보기
- 댓글: 작성·수정·삭제
- 로그인하지 않은 사용자의 접근 제한 (Interceptor)
- REST API: `/api/boards` (조회·등록·수정)

## 기술 스택
- Java 17, Spring Boot 3.5, Spring Data JPA
- Mustache (View)
- MySQL
- Gradle, JUnit5

## 구조
```
controller → service → repository → entity
dto / interceptor / exception / config
```

## ERD (간단)
- Member (id, pwd, name, age, addr, mobile)
- Board (id, memberid, title, content, createdAt)
- Comment (id, content, name, board_id → Board)

## 실행 방법
1. MySQL에서 DB 생성: `CREATE DATABASE sqlDB;`
2. 환경변수 설정: `DB_PASSWORD` (선택: `DB_USERNAME`, 기본값 root)
   - 참고: `exam/src/main/resources/application.properties.example`
3. `cd exam && ./gradlew bootRun`
4. http://localhost:8080/home 접속

## 구현하면서 배운 점
- 로그인 체크를 Interceptor로 분리해 컨트롤러마다 중복 검사하던 코드를 없앰
- 게시판/회원/댓글을 Controller-Service-Repository로 분리한 경험
- (직접 겪은 문제와 해결 과정을 1~2줄씩 적어주세요)

## 알려진 한계 / 개선 예정
- 비밀번호 평문 저장 → BCrypt 암호화 예정
- 세션 기반 인증만 사용 (Spring Security 미적용)
- 삭제가 GET 요청 (`/board/delete`) → DELETE/POST로 변경 예정
- 페이징 없음
