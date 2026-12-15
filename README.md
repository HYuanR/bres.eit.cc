# bres.eit.cc 资源站

`book.eit.cc` 的书籍数据与静态资源仓库。资源站与书站分离，便于长期扩展多个仓库/多个域名资源站。

## 源目录（git 跟踪）

```text
api/books/<bookId>.json       # 书籍清单（元数据 + 章节列表）
content/books/<bookId>/*.md   # 章节正文 Markdown
assets/images/books/*.svg     # 封面
resources.json                # 书站全局配置（由资源站统一维护）
scripts/build.mjs             # 构建脚本（纯 Node，无依赖）
```

## 构建产物（dist/，GitHub Actions 生成并部署）

```text
site.json                     # 资源站元数据与接口路径（book-resource-site/v1）
resources.json                # 全站配置
api/books.json                # 书籍摘要目录
api/books/<bookId>.json       # 书籍清单
api/books/<bookId>/source.json # 单书章节正文打包（供书站构建时一次拉取）
api/search-index.json         # 全文搜索索引（深度搜索）
api/search-index-lite.json    # 轻量搜索索引（模糊/精确搜索）
downloads/<bookId>.txt        # 全书 TXT
content/books/<bookId>/*.md   # 章节正文（逐章可访问）
assets/images/books/*.svg     # 封面
site.json                     # 资源站元数据（book-resource-site/v1 契约）
index.html                    # 资源站落地页
```

本地构建：

```bash
node scripts/build.mjs
```

## 多资源站约定

`book.eit.cc` 的 `config/resource-sites.json` 维护资源站列表；每个资源站遵循同一契约：

- 根目录必须有 `site.json`（`contract: book-resource-site/v1`）
- 提供书籍目录、书籍清单、章节正文、封面、下载与搜索索引路径
- 书站构建时会从各资源站拉取数据并预渲染页面；运行时搜索/封面/下载直接从资源站加载

新增资源站时，只需新建仓库按此结构托管数据，并把域名加入书站的 `config/resource-sites.json` 即可。
