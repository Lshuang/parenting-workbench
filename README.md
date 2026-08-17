# 父母教育学习工作台 · Parenting Workbench

一个**手机优先**的育儿学习与家庭教育指导 Web App（PWA），覆盖 0–12 岁：

- **课程**：分龄教育（0–6 岁发展篇）、父母角色与协作、行为习惯培养、情绪管理与亲子沟通
- **资源**：总体理念、小孩快乐成长、家长情绪管理、正面管教、分龄一日作息表、分龄绘本书单、蒙氏教育清单
- **问答**：可检索的真实育儿案例库（按年龄 / 主题筛选 + 关键词搜索）
- **学堂（6–12 岁）**：分级阅读、互动练习、知识科普、益智游戏、配套评估
- 支持**离线可用（PWA）**、进度存 `localStorage`、可“添加到主屏幕”

基于 AAP 美国儿科学会指南、正面管教体系，以及《何以为父》《何以为母》亲子角色经验。

## 本地预览

```bash
cd parenting-workbench
python -m http.server 8123
# 浏览器打开 http://127.0.0.1:8123
```

## 部署到 Cloudflare Pages（推荐）

这是一个**纯静态站点**，无需构建。

1. 把本仓库推送到 GitHub。
2. 打开 [Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git](https://dash.cloudflare.com/)。
3. 选择本仓库，构建设置如下：
   - **Framework preset**: `None`
   - **Build command**: _（留空）_
   - **Build output directory**: `/` （仓库根目录即站点，因为 `index.html` 在根）
4. 点击 **Save and Deploy**。
5. （可选）在 **Custom domains** 绑定自己的域名。
6. 每次推送到主分支即自动重新部署。

> 提示：根目录直接是 `index.html`，所以输出目录填 `/`（根）。如果你的仓库把站点放在子目录，则把输出目录改成对应子目录。

## 部署到 GitHub Pages（已配置）

本项目已通过 GitHub API 启用 GitHub Pages，从 `main` 分支根目录自动发布：

- **站点地址**：https://lshuang.github.io/parenting-workbench/
- 每次推送到 `main` 即自动重新部署（无需构建）。
- 应用内资源均使用相对路径，已兼容 GitHub Pages 的子路径 `/parenting-workbench/`。

> 注意：在中国大陆，直接访问 `*.github.io` 可能被网络限制。若无法打开，请使用网络代理，或绑定自定义域名（Custom domain）并接入国内可访问的 CDN。

## PWA / Service Worker 更新注意事项

`sw.js` 使用 `ppwb-v1` 缓存（`index.html` 等）。**更新内容后请修改 `sw.js` 里的缓存名**（如 `ppwb-v2`），否则已安装 PWA 的访客可能看到旧版本，直到他们清除站点数据。
也可以改成“网络优先”策略以便立即生效——按需调整 `sw.js` 的 `fetch` 逻辑。

## 文件结构

```
parenting-workbench/
├── index.html            # 全部页面与逻辑（单文件应用）
├── manifest.webmanifest  # PWA 清单
├── sw.js                 # Service Worker（离线缓存）
└── icons/                # PWA 图标
```
