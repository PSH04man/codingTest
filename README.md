# codingTest

한국폴리텍대학 빅데이터소프트웨어공학과에서 공부하며 푼 코딩 문제 모음입니다.

## 프로젝트 소개
프로그래머스 문제와 학과 포털(K-BigData) 기초 350제 풀이를 문제별 폴더로 정리했습니다.

## 개발 목적
매일 푼 문제를 꾸준히 기록하고, 나중에 다시 찾아보기 쉽게 하려고 만들었습니다.

## 주요 기능
- 문제마다 폴더 하나: 문제 설명(README)과 풀이 코드
- 직접 만든 크롬 확장 [K-BigData Hub](https://github.com/PSH04man/kbigdata-hub)로 포털에서 맞힌 풀이를 바로 올림

## 기술 스택
Java 17 · C · Python · Bash · Git

## 아키텍처 (시스템 구조)
풀이는 출처별로 나누고, 학과 포털 문제는 언어별 → 문제별 폴더로 한 번 더 나눴습니다.
포털에서 문제를 맞히면 K-BigData Hub 확장이 GitHub API로 문제 폴더를 만들고 풀이와 README를 커밋합니다.

```
포털에서 풀이 → '맞혔어요' → K-BigData Hub(크롬 확장) → GitHub API → 이 저장소
```

```
Programmers/level_0/            ← 프로그래머스 풀이
k-bigdataPortal/기초350/<언어>/   ← 학과 포털 풀이 (Java · C · Python · Ubuntu)
  └─ <번호. 제목>/README.md, Main번호.java
```

## 설치·실행 안내
JDK 11 이상만 있으면 됩니다. Java 파일은 컴파일 없이 `java 파일명.java`로 바로 실행됩니다.
Windows 터미널에서는 한글이 깨지지 않게 `-Dstdout.encoding=UTF-8` 옵션을 붙입니다.

```bash
git clone https://github.com/PSH04man/codingTest.git
cd codingTest
java -Dstdout.encoding=UTF-8 Programmers/level_0/IceAmericano.java
```

C는 `gcc Main001.c -o main && ./main`, Python은 `python Main001.py`, Ubuntu 문제는 `bash Main001.sh`로 실행합니다.

## 실행 화면
프로그래머스 '아이스 아메리카노' 풀이(`IceAmericano.java`)를 실행한 결과입니다.
15,000원으로 5,500원짜리 커피를 몇 잔 사고 얼마가 남는지 계산합니다.

```
$ java -Dstdout.encoding=UTF-8 Programmers/level_0/IceAmericano.java
가진 돈: 15000원
결과 [잔 수, 남는 돈]: [2, 4000]
```

## 본인 역할 (담당 역할)
혼자 운영하는 개인 저장소입니다.
- 문제 풀이: 프로그래머스 Lv.0과 학과 포털 350제를 직접 풀고 커밋
- 구조 설계: 출처 → 언어 → 문제별 폴더 구조를 정하고 문제마다 README를 둠
- 도구 개발: 풀이를 바로 올리는 크롬 확장 [K-BigData Hub](https://github.com/PSH04man/kbigdata-hub)를 직접 만듦
- 저장소 관리: 공개 저장소에 개인 파일이 올라가지 않도록 `.gitignore`와 커밋 전 검사(pre-commit 훅)를 작성

## 트러블슈팅
- 터미널 한글 깨짐 → `-Dstdout.encoding=UTF-8` 옵션 추가
- 올린 Java 풀이 13개 컴파일 오류(세미콜론 누락 등) → 하나씩 고치고 올리기 전에 실행해 확인
