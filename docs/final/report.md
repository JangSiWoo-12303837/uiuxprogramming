# 기말고사 · 사이트 완성 보고서

## 1. 제출 주소

- 서비스 이름 · 면접 준비 서비스
- 최종 배포 주소 https://jangsiwoo-12303837.github.io/uiuxprogramming/
- GitHub 저장소 주소 https://github.com/JangSiWoo-12303837/uiuxprogramming
- 14주차 개선 기록 https://github.com/JangSiWoo-12303837/uiuxprogramming/commit/1c4f3bd

## 2. 서비스 소개와 이용 방법

취업 준비생이 면접 예상 질문을 고르고 답변을 작성·저장한 뒤 직접 체크한 내용을 바탕으로 보완점을 확인하는 사이트다. 첫 화면 시작 버튼 → 질문 선택 → 답변과 선택적 직무 입력 → 내용 확인 → 최종 저장 → 자기 점검 결과 확인으로 진행한다. 결과를 보고 답변을 보완하거나 목록으로 돌아가거나 새 답변을 연습할 수 있다.

## 3. 14주차 이후 고친 내용

index.html, style.css, script.js를 수정했다. 기존 첫 화면에서는 연습 버튼을 찾으려면 아래로 이동해야 했다. 대상 사용자와 할 일을 첫 화면에 표시하고 질문 선택으로 바로 가는 시작 버튼을 추가했다. 상세 결과에 목록 복귀 버튼을 추가해 상세를 닫고 목록 제목으로 초점을 이동하도록 했다. 기존의 입력 검증과 새로고침 복구, 새 질문 시작, 저장 실패 후 재시도 흐름도 함께 검증했다.

- 변경 비교 https://github.com/JangSiWoo-12303837/uiuxprogramming/compare/1c4f3bd...master
- 수정 전 사이트 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/1c4f3bd/index.html
- 수정 전 복구 화면 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/master/docs/week14/draft-recovery-before.png
- 최종 첫 화면 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/master/docs/final/home-390.png
- 최종 결과 화면 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/master/docs/final/result-390.png

## 4. 마지막으로 확인한 내용

2026-12-13 Windows의 Chromium 151에서 1440×900, 390×844, 320×740 화면을 조작했다. 답변 작성·최종 저장·자기 점검·목록 복귀·다시 열기·새 연습이 통과했다. 빈 답변과 직무 누락은 오류 후 수정할 수 있었고 새로고침으로 입력이 복구됐다. 초안 폐기 후 입력이 비워지고 완료 기록은 유지됐다. 저장소 쓰기를 차단한 경우 입력을 유지하며 실패를 안내했고 차단 해제 후 재시도에 성공했다. 세 너비 모두 가로 넘침과 JavaScript 실행 오류가 없었다. 최종 배포 주소에서도 세 너비의 정상·예외 경로를 모두 다시 통과했다. Tab·Enter만으로 시작·오류 수정·최종 저장을 완료했고 초점 표시를 확인했다. 상세 테스트는 README 기말 테스트 기록에 있다.

참여자 재테스트는 이번 기말 확인에서 진행하지 않았다. 과거 참여자 관찰은 13주차 기록에 보존했다. 실물 모바일 기기, 화면 낭독기 음성 출력, 다른 컴퓨터에서의 직접 조작은 미확인이다. 완료 기록은 현재 브라우저에 저장되며 기기 간 동기화는 제공하지 않는다. 초안은 같은 탭에서 복구할 수 있다. 이미지 원저작자·취득 경로는 기존 저장소에 기록되어 있지 않아 출처 확인이 남아 있다.

## 5. 함께 낼 자료

- 최종 점검표 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/master/docs/final/checklist.md
- 대표 화면 https://github.com/JangSiWoo-12303837/uiuxprogramming/tree/master/docs/final
- 13주차 참여자 기록 https://github.com/JangSiWoo-12303837/uiuxprogramming/blob/master/docs/week13-user-test.md
- 사용 자료 · 기존 assets/images/service.png를 사용했다. 원출처는 미확인이다. 글꼴은 Google Fonts의 Noto Sans KR을 사용했다. https://fonts.google.com/noto/specimen/Noto+Sans+KR
