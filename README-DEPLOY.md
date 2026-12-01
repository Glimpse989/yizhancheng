# 一盏橙 · 部署说明（GitHub + Cloudflare Pages）

站点结构是「静态前台 + Pages Functions + D1 + R2」：

| 部分 | 位置 | 作用 |
| --- | --- | --- |
| 前台页面 | `src/`（Vite 构建到 `dist/`） | 首页、作品集、作品详情、小说集、创作日志、关于、交流、约稿、发布台 |
| 预渲染页面 | `scripts/gen-seo.mjs`（构建时执行） | 给 21 个公开路由各生成一份带独立 title/description/OG/JSON-LD 的 HTML，外加 `sitemap.xml`、`robots.txt`、`_redirects` |
| 接口层 | `functions/api/[[route]].js` → `worker/app.js` | `/api/*` 全部请求：留言读写、作品读取、发布台上传与发布 |
| 数据库 | `migrations/0001_schema.sql` | `works`（作品）、`comments`（留言） |
| 图片 | R2 桶，绑定名 `IMAGES` | 发布台上传的作品图，通过 `/api/images/<key>` 直出 |

---

## 零、先说三件容易踩的事

1. **zip 不能直接拖进 Cloudflare。** Wrangler 只接受「一个文件夹」，官方拖拽上传只接受 zip 但**不会编译 `functions/` 目录**——那样传上去，留言墙和发布台会全部 502。zip 是**源码包**，要先解压。
2. **只上传 `dist/` 也不够。** 静态页面能开，但 `/api/*` 不存在，留言和发布台用不了。必须让 `functions/` 跟上去（用 Wrangler 命令行，或连 GitHub 让它自己构建）。
3. **基础依赖**：Node 18 以上、npm、git。检查：`node -v` / `git --version`。本机现在是 node v22、git 2.44，可以直接用。

---

## 一、解压并跑通本地

```powershell
# 解压后进入目录（文件夹名以你解压出来的为准）
cd "路径\manman-art"

npm install
npm run build      # 产出 dist/，同时生成 sitemap、robots、_redirects
npm run preview    # 本地预览构建结果
```

想连发布台和留言墙一起试：

```powershell
# 终端 A：本地假后端（数据存在 .accio/dev-store.json，密码默认 manman）
npm run dev:api

# 终端 B：前台，/api 自动代理到 8788
npm run dev
```

---

## 二、推到 GitHub

### 方式 A：用 gh 命令行（最快，本机已装 2.45）

```powershell
cd "路径\manman-art"

git init
git add -A
git commit -m "一盏橙：画与字的个人站"

gh auth login                    # 一次性：GitHub.com → HTTPS → 浏览器授权
gh repo create yizhancheng-site --private --source=. --remote=origin --push
```

跑完仓库就有了，地址是 `https://github.com/<你的用户名>/yizhancheng-site`。

### 方式 B：网页建仓 + 手动推

1. github.com → New repository → 名字填 `yizhancheng-site` → **不要**勾 README / .gitignore / license（否则会有冲突提交）→ Create。
2. 然后：

```powershell
cd "路径\manman-art"
git init
git add -A
git commit -m "一盏橙：画与字的个人站"
git branch -M main
git remote add origin https://github.com/<你的用户名>/yizhancheng-site.git
git push -u origin main
```

HTTPS 推送要密码时，**不能填 GitHub 登录密码**：去 GitHub → Settings → Developer settings → Personal access tokens → Fine-grained token，权限给 `Contents: Read and write`，用它当密码；或者配 SSH key 后用 `git@github.com:` 地址。

### 方式 C：全程网页版（不装 git、不用命令行）

从建仓库到上线全部在浏览器里点完，适合只想改内容、不想碰终端的情况。

