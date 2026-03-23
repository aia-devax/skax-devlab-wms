---
description: "프로젝트 초기 파일 생성 | Create initial project structure for Vue 3 CDN"
---

# fe-scaffold

## 개요

Vue 3 CDN 기반 프로젝트의 초기 파일 구조를 생성합니다. index.html, app.js, router.js, api.js, store.js의 5개 핵심 파일을 생성합니다.

⚠️ **이 Skill은 수동 발동 전용입니다 (disable-model-invocation)**

**사용 시점**: 새로운 프론트엔드 프로젝트 초기화

## 템플릿 / 패턴

### index.html

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WMS 시스템</title>

    <!-- Vue 3 -->
    <script src="https://unpkg.com/vue@3.5.18/dist/vue.global.js"></script>
    <!-- Vue Router -->
    <script src="https://unpkg.com/vue-router@4.5.1/dist/vue-router.global.js"></script>

    <!-- Element Plus -->
    <link rel="stylesheet" href="https://unpkg.com/element-plus@2.11.4/dist/index.css" />
    <script src="https://unpkg.com/element-plus@2.11.4/dist/index.full.js"></script>
    <script src="https://unpkg.com/element-plus@2.11.4/dist/locale/ko.js"></script>

    <!-- Element Plus Icons -->
    <script src="https://unpkg.com/@element-plus/icons-vue@2.3.2/dist/index.iife.js"></script>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com/3.4.17"></script>

    <!-- Axios -->
    <script src="https://unpkg.com/axios@1.11.0/dist/axios.min.js"></script>

    <!-- 스타일 -->
    <link rel="stylesheet" href="./styles/main.css">
</head>
<body>
    <div id="app"></div>
    <script type="module" src="./app.js"></script>
</body>
</html>
```

### app.js

```javascript
import router from './router.js';

// CDN 라이브러리 로드 확인
if (!window.Vue) throw new Error('Vue 라이브러리 로드 실패');
if (!window.ElementPlus) throw new Error('Element Plus 라이브러리 로드 실패');
if (!window.axios) throw new Error('Axios 라이브러리 로드 실패');

const { createApp, defineAsyncComponent } = Vue;

// defineAsyncComponent 사용: () => import() 직접 등록 시 [object Promise] 렌더링 버그 방지
const app = createApp({
    template: `<AppLayout></AppLayout>`,
    components: {
        AppLayout: defineAsyncComponent(() => import('./components/layout/AppLayout.js'))
    }
});

// 전역 에러 핸들러 (createApp 이후에 설정)
app.config.errorHandler = (err) => {
    console.error('Global Error:', err);
    ElMessage.error('오류가 발생했습니다.');
};

app.use(ElementPlus, { locale: ElementPlusLocaleKo });
app.use(router);

app.mount('#app');
```

### router.js

```javascript
// 모든 모듈 라우트 중앙 관리 (분산 금지)
const { createRouter, createWebHashHistory } = VueRouter;

const routes = [
    { path: '/', component: () => import('./views/Home.js') },
    { path: '/login', component: () => import('./views/auth/Login.js') },
    // 모듈 라우트: views/{module}/pages/{Page}.js
    { path: '/user/list', component: () => import('./views/user/pages/List.js') },
    { path: '/user/create', component: () => import('./views/user/pages/Create.js') },
    { path: '/user/edit/:id?', component: () => import('./views/user/pages/Edit.js') },
];

const router = createRouter({
    history: createWebHashHistory(),
    routes
});

// 라우트 가드 (인증)
router.beforeEach((to, from, next) => {
    const token = localStorage.getItem('token');
    if (to.path !== '/login' && !token) {
        next('/login');
    } else {
        next();
    }
});

export default router;
```

### api.js

```javascript
const api = axios.create({
    baseURL: 'http://localhost:8080/api',
    timeout: 30000,
    headers: {
        'Content-Type': 'application/json'
    }
});

// 요청 인터셉터 (JWT 토큰 추가)
api.interceptors.request.use(config => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// 응답 인터셉터 (에러 처리)
api.interceptors.response.use(
    response => response.data,
    error => {
        if (error.response?.status === 401) {
            localStorage.removeItem('token');
            window.location.href = '/#/login';
        }
        throw error;
    }
);

export default api;
```

### store.js

```javascript
const { reactive, computed } = Vue;

const store = reactive({
    // 상태
    user: null,
    token: localStorage.getItem('token'),
    isLoading: false,

    // 액션
    setUser(user) {
        this.user = user;
    },

    setToken(token) {
        this.token = token;
        if (token) {
            localStorage.setItem('token', token);
        } else {
            localStorage.removeItem('token');
        }
    },

    setLoading(value) {
        this.isLoading = value;
    }
});

export default store;
```

### styles/main.css

```css
/* 전역 스타일 */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    height: 100%;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    font-size: 14px;
    line-height: 1.5;
    color: #303133;
    background-color: #ffffff;
}

