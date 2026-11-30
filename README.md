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

## 아키텍처
```
Programmers/level_0/            ← 프로그래머스 풀이
k-bigdataPortal/기초350/<언어>/   ← 학과 포털 풀이 (Java · C · Python · Ubuntu)
```

## 설치·실행 안내
```bash
git clone https://github.com/PSH04man/codingTest.git
java -Dstdout.encoding=UTF-8 Programmers/level_0/IceAmericano.java
```

## 실행 화면
```
가진 돈: 15000원
결과 [잔 수, 남는 돈]: [2, 4000]
```

## 본인 역할
개인 저장소로, 풀이와 폴더 구성, 업로드 확장 개발을 모두 직접 했습니다.

## 트러블슈팅
- 터미널 한글 깨짐 → `-Dstdout.encoding=UTF-8` 옵션 추가
- 올린 Java 풀이 13개 컴파일 오류(세미콜론 누락 등) → 하나씩 고치고 올리기 전에 실행해 확인