1. **解压 zip**，得到一个 `manman-art` 文件夹（名字以解压结果为准）。等会儿要拖的是**它里面的内容**，不是它本身——否则仓库里会多出一层 `manman-art/`，Cloudflare 找不到根目录的 `package.json`，构建必然失败。
2. 打开解压出来的文件夹，**把 `dist` 文件夹先删掉或排除**。`dist` 是构建产物，Cloudflare 会自己生成；网页上传不读 `.gitignore`，拖进去会白占仓库。（`dist` 有 36 个文件，去掉后是 59 个。）
3. github.com → 右上角 **+ → New repository** → 名字填 `yizhancheng-site` → 选 Private → **不要**勾 Add README / .gitignore / license → Create repository。
4. 新仓库页面点 **uploading an existing file**（或 **Add file → Upload files**）。
5. 把上一步文件夹里**所有内容**（`index.html`、`package.json`、`src`、`public`、`functions`、`worker`、`migrations`、`scripts` 等）一起拖进上传框。用 **Chrome / Edge**；Safari 拖文件夹经常失败。
6. 等文件列表全部出现 → 底部 Commit message 写一句 → **Commit changes**。

两条硬限制（GitHub 官方）：**单文件 ≤ 25 MiB**、**一次最多 100 个文件**。本包最大文件 287 KB、去掉 `dist` 后 59 个文件，一次拖完没问题；万一某次超了，就分两次提交（比如先拖 `src` + `public`，再拖其余）。

两个网页版的小坑：

- `.gitignore`、`.env.example` 这类点开头的文件，拖拽时可能被浏览器跳过。传完看一眼仓库根目录有没有 `.gitignore`；没有就 **Add file → Create new file**，文件名填 `.gitignore`，内容粘贴：

  ```
  node_modules
  dist
  .accio
  .env
  .env.local
  .env.*.local
  .DS_Store
  ```
- 网页上传**不会**应用 `.gitattributes` / `.gitignore` 的规则，拖进去什么就提交什么。所以别拖 `node_modules`（zip 里本来也没有）和 `dist`。

### 关于「哪些别提交」

`.gitignore` 已经挡掉 `node_modules`、`dist`、`.accio`、`.env`。所以：

- `dist/` 不会进仓库——Cloudflare 构建时会自己生成，这是对的。
- **`wrangler.toml` 可以提交**：里面的 `database_id` 不是密钥，官方推荐把它放在版本库里当配置源。真正不能进仓库的只有 `STUDIO_PASSWORD` 和 `SESSION_SECRET`（走 Secret）。
- 顺手确认一下：`git status` 里不该出现 `.env`、`.accio/`、`node_modules/`。

---

## 三、Cloudflare：建 D1 与 R2

先登录：

```powershell
npx wrangler login
```

建数据库，记下返回的 `database_id`：

```powershell
npx wrangler d1 create yizhancheng-db
```

建图片桶：

```powershell
npx wrangler r2 bucket create yizhancheng-images
```

把 `wrangler.toml.example` 复制成 `wrangler.toml`，把 id 填进去（`binding` 必须是 `DB`，代码里读的是 `env.DB`；`pages_build_output_dir` 必须是 `dist`）：

```toml
name = "yizhancheng"
pages_build_output_dir = "dist"
compatibility_date = "2024-11-01"

[[d1_databases]]
binding = "DB"
database_name = "yizhancheng-db"
database_id = "刚才返回的 id"

[[r2_buckets]]
binding = "IMAGES"
bucket_name = "yizhancheng-images"
```

建表：

```powershell
npx wrangler d1 execute yizhancheng-db --remote --file migrations/0001_schema.sql
```

### 全程网页版怎么做这一段

不装 wrangler 也能建完，只是要手抄两处值：

