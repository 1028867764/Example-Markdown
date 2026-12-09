下面是 **从“最强约定”到“最强配置”** 的纵向排序。越靠上越“开箱即用、按框架规矩来”；越靠下越“自由拼装、一切自己配”。同一生态放在相邻位置。

## 约定优于配置 → 配置优于约定（纵向总榜）

| 排名 | 框架                            | 端 / 语言      | 倾向   | 一句话定位                          |
| -- | ----------------------------- | ----------- | ---- | ------------------------------ |
| 1  | Rails                         | 后端 / Ruby   | 极强约定 | 约定优于配置的“祖师爷”，全栈 CRUD 极速        |
| 2  | Django                        | 后端 / Python | 极强约定 | Python 版 Rails，ORM/Admin/鉴权全家桶 |
| 3  | Laravel                       | 后端 / PHP    | 强约定  | PHP 一体化体验代表                    |
| 4  | ThinkPHP                      | 后端 / PHP    | 强约定  | PHP MVC 框架，具有明确的目录、路由和配置约定     |
| 5  | Spring Boot                   | 后端 / Java   | 强约定  | Java 生态自动装配 + starter          |
| 6  | Angular                       | 前端 / TS     | 强约定  | 企业级全家桶，模块/DI/路由全定好             |
| 7  | Next.js / Nuxt                | 前端          | 强约定  | 文件路由 + SSR/SSG 一体化             |
| 8  | Flutter                       | 移动端 / Dart  | 强约定  | 结构、Widget、渲染、跨端构建全约定           |
| 9  | Expo                          | 移动端 / RN    | 强约定  | RN + 原生托管，零原生配置起步              |
| 10 | uni-app                       | 跨端 / Vue、JS | 强约定  | 页面结构、生命周期、跨端构建统一约定             |
| 11 | Go-Zero                       | 后端 / Go     | 强约定  | Go 里的“准全家桶”，微服务架构约定            |
| 12 | Kratos                        | 后端 / Go     | 中强约定 | 大厂级布局/DI/错误规范                  |
| 13 | NestJS                        | 后端 / Node   | 中强约定 | 类 Spring/Angular，模块 + DI       |
| 14 | Vue.js                        | 前端 / JS、TS  | 中间派  | 渐进式框架，核心简洁，生态可按需组合             |
| 15 | FastAPI                       | 后端 / Python | 中间派  | 路由/校验/文档约定，工程结构自拼              |
| 16 | Quarkus                       | 后端 / Java   | 中间派  | 云原生优化，比 Spring Boot 稍“显式”      |
| 17 | Echo                          | 后端 / Go     | 偏配置  | 比 Gin 规整一点，仍是工具集               |
| 18 | Gin                           | 后端 / Go     | 偏配置  | 轻快、贴近标准库                       |
| 19 | Fiber                         | 后端 / Go     | 偏配置  | 仿 Express，熟悉的人顺手               |
| 20 | Express                       | 后端 / Node   | 偏配置  | 极简 HTTP + 中间件                  |
| 21 | Koa                           | 后端 / Node   | 偏配置  | 更“裸”的洋葱中间件                     |
| 22 | 裸 React + Webpack             | 前端          | 强配置  | 只管 UI，路由/状态/构建全自己来             |
| 23 | 纯 React Native                | 移动端         | 强配置  | iOS/Android 原生工程自己维护           |
| 24 | Flask                         | 后端 / Python | 强配置  | 极简工具集，扩展靠自己                    |
| 25 | Axum                          | 后端 / Rust   | 强配置  | Tower 生态，显式优先                  |
| 26 | Actix Web                     | 后端 / Rust   | 强配置  | 性能强、安全、样板多                     |
| 27 | Tornado                       | 后端 / Python | 强配置  | 异步工具库，工程全自建                    |
| 28 | net/http（Go）/ 裸 Servlet（Java） | 后端          | 极强配置 | 标准库/规范，一切从零写                   |

## 按语言生态拆开看（同样是纵向）

**Python**

1. Django（强约定）
2. FastAPI（中间）
3. Flask（偏配置）
4. Tornado（强配置）

**Go**

1. Go-Zero（强约定）
2. Kratos（中强约定）
3. Echo（偏配置）
4. Gin（偏配置）
5. Fiber（偏配置）
6. net/http（极强配置）

**Java / JVM**

1. Spring Boot（强约定）
2. Quarkus（中间）
3. 裸 Servlet / JAX-RS（强配置）

**Node / 前端**

1. Angular / Next / Nuxt（强约定）
2. NestJS（中强约定）
3. Vue.js（中间派）
4. Express / Koa（偏配置）
5. 裸 React + Webpack（强配置）

**移动端**

1. Flutter / Expo / uni-app（强约定）
2. 纯 React Native（强配置）

**Ruby / PHP**

1. Rails / Laravel / ThinkPHP（强约定）
2. Sinatra / Symfony（偏配置）

**Rust**

1\. Axum / Actix Web（整体偏配置，暂无强约定全家桶）