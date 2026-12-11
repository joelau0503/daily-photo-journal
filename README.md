<img width="3860" height="1910" alt="PixPin_2026-12-11_16-28-38" src="https://github.com/user-attachments/assets/be7d1d7c-3973-4337-b8df-19507748ec5c" />

<img width="3860" height="1910" alt="PixPin_2026-12-11_16-31-32" src="https://github.com/user-attachments/assets/b5938c3d-ed57-40c9-ab3f-93a84c6529b4" />

<img width="3858" height="1904" alt="PixPin_2026-12-11_16-29-52" src="https://github.com/user-attachments/assets/fdade14a-2f0b-4aae-9ef2-c3ba6ace408f" />

# 每日图记

每日图记的前后端分离项目。首页提供登录入口，超级管理员登录后可以管理管理员账号和普通账号。

| 目录 | 技术 |
| --- | --- |
| `backend/` | JDK 17、Spring Boot 4.1、Spring MVC、MyBatis-Plus、Flyway、MySQL、Spring Data Redis、MinIO SDK、Maven |
| `frontend/` | Vue 3、TypeScript、Vite |
| `android/` | Kotlin、Android WebView 客户端 |

## 数据库

新部署时，在 MySQL 创建一个空数据库，把连接地址和账号配置到后端，然后启动后端。Flyway 会执行 [V1__init.sql](backend/src/main/resources/db/migration/V1__init.sql)，一次创建全部应用表，并在 `flyway_schema_history` 登记初始化结果。应用连接所用的 MySQL 账号需要有建表和添加外键的权限。

## 日记内容加密

`journal_entry.title`、`journal_entry.body` 和 `journal_tag.name` 以 AES-256-GCM 密文存入数据库，每次加密使用随机 IV，密文带 `enc:v1:` 版本前缀。直接用数据库客户端查看这三列只能看到密文；登录后由后端自动解密，接口和前端展示保持不变。

### 配置密钥

密钥只从环境变量 `JOURNAL_ENCRYPTION_KEY` 读取，必须是 32 字节随机密钥的 Base64 编码。可用以下命令生成：

