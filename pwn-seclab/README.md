# pwn.seclab — CS 6265 익스플로잇 트레이너

Georgia Tech **CS 6265 (Information Security Lab: Reverse Engineering and Binary Exploitation)** 학습용 인터랙티브 트레이너. 리턴 주소를 덮어 프로그램 흐름을 가로채는 과정을 브라우저에서 직접 조립하고 실행(시뮬레이션)해 볼 수 있다.

> 모든 익스플로잇은 의도적으로 취약하게 만든 **가상 프로그램** 대상의 교육용 시뮬레이션이다. 실제 시스템은 공격하지 않는다.

## 레벨

| # | 주제 | 배우는 것 |
|---|------|-----------|
| 1 | ret2win (스택 오버플로우) | 패딩 오프셋, 리턴 주소 덮기, movaps 스택 16바이트 정렬 |
| 2 | 스택 카나리 우회 | 카나리 유출 → 값 보존하며 덮기 |
| 3 | PIE/ASLR 베이스 유출 | 유출 주소로 base 계산, `win = base + offset` |
| 4 | ROP 체인 | `pop rdi → "/bin/sh" → ret → system` 가젯 체이닝 |

각 레벨은 취약 소스·checksec·스택 레이아웃을 실시간으로 보여주고, 페이로드 블록을 조립하면 성공/크래시를 시뮬레이션하며 실패 원인을 짚어 준다.

## 실행

정적 HTML 한 파일이다. `index.html`을 브라우저에서 열면 된다.

## 참고

- 공식 튜토리얼: https://tc.gts3.org/cs6265/tut/index.html
- 실제 랩은 Georgia Tech 수강생용 VM에서 진행된다.
