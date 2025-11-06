# Spring Boot Filter 與 Interceptor 深度比較分析

> 基於 Spring Framework 原始碼的深入分析
>
> 分析日期：2025-11-06

## 目錄

- [1. 架構層級差異](#1-架構層級差異)
- [2. 請求處理流程與執行順序](#2-請求處理流程與執行順序)
- [3. 核心差異對比表](#3-核心差異對比表)
- [4. 實際程式碼範例](#4-實際程式碼範例)
- [5. 關鍵特性深入解析](#5-關鍵特性深入解析)
- [6. 使用場景建議](#6-使用場景建議)
- [7. 設定方式比較](#7-設定方式比較)
- [8. 進階特性](#8-進階特性)
- [9. 效能與最佳實踐](#9-效能與最佳實踐)
- [10. 總結與選擇指南](#10-總結與選擇指南)

---

## 1. 架構層級差異

### Filter (過濾器)

- **屬於**: Jakarta Servlet 規範（Java EE 標準）
- **位置**: Servlet 容器層級（Tomcat、Jetty 等）
- **介面**: `jakarta.servlet.Filter`
- **來源檔案**: `spring-web/src/main/java/org/springframework/web/filter/GenericFilterBean.java`

```java
// Filter 是 Servlet 規範的一部分
public abstract class OncePerRequestFilter extends GenericFilterBean {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain filterChain) throws ServletException, IOException {
        // 處理邏輯
        filterChain.doFilter(request, response);  // 繼續過濾鏈
    }
}
```

### Interceptor (攔截器)

- **屬於**: Spring MVC 框架
- **位置**: Spring 應用層級（DispatcherServlet 內部）
- **介面**: `org.springframework.web.servlet.HandlerInterceptor`
- **來源檔案**: `spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java`

```java
// Interceptor 是 Spring MVC 的一部分
public interface HandlerInterceptor {
    // 三個生命週期方法
    default boolean preHandle(HttpServletRequest request,
                            HttpServletResponse response,
                            Object handler) throws Exception {
        return true;
    }

    default void postHandle(HttpServletRequest request,
                          HttpServletResponse response,
                          Object handler,
                          @Nullable ModelAndView modelAndView) throws Exception {
    }

    default void afterCompletion(HttpServletRequest request,
                               HttpServletResponse response,
                               Object handler,
                               @Nullable Exception ex) throws Exception {
    }
}
```

---

## 2. 請求處理流程與執行順序

```
HTTP 請求
    ↓
┌─────────────────────────────────────────────┐
│  Servlet Container (Tomcat/Jetty)          │
│  ┌───────────────────────────────────┐     │
│  │  Filter 1 → Filter 2 → Filter N   │     │
│  └───────────────────────────────────┘     │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  DispatcherServlet (Spring MVC)             │
│  ┌───────────────────────────────────────┐ │
│  │  Interceptor 1.preHandle()            │ │
│  │  Interceptor 2.preHandle()            │ │
│  │         ↓                             │ │
│  │  Handler (Controller Method)          │ │
│  │         ↓                             │ │
│  │  Interceptor 2.postHandle() ← 反向   │ │
│  │  Interceptor 1.postHandle()           │ │
│  │         ↓                             │ │
│  │  View Rendering                       │ │
│  │         ↓                             │ │
│  │  Interceptor 2.afterCompletion() ← 反向│ │
│  │  Interceptor 1.afterCompletion()      │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
    ↓
HTTP 回應
```

### 關鍵觀察

- **Filter** 在整個請求最外層執行
- **Interceptor** 在 DispatcherServlet 內部執行
- **Interceptor 的 postHandle/afterCompletion 以反向順序執行**

---

## 3. 核心差異對比表

| 特性 | Filter | Interceptor |
|------|--------|-------------|
| **標準來源** | Jakarta Servlet 規範 | Spring MVC 框架 |
| **執行層級** | Servlet 容器層級 | Spring 應用層級 |
| **生命週期方法** | `doFilter()` (1個) | `preHandle()`, `postHandle()`, `afterCompletion()` (3個) |
| **存取 Spring Bean** | 需透過 `DelegatingFilterProxy` | 直接注入 ✅ |
| **存取 Handler 資訊** | ❌ 無法取得 | ✅ 可取得 Controller 和方法資訊 |
| **存取 ModelAndView** | ❌ 無法取得 | ✅ 可在 postHandle 存取 |
| **異常處理** | 透過 Servlet 異常機制 | `afterCompletion()` 可接收異常參數 |
| **請求/回應包裝** | ✅ 可包裝 | ⚠️ 較困難 |
| **執行順序控制** | `web.xml` 或 `@Order` | `@Order` 或 `InterceptorRegistry` |
| **攔截粒度** | URL 模式 (粗粒度) | URL 模式 + HTTP 方法 (細粒度) |
| **適用範圍** | 所有 Web 請求 | 僅 Spring MVC 請求 |

---

## 4. 實際程式碼範例

### 4.1 Filter 實作範例 - CharacterEncodingFilter

來源: `spring-web/src/main/java/org/springframework/web/filter/CharacterEncodingFilter.java`

```java
public class CharacterEncodingFilter extends OncePerRequestFilter {

    private String encoding;
    private boolean forceRequestEncoding = false;
    private boolean forceResponseEncoding = false;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        // 設定請求編碼
        if (this.forceRequestEncoding || request.getCharacterEncoding() == null) {
            request.setCharacterEncoding(this.encoding);
        }

        // 設定回應編碼
        if (this.forceResponseEncoding) {
            response.setCharacterEncoding(this.encoding);
        }

        // 繼續過濾鏈
        filterChain.doFilter(request, response);
    }
}
```

### 4.2 Interceptor 執行鏈實作 - HandlerExecutionChain

來源: `spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java:142-150`

```java
// applyPreHandle: 正向執行
boolean applyPreHandle(HttpServletRequest request, HttpServletResponse response)
        throws Exception {
    for (int i = 0; i < this.interceptorList.size(); i++) {
        HandlerInterceptor interceptor = this.interceptorList.get(i);
        if (!interceptor.preHandle(request, response, this.handler)) {
            // 如果返回 false，觸發已執行的 interceptor 的 afterCompletion
            triggerAfterCompletion(request, response, null);
            return false;  // 中斷執行鏈
        }
        this.interceptorIndex = i;  // 記錄執行到哪個 interceptor
    }
    return true;
}
```

### 4.3 自訂 Filter 範例

```java
@Component
@Order(1)
public class RequestLoggingFilter extends OncePerRequestFilter {

    private static final Logger logger = LoggerFactory.getLogger(RequestLoggingFilter.class);

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        long startTime = System.currentTimeMillis();

        logger.info("請求開始: {} {}", request.getMethod(), request.getRequestURI());

        try {
            filterChain.doFilter(request, response);
        } finally {
            long duration = System.currentTimeMillis() - startTime;
            logger.info("請求結束: {} {} - 耗時: {}ms - 狀態: {}",
                request.getMethod(),
                request.getRequestURI(),
                duration,
                response.getStatus());
        }
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
        // 排除靜態資源
        String path = request.getServletPath();
        return path.startsWith("/static/") ||
               path.startsWith("/webjars/") ||
               path.endsWith(".css") ||
               path.endsWith(".js");
    }
}
```

### 4.4 自訂 Interceptor 範例

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    @Autowired
    private AuthService authService;

    @Override
    public boolean preHandle(
            HttpServletRequest request,
            HttpServletResponse response,
            Object handler) throws Exception {

        // 取得 Handler 資訊
        if (handler instanceof HandlerMethod handlerMethod) {
            // 檢查是否有 @RequireAuth 註解
            RequireAuth requireAuth = handlerMethod.getMethodAnnotation(RequireAuth.class);

            if (requireAuth != null) {
                String token = request.getHeader("Authorization");

                if (!authService.validateToken(token)) {
                    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                    response.getWriter().write("{\"error\": \"未授權\"}");
                    return false;  // 中斷請求
                }
            }
        }

        return true;  // 繼續執行
    }

    @Override
    public void postHandle(
            HttpServletRequest request,
            HttpServletResponse response,
            Object handler,
            ModelAndView modelAndView) throws Exception {

        // 可修改 ModelAndView，添加共用資料
        if (modelAndView != null) {
            modelAndView.addObject("serverTime", LocalDateTime.now());
        }
    }

    @Override
    public void afterCompletion(
            HttpServletRequest request,
            HttpServletResponse response,
            Object handler,
            Exception ex) throws Exception {

        // 清理資源，記錄審計日誌
        if (ex != null) {
            logger.error("請求處理發生異常: {}", request.getRequestURI(), ex);
        }
    }
}
```

---

## 5. 關鍵特性深入解析

### 5.1 Filter 的 "只執行一次" 保證機制

來源: `spring-web/src/main/java/org/springframework/web/filter/OncePerRequestFilter.java:88-123`

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response,
                    FilterChain filterChain) throws ServletException, IOException {

    String alreadyFilteredAttributeName = getAlreadyFilteredAttributeName();
    boolean hasAlreadyFilteredAttribute =
        request.getAttribute(alreadyFilteredAttributeName) != null;

    if (skipDispatch(httpRequest) || shouldNotFilter(httpRequest)) {
        // 跳過此 Filter
        filterChain.doFilter(request, response);
    }
    else if (hasAlreadyFilteredAttribute) {
        // 已經過濾過，直接繼續
        filterChain.doFilter(request, response);
    }
    else {
        // 設定 "已過濾" 屬性
        request.setAttribute(alreadyFilteredAttributeName, Boolean.TRUE);
        try {
            doFilterInternal(httpRequest, httpResponse, filterChain);
        }
        finally {
            // 清除屬性
            request.removeAttribute(alreadyFilteredAttributeName);
        }
    }
}
```

**用途**: 防止在 forward、include、async dispatch 時重複執行

**機制說明**:
1. 使用 request attribute 標記是否已執行
2. Attribute 名稱格式: `{FilterName}.FILTERED`
3. 支援 ASYNC 和 ERROR dispatch type
4. 子類可覆寫 `shouldNotFilterAsyncDispatch()` 和 `shouldNotFilterErrorDispatch()`

### 5.2 Interceptor 的反向執行機制

來源: `spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java:108-156`

```java
/**
 * postHandle 在 handler 成功執行後調用
 * 以執行鏈的「反向順序」執行
 * (getting applied in inverse order of the execution chain)
 */
default void postHandle(HttpServletRequest request,
                       HttpServletResponse response,
                       Object handler,
                       @Nullable ModelAndView modelAndView) throws Exception {
}

/**
 * afterCompletion 在 view 渲染完成後調用
 * 以「反向順序」執行，第一個 interceptor 最後被調用
 * (in reverse order, so the first interceptor will be the last to be invoked)
 *
 * 注意：只有 preHandle 成功返回 true 的 interceptor 才會被調用
 */
default void afterCompletion(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           @Nullable Exception ex) throws Exception {
}
```

**執行順序範例**:

```
請求進入:
  Interceptor1.preHandle()  → 執行
  Interceptor2.preHandle()  → 執行
  Interceptor3.preHandle()  → 返回 false，中斷

請求返回:
  Interceptor2.afterCompletion()  → 反向執行
  Interceptor1.afterCompletion()  → 反向執行
```

### 5.3 Spring 內建 Filter 實作列表

| Filter 類別 | 功能 | 檔案位置 |
|------------|------|---------|
| `CharacterEncodingFilter` | 字元編碼設定 | `spring-web/filter/CharacterEncodingFilter.java` |
| `CorsFilter` | CORS 跨域處理 | `spring-web/filter/CorsFilter.java` |
| `FormContentFilter` | 解析 PUT/PATCH/DELETE 表單資料 | `spring-web/filter/FormContentFilter.java` |
| `HiddenHttpMethodFilter` | 支援 `_method` 參數覆寫 HTTP 方法 | `spring-web/filter/HiddenHttpMethodFilter.java` |
| `ForwardedHeaderFilter` | 處理 `X-Forwarded-*` headers | `spring-web/filter/ForwardedHeaderFilter.java` |
| `ShallowEtagHeaderFilter` | 生成 ETag 快取標頭 | `spring-web/filter/ShallowEtagHeaderFilter.java` |
| `RequestContextFilter` | 將請求暴露給當前執行緒 | `spring-web/filter/RequestContextFilter.java` |
| `CommonsRequestLoggingFilter` | 請求日誌記錄 | `spring-web/filter/CommonsRequestLoggingFilter.java` |

### 5.4 Spring 內建 Interceptor 實作列表

| Interceptor 類別 | 功能 | 檔案位置 |
|-----------------|------|---------|
| `LocaleChangeInterceptor` | 根據請求參數改變語言設定 | `spring-webmvc/i18n/LocaleChangeInterceptor.java` |
| `ThemeChangeInterceptor` | 主題切換 | `spring-webmvc/theme/ThemeChangeInterceptor.java` |
| `WebContentInterceptor` | 快取控制、Session 驗證 | `spring-webmvc/mvc/WebContentInterceptor.java` |
| `UserRoleAuthorizationInterceptor` | 基於角色的授權 | `spring-webmvc/handler/UserRoleAuthorizationInterceptor.java` |
| `ConversionServiceExposingInterceptor` | 暴露 ConversionService | `spring-webmvc/handler/ConversionServiceExposingInterceptor.java` |

---

## 6. 使用場景建議

### 6.1 使用 Filter 的場景

#### ✅ 適合的使用情境:

1. **字元編碼設定** - `CharacterEncodingFilter`
   - 必須在讀取請求參數前設定

2. **CORS 處理** - `CorsFilter`
   - 需要在 Spring MVC 前處理 preflight 請求

3. **請求/回應包裝**
   - 需要修改請求體或回應體
   - 例如: `FormContentFilter` 包裝 PUT/PATCH/DELETE 請求

4. **壓縮處理**
   - GZIP 壓縮/解壓縮

5. **全域安全過濾**
   - Spring Security FilterChain
   - 需要在最外層攔截所有請求

6. **日誌記錄**
   - `CommonsRequestLoggingFilter`
   - 記錄所有 HTTP 請求（包括靜態資源）

7. **XSS/CSRF 防護**
   - 請求內容清理
   - 需要在進入應用前處理

#### 範例場景:

```java
// 場景: 需要記錄所有請求的原始 body (包括被 Controller 消費前)
@Component
public class RequestBodyCaptureFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {

        // 包裝 request 以便多次讀取 body
        ContentCachingRequestWrapper wrappedRequest =
            new ContentCachingRequestWrapper(request);

        filterChain.doFilter(wrappedRequest, response);

        // 記錄請求 body
        byte[] content = wrappedRequest.getContentAsByteArray();
        if (content.length > 0) {
            String body = new String(content, wrappedRequest.getCharacterEncoding());
            logger.info("Request body: {}", body);
        }
    }
}
```

### 6.2 使用 Interceptor 的場景

#### ✅ 適合的使用情境:

1. **權限檢查** - `UserRoleAuthorizationInterceptor`
   - 可以取得 Handler 資訊，知道調用哪個 Controller

2. **國際化** - `LocaleChangeInterceptor`
   - 根據請求參數改變 Locale

3. **快取控制** - `WebContentInterceptor`
   - 針對特定 URL 設定快取策略

4. **審計日誌**
   - 記錄哪個使用者調用了哪個 Controller 方法

5. **效能監控**
   - 記錄 handler 執行時間
   - 可精確知道是哪個方法

6. **動態修改 ModelAndView**
   - 在 postHandle 中添加共用模型資料

7. **主題切換** - `ThemeChangeInterceptor`
   - 根據請求參數改變主題

#### 範例場景:

```java
// 場景: 審計日誌 - 記錄誰在什麼時間調用了哪個 API
@Component
public class AuditLogInterceptor implements HandlerInterceptor {

    @Autowired
    private AuditLogService auditLogService;

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {

        if (handler instanceof HandlerMethod handlerMethod) {
            String username = SecurityContextHolder.getContext()
                .getAuthentication().getName();
            String className = handlerMethod.getBeanType().getName();
            String methodName = handlerMethod.getMethod().getName();
            String httpMethod = request.getMethod();
            String uri = request.getRequestURI();

            // 記錄審計日誌
            auditLogService.log(AuditLog.builder()
                .username(username)
                .className(className)
                .methodName(methodName)
                .httpMethod(httpMethod)
                .uri(uri)
                .timestamp(LocalDateTime.now())
                .build());
        }

        return true;
    }
}
```

### 6.3 決策對照表

| 需求 | 推薦選擇 | 理由 |
|------|---------|------|
| 修改請求/回應 body | Filter | 需要包裝 HttpServletRequest/Response |
| JWT Token 驗證 | Filter | 需要在 Spring MVC 前執行 |
| 基於角色的權限控制 | Interceptor | 可取得 Handler 方法資訊 |
| 記錄 API 調用統計 | Interceptor | 需要知道具體的 Controller 方法 |
| GZIP 壓縮 | Filter | 需要修改回應內容 |
| 國際化切換 | Interceptor | Spring MVC 層級處理即可 |
| 字元編碼設定 | Filter | 必須在讀取參數前設定 |
| 添加共用 Model 資料 | Interceptor | 可存取 ModelAndView |
| 靜態資源快取控制 | Filter | 需要處理非 Spring MVC 請求 |
| Controller 快取控制 | Interceptor | 只針對 Spring MVC 請求 |

---

## 7. 設定方式比較

### 7.1 Filter 註冊方式

#### 方式 1: 使用 `@Component` + `@Order`

```java
@Component
@Order(1)  // 數字越小越優先執行
public class MyFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {
        // 邏輯處理
        filterChain.doFilter(request, response);
    }
}
```

**優點**: 簡單，自動註冊
**缺點**: 套用到所有 URL 模式，無法指定特定路徑

#### 方式 2: 使用 `FilterRegistrationBean`

```java
@Configuration
public class FilterConfig {

    @Bean
    public FilterRegistrationBean<MyFilter> myFilter() {
        FilterRegistrationBean<MyFilter> registration = new FilterRegistrationBean<>();

        registration.setFilter(new MyFilter());
        registration.addUrlPatterns("/api/*", "/admin/*");  // 指定 URL 模式
        registration.setOrder(1);  // 設定執行順序
        registration.setName("myFilter");

        // 設定 init 參數
        registration.addInitParameter("encoding", "UTF-8");

        return registration;
    }
}
```

**優點**: 可精確控制 URL 模式、執行順序、初始化參數
**缺點**: 配置較繁瑣

#### 方式 3: 使用 `@WebFilter` (需啟用 `@ServletComponentScan`)

```java
@WebFilter(
    filterName = "myFilter",
    urlPatterns = {"/api/*"},
    initParams = {
        @WebInitParam(name = "encoding", value = "UTF-8")
    }
)
public class MyFilter extends OncePerRequestFilter {
    // ...
}

// 在 Spring Boot 主類別啟用
@SpringBootApplication
@ServletComponentScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**優點**: 標準 Servlet 3.0+ 註解
**缺點**: 無法注入 Spring Bean，除非配合 `DelegatingFilterProxy`

### 7.2 Interceptor 註冊方式

#### 方式 1: 實作 `WebMvcConfigurer`

```java
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Autowired
    private AuthInterceptor authInterceptor;  // 可直接注入 Spring Bean

    @Autowired
    private LoggingInterceptor loggingInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {

        // 註冊 AuthInterceptor
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")           // 包含路徑
                .excludePathPatterns(                 // 排除路徑
                    "/api/public/**",
                    "/api/login",
                    "/api/register"
                )
                .order(1);                            // 執行順序

        // 註冊 LoggingInterceptor
        registry.addInterceptor(loggingInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns("/static/**", "/webjars/**")
                .order(2);
    }
}
```

#### 方式 2: 直接創建 Bean (不推薦)

```java
@Configuration
public class InterceptorConfig extends WebMvcConfigurationSupport {

    @Override
    protected void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new AuthInterceptor())
                .addPathPatterns("/api/**");
    }
}
```

**注意**: 繼承 `WebMvcConfigurationSupport` 會覆蓋 Spring Boot 的自動配置，通常不推薦

### 7.3 路徑模式語法比較

#### Filter URL 模式 (Servlet 標準)

```java
"/api/*"        // 匹配 /api/users, /api/orders (不含子路徑)
"/api/**"       // ❌ Filter 不支援 ** (僅 Spring 支援)
"*.do"          // 匹配所有 .do 結尾的請求
"/*"            // 匹配所有請求
```

#### Interceptor 路徑模式 (Spring PathPattern)

```java
"/api/*"        // 匹配 /api/users (一層)
"/api/**"       // 匹配 /api/users, /api/users/123, /api/users/123/orders (多層)
"/api/*/detail" // 匹配 /api/users/detail, /api/orders/detail
"/api/{id}"     // 匹配 /api/123 (路徑變數)
"/api/**/*.json"// 匹配所有 .json 結尾的請求
```

### 7.4 執行順序控制

#### Filter 執行順序

```java
// 方式 1: @Order 註解
@Component
@Order(1)
public class Filter1 extends OncePerRequestFilter { }

@Component
@Order(2)
public class Filter2 extends OncePerRequestFilter { }

// 方式 2: FilterRegistrationBean
@Bean
public FilterRegistrationBean<Filter1> filter1() {
    FilterRegistrationBean<Filter1> bean = new FilterRegistrationBean<>();
    bean.setFilter(new Filter1());
    bean.setOrder(1);
    return bean;
}
```

**順序**: 數字越小越優先執行

#### Interceptor 執行順序

```java
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(interceptor1).order(1);  // 優先執行
        registry.addInterceptor(interceptor2).order(2);
        registry.addInterceptor(interceptor3).order(3);
    }
}
```

**順序**:
- `preHandle`: 數字越小越優先執行
- `postHandle` / `afterCompletion`: 反向執行（數字大的先執行）

---

## 8. 進階特性

### 8.1 Filter 的 DelegatingFilterProxy 模式

來源: `spring-web/src/main/java/org/springframework/web/filter/DelegatingFilterProxy.java`

**問題**: 標準的 Servlet Filter 由 Servlet 容器管理，無法直接注入 Spring Bean

**解決方案**: `DelegatingFilterProxy` 作為代理，將實際工作委託給 Spring 管理的 Bean

```java
public class DelegatingFilterProxy extends GenericFilterBean {

    @Nullable
    private volatile Filter delegate;

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain filterChain) throws ServletException, IOException {

        Filter delegateToUse = this.delegate;
        if (delegateToUse == null) {
            synchronized (this.delegateMonitor) {
                delegateToUse = this.delegate;
                if (delegateToUse == null) {
                    // 從 Spring ApplicationContext 取得實際的 Filter Bean
                    WebApplicationContext wac = findWebApplicationContext();
                    delegateToUse = initDelegate(wac);
                }
            }
        }

        // 委託給實際的 Filter
        delegateToUse.doFilter(request, response, filterChain);
    }

    protected Filter initDelegate(WebApplicationContext wac) throws ServletException {
        String targetBeanName = getTargetBeanName();
        Filter delegate = wac.getBean(targetBeanName, Filter.class);

        if (isTargetFilterLifecycle()) {
            delegate.init(getFilterConfig());
        }

        return delegate;
    }
}
```

**使用範例**:

```java
// 在 web.xml 中配置 (傳統方式)
<filter>
    <filter-name>myFilter</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    <init-param>
        <param-name>targetBeanName</param-name>
        <param-value>myFilterBean</param-value>
    </init-param>
</filter>

// 在 Spring 中定義實際的 Filter Bean
@Component("myFilterBean")
public class MyFilter implements Filter {

    @Autowired
    private UserService userService;  // 可注入 Spring Bean

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain chain) throws IOException, ServletException {
        // 使用 userService
        chain.doFilter(request, response);
    }
}
```

**Spring Boot 自動配置**: Spring Boot 已自動將 `@Component` 標註的 Filter 註冊為 Bean，無需手動配置 `DelegatingFilterProxy`

### 8.2 Interceptor 的 MappedInterceptor

來源: `spring-webmvc/src/main/java/org/springframework/web/servlet/handler/MappedInterceptor.java`

**功能**: Spring 內部使用 `MappedInterceptor` 來包裝 `HandlerInterceptor`，實現路徑模式匹配

```java
public final class MappedInterceptor implements HandlerInterceptor {

    @Nullable
    private final String[] includePatterns;

    @Nullable
    private final String[] excludePatterns;

    @Nullable
    private final String[] includeHttpMethods;  // Spring 7.0+

    @Nullable
    private final String[] excludeHttpMethods;  // Spring 7.0+

    private final HandlerInterceptor interceptor;

    @Nullable
    private PathMatcher pathMatcher;

    // 判斷是否應該攔截此請求
    public boolean matches(HttpServletRequest request) {
        // 1. 檢查 HTTP 方法
        if (!matchesHttpMethod(request.getMethod())) {
            return false;
        }

        // 2. 檢查路徑模式
        String lookupPath = UrlPathHelper.getResolvedLookupPath(request);

        // 檢查 exclude patterns
        if (this.excludePatterns != null) {
            for (String pattern : this.excludePatterns) {
                if (this.pathMatcher.match(pattern, lookupPath)) {
                    return false;
                }
            }
        }

        // 檢查 include patterns
        if (this.includePatterns != null) {
            for (String pattern : this.includePatterns) {
                if (this.pathMatcher.match(pattern, lookupPath)) {
                    return true;
                }
            }
            return false;
        }

        return true;  // 沒有 pattern 限制，全部匹配
    }

    // 委託給實際的 interceptor
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                           Object handler) throws Exception {
        return this.interceptor.preHandle(request, response, handler);
    }
}
```

**運作流程**:

```java
// AbstractHandlerMapping.java:669-693
protected HandlerExecutionChain getHandlerExecutionChain(Object handler,
                                                        HttpServletRequest request) {
    HandlerExecutionChain chain = new HandlerExecutionChain(handler);

    for (HandlerInterceptor interceptor : this.adaptedInterceptors) {
        if (interceptor instanceof MappedInterceptor mappedInterceptor) {
            // MappedInterceptor: 先檢查是否匹配
            if (mappedInterceptor.matches(request)) {
                chain.addInterceptor(mappedInterceptor.getInterceptor());
            }
        } else {
            // 普通 Interceptor: 直接添加
            chain.addInterceptor(interceptor);
        }
    }

    return chain;
}
```

### 8.3 Async 請求處理

#### Filter 處理 Async 請求

```java
public class AsyncFilter extends OncePerRequestFilter {

    @Override
    protected boolean shouldNotFilterAsyncDispatch() {
        // return true: 不在 async dispatch 執行
        // return false: 在 async dispatch 也執行
        return false;  // 在 async dispatch 也執行
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {

        if (isAsyncDispatch(request)) {
            logger.info("處理 async dispatch");
        } else {
            logger.info("處理正常 request");
        }

        filterChain.doFilter(request, response);
    }
}
```

#### Interceptor 處理 Async 請求

```java
public class AsyncInterceptor implements AsyncHandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {
        logger.info("preHandle 執行");
        return true;
    }

    @Override
    public void afterConcurrentHandlingStarted(HttpServletRequest request,
                                              HttpServletResponse response,
                                              Object handler) throws Exception {
        // 當 handler 開始 async 處理時調用
        // 此時不會調用 postHandle 和 afterCompletion
        logger.info("Async 處理開始");
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                              HttpServletResponse response,
                              Object handler,
                              Exception ex) throws Exception {
        // Async 完成後會被調用
        logger.info("Async 處理完成");
    }
}
```

### 8.4 CompositeFilter - 組合多個 Filter

來源: `spring-web/src/main/java/org/springframework/web/filter/CompositeFilter.java`

```java
public class CompositeFilter implements Filter {

    private List<Filter> filters = new ArrayList<>();

    public void setFilters(List<Filter> filters) {
        this.filters = new ArrayList<>(filters);
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain chain) throws IOException, ServletException {
        // 創建虛擬 FilterChain
        new VirtualFilterChain(chain, this.filters).doFilter(request, response);
    }

    // 內部類: 虛擬 FilterChain
    private static class VirtualFilterChain implements FilterChain {

        private final FilterChain originalChain;
        private final List<Filter> filters;
        private int currentPosition = 0;

        public VirtualFilterChain(FilterChain chain, List<Filter> filters) {
            this.originalChain = chain;
            this.filters = filters;
        }

        @Override
        public void doFilter(ServletRequest request, ServletResponse response)
                throws IOException, ServletException {

            if (this.currentPosition == this.filters.size()) {
                // 所有 filters 執行完畢，調用原始 chain
                this.originalChain.doFilter(request, response);
            } else {
                // 執行下一個 filter
                Filter nextFilter = this.filters.get(this.currentPosition);
                this.currentPosition++;
                nextFilter.doFilter(request, response, this);
            }
        }
    }
}
```

**使用範例**:

```java
@Bean
public FilterRegistrationBean<CompositeFilter> securityFilterChain() {
    CompositeFilter compositeFilter = new CompositeFilter();
    compositeFilter.setFilters(Arrays.asList(
        new CorsFilter(),
        new JwtAuthenticationFilter(),
        new AuthorizationFilter()
    ));

    FilterRegistrationBean<CompositeFilter> registration = new FilterRegistrationBean<>();
    registration.setFilter(compositeFilter);
    registration.addUrlPatterns("/api/*");
    return registration;
}
```

---

## 9. 效能與最佳實踐

### 9.1 效能考量

#### Filter 效能影響

```
優點:
  ✅ 在 Servlet 容器層級，對所有請求統一處理
  ✅ 可提早終止請求，節省資源

缺點:
  ❌ 會影響所有請求（包括靜態資源）
  ❌ 如果處理邏輯複雜，會拖慢整體效能
  ❌ 過多的 Filter 會增加請求處理時間
```

**效能優化建議**:

```java
public class OptimizedFilter extends OncePerRequestFilter {

    private static final Set<String> SKIP_EXTENSIONS = Set.of(
        ".css", ".js", ".jpg", ".png", ".gif", ".ico", ".woff", ".woff2"
    );

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request)
            throws ServletException {

        String path = request.getServletPath();

        // 1. 排除靜態資源
        for (String ext : SKIP_EXTENSIONS) {
            if (path.endsWith(ext)) {
                return true;
            }
        }

        // 2. 排除特定路徑
        if (path.startsWith("/static/") ||
            path.startsWith("/webjars/") ||
            path.startsWith("/actuator/")) {
            return true;
        }

        return false;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {

        // 只處理真正需要的請求
        filterChain.doFilter(request, response);
    }
}
```

#### Interceptor 效能影響

```
優點:
  ✅ 只影響 Spring MVC 處理的請求
  ✅ 不會處理靜態資源（如果靜態資源由 Spring 外部提供）
  ✅ 路徑匹配更精確，減少不必要的執行

缺點:
  ❌ 如果 preHandle 返回 false，仍需執行 afterCompletion
  ❌ 過多的 interceptor 會增加 Handler 處理延遲
```

**效能優化建議**:

```java
@Component
public class OptimizedInterceptor implements HandlerInterceptor {

    // 快取已檢查過的 Handler
    private final Map<HandlerMethod, Boolean> authRequiredCache =
        new ConcurrentHashMap<>();

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {

        if (!(handler instanceof HandlerMethod handlerMethod)) {
            return true;  // 不是 HandlerMethod，直接通過
        }

        // 使用快取避免重複檢查
        Boolean authRequired = authRequiredCache.computeIfAbsent(
            handlerMethod,
            this::isAuthRequired
        );

        if (!authRequired) {
            return true;  // 不需要認證，直接通過
        }

        // 執行認證邏輯
        return performAuthentication(request, response);
    }

    private Boolean isAuthRequired(HandlerMethod method) {
        return method.hasMethodAnnotation(RequireAuth.class) ||
               method.getBeanType().isAnnotationPresent(RequireAuth.class);
    }

    private boolean performAuthentication(HttpServletRequest request,
                                         HttpServletResponse response) {
        // 認證邏輯
        return true;
    }
}
```

### 9.2 記憶體管理

#### 避免記憶體洩漏

```java
// ❌ 錯誤: 使用 ThreadLocal 但沒有清理
public class BadFilter extends OncePerRequestFilter {

    private static final ThreadLocal<UserContext> userContext = new ThreadLocal<>();

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {

        userContext.set(new UserContext(request));
        filterChain.doFilter(request, response);
        // ❌ 沒有清理 ThreadLocal，可能導致記憶體洩漏
    }
}

// ✅ 正確: 使用 try-finally 確保清理
public class GoodFilter extends OncePerRequestFilter {

    private static final ThreadLocal<UserContext> userContext = new ThreadLocal<>();

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {
        try {
            userContext.set(new UserContext(request));
            filterChain.doFilter(request, response);
        } finally {
            userContext.remove();  // ✅ 確保清理
        }
    }
}
```

### 9.3 異常處理最佳實踐

#### Filter 異常處理

```java
@Component
@Order(1)
public class ExceptionHandlingFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                   HttpServletResponse response,
                                   FilterChain filterChain)
            throws ServletException, IOException {
        try {
            filterChain.doFilter(request, response);
        } catch (Exception ex) {
            logger.error("請求處理異常", ex);

            // 設定錯誤回應
            response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setCharacterEncoding("UTF-8");

            String errorJson = String.format(
                "{\"error\": \"內部伺服器錯誤\", \"message\": \"%s\"}",
                ex.getMessage()
            );
            response.getWriter().write(errorJson);
        }
    }
}
```

#### Interceptor 異常處理

```java
@Component
public class ExceptionHandlingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {
        try {
            // 預處理邏輯
            return true;
        } catch (BusinessException ex) {
            logger.warn("業務異常: {}", ex.getMessage());
            response.setStatus(HttpServletResponse.SC_BAD_REQUEST);
            response.getWriter().write(
                String.format("{\"error\": \"%s\"}", ex.getMessage())
            );
            return false;  // 中斷執行鏈
        }
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                              HttpServletResponse response,
                              Object handler,
                              Exception ex) throws Exception {

        if (ex != null) {
            // 記錄異常
            logger.error("Handler 執行異常", ex);

            // 注意: 此時回應可能已經 committed，無法修改
            if (!response.isCommitted()) {
                response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
            }
        }
    }
}
```

### 9.4 測試最佳實踐

#### Filter 單元測試

```java
@ExtendWith(MockitoExtension.class)
class MyFilterTest {

