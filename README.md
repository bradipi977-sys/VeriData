VeriData

AI 기반 항공화물 데이터 품질관리 및 물류 운영 자동화 플랫폼

AI-Powered Air Cargo Data Quality Management & Logistics Automation

⸻

1. Project Overview

VeriData는 항공화물 물류 운영 과정에서 발생하는 데이터 누락, 중복, 수량 및 중량 오류 등을 검출하고 데이터 품질을 관리하기 위해 기획한 AI 기반 물류 데이터 관리 프로젝트입니다.

초기에는 Python과 Pandas를 활용한 상품 데이터 검수 프로토타입으로 시작했으며, 향후 항공화물 WMS(Warehouse Management System) 데이터를 중심으로 데이터 검수 및 운영 프로세스 자동화 기능을 확장할 계획입니다.

또한 LLM(Large Language Model)과 MCP(Model Context Protocol)를 연계한 AI 에이전트 **Vdai(비다이)**를 도입하여 자연어 명령 기반 데이터 조회, 오류 분석 및 보고서 생성을 지원하는 것을 목표로 합니다.

VeriData는 향후 웹사이트와 모바일 앱으로 확장하는 것을 목표로 하는 개인 프로젝트입니다.

※ 현재 구현된 기능과 향후 개발 예정 기능은 구분하여 기술합니다. 실제 항공화물 기업의 내부 시스템 및 운영 데이터와는 무관한 개인 프로젝트입니다.

⸻

2. Project Objectives

* 항공화물 데이터 품질 검수 자동화
* AWB 번호 및 화물 정보의 누락·중복 검출
* 화물 수량 및 중량 데이터 오류 검출
* 출발지 및 도착지 정보 검증
* SQLite 및 SQL 기반 데이터 저장·조회
* 오류 유형별 데이터 분석 및 집계
* Excel 검수 보고서 자동 생성
* LLM 기반 데이터 분석 및 자연어 명령 지원
* MCP 기반 외부 도구 및 데이터 연계
* 웹사이트 및 모바일 앱 기반 서비스 확장

⸻

3. Tech Stack

Technology	Purpose
Python	데이터 검수 및 자동화 로직
Pandas	데이터 처리 및 분석
SQLite	데이터베이스 저장
SQL	데이터 조회 및 분석
Google Colab	초기 개발 및 실행 환경
Excel	검수 결과 보고서
LLM	자연어 명령 해석 및 오류 분석
MCP	AI 에이전트와 외부 도구 연결
GitHub	소스 코드 및 프로젝트 관리

※ LLM, MCP 및 웹·앱 기술은 향후 개발 목표이며 현재 구현 완료된 기술과 구분합니다.

⸻

4. Main Features

4-1. Initial Prototype: Product Data Validation

초기 상품 데이터 검수 프로토타입에서 구현한 기능입니다.

* 상품명 누락 검사
* 카테고리 누락 검사
* 상품코드 중복 검사
* 가격 오류 검사
* 재고 오류 검사
* 오류 상세 내역 출력
* 오류 유형별 발생 건수 집계

4-2. Database Management

초기 프로토타입에서 실습한 데이터베이스 기능입니다.

* SQLite 데이터베이스 생성
* 상품 데이터 저장
* SQL 조건 검색
* 중복 상품코드 조회

※ Pandas 기반 데이터 검수와 SQLite 기반 데이터 저장·조회는 각각 실습한 기능으로, 완전한 데이터베이스 연동 파이프라인으로 통합된 상태는 아닙니다.

4-3. Excel Report Automation

검수 결과를 Excel 파일로 자동 생성합니다.

생성 시트:

1. 전체상품
2. 오류상세
3. 오류집계

⸻

5. Future Development: Air Cargo WMS

향후 상품 데이터 검수 구조를 항공화물 데이터 품질관리 영역으로 확장할 계획입니다.

5-1. Air Cargo Data Validation

Data Field	Validation
AWB Number	운송장 번호 누락 및 중복
Cargo Name	화물 정보 누락
Origin	출발 공항 정보 검증
Destination	도착 공항 정보 검증
Quantity	화물 수량 오류
Gross Weight	총중량 누락 및 이상값
Volume Weight	부피중량 계산값 검증
Flight Number	항공편 정보 누락
Arrival Date	도착 일시 검증
Cargo Status	화물 상태값 검증

