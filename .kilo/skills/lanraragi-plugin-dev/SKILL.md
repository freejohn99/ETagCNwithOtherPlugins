---
name: lanraragi-plugin-dev
description: LANraragi（LRR）刮削插件开发与调试速查。用于编写/修改 Perl 元数据与登录插件（ETagCN/WnacgCN/PicacgCN/TitleTagsCN 等）、站点抓取与标签反查（EhTagTranslation db.text.json）、登录/cookie/token、debug 脚本，以及排查 LRR 的 arcid/搜索索引/幽灵记录问题。
---

# LANraragi 插件开发与调试

## 文件与约定
- 插件放仓库根目录，如 `WnacgCN.pm`、`WnacgLogin.pm`、`PicacgCN.pm`、`PicacgLogin.pm`、`TitleTagsCN.pm`、`ETagCN.pm`、`EHentai.pm`。
- **文件名 = package 末段**：`WnacgCN.pm` → `LANraragi::Plugin::Metadata::WnacgCN`；`WnacgLogin.pm` → `LANraragi::Plugin::Login::WnacgLogin`。LRR 按路径反推类名，不一致会被跳过。
- `plugin_info` 常用字段：`name/type/namespace/author/version/description/parameters/oneshot_arg/cooldown`。登录插件用 `type => "login"`，元数据插件用 `type => "metadata"` 且 `login_from => "<登录namespace>"`。
- 元数据插件 `get_tags` 返回 `(tags => "a, b, c", title => ..., summary => ...)`；无结果返回空。登录插件 `do_login` **只能返回 `Mojo::UserAgent`**。

## 参数与调用（高频坑）
- 数组式：`parameters => [ {type=>"string",desc=>...}, ... ]`，`get_tags($info,@params)` / `do_login(@params)` 按位置接收。
- **参数顺序必须与方法签名一致**（曾因 `plugin_info` 是「帐号,密码,API」而 `do_login` 按「API,帐号,密码」取值，导致“No email/password”）。
- 加新参数一律追加到末尾，避免已有配置错位；`default_value` 可给默认。
- 方法内先 `shift;` 去掉 invocant，再取值。

## 登录 / Cookie / Token
- LRR 每次执行元数据插件都会调用一次 `do_login`，不会缓存 UA。网络登录应在插件内用 Redis 缓存（`LANraragi::Model::Config->get_redis`，key 用域名+帐号+密码的 SHA-256，`set`+`expire`），失败静默降级。
- Picacg token 跨插件传递：登录插件把 token 写进 cookie jar（伪域名 `picacg.local`、name `picacg_token`）；元数据插件遍历 `$ua->cookie_jar->all` 按 name 取。
- **`Mojo::UserAgent::CookieJar->find` 只接受 `Mojo::URL`**（内部调 `$url->ihost`），**不支持 `find(name=>...)`**；按名字取 cookie 必须 `all` 过滤，否则报 `Can't locate object method "ihost" via package "name"`。

## 匹配流程（元数据插件）
1. `oneshot_param`（URL/ID）
2. `existing_tags` 里的 `source:` 或专用 id 标签（如 `aid:` / `picacg:`）
3. 标题数字 ID（可选）
4. 标题搜索（失败再重试：去 id/去括号，见 `search_keywords`）

搜索词生成：去前导编号与 `id-<数字>`/`aid-<数字>`；重试时再去掉所有括号（`[]【】()（）《》「」『』`）。只去掉 `id-` 保留括号，失败后再去括号。

## 站点速查
### wnacg
- 默认域名必须是 **`www.wnacg.com`**（不带 www 会报错）。
- 登录：`POST https://<domain>/users-check_login.html`，form `login_name/password`，响应 JSON `html` 含“登錄成功”。
- 搜索：`GET /search/?q=<kw>&f=_all&s=create_time_DESC&syn=yes`；首条 `div.grid div.gallary_wrap > ul.cc > li`，`div.pic_box > a` 的 `aid-(\d+)`。
- 详情：`/photos-index-page-1-aid-<aid>.html`；标题 `div.userwrap > h2`；分类/页数 `div.asTBcell.uwconn > label`（按 `：`/`:` 拆）；标签 `a.tagshow`；上传者 `div.asTBcell.uwuinfo > a > p`。
- 标签/分类可能是一个 `a/b/c` 或 `同人誌／日語` 字符串：按 `/`、`／` 拆分，逐条成为独立标签。
- 作者常出现在标签/文件名里：`[团体 (艺术家)]` 需拆成 `团队:` 与 `艺术家:`；标题最前方无圆括号的 `[名字]` 按作者/团队/艺术家都加（宁滥勿缺）。

### picacg
- API 默认 `https://picaapi.picacomic.com`；登录 JSON 字段是 **`email`**（值可为用户名/帐号）。
- 签名：`data = lc(path + time + nonce + uc(method) + apiKey)`，`signature = HMAC-SHA256(secret, data)`；`path` 无开头斜杠但**包含 query**（如 `comics/advanced-search?page=1`）。请求头需 `api-key / time / nonce / signature / authorization / app-channel / app-version / app-uuid / image-quality / app-platform / app-build-version / version / user-agent: okhttp/3.8.1` 等。
- 搜索：`POST /comics/advanced-search?page=1`（**分页从 1 开始；page=0 返回空**），body `{keyword, sort:"dd"}`。
- 详情：`GET /comics/{id}` → `data.comic`（author/chineseTeam/categories/tags/pagesCount/likesCount/updated_at/_creator.name）。
- 作者常为 `团体 (艺术家)`：拆分后分别反查 `团队/艺术家`，并保留原始名；`汉化组` 同理。
- token 读不到时提示先启用 Picacg 登录插件。