    @InjectMocks
    private MyFilter filter;

    @Mock
    private FilterChain filterChain;

    private MockHttpServletRequest request;
    private MockHttpServletResponse response;

    @BeforeEach
    void setUp() {
        request = new MockHttpServletRequest();
        response = new MockHttpServletResponse();
    }

    @Test
    void shouldFilterRequest() throws Exception {
        // Given
        request.setRequestURI("/api/users");
        request.setMethod("GET");

        // When
        filter.doFilter(request, response, filterChain);

        // Then
        verify(filterChain).doFilter(request, response);
        assertEquals(HttpServletResponse.SC_OK, response.getStatus());
    }

    @Test
    void shouldSkipStaticResources() throws Exception {
        // Given
        request.setRequestURI("/static/css/style.css");

        // When
        filter.doFilter(request, response, filterChain);

        // Then
        verify(filterChain).doFilter(request, response);
        // 驗證沒有執行過濾邏輯
    }
}
```

#### Interceptor 單元測試

```java
@ExtendWith(MockitoExtension.class)
class MyInterceptorTest {

    @InjectMocks
    private MyInterceptor interceptor;

    @Mock
    private AuthService authService;

    private MockHttpServletRequest request;
    private MockHttpServletResponse response;
    private HandlerMethod handlerMethod;