```node
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

把结果写入 `backend/.env.local`：

```properties
JOURNAL_ENCRYPTION_KEY=这里填生成的Base64字符串
```

部署时直接注入同名环境变量。密钥不要提交到 Git，也不要丢失；更换或丢失后，已有日记将无法解密。建议把密钥和数据库备份分开保管。AES 密钥和盲索引 HMAC 密钥都由这个主密钥派生，不需要额外配置。

### 启动迁移与密钥校验

Flyway 完成数据库结构迁移后，后端启动时会自动执行一次可重复的数据迁移：

1. 先读取 `journal_crypto_meta` 里的密钥校验串并用当前密钥解密。校验失败会立即停止启动，不会用错密钥写入任何密文。
2. 首次运行且还没有校验串时，会先抽检库中已有密文（如果有），再写入校验串。
3. 在一个持有元数据行锁的事务里，把历史明文的标题、正文、标签名改写为密文，回填标签 `name_hash` 和标题/正文的盲索引词元。
4. 成功后写入 `data_migrated` 标记，后续启动直接跳过。中途失败会整体回滚，旧数据保持明文，可修复后重试。

新部署的空库在这一步初始化密钥校验记录。

### 搜索能力变化

- 标题和正文使用 HMAC 盲索引表 `journal_entry_keyword` 按词匹配：中文按相邻双字组合，英文和数字按整词（忽略大小写）。搜索语义是“同时包含查询中的全部词”，不再支持任意子串匹配；标点、空白和表情不参与索引。
- 附件原始文件名仍使用数据库 `LIKE` 做片段匹配（文件名不在本次加密范围）。
- 标签使用 `journal_tag.name_hash` 做等值查询和 `(entry_id, name_hash)` 唯一约束，标签筛选与同篇去重能力保持不变；标签建议改为在应用层解密后去重、排序。
- 数据库不能再对标题、正文、标签名做 `LIKE`、排序或明文唯一索引。日记列表仍按日期和 ID 排序，不受影响。
- 列表摘要改为读取密文正文后在应用层解密并截取前 160 个字符，单页传输的正文数据量会略增。
- 账号显示名、附件原始文件名不在加密范围内，仍按明文存储。
- 盲索引只隐藏原文，不隐藏等值关系：数据库仍能看出不同日记是否包含相同词元、是否使用相同标签。这是按词搜索和标签唯一约束的固有折中。

## 初始化超级管理员

**仅新库或没有超级管理员的数据库需要初始化。** 后端启动时只在库中不存在 `role = 'SUPERADMIN'` 的账号时创建超级管理员；数据库唯一索引保证超级管理员最多一个。

1. 默认登录名为 `superadmin`，默认初始密码为 `123456`，首次登录必须先修改密码。需要覆盖默认密码时，在 `backend/.env.local` 设置明文密码，不加引号，密码须为 6–64 个字符：

   ```properties
   JOURNAL_BOOTSTRAP_SUPERADMIN_PASSWORD=你的初始密码
   ```

2. 启动后端。Flyway 会自动完成数据库迁移，然后创建超级管理员并强制首次改密。
3. 登录成功后可以删掉本地配置中的密码变量；再次启动不会重建已有的超级管理员。

角色与权限：

- **SUPERADMIN**：全库唯一的超级管理员。可以创建普通管理员和普通用户，查看和管理所有账号与日记，并设置普通管理员的权限开关。
- **ADMIN**：普通管理员，默认只能访问自己的资料和日记。由超级管理员按需开启「可修改普通用户资料」和「可查看普通用户日记」两个开关；关闭时对普通用户没有任何越权能力，也不能管理其他管理员。
- **USER**：普通用户，只能访问自己的资料和日记。

超级管理员不能被删除、降级或替换；普通管理员不能编辑超级管理员。新建和重置后的账号使用 `123456`，登录后需立即修改密码。改密、重置和停用会使该账号的旧会话立即失效；角色和权限开关每次请求都会重新从数据库读取，因此修改后即时生效。登录会话以不透明令牌保存在 Redis 中，空闲 30 分钟自动过期，访问时滑动续期；服务重启或多实例部署不会丢失登录态。

## 本地启动

需要 JDK 17、Maven 3.6.3+ 和 Node.js 20.19.x+（20 系列）或 22.12+。用 `mvn -v` 确认 Maven 使用 JDK 17。

先按下文配置局域网服务。在仓库根目录打开两个终端，终端一启动后端。

```sh
cd backend
mvn spring-boot:run
```

终端二启动前端。在 Windows PowerShell 中可使用 `npm.cmd`。

```sh
cd frontend
npm ci
npm run dev
```

打开 [http://127.0.0.1:5173](http://127.0.0.1:5173)。Vite 默认将 `/api` 代理到 `http://127.0.0.1:8088`。

### 启动 Redis

登录会话保存在 Redis。本机没有 Redis 时，可在仓库根目录用 Docker Compose 启动：

```sh
docker compose up -d redis
```

默认监听 `127.0.0.1:6379`，数据保存在 `redis-data` 卷中。已连接局域网 Redis 时无需启动本地实例，直接在 `backend/.env.local` 中配置 `JOURNAL_REDIS_HOST`、`JOURNAL_REDIS_PORT`、`JOURNAL_REDIS_PASSWORD` 即可。会话空闲过期时间由 `JOURNAL_SESSION_TTL` 控制（默认 `30m`，访问时自动续期）。

## 后端架构

请求按 `Controller → Service → Mapper → 数据库` 流转：

- `controller`：定义 HTTP 接口，处理请求和响应，不直接访问数据库。
- `service`：处理业务逻辑，通过 Mapper 读写数据。
- `mapper`：定义数据访问接口，由 MyBatis-Plus 扫描并生成实现。账号相关 SQL 由 `UserMapper` 定义。

## 图文日记

账号、图记和照片的新 ID 均由后端的 MyBatis-Plus `IdentifierGenerator` 分配，不改已有 ID。API 以字符串传输 ID。多实例部署时，每个同时运行的后端应配置不同的 `JOURNAL_ID_WORKER_ID` 和 `JOURNAL_ID_DATACENTER_ID` 组合，两个值均为 0–31。