#app {
    height: 100%;
}

/* Tailwind 유틸리티 추가 */
.flex { display: flex; }
.justify-between { justify-content: space-between; }
.items-center { align-items: center; }
.gap-4 { gap: 1rem; }
.gap-5 { gap: 1.25rem; }
.p-4 { padding: 1rem; }
.p-5 { padding: 1.25rem; }
.mb-4 { margin-bottom: 1rem; }
.mb-5 { margin-bottom: 1.25rem; }
```

### components/layout/AppLayout.js

```javascript
const { defineComponent } = Vue;

export default defineComponent({
    name: 'AppLayout',
    template: `
        <div class="app-layout">
            <div class="app-header">
                <div class="flex justify-between items-center p-4">
                    <h1 class="text-xl font-semibold">WMS 시스템</h1>
                    <div>
                        <el-button type="text" @click="handleLogout">로그아웃</el-button>
                    </div>
                </div>
            </div>

            <div class="app-container">
                <div class="app-sidebar">
                    <el-menu>
                        <el-menu-item index="/user/list">
                            <span>사용자 관리</span>
                        </el-menu-item>
                    </el-menu>
                </div>

                <div class="app-content">
                    <router-view></router-view>
                </div>
            </div>
        </div>
    `,
    setup() {
        const handleLogout = () => {
            localStorage.removeItem('token');
            window.location.href = '/#/login';
        };

        return { handleLogout };
    }
});
```

### views/Home.js

```javascript
const { defineComponent } = Vue;

export default defineComponent({
    name: 'Home',
    template: `
        <div class="home">
            <h1>WMS 시스템에 오신 것을 환영합니다</h1>
            <p>메뉴에서 원하는 기능을 선택하세요.</p>
        </div>
    `
});
```

## 디렉토리 구조

```
frontend/
├── index.html              # 메인 HTML (CDN 라이브러리, type="module" 진입점)
├── app.js                  # Vue 앱 초기화
├── router.js               # Vue Router 설정 (모든 라우트 중앙 관리)
├── api.js                  # Axios 설정
├── store.js                # 전역 상태 관리
├── sidebar.js              # 사이드바 메뉴 구성 (신규 모듈 메뉴 등록)
├── styles/
│   └── main.css            # 전역 스타일
├── components/
│   ├── layout/
│   │   └── AppLayout.js    # 메인 레이아웃
│   └── common/             # 공통 컴포넌트
├── views/
│   ├── Home.js
│   ├── auth/
│   │   └── Login.js
│   └── {module}/           # 모듈별 디렉토리
│       ├── pages/          # 페이지 컴포넌트
│       │   ├── List.js
│       │   ├── Create.js
│       │   └── Edit.js
│       └── components/     # 모듈 전용 컴포넌트
└── composables/            # Vue 3 Composables
```

## 사용 가이드

1. **프로젝트 디렉토리 생성**: `frontend/`
2. **파일 생성**: 위의 5개 핵심 파일 생성
3. **Live Server 실행**: VSCode Live Server 또는 Python `python -m http.server 8000`
4. **URL 접근**: http://localhost:5500 (Live Server) 또는 http://localhost:8000
5. **컴포넌트 추가**: `components/` 디렉토리에 추가
6. **페이지 추가**: `views/` 디렉토리에 추가
7. **라우트 추가**: `router.js`에 경로 추가

## 체크리스트

- [ ] 프로젝트 디렉토리 생성
- [ ] index.html 생성 및 CDN 링크 확인
- [ ] app.js 생성 (Vue 앱 초기화)
- [ ] router.js 생성 (라우팅 설정)
- [ ] api.js 생성 (Axios 설정)
- [ ] store.js 생성 (전역 상태)
- [ ] styles/main.css 생성
- [ ] components/layout/AppLayout.js 생성
- [ ] views/Home.js 생성
- [ ] Live Server로 실행 확인
- [ ] 브라우저 개발자 도구에서 에러 확인