    @BeforeEach
    void setUp() throws NoSuchMethodException {
        request = new MockHttpServletRequest();
        response = new MockHttpServletResponse();

        Method method = TestController.class.getMethod("testMethod");
        handlerMethod = new HandlerMethod(new TestController(), method);
    }

    @Test
    void shouldAllowAuthenticatedRequest() throws Exception {
        // Given
        request.addHeader("Authorization", "Bearer valid-token");
        when(authService.validateToken("Bearer valid-token")).thenReturn(true);

        // When
        boolean result = interceptor.preHandle(request, response, handlerMethod);

        // Then
        assertTrue(result);
        verify(authService).validateToken("Bearer valid-token");
    }

    @Test
    void shouldRejectUnauthenticatedRequest() throws Exception {
        // Given
        when(authService.validateToken(null)).thenReturn(false);

        // When
        boolean result = interceptor.preHandle(request, response, handlerMethod);

        // Then
        assertFalse(result);
        assertEquals(HttpServletResponse.SC_UNAUTHORIZED, response.getStatus());
    }

    static class TestController {
        @RequireAuth
        public void testMethod() {}
    }
}
```

### 9.5 監控與日誌

#### 效能監控 Interceptor

```java
@Component
public class PerformanceMonitorInterceptor implements HandlerInterceptor {

