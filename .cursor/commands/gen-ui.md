---
description: "UI 스캐폴딩 | Lab 2: Frontend Scaffolding & Component Setup"
---

# /gen-ui

## 개요
Task 분석 산출물을 기반으로 프론트엔드 초기 구조를 자동 생성합니다.
Vue 3 CDN 환경에서 페이지, 컴포넌트, 라우팅을 일괄 구성합니다.

> ⚠️ **목적 분리**: `/gen-ui`는 **파일 스캐폴딩** (빈 껍데기 생성) 전용입니다.
> 실제 UI 로직 구현은 `/dev-fe`에서 수행합니다.
> - `/gen-ui` → 디렉토리 구조 + 빈 템플릿 파일 생성
> - `/dev-fe` → 비즈니스 로직, 이벤트 바인딩, API 연동 구현

## 입력
- /gen-task 산출물 경로 또는 기능명
- 예: "task-입고관리.md" 또는 "입고 관리"

## 워크플로우
1. **초기 파일 구조 생성**
   - Skills: fe-scaffold
   - frontend/views/{module}/ 디렉토리 생성
   - index.html, main.js 스켈레톤 생성

2. **페이지/컴포넌트 스캐폴딩**
   - Skills: fe-component
   - CRUD 페이지 템플릿 생성 (Create/Read/Update/Delete)
   - 재사용 컴포넌트 스켈레톤 (Form, Table, Dialog)
   - 스타일시트 생성 (CDN 기반 CSS)

3. **라우팅 등록**
   - main.js에 라우팅 설정 추가
   - 각 페이지에 path, component 매핑
   - 타이틀 설정

4. **메뉴 통합 (선택)**
   - sidebar.js에 모듈 메뉴 추가
   - 계층 구조 반영

## 산출물
- **frontend/views/{module}/**
  - index.html (엔트리 포인트)
  - main.js (라우팅 설정)
  - pages/
    - List.html (목록 페이지)
    - Create.html (생성 페이지)
    - Edit.html (편집 페이지)
  - components/
    - {Module}Form.html
    - {Module}Table.html
    - {Module}Dialog.html
  - styles/
    - main.css (CDN 기반 스타일)

> 모든 산출물은 **스켈레톤 상태** (placeholder 콘텐츠)로 생성됩니다.
> 실제 구현은 `/dev-fe` 명령어로 수행하세요.

## /gen-ui vs /dev-fe 차이점

| 구분 | /gen-ui (스캐폴딩) | /dev-fe (구현) |
|------|-------------------|---------------|
| **목적** | 파일 구조 생성 | 비즈니스 로직 구현 |
| **산출물** | 빈 템플릿, 디렉토리 | 완성된 페이지, 컴포넌트 |
| **Skills** | fe-scaffold, fe-component | fe-composable-crud, fe-page-crud |
| **실행 시점** | Task 분석 직후 | BE API 완성 후 |
| **의존성** | /gen-task 산출물 | /gen-ui 산출물 + BE API |

## 체크포인트
- [ ] 모든 필수 페이지가 생성되었는가?
- [ ] 라우팅 설정이 동작하는가?
- [ ] 컴포넌트가 import 없이 window.Vue로 접근하는가?
- [ ] Element Plus 컴포넌트가 CDN 기반인가?
