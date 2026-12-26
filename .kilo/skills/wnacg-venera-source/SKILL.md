---
name: wnacg-venera-source
description: Venera 漫画源 venera_plugins/wnacg.js（紳士漫畫）调试速查。用于修改该插件时排查：域名/自定义域名、相册详情解析、合集章节（data-chid/目录分页/章节映射）、上传者跳转与游标分页、封面图片归一化、标签点击、收藏/登录、index.json 版本与 Node harness 验证。通用 Venera API 见 venera-plugin-dev；LANraragi 源见 lanraragi-venera-source。
---

# Venera × 紳士漫畫 源插件（wnacg.js）调试速查

文件：`venera_plugins/wnacg.js`，`class Wnacg extends ComicSource`。
只实现客户端抓取；改完务必 `node --check`，并同步 `index.json` 的 `version`。

## 版本 / 生效
- 每次改功能 bump `version`；`venera_plugins/index.json` 中 `fileName: "wnacg.js"` 的 `version` 同步。
- 不要用 PowerShell `-replace` 改 `version = "..."`：大小写不敏感会连带把 `minAppVersion` 改坏。用编辑工具精确改。
- 本地从配置文件/GitHub 导入；`key` 相同会报 `key already exists`，需先删除旧源。
- `url` 指向 `https://raw.githubusercontent.com/freejohn99/ETagCNwithOtherPlugins/master/venera_plugins/wnacg.js`；GitHub 更新需 commit+push `master`。

## 域名设置
- `baseUrl`：`domainSelection`（`0`=自定义 `domain0`，`1..N`=`Wnacg.domains`）决定；自定义默认 `wnacg.com`。
- `refreshDomains` 抓 `https://wn01.link/`，提取 `a[href]` 域名；过滤 `wn01.link/google.cn/cdn-cgi`；失败退回已有/自定义。
- 分页/章节等缓存**存相对路径**，避免切换域名后仍指向旧域名。

## 相册详情
- URL：`${baseUrl}/photos-index-page-1-aid-<aid>.html`。
- 标题 `div.userwrap > h2`；封面 `div.userwrap div.asTBcell.uwthumb > img`（`_normalizeCover` 兼容 `//`、`////`）。
- 信息 `div.asTBcell.uwconn > label`：按首个 `：`/`:` 拆成 `labelMap`（页数/章节/状态/分类），不依赖标签顺序。
- 真实标签 `div.addtags a.tagshow`；分类等多值按 `/`、`／` 拆分并去重（`_splitValues`/`_dedupe`）。
- 上传者：`div.asTBcell.uwuinfo > a`（href `/albums-user-uid-<uid>.html`），名字 `... > a > p`。
- 自建 tag 组名统一英文 key：`Uploader`、`Image Format`、`Pages`、`Chapters`、`Status`、`Categories`、`Tags`；在 `translation.zh_CN` / `zh_TW` 各自对照翻译（en 等环境 `.ts()` 自动回退英文 key）。网站抓到的值（分类/标签文本、页数等）保持原文不翻译。

## 合集 / 多章节
- 合集检测：`div.sr_compact > a[data-chid]` 存在即合集。
- 章节条目：优先 `data-chid`，否则 href 的 `(?<=-aid-)<digits>`；名称取链接文本。
- 目录分页：`photos-index-aid-<id>-page-<p>.html`；`div.f_left.paginator > a` 取最大页码（含「後頁」）。
- 并发：实测 5 并发会被站点拒绝，稳定用 **3**；失败页顺序重试 2 次；页数保护上限 200。
- 缓存：`wnacgChapterMap_<id>`（章节名→aid）、`wnacgFirstEp_<id>`（第 1 话 aid，供预览/缩略图）。
- `loadEp`：`epId` 为章节名时查 map；纯数字按 aid；`'0'`/空用 comicId；map 缺失时重建目录。
- `loadThumbnails`：合集用 `wnacgFirstEp_<id>` 预览第 1 话；`next` 即页码；分页器最大页判定末页。
- 详情描述对合集追加提示（Venera 预览只显示第 1 话，切章节用章节按钮）。

## 上传者作品页（游标分页）
- 第 1 页 `${baseUrl}/albums-user-uid-<uid>.html`。
- 下一页：`div.f_left.paginator span.next > a` → `/albums-user-uid-<uid>-cursor-<lastAid>.html`（**不是数字页码**）。
- 列表：`div.grid div.gallary_wrap > ul.cc > li`，与 `parseComic` 兼容（`div.pic_box > a`、`div.info > div.title > a`、`div.info > div.info_col`）。
- 已实现：
  - `loadInfo` 存 `wnacgUploaderPath_<name>` = href；`tags.set("Uploader", [name])`。
  - `onClickTag('Uploader', name)` → `{ action:'category', keyword:name, param:path }`。
  - `categoryComics.load` 识别 `albums-user-uid-*` → `_loadUploader`。
  - `_loadUploader`：`wnacgUploaderNext_<uid>` 存 `page→path`；缺失时从第 1 页顺序补链；第 1 页用 `param`；无 next/空结果结束。