    private static final String START_TIME_ATTRIBUTE = "startTime";

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {

        request.setAttribute(START_TIME_ATTRIBUTE, System.currentTimeMillis());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                              HttpServletResponse response,
                              Object handler,
                              Exception ex) throws Exception {

        Long startTime = (Long) request.getAttribute(START_TIME_ATTRIBUTE);
        if (startTime != null) {
            long duration = System.currentTimeMillis() - startTime;

            String handlerName = getHandlerName(handler);
            String uri = request.getRequestURI();
            String method = request.getMethod();
            int status = response.getStatus();

            // 記錄效能指標
            logger.info("API 效能: {} {} - Handler: {} - 耗時: {}ms - 狀態: {}",
                method, uri, handlerName, duration, status);

            // 如果超過閾值，記錄警告
            if (duration > 1000) {
                logger.warn("慢查詢警告: {} {} 耗時 {}ms", method, uri, duration);
            }

            // 可整合 Micrometer 或 Prometheus
            // meterRegistry.timer("api.requests")
            //     .tag("method", method)
            //     .tag("uri", uri)
            //     .tag("status", String.valueOf(status))
            //     .record(Duration.ofMillis(duration));
        }
    }

    private String getHandlerName(Object handler) {
        if (handler instanceof HandlerMethod handlerMethod) {
            return handlerMethod.getBeanType().getSimpleName() + "." +
                   handlerMethod.getMethod().getName();
        }
        return handler.toString();
    }
}
```

---

## 10. 總結與選擇指南

### 10.1 快速決策樹

```
需要處理所有 Web 請求（包括靜態資源）？
    ├─ 是 → 使用 Filter
    └─ 否 → 需要修改請求/回應物件？
            ├─ 是 → 使用 Filter
            └─ 否 → 需要存取 Controller/Handler 資訊？
                    ├─ 是 → 使用 Interceptor ✅
                    └─ 否 → 需要存取 ModelAndView？
                            ├─ 是 → 使用 Interceptor ✅
                            └─ 否 → 兩者皆可，建議 Interceptor（更貼近 Spring 生態）