登录进入独立工作台，可按日期创建、浏览图文日记。选择照片后会显示预览与数量，保存时才上传。管理员可以查看所有记录和作者，普通用户只能查看自己的记录。列表、详情和照片读取都由后端检查权限。每篇日记最多 6 个附件，支持任意文件类型。单个文件和附件总量上限均为 1 GB（1,073,741,824 字节）。详情页图片以网格排列，可点击放大查看或下载原图。浏览器支持的音频和视频可以在详情页播放；无法播放的格式仍可按原文件名下载。

列表按词搜索标题和正文，并可用片段搜索附件原始文件名，可与标签及年月日组合筛选。新建或编辑时用逗号分隔标签，每篇可添加 8 个，标签会显示在列表和详情。

日记支持编辑日期、标题、正文、标签、附件和封面。编辑器会将未完成的文字、日期、标签、保留附件及封面草稿按账号保存到浏览器，附件文件本身不会存入草稿，返回后需重新选择上传。工作台新增按月份浏览图片的相册入口。工作台显示实际创建时间，保存编辑后显示「已编辑」及最后编辑时间。删除会移入回收站，可以恢复，也可永久删除。管理员可在回收站管理全部账号的日记，普通用户只管理自己的记录。永久删除会先清理 MinIO 对象；对象删除失败时，日记仍留在回收站，可稍后重试。

### 本版功能验收

- **时光日历**。点有圆点的日期查看当天图记。选一个过去的日期并点击「补记这一天」，确认编辑器预填了该日期。保存后回到月历检查圆点和当天列表。
- **时光相册和回忆**。在相册输入年份、选择月份后查看照片。为去年同月同日创建带封面的图记，在月历「往年今日」中选择对应参考日期，确认卡片可打开原图记。历史照片推荐选取参考日期至少一个月前的自有照片。
- **心情和生活统计**。同一天保存两篇不同心情的图记，再查看记录天数、篇数、照片数、月度分布和指定心情的逐月趋势。连记从今天往前算，今天尚未记录时从昨天算。同日多篇算一个记录日，心情按篇统计，回收站记录不纳入。
- **地点、天气和正文**。分别手填地点和天气。保存后在详情中查看，也可以刷新页面验证草稿恢复。正文按纯文本显示，旧日记保留原文。

### 客户端 API

| 用途 | 请求 |
| --- | --- |
| 当月有记录的日期 | `GET /api/journal/entries/calendar?year=2026&month=12` |
| 个人同月同日回忆 | `GET /api/journal/entries/memories?date=2026-12-10&page=1` |
| 个人历史照片推荐 | `GET /api/journal/entries/memory-photos?date=2026-12-10` |
| 指定年月的相册 | `GET /api/journal/entries/album?page=1&year=2026&month=12` |
| 个人统计 | `GET /api/journal/entries/stats?year=2026&through=2026-12-10` |

新增查询沿用现有登录会话和 JSON 响应。新建及编辑的 multipart 表单可传 `mood`、`locationName`、`weatherText`。地点和天气可以分别填写，各支持最多 100 个字符。编辑时提交空字符串会清除对应字段，省略字段会保留现有值。

照片使用已配置的 MinIO 私有桶，桶需提前创建，应用账号需要读取、写入及删除对象的权限（删除对象用于清理失败上传和永久删除）。不要给桶设置匿名读取权限；前端经后端接口读取照片。如果有反向代理，将上传请求体上限设为至少 1100 MiB，并按网络速度设置上传超时。上传在服务器临时目录落盘，请为并发请求保留足够磁盘空间。

## 连接局域网服务

在 `backend/` 下把 `.env.example` 复制为 `.env.local` 并填入连接凭据（已有 `.env.local` 则不用复制）。此文件不会提交到 Git；部署时也可以直接注入同名环境变量。

从 IDE 或命令行启动时，工作目录可为项目根目录或 `backend/`：两种方式都能读取 `backend/.env.local`。如果当前工作目录还存在另一份 `.env.local`，它优先。部署到其他工作目录时，请在该目录提供 `.env.local`，或直接注入环境变量。

部署到 HTTPS 站点时设置 `JOURNAL_SESSION_COOKIE_SECURE=true`。

### 验证 MinIO 连接

在 `backend/.env.local` 中设置 `JOURNAL_MINIO_ENDPOINT`（S3 API 地址）、`JOURNAL_MINIO_ACCESS_KEY`、`JOURNAL_MINIO_SECRET_KEY`、`JOURNAL_MINIO_BUCKET`，并提前建好私有桶。可在项目根目录运行：

