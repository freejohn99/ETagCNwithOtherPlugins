---
name: venera-plugin-dev
description: Venera 漫画源插件（venera_plugins/*.js）通用开发与调试速查。用于新增/修改任意 Venera 源插件、确认 Venera API 能力边界（标签点击/uploader 不可点）、分类与分页语义、linkedom harness、版本号与 venera_plugins/index.json。源专项见 wnacg-venera-source 与 lanraragi-venera-source。
---

# Venera 插件通用开发与调试

> 源专项技能：
> - `wnacg-venera-source`：`venera_plugins/wnacg.js`（紳士漫畫）
> - `lanraragi-venera-source`：`venera_plugins/lanraragi.js`（LANraragi 源）
> - `lanraragi-plugin-dev`：LRR 服务端 Perl 插件（非 Venera）

## 文件 / 版本 / 生效
- 插件位于 `venera_plugins/*.js`，类 `X extends ComicSource`，字段 `name/key/version/minAppVersion/url`。
- 每次改功能 bump `version`，并同步 `venera_plugins/index.json` 对应条目的 `version`（本仓库用 `fileName`，不是 `filename`）。
- `url` 指向 `https://raw.githubusercontent.com/freejohn99/ETagCNwithOtherPlugins/master/venera_plugins/<file>`；App「从 GitHub 更新」前必须 commit+push 到 `master`。
- 本地导入：`key` 相同会报 `key already exists`，先删旧源。不要用 PowerShell `-replace` 改 `version = "..."`（大小写不敏感会改坏 `minAppVersion`）。
- 改缩略图/封面逻辑后清一次 App 图片缓存（旧图可能已被缓存）。

## Venera API 关键点（决定能实现什么）
- `comic.loadInfo(id)` 返回 `new ComicDetails({title, cover, tags, description, chapters, uploader, ...})`；`tags` 是 `Map<string, string[]>`。
- **只有 tags 里的值可点击**，回调 `comic.onClickTag(namespace, tag)`；`comic.uploader` 字段不可点击，API 也没有 `onClickUploader`。
- 自建 tag 组名用英文 key（如 `Uploader`、`Image Format`、`Pages`），在 `translation.zh_CN` / `zh_TW` 里对照翻译；App 的 `.ts(sourceKey)` 按 locale 取译文、英文环境回退 key；网站抓到的标签值保持原文不翻译。
- `onClickTag` 返回：
  - 旧格式：`{ action:'search', keyword }` 或 `{ action:'category', keyword, param }`
  - 新格式：`{ page:'search', attributes:{ text, options } }`（可预置筛选项）
  - `category` → App 打开 `CategoryComicsPage` → `categoryComics.load(category=keyword, param, options, page)`，`page` 从 **1** 开始。
- `categoryComics.load` 返回 `{ comics, maxPage }`：`maxPage` 写入 `Res.subData`；返回空数组=末页；有下一页可返回 `maxPage: page + 1`；末页 `maxPage: page`。
- `comic.loadEp(comicId, epId)` → `{ images }`；`loadThumbnails(id, next)` → `{ thumbnails, next }`；`onThumbnailLoad/onImageLoad` 返回加载配置（可改 URL/headers/onResponse）。
- `Network.fetchBytes(method, url, headers, data)` 返回 `{status, headers, body: ArrayBuffer}`；可配 `Range` 只取文件头（`new Uint8Array(body)` 看魔数或读 `headers` 的 `Content-Type`），GET 时 `data` 传 `null`。`Network.get` 的 body 是字符串。
- `HtmlDocument` 是自定义绑定：`querySelector/All`、元素 `.text`、`.attributes{}`、`.dispose()`；每次用完 `dispose()`。
- QuickJS 支持：lookbehind、`Map/Set`、`matchAll`、`startsWith`、模板字符串。
- `ComicList` 页码 1-based；连续模式在末项构建时加载下一页，空页或达到 `maxPage` 即停。

## App 列表 / 刷新行为（App 侧，插件改不了）
- 发现页刷新 FAB → `ComicList.refresh()`：清空数据、回第 1 页重新 `load(1)`；连续快点可能被并发保护跳过。
- 只有发现页有刷新按钮；搜索页/分类页没有下拉刷新或刷新按钮。
- 搜索页列表 key = `text + options + sourceKey`，同条件重复搜索会复用列表、不一定重新请求。
- 列表加载后会缓存，返回详情不会重建列表项；详情结果也不会反向同步到已渲染的列表。
- VeneraX（kyosee fork）：详情页支持下拉刷新、会隐藏标签组名；stock Venera 无。

## 本地 linkedom harness（无需 App）
1. 在临时目录 `npm i linkedom`。
2. 用 `vm.runInContext` 运行插件源码，末尾追加 `globalThis.__Plugin = <Class>;` 暴露类。
3. 打桩全局：`ComicSource`（`loadSetting/loadData/saveData/deleteData`）、`Comic`/`ComicDetails`（`Object.assign`）、`Network.get`（Node fetch 返回 `{status, body}`）与 `Network.fetchBytes`（返回 `{status, headers, body: ArrayBuffer}`）、`HtmlDocument`（linkedom 包装）、`fetch/randomDouble/UI`。
4. HtmlElement 包装要点：`.text = textContent`、`.attributes` 转普通对象、`querySelectorAll` 返回**数组**。
5. 直接调用 `src.comic.loadInfo(id)`、`src.comic.onClickTag(...)`、`src.categoryComics.load(...)` 验证；语法 `node --check`。
6. Node 22 可用 `NODE_USE_ENV_PROXY=1`（或 `--use-env-proxy`）让 fetch 走 `HTTP_PROXY`；也可用 undici `ProxyAgent`。

### harness 关键桩（linkedom）
```js
class HElement {
  constructor(el) { this.el = el }
  get text() { return this.el.textContent ?? '' }
  get attributes() { const o = {}; for (const a of this.el.attributes ?? []) o[a.name] = a.value; return o }
  querySelector(s) { const r = this.el.querySelector(s); return r ? new HElement(r) : null }
  querySelectorAll(s) { return [...this.el.querySelectorAll(s)].map(e => new HElement(e)) }
  dispose() {}
}
class HtmlDocument extends HElement { constructor(h) { super(parseHTML(h).document) } }
class ComicSource {
  loadSetting(k) { return this._settings?.[k] }
  loadData(k) { return this._data?.[k] }
  saveData(k, v) { (this._data ??= {})[k] = v }
  deleteData(k) { if (this._data) delete this._data[k] }
}
class Comic { constructor(o) { Object.assign(this, o) } }
class ComicDetails { constructor(o) { Object.assign(this, o) } }
const Network = {
  async get(u, h = {}) {
    const r = await fetch(u, { headers: h })
    return { status: r.status, headers: Object.fromEntries(r.headers), body: await r.text() }
  },
  async fetchBytes(method, u, h = {}, data = null) {
    const r = await fetch(u, { method, headers: h, body: data ?? undefined })
    return { status: r.status, headers: Object.fromEntries(r.headers), body: await r.arrayBuffer() }
  },
}

// 运行：
// let code = fs.readFileSync(pluginPath, 'utf8') + '\n;globalThis.__Plugin = <Class>;'
// const ctx = vm.createContext({ console, RegExp, Map, Set, Array, Object, String, Number, Math, JSON,
//   parseInt, isNaN, Promise, ComicSource, Comic, ComicDetails, HtmlDocument, Network, fetch });
// vm.runInContext(code, ctx)
// const src = new ctx.__Plugin()
```

## 验证清单（通用）
- [ ] `node --check` 通过；`index.json` 版本与插件 `version` 一致。
- [ ] `loadInfo` 标题/封面/标签正常；标签点击命中（搜索/分类/上传者等）。
- [ ] 分类分页 1-based、`maxPage`/末页正确；空页能停止加载。
- [ ] 切换设置/域名后 URL 仍正确；必要时清图片缓存。