1. **D1**：控制台 → **Workers & Pages → D1 SQL Database → Create database**，名字填 `yizhancheng-db`。建好后页面顶部就是 `database_id`，抄下来。表结构在 D1 页面 → **Console** 标签 → 把 `migrations/0001_schema.sql` 的内容整段粘进去 → Execute。
2. **R2**：控制台 → **R2 → Create bucket**，名字填 `yizhancheng-images`（首次使用会要求绑一张卡，免费额度内不收费）。
3. **绑定**：Pages 项目 → **Settings → Bindings**（Functions 那一组）→ 加 **D1 database**，变量名必须是 `DB`，选刚才那个库；再加 **R2 bucket**，变量名必须是 `IMAGES`。Production 和 Preview 两栏都加上。
4. 绑定加完必须 **Deployments → 最近一次 → Retry deployment** 才会生效。

> 只想要「静态作品集 + 小说 + 日志」的话，D1 / R2 可以整章跳过：前台照常显示（静态内容来自 `src/content/*`），只是留言墙和发布台不可用。以后要开，再回来做。

---

## 四、部署到 Cloudflare Pages

### 方式 A：连 GitHub 自动部署（推荐，推一次发一次）

1. Cloudflare 控制台 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
2. 授权 GitHub，选中 `yizhancheng-site`。
3. 构建设置：
   - Framework preset：`Vite`（或 None）
   - Build command：`npm run build`
   - Build output directory：`dist`
   - Node 版本保持在默认的 18+ 即可
4. **Save and Deploy**。这次构建只用静态内容也能成功，地址是 `https://yizhancheng.pages.dev`。
5. **绑定二选一，不要两边同时配**：
   - 仓库里有 `wrangler.toml`（含真实 `database_id`）：绑定以文件为准，控制台对应字段会变成只读。
   - 没有 `wrangler.toml`（全程网页版就是这种情况）：用上一节「全程网页版」的第 3 步在控制台加绑定即可。
   两种都要记得：绑定加完之后 Retry 一次部署，Functions 才会拿到 `env.DB` / `env.IMAGES`。

> 如果构建报「需要 V2 build system」：项目 → Settings → Build → Build system version 选 **V2**，再重新部署一次。

### 方式 B：命令行直传（不连 GitHub，本地一敲就上线）

必须在**解压出来的项目根目录**执行（`functions/` 在同一层才会被一起上传）：

```powershell
cd "路径\manman-art"

npx wrangler login
npx wrangler pages project create yizhancheng --production-branch main

npm run build
npx wrangler pages deploy dist --project-name yizhancheng
```

以后每次改完内容，重复最后两行即可。

### 方式 C：拖拽 zip（不推荐）

控制台 → Workers & Pages → Create → Pages → Upload assets，把 zip 拖进去也行，但**不会带上 `functions/`**，留言墙和发布台会挂。只想要纯静态展示时可以这么干；否则用 A 或 B。

---

## 五、两个密码（Secret）

`/studio` 发布台要用。二选一：

```powershell
# 命令行
npx wrangler pages secret put STUDIO_PASSWORD --project-name yizhancheng
npx wrangler pages secret put SESSION_SECRET  --project-name yizhancheng
```

或者在控制台：项目 → **Settings → Variables and Secrets** → 各加一条，类型选 **Secret**（不要用明文变量）。

| 名称 | 要求 | 说明 |
| --- | --- | --- |
| `STUDIO_PASSWORD` | 自己定，建议 12 位以上 | `/studio` 的登录密码 |
| `SESSION_SECRET` | ≥ 16 字符随机串 | 给登录 Cookie 签名；换掉它 = 所有会话立刻失效 |

生成随机串：

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## 六、第一次打开发布台

1. 访问 `https://你的域名/studio`。
2. 输入 `STUDIO_PASSWORD`。
3. 上传一张作品图（8 MB 以内，建议 4:5 或 3:4，长边 1200px 左右），填标题、材料、尺寸、日期、一句话。
4. 点「发布到作品集」→ 前台立刻可见，不用重新部署。

「转草稿」会把作品从前台列表和详情接口里隐藏，数据还在。

---

## 七、换域名与 SEO 收尾