```

### 10.2 核心原則

#### 使用 Filter 的情境:

1. **底層、通用、不依賴 Spring**
   - 字元編碼、CORS、壓縮

2. **需要修改請求/回應物件**
   - 包裝 HttpServletRequest/Response
   - 讀取/修改 body

3. **全域安全控制**
   - 需要在 Spring MVC 前執行
   - Spring Security FilterChain

4. **處理所有請求類型**
   - 包括靜態資源、JSP 等

#### 使用 Interceptor 的情境:

1. **業務邏輯相關**
   - 權限檢查、審計日誌

2. **依賴 Spring 容器**
   - 需要注入 Service、Repository

3. **需要 Handler 資訊**
   - 知道調用哪個 Controller 方法
   - 讀取方法上的註解

4. **修改 ModelAndView**
   - 添加共用模型資料

### 10.3 常見問題 FAQ

#### Q1: Filter 和 Interceptor 可以一起使用嗎？

**A**: 可以。Filter 在外層執行，Interceptor 在內層執行。通常的設計是：
- Filter: 處理全域性的技術關注點（編碼、CORS、安全）
- Interceptor: 處理業務相關的邏輯（權限、審計、國際化）

#### Q2: 執行順序是什麼？

**A**:
```
Request → Filter1 → Filter2 → DispatcherServlet →
    Interceptor1.preHandle() → Interceptor2.preHandle() →
    Controller →
    Interceptor2.postHandle() → Interceptor1.postHandle() →
    View Rendering →
    Interceptor2.afterCompletion() → Interceptor1.afterCompletion() →
