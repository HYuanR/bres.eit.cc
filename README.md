# bres.eit.cc 资源站

`book.eit.cc` 的书籍数据与静态资源仓库。资源站与书站分离，便于长期扩展多个仓库/多个域名资源站。

本资源站当前收录 **6176 部 / 10817 章节**。`book.eit.cc` 全库由 `bres.eit.cc` 与 `bres2.eit.cc`～`bres10.eit.cc` 共 10 个分布式资源站组成，合计 **12289 部公版古籍 / 16945 章节**（含《四库全书》系史藏、儒藏、易藏、诗藏、集藏、子藏、艺藏、医藏、佛藏以及经史子集经典与现代公版译本），每个站点产物均控制在约 900 MB 以内并预留约 100 MB 空间。

## 源目录（git 跟踪）

```text
api/books/<bookId>.json       # 书籍清单（元数据 + 章节列表）
content/books/<bookId>/*.md   # 章节正文 Markdown
content/books/<bookId>/images/*.webp  # 可选：章节插图（统一 WebP）
assets/images/books/*.webp    # 封面（统一 WebP）
resources.json                # 书站全局配置（由资源站统一维护）
scripts/build.mjs             # 构建脚本（使用 sharp 处理图片）
scripts/optimize-images.mjs   # 将仓库内非 WebP 图片统一转换并改写引用
```

## 图片规范（全部 WebP）

- 书站阅读器支持章节 Markdown 中的标准图片语法：`![图片说明](images/foo.webp)`，前端会自动解析为资源站绝对地址并交给 zreader 渲染，支持点击放大。
- 仓库内所有封面、插图统一为 `.webp`。新增图片可先放入 `assets/images/` 或 `content/books/<bookId>/images/`，运行 `npm run optimize:images` 自动转换为 WebP 并改写清单/Markdown 引用。
- 即使源仓库中混入 PNG/JPEG/GIF/SVG，`scripts/build.mjs` 构建时也会自动转为 WebP 输出并改写 `dist/` 中的 Markdown 引用，保证线上全部为 WebP。

## 构建产物（dist/，GitHub Actions 生成并部署）

```text
site.json                     # 资源站元数据与接口路径（book-resource-site/v1）
resources.json                # 全站配置
api/books.json                # 书籍摘要目录
api/books/<bookId>.json       # 书籍清单
api/library.json              # 全部书籍清单打包（书站构建时一次请求同步元数据）
api/search-manifest.json      # 分片索引清单（含内容哈希版本号 version；本站当前 lite 39 片 / full 706 片，全库合计 lite 66 片 / full 5100 片）
api/search/lite/*.json        # 轻量索引分片（模糊/精确搜索）
api/search/full/*.json        # 全文索引分片（深度搜索，完整未压缩正文）
downloads/<bookId>.txt        # 全书 TXT
content/books/<bookId>/*.md   # 章节正文（逐章可访问）
content/books/<bookId>/images/*.webp # 章节插图
assets/images/books/*.webp    # 封面
index.html                    # 资源站落地页
```

本地构建：

```bash
npm ci
npm run build
npm run optimize:images   # 有新增非 WebP 图片时执行
```

## 多资源站约定

`book.eit.cc` 的 `config/resource-sites.json` 维护资源站列表；每个资源站遵循同一契约：

- 根目录必须有 `site.json`（`contract: book-resource-site/v1`）
- 提供书籍目录、书籍清单、章节正文、封面、下载与搜索索引路径
- 书站构建时会从各资源站拉取数据并预渲染页面；运行时搜索/封面/下载直接从资源站加载

新增资源站时，只需新建仓库按此结构托管数据，并把域名加入书站的 `config/resource-sites.json` 即可。
