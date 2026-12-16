# 라이브 퀴즈쇼

행사용 라이브 퀴즈. 진행자가 큰 화면에 문제를 띄우면 참가자는 QR로 들어와 휴대폰으로 답합니다.

- 진행자 화면: https://jgone-kr.github.io/dmu-quiz/host.html
- 참가자 화면: https://jgone-kr.github.io/dmu-quiz/ (진행 화면의 QR로 입장)
- 예비 사이트: https://dmu-quiz.netlify.app (행사 전 최종본만 한 번 올림)

게임 데이터(입장, 답, 점수, 추첨)는 Supabase에 저장됩니다. 문제와 설정은 진행자 컴퓨터 브라우저에 저장됩니다.

## 사용한 외부 자료

- 대기·정답 공개 음악 `bgm/awards.mp3`: "The Awards" – Polytunes, Pixabay 콘텐츠 라이선스 (https://pixabay.com/music/main-title-the-awards-637647/)
- 마스코트 이미지 `img/`: 동양미래대학교 마스코트 (학교 소유)
- 글꼴: Pretendard (SIL Open Font License 1.1)
- QR 코드: qrcodejs (MIT License)
- 순위·추첨 발표 긴장감 음악 `bgm/tension.mp3`: 이 프로젝트에서 직접 합성해 만든 곡