← Filter2 ← Filter1 ← Response
```

#### Q3: 如何在 Filter 中注入 Spring Bean？

**A**:
```java
// 方式 1: 使用 @Component（推薦）
@Component
public class MyFilter extends OncePerRequestFilter {
    @Autowired
    private UserService userService;  // 直接注入
}

// 方式 2: 手動從 ApplicationContext 取得
public class MyFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(...) {
        ServletContext servletContext = request.getServletContext();
        WebApplicationContext context =
            WebApplicationContextUtils.getWebApplicationContext(servletContext);
        UserService userService = context.getBean(UserService.class);
    }
}
```

#### Q4: Interceptor 的 preHandle 返回 false 後會發生什麼？

**A**:
1. 停止執行後續的 Interceptor 和 Handler
2. 觸發已執行的 Interceptor 的 `afterCompletion()` 方法（反向順序）
3. 不會調用 `postHandle()`
4. 直接返回回應

#### Q5: 如何選擇 Filter 還是 Interceptor 處理身份驗證？

**A**:
- **JWT Token 驗證**: 建議用 Filter（需要在 Spring MVC 前執行，攔截所有請求）
- **基於角色的權限控制**: 建議用 Interceptor（可取得 Handler 資訊，檢查方法註解）

#### Q6: Filter 和 Interceptor 對效能的影響如何？

**A**:
- Filter 影響較大（處理所有請求，包括靜態資源）
- Interceptor 影響較小（只處理 Spring MVC 請求）
- 建議: 在 Filter 中使用 `shouldNotFilter()` 排除靜態資源

#### Q7: 可以在 Interceptor 中修改請求 body 嗎？

**A**:
技術上可以，但不推薦。修改請求 body 應該用 Filter：
```java
// 在 Filter 中包裝請求
ContentCachingRequestWrapper wrappedRequest =
    new ContentCachingRequestWrapper(request);
