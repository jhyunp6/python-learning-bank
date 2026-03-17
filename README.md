# 🐍 2026-AP 파이썬 핵심 문법 마스터 뱅크

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

본 프로젝트는 파이썬(Python) 프로그래밍의 기초부터 실무 수준의 자료구조 활용까지, 단계별로 학습할 수 있도록 설계된 **웹 기반 인터랙티브 워크북**입니다. 보조교사 AI가 설계한 40개의 엄선된 문제를 통해 파이썬 문법을 완벽하게 체득할 수 있습니다.

---

## 📂 워크북 구성

프로젝트는 학습 난이도와 주제에 따라 두 개의 핵심 모듈로 나뉩니다.

### 1. Step 1: 기초 문법 연습 (Core Syntax)
* **파일**: `workbook-basic.html` (기존 `python_basic01.html`)
* **대상**: 파이썬 입문자 및 기초 개념 복습이 필요한 학습자
* **주요 내용**: 기본 입출력(`input`, `print`), 조건문(`if`, `elif`), 리스트 기초 및 반복문
* **특징**: 각 문제마다 교수법 팁과 흔한 오류(Debugging) 가이드 제공

### 2. Step 2: 실무 응용 마스터 (Advanced Practice)
* **파일**: `workbook-advanced.html` (기존 `python_basic02.html`)
* **대상**: 자료구조 활용 및 종합적인 문제 해결 능력을 기르고 싶은 학습자
* **주요 내용**: 문자열 조작(`split`), 집합(`set`), 딕셔너리(`dict`), 외장 모듈 활용 등
* **특징**: 대시보드를 통한 문법 요소별 출제 빈도 시괄화 및 학습 완료 체크 기능 제공

---

## ✨ 주요 기능

* **인터랙티브 대시보드**: `Chart.js`를 활용하여 학습 중인 문제의 문법 분포를 시각적으로 확인 가능
* **단계별 해설 시스템**: '정답 보기' 버튼을 통해 자기주도적 학습 유도
* **반응형 UI**: `Tailwind CSS`를 사용하여 PC와 모바일 어디서든 쾌적한 학습 환경 제공
* **디버깅 가이드**: 학생들이 자주 실수하는 포인트(`IndentationError`, `KeyError` 등) 제시

---

## 🚀 시작하기 (Deployment)

본 리포지토리는 **GitHub Pages**를 통해 별도의 서버 설치 없이 웹에서 바로 실행할 수 있습니다.

1. 본 저장소를 `Fork`하거나 `Clone`합니다.
2. `Settings > Pages`에서 `Branch`를 `main`으로 설정 후 저장합니다.
3. 제공되는 URL에 접속하여 `index.html`을 통해 학습을 시작합니다.

---

## 🛠 기술 스택
* **Frontend**: HTML5, JavaScript (ES6+), Tailwind CSS
* **Visualization**: Chart.js
* **Content**: Python 3.x 핵심 문법