# codingTest

한국폴리텍대학 서울강서캠퍼스 빅데이터소프트웨어공학과에서 공부하며 푼 코딩 문제 모음입니다.

## 프로젝트 소개

프로그래머스 문제와 학과 포털(K-BigData) 기초 350제 풀이를 언어별·문제별로 정리한 저장소입니다.
문제마다 폴더를 따로 두고, 그 안에 문제 설명(README)과 풀이 코드를 함께 넣었습니다.

## 개발 목적

- 매일 한 문제 이상 꾸준히 풀고 그 기록을 남기기
- Java를 중심으로 C·Python·리눅스 명령어까지 기초 문법을 손에 익히기
- 나중에 다시 볼 때 문제와 풀이를 한곳에서 바로 찾을 수 있게 하기

## 주요 기능

- **문제별 폴더 정리**: `번호. 제목/` 폴더에 문제·난이도·분류·입출력 예제(README)와 풀이 파일을 함께 보관
- **풀이 바로 올리기**: 직접 만든 크롬 확장 [K-BigData Hub](https://github.com/PSH04man/kbigdata-hub)로 포털에서 '맞혔어요'를 누르면 이 저장소에 바로 커밋
- **개인 파일 유출 방지**: `pre-commit` 훅이 허용 목록 밖의 파일과 비밀번호·키처럼 보이는 값을 커밋 전에 막음
- **커밋 양식**: `.gitmessage` 템플릿으로 문제·시간·메모리·풀이·배운 점을 같은 형식으로 기록

## 기술 스택

| 구분 | 사용 |
|---|---|
| 언어 | Java 17, C, Python, Bash |
| 도구 | IntelliJ IDEA, Git, GitHub |
| 자동화 | Git hooks, Chrome 확장(JavaScript, GitHub API) |

## 아키텍처

```
codingTest/
├─ Programmers/
│  └─ level_0/*.java            ← 프로그래머스 Lv.0 풀이
├─ k-bigdataPortal/
│  └─ 기초350/
│     ├─ Java/<번호. 제목>/       ← README.md + Main번호.java
│     ├─ C/<번호. 제목>/          ← README.md + Main번호.c
│     ├─ Python/<번호. 제목>/     ← README.md + Main번호.py
│     └─ Ubuntu/<번호. 제목>/     ← README.md + Main번호.sh
├─ .githooks/pre-commit          ← 허용 목록·비밀정보 검사
└─ .gitmessage                   ← 커밋 메시지 양식
```

풀이가 올라가는 흐름:

```
포털에서 문제 풀이 → '맞혔어요' → K-BigData Hub → GitHub API → 이 저장소에 커밋
```

## 설치·실행 안내

```bash
git clone https://github.com/PSH04man/codingTest.git
cd codingTest
git config core.hooksPath .githooks     # 유출 방지 훅 켜기 (PC마다 한 번)
git config commit.template .gitmessage  # 커밋 양식 쓰기

# Java 11 이상이면 컴파일 없이 바로 실행
java -Dstdout.encoding=UTF-8 Programmers/level_0/IceAmericano.java
```

C는 `gcc Main001.c -o main && ./main`, Python은 `python Main001.py`, Ubuntu는 `bash Main001.sh`로 실행합니다.

## 실행 화면

```
$ java -Dstdout.encoding=UTF-8 Programmers/level_0/IceAmericano.java
가진 돈: 15000원
결과 [잔 수, 남는 돈]: [2, 4000]
```

## 본인 역할

혼자 운영하는 개인 저장소입니다. 문제 풀이, 폴더 구조 설계, 커밋 훅·양식 작성, 풀이를 올리는 크롬 확장 개발을 모두 직접 했습니다.

## 트러블슈팅

| 문제 | 원인 | 해결 |
|---|---|---|
| 터미널에서 한글 출력이 깨짐 | Windows 터미널 기본 인코딩이 UTF-8이 아님 | 실행할 때 `-Dstdout.encoding=UTF-8` 옵션 추가 |
| 폴더를 옮긴 파일이 실행되지 않음 | 예전 `package` 선언이 남아 실제 경로와 어긋남 | 남은 `package` 선언을 지우고 단일 파일 실행으로 통일 |
| 올린 Java 풀이 13개가 컴파일되지 않음 | 세미콜론 누락, `sc.` 없이 `nextInt()` 호출, `print`·`printf` 혼동 | 하나씩 컴파일해 보며 고치고, 이후로는 올리기 전에 예제를 실행해 확인 |
| 공개 저장소에 개인 파일이 올라갈 뻔함 | `git add .`로 메모·문서까지 함께 스테이징됨 | `.gitignore` 강화 + `pre-commit` 허용 목록으로 코드와 문서만 커밋되게 막음 |

---
*한국폴리텍대학 학습 아카이브*