```

### 10.4 最佳實踐總結

#### ✅ DO (建議做法)

1. **使用 `OncePerRequestFilter` 作為 Filter 基類**
2. **在 Filter 中實作 `shouldNotFilter()` 排除不需要的請求**
3. **Interceptor 處理業務邏輯，Filter 處理技術關注點**
4. **使用 `try-finally` 清理 ThreadLocal 資源**
5. **為 Filter 和 Interceptor 設定明確的執行順序**
6. **編寫單元測試驗證 Filter 和 Interceptor 的行為**
7. **使用 `@Order` 或 `order()` 明確指定優先級**

#### ❌ DON'T (避免做法)

1. **不要在 Filter 中處理業務邏輯**
2. **不要在 Interceptor 中嘗試修改請求 body**
3. **不要忘記調用 `filterChain.doFilter()` 或返回 `true`**
4. **不要在生產環境使用過多的 Filter/Interceptor**
5. **不要在 Filter/Interceptor 中捕獲異常後不處理**
6. **不要使用 ThreadLocal 而不清理**
7. **不要在 Interceptor 的 `afterCompletion` 修改已 committed 的 response**

### 10.5 架構設計建議

#### 典型的 Filter + Interceptor 架構

```
┌────────────────────────────────────────┐
│  Filter Layer (Servlet Container)     │
├────────────────────────────────────────┤
│  1. CharacterEncodingFilter           │  ← 字元編碼
│  2. CorsFilter                         │  ← CORS 處理
│  3. RequestLoggingFilter               │  ← 請求日誌
│  4. JwtAuthenticationFilter            │  ← JWT 驗證
└────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────┐
│  DispatcherServlet                     │
└────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────┐
│  Interceptor Layer (Spring MVC)        │
├────────────────────────────────────────┤
│  1. LocaleChangeInterceptor            │  ← 國際化
│  2. AuthorizationInterceptor           │  ← 權限檢查
│  3. AuditLogInterceptor                │  ← 審計日誌
│  4. PerformanceMonitorInterceptor      │  ← 效能監控
└────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────┐
│  Controller Layer                      │
└────────────────────────────────────────┘
```

---

## 附錄: Spring Framework 原始碼參考

### Filter 相關原始碼

| 檔案 | 路徑 | 說明 |
|------|------|------|
| `GenericFilterBean` | `spring-web/src/main/java/org/springframework/web/filter/GenericFilterBean.java` | Filter 基類 |
| `OncePerRequestFilter` | `spring-web/src/main/java/org/springframework/web/filter/OncePerRequestFilter.java` | 保證單次執行 |
| `DelegatingFilterProxy` | `spring-web/src/main/java/org/springframework/web/filter/DelegatingFilterProxy.java` | 代理模式 |
| `CompositeFilter` | `spring-web/src/main/java/org/springframework/web/filter/CompositeFilter.java` | 組合模式 |
| `CharacterEncodingFilter` | `spring-web/src/main/java/org/springframework/web/filter/CharacterEncodingFilter.java` | 編碼設定 |
| `CorsFilter` | `spring-web/src/main/java/org/springframework/web/filter/CorsFilter.java` | CORS 處理 |

### Interceptor 相關原始碼

| 檔案 | 路徑 | 說明 |
|------|------|------|
| `HandlerInterceptor` | `spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java` | 核心介面 |
| `AsyncHandlerInterceptor` | `spring-webmvc/src/main/java/org/springframework/web/servlet/AsyncHandlerInterceptor.java` | Async 支援 |
| `HandlerExecutionChain` | `spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java` | 執行鏈 |
| `MappedInterceptor` | `spring-webmvc/src/main/java/org/springframework/web/servlet/handler/MappedInterceptor.java` | 路徑匹配 |
| `AbstractHandlerMapping` | `spring-webmvc/src/main/java/org/springframework/web/servlet/handler/AbstractHandlerMapping.java` | 映射處理 |
| `DispatcherServlet` | `spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java` | 核心 Servlet |
| `LocaleChangeInterceptor` | `spring-webmvc/src/main/java/org/springframework/web/servlet/i18n/LocaleChangeInterceptor.java` | 國際化 |

### 測試工具類別

| 檔案 | 路徑 | 說明 |
|------|------|------|
| `MockFilterChain` | `spring-web/src/testFixtures/java/org/springframework/web/testfixture/servlet/MockFilterChain.java` | Mock FilterChain |
| `MockFilterConfig` | `spring-web/src/testFixtures/java/org/springframework/web/testfixture/servlet/MockFilterConfig.java` | Mock FilterConfig |
| `HandlerExecutionChainTests` | `spring-webmvc/src/test/java/org/springframework/web/servlet/HandlerExecutionChainTests.java` | 執行鏈測試 |

---

## 參考資源

- [Spring Framework 官方文件 - Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Framework 官方文件 - Filters](https://docs.spring.io/spring-framework/reference/web/webmvc/filters.html)
- [Jakarta Servlet 規範](https://jakarta.ee/specifications/servlet/)
- [Spring Boot 官方文件 - Web](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html)

---

**文件版本**: 1.0
**最後更新**: 2025-11-06
**基於**: Spring Framework 原始碼分析