1. 项目 → **Custom domains** → 添加你的域名，按提示改 DNS。
2. **`VITE_SITE_ORIGIN` 是构建期变量**，必须在「构建之前」设好，否则 canonical 和 sitemap 里还是占位域名：
   - 连 Git 的：Settings → Variables and Secrets → 加 `VITE_SITE_ORIGIN = https://你的域名`（类型选明文 variable，不是 Secret），然后 Retry deployment。
   - 本地直传的：`$env:VITE_SITE_ORIGIN="https://你的域名"; npm run build; npx wrangler pages deploy dist --project-name yizhancheng`
3. 去 Google Search Console / Bing Webmaster 提交 `https://你的域名/sitemap.xml`。

已经做好的 SEO：21 个路由各有预渲染 HTML（title / description / canonical / og:* / twitter:* / JSON-LD），`robots.txt` 里 `/studio` 已 disallow + noindex，每张作品图有描述性 `alt`。

还没做：站内搜索、标签页、RSS；从发布台发的作品没有预渲染 HTML（由 `_redirects` 回落到 `index.html` 后浏览器渲染，Google 能执行 JS 也能收录，只是首屏 meta 是站点默认值）。

---

## 八、内容怎么更新

| 想做的事 | 在哪做 |
| --- | --- |
| 发新作品、传图 | `/studio` 发布台（写进 D1，即时生效） |
| 改静态作品的文字、加一批作品 | 改 `src/content/works.js`，重新部署 |
| 改作品分类标签 | 改 `src/content/works.js` 里的 `categories` 数组和每件作品的 `category` |
| 改创作日志 | 改 `src/content/journal.js`，重新部署 |
| 改小说（标题、简介、章节正文） | 改 `src/content/novels.js`，重新部署 |
| 改关于我、约稿价目、FAQ、礼貌约定 | 改 `src/content/site.js`，重新部署 |
| 改小说插画约稿的报价与授权 | 改 `src/pages/NovelCommissionPage.jsx` 里的 `items`、`steps`、`faqs` |
| 换掉示意用的占位作品图 | 把真图放进 `public/assets/images/`，替换同名文件或改 `works.js` 里的 `cover` |

静态内容（`src/content/*`）永远显示；数据库里的作品排在前面，同一个 slug 不会重复出现。

---

## 九、出问题怎么查

| 现象 | 大概率原因 |
| --- | --- |
| 留言发不出去、发布台提示没连上 | `functions/` 没上传（用了拖拽），或 D1 没绑成 `DB` |
| 上传图片 503 | R2 桶没绑成 `IMAGES` |
| 登录一直说密码不对 | `STUDIO_PASSWORD` 没设，或设成了明文变量而不是 Secret |
| 刷新子页面 404 | `dist/_redirects` 没上传（`npm run build` 会生成） |
| 刷新后登录状态一直掉 | `SESSION_SECRET` 在两次部署间变了 |
| 构建时报 wrangler.toml 配置冲突 | 配置文件与控制台同时配了绑定；用 wrangler.toml 当唯一来源 |
| 页面打开了但样式全无 | Build output directory 没填 `dist`，上传的是整个仓库 |

看服务端日志：项目 → **Deployments** → 某次部署 → **Functions → Real-time logs**。

---

## 十、这套站**没有**做的事（避免误判）

- **没有在线支付**。约稿页只做展示与询价（点提交会打开你的邮件客户端），不收任何款项。
- **留言没有审核后台**，直接上墙；要隐藏某条用 SQL：
  ```powershell
  npx wrangler d1 execute yizhancheng-db --remote --command "update comments set status='hidden' where id='那条留言的 id'"
  ```
- **发布台上传的图片不压缩**，建议自己先压到长边 1200px、200 KB 左右。
- **没有多管理员、没有找回密码**；忘记密码就重设 `STUDIO_PASSWORD` 再部署。
- **删除作品只能走 SQL**：`delete from works where id='...'`。
- **作品详情页的留言只属于该作品**，没有楼中楼、没有点赞。