- 原 `uploader` 字段按需保留：保留时信息区两行上传者（原行不可点击，tag 行可点击）。
- 实测 uid `41833`：第 1/2/3 页各 24 条，`maxPage` 依次 2/3/4。

## 封面 / 图片
- 封面/缩略图统一 `_normalizeCover`：`//host`、`////host` → `https://host`。
- 图片页 `${baseUrl}/photos-gallery-aid-<id>.html`；正则 `//[^"]+/[^"]+\.[^"]+` 抓取，去尾引号后归一化。
- 图片格式探测（`_detectImageFormat`）：
  - 对封面 URL 用 `Network.fetchBytes('GET', url, { range:'bytes=0-63', accept:'*/*', referer: baseUrl+'/' }, null)` 取前 64 字节，按魔数识别 JPEG/PNG/WEBP/GIF/BMP/JXL/AVIF/HEIF；失败回退 `Content-Type`。
  - 结果按 `wnacgImageFormat_<id>` 缓存；设置 `detectImageFormat`（默认开）；tag key `Image Format`（zh_CN 显示 `图片格式`，zh_TW 显示 `圖片格式`；值如 `JPEG`/`WEBP`/`PNG`）。
  - **Cloudflare Polish 注意**：`Accept: */*` 返回源格式（jpeg/png/webp 保持）；浏览器式 `Accept: image/webp,...` 会把 JPEG/PNG 转成 WebP。探测必须用 `*/*`。

## 标签点击 / 搜索
- `onClickTag`：`Uploader` → category（作品页）；其余 → `{ action:'search', keyword }`。
- 搜索：`/search/?q=<kw>&f=_all&s=create_time_DESC&syn=yes`，分页 `&p=<page>`；约 24 条/页；总数 `p.result > b`。
- 分类/排行：`albums-index-cate-<n>.html`、`albums-favorite_ranking-type-<option>`；`categoryComics.load` 按 `page` 改写 param 生成翻页 URL（1-based）。

## 收藏 / 账户
- 登录 `POST /users-check_login.html`，form `login_name/login_pass`，响应 JSON 的 `html` 含「登錄成功」。
- 收藏夹选项 `users-addfav-id-210814.html`（当前代码写死）；保存 `users-save_fav-id-<aid>.html`（`favc_id`）；删除 `users-fav_del-id-<fid>.html`。
- 收藏列表 `users-users_fav-page-<page>-c-<folder>.html.html`（注意双 `.html`）。

## 本地验证（无需 App）
通用 linkedom harness 见 `venera-plugin-dev`；wnacg 用例：
- `loadInfo('411800')`：标题/标签正常，上传者 `Mother Emperor`，`wnacgUploaderPath_Mother Emperor = /albums-user-uid-41833.html`，`Image Format = ["JPEG"]`（显示 `图片格式`）；再次调用命中 `wnacgImageFormat_411800` 缓存（0 次 fetchBytes）。
- 格式探测：`_detectImageFormat` 对 png/webp/jpg 样例分别返回 `PNG`/`WEBP`/`JPEG`。
- `onClickTag('Uploader','Mother Emperor')` → `{action:'category', param:'/albums-user-uid-41833.html'}`。
- `categoryComics.load(name, param, [], 1/2/3)` → 各 24 条、`maxPage` 递增（验证游标链/补链）。
- 合集：找一个多章 aid 验证 `chapters.size`、`wnacgFirstEp` 存在、`loadEp(章节名)` 可读。
- Node 22 可用 `NODE_USE_ENV_PROXY=1`（或 `--use-env-proxy`）让 fetch 走 `HTTP_PROXY`；也可配 undici `ProxyAgent`。

## 验证清单
- [ ] `node --check` 通过；`index.json` 版本与插件 `version` 一致。
- [ ] 单本详情标题/封面/标签/上传者正常；两种斜杠封面都归一化正确。
- [ ] 合集章节数/排序/重名后缀正确；预览=第 1 话；`loadEp` 按章节名可读。
- [ ] 上传者 tag 点击进入作品页，第 2/3 页游标翻页正确；切换域名后仍可用。
- [ ] 普通标签走搜索；分类/排行分页正常。
- [ ] `Image Format` tag（显示 `图片格式`/`圖片格式`）能显示 JPEG/WEBP/PNG；二次打开走缓存；关闭 `detectImageFormat` 后不探测。