```powershell
mvn -f backend/pom.xml '-Dtest=MinioConnectivityTest' '-Djournal.minio.smoke=true' test
```

该命令复用应用的 MinIO 客户端配置，在 `journal/photos/` 下写一个随机名称的临时对象，校验读回内容后尝试清理该对象。普通构建默认不运行这项联调，不会访问真实 MinIO。完整业务联调可在执行 SQL 后通过「写日记 → 选照片 → 保存 → 打开详情」验证。

## 构建

- 在 `backend/` 运行 `mvn verify`，JAR 输出到 `backend/target/`。
- 在 `frontend/` 运行 `npm ci` 和 `npm run build`，静态文件输出到 `frontend/dist/`。

后续部署到服务器时，用 JDK 17 运行 JAR，由静态服务器提供 `dist/`，并将同源的 `/api/` 请求转发到后端。

## 安卓端构建与后端地址配置

安卓工程在 `android/`，应用模块为 `android/app`，包名 `com.dailyphotojournal.app`。`compileSdk` 与 `targetSdk` 均为 35，`minSdk` 为 26，当前 `versionName` 为 `3.3.0`。

APK 是 WebView 外壳：界面来自内嵌的 Vue 前端，运行时用 WebView 打开配置的后端地址，并由外壳拦截该地址下的 `/`、`/assets/`、`/app-icon.svg`、`/manifest.webmanifest` 等请求，从 APK 内置资源返回前端文件。因此设备必须能访问所配置的地址，且该地址允许明文 HTTP（清单中已启用 `android:usesCleartextTraffic="true"`）。如果后端只监听 `127.0.0.1`，或在手机不可达的内网地址上，APK 将显示空白页。

`android/app/src/main/java` 下的 Compose/Room 代码不参与编译，实际生效的是 `android/app/src/embedded` 中的 WebView 外壳。修改安卓逻辑请改 `src/embedded`。

### 修改后端地址

后端地址通过 `BuildConfig.JOURNAL_SERVER_URL` 在编译期注入，编译后固定在 APK 内，运行期无法切换。默认值为 `http://192.168.31.189:8090`。

方式一，不改文件，在 `android` 目录下构建时用 Gradle 属性覆盖：

```powershell
.\gradlew.bat assembleDebug -PjournalServerUrl=http://192.168.1.10:8088
```

方式二，直接修改 [android/app/build.gradle.kts](android/app/build.gradle.kts) 中 `providers.gradleProperty("journalServerUrl").orElse(...)` 的默认值。

修改后必须重新构建 APK，旧 APK 仍指向旧地址。

### 构建前先构建前端

`android/app` 通过 `assets.srcDir("../../frontend/dist")` 内嵌前端产物。改了前端代码后，先执行：

```powershell
cd frontend
npm run build
```

否则打进 APK 的是 `frontend/dist` 中的旧资源。首次构建或 `dist` 不存在时同样需要先执行这一步。

### 打包 Debug APK

SDK 位于 `C:\Develop\AndroidSdk`，`android/local.properties` 已配置 `sdk.dir`。Android Gradle Plugin 需要 JDK 17，构建前设置 `JAVA_HOME`：

```powershell
cd android
$env:JAVA_HOME = "C:\Develop\jdk-17.0.21.0.3"
.\gradlew.bat assembleDebug
```

若 Gradle wrapper 的发行包下载不完整导致构建失败，可用本机 Gradle 8.9 替代：

```powershell
cd android
$env:JAVA_HOME = "C:\Develop\jdk-17.0.21.0.3"
C:\Develop\AndroidBuildTools\gradle-8.9\bin\gradle.bat assembleDebug
```

产物输出到 `android\app\build\outputs\apk\debug\app-debug.apk`，可直接安装到 `minSdk` 26 及以上的设备。

### Release 构建与签名

`assembleRelease` 目前未配置 `signingConfigs`，产物未签名，不能直接安装。正式分发前需要二选一：

- 在 `android/app/build.gradle.kts` 中补充 `signingConfigs` 与 `buildTypes.release.signingConfig`，再执行 `.\gradlew.bat assembleRelease`。
- 或用 `apksigner` 对 `assembleRelease` 产出的未签名 APK 做外部签名后再分发。
