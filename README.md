# 수업 퀴즈 참여 (class-quiz-live)

학생이 수업 코드로 들어와 함께 푸는 정리 퀴즈입니다.

- 학생: https://yunymama.github.io/class-quiz-live/
- 선생님: https://yunymama.github.io/class-quiz-live/#teacher
- 연습 모드(Firebase 연결 없음): https://yunymama.github.io/class-quiz-live/?demo#teacher

`database.rules.json`은 Firebase Realtime Database에 게시한 보안 규칙입니다. 규칙을 바꾸면 Firebase 콘솔에서도 다시 게시해야 합니다.

## 데이터 메모

- `games/<코드>/players/<학생>/at`: 아바타 번호입니다. 캐릭터·색깔·눈·입·모자·소품 번호를 16진수 한 자리씩 묶은 숫자이고, 마지막 자리는 예전 배경 자리라 쓰지 않습니다. 1억대를 크게 넘는 값은 예전에 저장하던 참여 시각이라, 학생마다 정해진 기본 아바타로 보여 줍니다.