5-2. AI Agent: Vdai

VeriData의 AI 에이전트 Vdai를 통해 자연어 명령 기반 데이터 관리 기능을 구현하는 것이 목표입니다.

예상 기능:

* 항공화물 데이터 검수 요청
* AWB 번호 중복 조회
* 화물 중량 오류 분석
* 입고 및 출고 데이터 조회
* 오류 원인 설명 및 개선 방향 제안
* 검수 결과 보고서 생성

5-3. MCP Integration

MCP를 활용하여 LLM과 데이터 검수 기능 및 외부 도구를 연결하는 구조를 개발할 계획입니다.

예상 처리 구조:

User Command → LLM → MCP Server → Python Validation → Database → Result

⸻

6. Website & Mobile App Development

향후 VeriData를 실제 사용자가 접근할 수 있는 서비스 형태로 확장할 계획입니다.

Website

* 회원가입 및 로그인
* Free / Plus / Pro 구독 플랜
* 항공화물 데이터 업로드
* 데이터 검수 및 오류 분석
* AI 에이전트 Vdai 연동
* Excel 보고서 다운로드
* 검수 이력 및 대시보드

Mobile App

* 모바일 기반 검수 결과 조회
* AI 에이전트 대화 기능
* 오류 알림 및 검수 현황 확인
* 보고서 확인 및 관리

※ 웹사이트와 모바일 앱은 기획 단계이며 현재 구현된 기능이 아닙니다.

⸻

7. Subscription Model (Planned)

Plan	Main Features
Free	기본 데이터 검수 및 기본 보고서
Plus	상세 오류 분석 및 AI 기능 확장
Pro	고급 데이터 분석 및 확장 기능

향후 결제 시스템과 구독 관리 기능을 도입하는 것을 검토합니다.

예정 결제 수단:

* PayPal
* Stripe Link
* KakaoPay
* Toss Pay
* Apple Pay
* Credit Card

※ 결제 수단 및 구독 정책은 서비스 개발 단계에서 지원 가능 여부를 확인할 예정입니다. 현재 실제 결제 기능은 구현되어 있지 않습니다.

⸻

8. Project Structure

현재 프로젝트 파일 구성 예시입니다.

VeriData/
│
├── README.md
├── VeriData_Automation.ipynb
└── VeriData_통합상품검수보고서.xlsx

향후 항공화물 데이터 검수 및 웹·앱 기능이 개발되면 프로젝트 구조를 확장할 예정입니다.

⸻

9. Development Roadmap

Phase	Development	Status
Phase 1	상품 데이터 검수 프로토타입	Completed
Phase 2	항공화물 WMS 데이터 검수	Planned
Phase 3	SQLite 기반 데이터 관리 고도화	Planned
Phase 4	LLM 기반 AI 에이전트 Vdai	Planned
Phase 5	MCP 서버 및 도구 연동	Planned
Phase 6	웹사이트 개발	Planned
Phase 7	모바일 앱 개발	Planned
Phase 8	구독 및 결제 시스템	Planned
Phase 9	WES·WCS 데이터 분석 영역 확장	Planned

⸻

10. Project Scope

VeriData는 데이터 품질관리와 물류 운영 프로세스 자동화 가능성을 확인하기 위해 시작한 개인 프로젝트입니다.

초기 프로토타입은 가상 상품 데이터를 활용하여 Python, Pandas, SQLite 및 SQL 기반의 데이터 검수와 보고서 생성 기능을 실습했습니다.

개발 과정에서 ChatGPT를 활용해 Python 및 SQL 코드 초안을 생성했으며, Google Colab에 코드를 적용하고 실행 결과를 확인했습니다.

향후 항공화물 WMS 데이터 품질관리, LLM 및 MCP 기반 AI 에이전트, 웹사이트와 모바일 앱을 단계적으로 개발하는 것을 목표로 합니다.

본 프로젝트는 현재 개인 프로토타입 단계이며 실제 기업의 WMS와 연동되거나 상용 서비스로 배포된 시스템이 아닙니다.