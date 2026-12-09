---
name: lanraragi-venera-source
description: Venera 漫画源 venera_plugins/lanraragi.js（LANraragi 客户端插件）调试速查。用于修改该插件时排查：搜索/选项默认值、tag 点击跳转、随机排序与随机入口、缩略图 no_fallback/占位图缓存、登录与 APIKEY、标签大小写、导入与 Node harness 验证。LRR 服务端 Perl 插件请用 lanraragi-plugin-dev。
---

# Venera × LANraragi 源插件（lanraragi.js）调试速查

文件：`venera_plugins/lanraragi.js`，`class Lanraragi extends ComicSource`。
只实现客户端逻辑；服务端是 LRR 的 `/api/*`。改完务必 `node --check`。

## 版本 / 导入 / 生效
- 每次改功能 bump `version`；本地测试用「漫画源 → 使用配置文件」导入。
- **导入前先删除旧的 Lanraragi 源**：`key` 相同会报 `key already exists` 解析失败。
- 改缩略图/封面相关逻辑后要**清一次 App 图片缓存**，旧占位图可能已被缓存。
- Venera 与 VeneraX（kyosee fork）细节不同：VeneraX 详情页支持下拉刷新；VeneraX 会隐藏标签组名（见「随机标记」）。
- **不要用 PowerShell `-replace` 改 `version = "..."`**：它大小写不敏感，会连带把 `minAppVersion` 改成 `minAppversion`，导入报 `Invalid number(character 1)`。用编辑工具精确改，或 `(?m)^\s*version\s*=` 并逐行确认。

## LRR API 要点
- `baseUrl`：设置里的 `api`，去尾斜杠，缺协议补 `http://`。
- 鉴权头：`Authorization: Bearer <base64(apiKey)>`（`Convert.encodeBase64(Convert.encodeUtf8(raw))`）。不含 APIKEY 时返回 `{}`。
- `/api/search`：`filter, sortby, order, newonly, untaggedonly, groupby_tanks, start, category`；返回 `{ data, recordsFiltered, recordsTotal }`；`start` 是偏移量。
- `/api/search/random`：`filter, count, newonly, untaggedonly, groupby_tanks`（**不接受 order/start**）；返回 `{ data, recordsTotal }`（没有 `recordsFiltered`）。
- `/api/archives/{id}/metadata|files?force=false|categories`、`/api/archives/{id}/thumbnail[?page=N]`、`/api/categories`。
- 收藏 = LRR categories；评分写进 `rating:` 标签。

## 搜索选项（高频坑）
- **不要给 `search.optionList` 写 `default`**：Venera 会对 default 做 `jsonEncode`，`"title"` 变成带引号的 `"title"`，既不命中选项 key（不勾选），又把带引号的值传给 JS 导致 URL 参数错。把想要的默认项放**第一个**即可。
- App 传给 `search.load(keyword, options, page)` 的 `options` 是选项的 **value**（如 `random`），不是显示文本。
- `pick(key, def)`：去首尾引号（兼容旧版本）、按第一个 `-` 截断、空值回退默认。
- 随机排序检测：`String(order).toLowerCase() === 'random'` → 改走 `/api/search/random`，**不发送 order**（与 Mihon 实现一致）。

## tag 点击 / 跳转
- 只有 `ComicDetails.tags` 里的**值**可点击，回调 `comic.onClickTag(namespace, tag)`；`uploader`/封面不可点击。
- 返回旧格式 `{ action:'search', keyword }`，或新格式 `{ page:'search', attributes:{ text, options } }`（带 options 可预置筛选项，Random 标记用这个）。
- 无命名空间标签被合成为 `Tags` 组：点击时**不能加前缀**（`Tags:xxx` 搜不到）。
- 带空格的标签要把**整个 token** 加引号：正确 `"artist:foo bar"`，错误 `artist:"foo bar"`（LRR 会拆成两个 token）。
- `source:` 命名空间的值会转换成链接并入描述；空标签组会被删除，所以 `Source` 翻译/点击判断可清理。

## 随机入口 / 随机排序
- 服务端 random 是随机的（`rand` + `splice`），`get_archive_json_multi` 保留顺序；插件端**不要自洗牌**，直接用服务端顺序。
- 随机 URL 加时间戳 `_=<Date.now()>` 做缓存穿透（对应 Mihon 的 `FORCE_NETWORK`）。
- 随机入口只在**发现页**顶部插入（不要加到 `search.load`，否则 tag/搜索页也有）。
- 当前设计：列表加载时请求 `count=1` 拿一部**真实 arcid** 的漫画构建卡片（真实标题/封面/标签），`id` 用真实 arcid，列表与详情一致；**刷新列表**换一部。
- 详情页更新限制（App 行为，插件改不了）：
  - 封面固定用列表传入的 `widget.cover ?? comic.cover`，详情里不会换成别的封面。
  - 详情「重新加载」= 重新 `loadInfo(widget.id)`；stock Venera 无下拉刷新。
  - 无法把详情页结果反向同步到已渲染的列表项；返回列表需手动刷新。
  - 唯一可行「详情内换随机」的方案是伪 id（详情每次重随机），但封面永远是列表占位图且无法同步列表——已放弃。
- 随机标记标签：`tagsObj['随机'] = ['Lanraragi(Random)']`。
  - 原版 Venera 显示 `随机: Lanraragi(Random)`；VeneraX 隐藏组名后显示 `Lanraragi(Random)`。
  - 点击值 `Lanraragi(Random)` → `onClickTag` 返回随机搜索 target（空关键词 + `order=random`）。

