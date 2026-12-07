# 의도: slog p-14181 1~17강 구현 (praticeSecurity1)

확정일: 2026-12-07

## 목표 (Why)
- slog p-14181(스프링부트, 인증, 인가) 1부 API KEY의 1~17강을 구현하면서, 커밋 하나하나를 스스로 이해한다.
- 커밋마다 무엇을 했는지와 스크린샷을 README.md에 남겨 학습 기록을 만든다.

## 진행 방식
- 폴더: `C:\Users\sgosp\orca\projects\praticeSecurity1`
- 원격: https://github.com/smj0617/praticeSecurity1
- 기반 코드: 1·2강 결과(강사 `jhs512/p-14172-2`의 `068` 태그 + Spring Boot 4.2.0, JDK 25, description "p-14181-2", 1강 Gradle Wrapper 유지)를 시작점 커밋 하나로 올린다. README 설명·캡처 없음.
- 커밋: 4강부터 기능이 붙는 작업을 "커밋 하나 = 개념 하나"로 나눈다. 나눠도 의미 없는 작업은 커밋 하나. 메시지 형식은 `001: … (N강)`처럼 001부터 순서대로 번호를 매긴다(시작점 커밋이 001). 코드 없는 강의(3, 8, 12, 13, 16, 17강)는 커밋하지 않는다(README에 짧은 메모만).
- 작성: Claude가 코드 작성 → 커밋마다 기존 형식(바뀐 것 표, 줄 번호+코드 설명, 확인 질문+답)으로 설명 → 바뀐 파일을 VS Code로 열기 → 사용자가 이해했다고 하면 다음 커밋.
- README: 커밋별 섹션(무엇을 했는지 + 스크린샷). API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 diff 이미지. 이미지는 `docs/images/`.
- 강의 원문: https://www.slog.gg/p/14181 (JS로 렌더링되므로 raw HTML의 `self.__next_f` 데이터에서 추출)

## 하지 않을 것 (Out of scope)
- 18강 이후 내용
- 068 가져오기 과정에 대한 README 설명
- Postman 캡처
- 사용자가 직접 코드를 쓰는 튜터 방식