### 禁漫（JM，暂缓）
- App API 返回 `base64(AES-128-ECB)`；官方 LRR 依赖无 AES（`Net::SSLeay` 仅暴露 `EVP_get_cipherbyname`，无加解密）。可选：内置纯 Perl AES / CryptX / openssl CLI / 抓 HTML。

## 标签反查（EhTagTranslation db.text.json）
- 结构：`{data:[{namespace, frontMatters:{name}, data:{key:{name,intro}}}]}`。
- 索引：`token -> [{ns, canon:"显示名:值"}]`；对每个条目索引 **中文 name 与英文 key**；跳过 `rows`（元索引）和 `male`（按取向不参与）。
- 查询：先折叠后再精确（先简体后原文），输出规范标签。
- 命名空间优先级（窄）：`female > mixed > other > language > reclass`；`artist/group` 作为“人名类”单独处理：作者/角色/团队/标签命中时**全部加上**，并在 `作者/汉化组` 时保留原始名。
- 繁→简折叠表：空格分隔的一对一映射（如 `純纯 愛爱 華华 楽乐`），含常见日文新字体（`図图 圧压 検检 駅驿` 等）。表只用于**匹配**，不用于输出。
- 去重：名人类（`作者/艺术家/团队/汉化组`）**精确去重**（保留原文与反查名）；普通标签按繁简折叠去重。LRR 自身只做精确字符串去重，不识别繁简。
- 反查索引缓存：进程内缓存 key 要带**结构版本**（如 `path|mtime|v2`），否则升级后可能命中旧的纯字符串索引，报 `Can't use string ... as a HASH ref`。
- `decode_json` 需读取**原始字节**（`open '<'`），不要 `:encoding(UTF-8)` 后再 decode。

## LRR 内部与排障（重要）
- **arcid = 文件前 512KB 的 SHA-1**（`LANraragi/Utils/Database.pm::compute_id`）。内容相同的副本会得到同一 arcid → 库中只保留一条，副本不会单独出现；只改名不改内容也不会产生新 arcid。
- 文件内容变化导致 ID 改变时，`change_archive_id` 只重命名 Redis 哈希，**不更新搜索索引** → 新 arcid 可见但搜不到；旧 arcid 变成“幽灵”。修复：触发索引重建。
- API：
  - `/api/archives` 只返回文件存在的档案（`build_json` 会跳过 `file` 缺失者）。
  - `/api/database/backup` 返回 DB 全部条目（`arcid,filename,title,tags,stamps,thumbhash`，**不含文件路径**）。
  - 认证：`Authorization: Bearer base64(api_key)`。
- 重建：`POST /api/database/clean` → 删除 `file` 缺失的幽灵条目 + `invalidate_cache(1)` → Minion `build_stat_hashes` 全量重建 `LRR_TITLES / INDEX_* / LRR_TANKGROUPED / LRR_NEW / LRR_UNTAGGED`。等待数秒~数十秒；期间搜索可能短暂报 `Premature connection close`。
- 审计：对 S 盘每个漫画文件算前 512KB SHA-1，与 backup 的 arcid 对比：
  - S 有、DB 无 → 从未入库（需重扫/改名/上传）；
  - DB 有、S 无 → 幽灵；
  - 多个 S 文件同 arcid → 同内容副本（LRR 会合并）。
- LRR 会**缓存已加载的插件模块**：替换 `.pm` 后必须 `docker restart lanraragi`，否则仍运行旧代码。
- 上传插件后 `login_from` 指向的登录插件也必须安装并启用。

## 本仓库调试工具
- `tools/debug_wnacg.pl`、`tools/debug_picacg.pl`、`tools/debug_titletags.pl`：独立复刻插件逻辑，带 `--selftest` 与在线调试。
- `tools/docker_check_wp.pl`：容器内直接加载真实插件，调用 `do_login`/`get_tags`。
- `tools/run_etagcn_batches.py`：走 REST `/api/plugins/use` 批量跑插件。
- Windows 运行：用 `D:\Perl\5.42.3.1\portableshell.bat`（PATH 含 `c\bin`，HTTPS 才能加载 `IO::Socket::SSL`）；直接 `perl.exe` 会缺 SSL。
- 控制台编码：脚本需处理 GBK 控制台（`setup_io_encoding`：`@ARGV` 按 `Win32::GetACP()` 解码；真实终端按控制台 CP 输出，重定向/管道用 UTF-8）。
- 本地 `perl -c` 需要 LRR 桩模块：临时目录放 `LANraragi/Model/Plugins.pm`、`LANraragi/Utils/Logging.pm`、`LANraragi/Model/Config.pm`，用 `perl -I<stub> -c X.pm`。
- Windows Perl `readdir` 返回 **cp936 字节**；含非 GBK 字符的文件名会显示为 8.3 短名。需要真实名字用 PowerShell `ls -Name`（宽字符 API），比较时统一 NFC。

## 验证清单
- [ ] 所有插件/脚本 `perl -c` 通过；`--selftest` 全过。
- [ ] 登录成功；搜索命中；详情字段/标签/作者拆分正确。
- [ ] 反查：女性/混合/其他等映射正确；繁简/日文变体可折叠；多义按优先级；名人类保留原文。
- [ ] 标签逐个独立（不残留 `/` 拼接）；3P 追加 `混合:女男女3P`。
- [ ] 上传插件 + `docker restart lanraragi` 后再在 LRR 内验证。
- [ ] 入库后用 arcid 审计确认 S 与 DB 一一对应；必要时 `POST /api/database/clean` 重建索引。