## 缩略图（no thumbnail 的根因）
- LRR 在缩略图不存在时默认返回 `public/img/noThumb.png`（HTTP 200，固定 **55876 字节** PNG）；Venera 会把占位图当有效图片缓存，且缓存命中后不再请求 → 永久 no thumbnail。
- `onThumbnailLoad(url)`（同步）给 URL 加 `no_fallback=true`：LRR 改为返回 202 并投递 minion 任务生成缩略图。
- 再用 `onResponse` 校验字节：只接受 JPEG/JXL/GIF/WebP/非占位 PNG；命中占位 PNG（55876）或 202 JSON 时返回 `null`，让 Venera 判失败并**跳过缓存**，下次加载即可拿到真图。
- `onResponse` 入参是 `ArrayBuffer`，用 `new Uint8Array(buffer)` 检查 magic；返回原 buffer 或 `null`。
- 缩略图是 jpg/jxl，正常不会是 PNG；用「PNG 且长度 55876」精确判定占位图，避免误伤。
- 改完让用户清图片缓存；已被缓存的旧占位图插件无法清除。
- 详情页预览 `loadThumbnails(id)` 若用伪 id 会请求 `/metadata` 返回 400；现在入口用真实 arcid，无此问题。

## 登录 / 账户
- Venera：`isLogged => data["account"] != null`。`apply` 外层「Log in」永远进子页面，插件无法让它直接登录。
- 解决：`init()` 里直接 `saveData('account','ok')`（token 式登录），不再出现登录入口；真实鉴权只看 `apiKey`。
- 收藏/评分在 `retryZone` 里要求 `isLogged`，无 token 时插件方法自己会抛 `API token required ...`，提示清晰。
- `account.loginWithCookies.validate` 必须是**箭头函数**：Venera 以 `account.loginWithCookies.validate(...)` 调用，普通函数 `this` 指向 `loginWithCookies` 而非源实例。
- 需要「登出」= 清空 APIKEY。

## 标签大小写 / 翻译
- `comic.enableTagsTranslate: true` 且中文环境时，App 的 `TagsTranslation.translationTagWithNamespace` 会 `text.toLowerCase()`，把 `Lanraragi(Random)` 变 `lanraragi(random)`。
- LRR 标签是用户自定义的：设 `enableTagsTranslate: false`，保留原值大小写。
- 标签**组名**仍由插件 `translation` 映射经 `.ts()` 翻译（如 `artist→画师`、`随机→随机/Random`），不受影响。

## App 刷新/分页行为
- 发现页刷新 FAB → `ComicList.refresh()`：清空数据、回到第 1 页并重新 `load(1)`；`_loading[page]` 有并发保护，连续快速点可能被跳过（等当前加载结束）。
- 只有「发现（Explore）」页有刷新按钮；搜索页/分类页没有下拉刷新或刷新按钮。
- 搜索页 ComicList key = `text + options + sourceKey`，同条件重复搜索会复用列表、不一定重新请求。
- 列表页数据加载后缓存，返回详情不会重建列表项。
- `ComicList` 页码 1-based；`multiPageComicList` 返回 `maxPage` 控制是否继续加载。

## 本地验证（无需 App）
用 Node 桩跑逻辑，再做 `node --check`：
```js
globalThis.ComicSource = class {
  loadSetting(k){ return state.settings[k] }
  saveData(k,v){ state.data[k]=v }
  loadData(k){ return state.data[k] }
  deleteData(k){ delete state.data[k] }
}
globalThis.Comic = class { constructor(o){ Object.assign(this,o) } }
globalThis.ComicDetails = class { constructor(o){ Object.assign(this,o) } }
globalThis.Convert = { encodeUtf8:s=>Buffer.from(s), encodeBase64:b=>Buffer.from(b).toString('base64') }
globalThis.Network = { get: async (u,h)=>({ status:200, body:'{"data":[],"recordsFiltered":0}' }) }
globalThis.PageJumpTarget = class { constructor(o){ Object.assign(this,o) } }
eval(fs.readFileSync(path,'utf8') + ';globalThis.Lanraragi=Lanraragi')
const src = new Lanraragi()
```
重点用例：
- `search.load` 在 options 为 `['title','asc','false','false','true']`、空数组、带引号默认值三种情况下生成的 URL。
- `onClickTag('Tags','foo bar')` / `('artist','foo bar')` / `('随机','Lanraragi(Random)')`。
- `_validateThumbResponse`：下载真实 `public/img/noThumb.png` 测拒绝；JPEG magic 测通过；202 JSON 测拒绝。
- 连续两次列表 load 的随机卡 arcid 是否变化；`loadThumbnails`/`loadEp` 是否用真实 id。

## 验证清单
- [ ] `node --check` 通过；导入后版本号正确；无 `minAppversion` 之类拼写损坏。
- [ ] 标签跳转搜索能命中（含空格/命名空间）；选项默认已勾选。
- [ ] 随机排序每次请求顺序变化；发现页随机卡可刷新更换且列表/详情一致。
- [ ] 缺失缩略图在清缓存后刷新能变正常；详情预览无 400。
- [ ] 无 APIKEY 时收藏/评分有明确提示；有 APIKEY 时正常。
- [ ] 标签值保留原大小写；`随机` 标记显示为 `随机: Lanraragi(Random)`（VeneraX 为 `Lanraragi(Random)`）。
