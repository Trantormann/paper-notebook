# 部署 SOP 手册 · 端到端安装配置全流程

> 配套 `00_总览与架构.md` 使用  
> 全程预估：60-90 分钟（含等待下载时间）  
> 目标：从零搭建可跨端、AI 驱动的论文阅读工作流

---

## 部署前准备清单

### 账号准备（5 分钟）
| 账号 | 用途 | 注册地址 |
|---|---|---|
| Zotero 账号 | PDF 库云同步 | https://www.zotero.org/user/register |
| Google 账号 | NotebookLM 登录 | https://accounts.google.com |
| Apple ID | iCloud for Windows 同步 | （已有 Apple 设备即有） |

> 验收：三个账号均可登录，密码已记录到密码管理器。

---

## 阶段 1 · Zotero 桌面端（Windows）

### 1.1 下载与安装（10 分钟）
1. 访问 https://www.zotero.org/download/
2. 下载 Windows 版安装包（`Zotero-x.x.x_setup.exe`）
3. 双击安装，建议路径含中文需评估；默认 `C:\Program Files\Zotero` 即可
4. 安装完成后启动 Zotero，出现空库界面

### 1.2 登录与同步配置
1. 顶部菜单 `Edit → Preferences`（或齿轮图标 → Preferences）
2. 切到 `Sync` 标签
3. 输入 Zotero 账号密码 → `Link Account` → `Set Up Syncing`
4. 确认以下勾选：
   - ☑ Sync automatically in the background
   - ☑ Sync attached files in my library（关键：决定 PDF 是否上云）
   - ☑ Sync full-text content（全文索引，可在库内搜索 PDF 内容）

### 1.3 偏好设置（推荐）
- `General → File Attachment Handling`：
  - 默认 attachment 存储用 Zotero Storage（订阅方案）
  - 关联 PDF 打开方式：建议 Zotero 内置 PDF reader
- `General → Quick Copy`：
  - Default Format 选 `Better BibTeX`（需后装插件）或 `BibTeX`
  - 用于在任何编辑器 Alt+Shift+拖动 直接生成引用
- `Export → Quick Copy`：可自定义清单/笔记导出格式

### 1.4 安装浏览器 Connector
1. Chrome/Edge 访问 https://www.zotero.org/download/connectors
2. 安装对应浏览器扩展（Chrome Web Store 或 Edge Add-ons）
3. 安装后浏览器右上角出现 Zotero 图标
4. 验收：打开任一论文页面（如 arXiv/IEEE/ACM）→ 图标变化为论文条目形状 → 点击 → 在 Zotero 桌面端看到新条目自动出现（含 PDF 抓取）

> 如果点 Connector 后条目无 PDF：站点可能屏蔽 PDF 抓取，可手动下载后拖到条目。

### 1.5 验收（阶段1）
- [ ] Zotero 桌面库可访问
- [ ] Connector 可一键入库含元数据 + PDF
- [ ] `Edit → Preferences → Sync` 显示已链接账号
- [ ] 库内新建一条目 → 在 https://www.zotero.org/settings/storage 看到存储用量增加

---

## 阶段 2 · Zotero iOS App

### 2.1 安装与登录（5 分钟）
1. App Store 搜索 `Zotero`（官方蓝底大写 Z 图标），开发者：Center for History and New Media
2. 安装后启动 → 点击 `Sign In` → 输入 Zotero 账号
3. 同步开始，可看到桌面端库内容

### 2.2 PDF 阅读与批注
1. 任意点开一篇含 PDF 的条目
2. 底部工具栏支持：高亮、下划线、批注、笔记、文本选择工具
3. 标注会自动保存到云端，几秒后 Windows 端打开同一 PDF 即可看到

### 2.3 离线下载
- 长按条目 → `Download Attachment` → PDF 入本地缓存（适合通勤无网环境）

### 2.4 验收（阶段2）
- [ ] iOS 端能登录同一账号看到全部库
- [ ] 在 iOS 高亮一段后 Windows 端 5 秒内出现相同标注
- [ ] 崩溃概率低；如频繁崩溃请检查 iOS 版本 ≥15.4

---

## 阶段 3 · NotebookLM 接入

### 3.1 进入平台
1. 浏览器访问 https://notebooklm.google.com
2. 用 Google 账号登录
3. 首次进入引导：可跳过，直接点击 `Create new notebook`

### 3.2 创建第一个测试 notebook（10 分钟）
1. 命名：`测试-Transformer 入门`
2. 点 `Add source` → 选择上传 PDF（或拖拽）
3. 上传 1 篇 PDF（建议 12 页以内首次验证）
4. 等数秒解析完成 → 源卡片显示"已就绪"

### 3.3 验证 AI 能力
依次跑通下列测试：
- **摘要**：点击源卡片底部 `Source guide` → 自动生成摘要
- **问答**：在底部输入框问"这篇文章的核心创新点是什么？" → 答案含脚注引用
- **翻译**：输入"用中文翻译第 3 节" → 检查译文连贯性
- **跨源**：再传 1 篇 PDF → 问"这两篇论文的方法主要区别？" → NotebookLM 可对比

### 3.4 分本策略
- 每本 ≤50 源（超出会拒绝添加）
- 按研究方向命名：`NLIS-预训练`、`CV-扩散模型`、`RL-离线学习`
- 同一主题子方向也可再分：`量量子主题-量化训练`

### 3.5 验收（阶段3）
- [ ] 能上传 PDF 并成功解析
- [ ] 全文摘要产出且含脚注引用
- [ ] 可在同一 notebook 内多源问答
- [ ] 已建立 ≥2 个主题 notebook

> 进阶：iOS Safari 同样可访问 NotebookLM Web 版（界面响应式适配）。建议加到主屏幕：分享 → 添加到主屏幕，体验近原生 App。

---

## 阶段 4 · Obsidian Windows 端

### 4.1 下载与安装（10 分钟）
1. 访问 https://obsidian.md/download → 下载 Windows 版
2. 安装到任意路径（如默认 `%LocalAppData%\Obsidian`）
3. 首次启动选择 `Create new vault`

### 4.2 关键：vault 路径必须落在 iCloud Drive
本方案选择 iCloud 免费同步路径，新建 vault 时**路径选择**：

```
C:\Users\<你的用户名>\iCloudDrive\ObsidianVault
```

> 前提：阶段 5 已完成 iCloud for Windows 安装与登录，且 iCloud Drive 已写入该路径。
> 若阶段 5 尚未完成，请先做阶段 5 再回来做 4.2。

### 4.3 创建 vault
1. 在 Obsidian 选择 `Create new vault → Choose folder`
2. 浏览到 `C:\Users\<用户名>\iCloudDrive\`，新建文件夹 `ObsidianVault`，选中
3. 点击 `Create`，vault 初始化完成（数秒）
4. 验证：资源管理器进入 `iCloudDrive\ObsidianVault` → 应看到 `.obsidian` 配置目录和若干 `.md`

### 4.4 关闭官方 Sync 提示
- Obsidian 默认会提示购买 Sync，选择 `Use iCloud` 或 `Disable sync reminders`
- 勿购买 Sync（$48/年），本方案走 iCloud 免费

### 4.5 推荐安装的最小插件集（5 分钟）
进入 `Settings → Community plugins → Browse`，搜索安装：
- **Citations**：连接 Zotero Better BibTeX 导出，直接在 Obsidian 内插件论文笔记
- **Dataview**：用类 SQL 查询笔记，构建论文清单视图
- **Templater**：快速插入论文笔记模板
- **Pandoc Reference List**（可选）：描述引用文献

> 插件路径会被 iCloud 同步，但插件本体需在每端分别启用一次。

### 4.6 验收（阶段4）
- [ ] vault 落在 `iCloudDrive\ObsidianVault` 目录
- [ ] 资源管理器可看到 vault 文件实时更新
- [ ] 测试新建一个 `.md` 笔记 → 在文件管理器即时出现

---

## 阶段 5 · iCloud for Windows 安装与配置

> 此阶段与阶段 4 关联，建议顺序：先做 5.1-5.3，再做阶段 4，再回头 5.4 验证。

### 5.1 安装（5 分钟）
1. Microsoft Store 搜索 `iCloud` 或访问 https://support.apple.com/zh-C.../icloud-for-windows
2. 安装后启动 → 输入 Apple ID + 密码
3. 首次登录可能需要双重认证（手机短信或 Apple 设备确认）

### 5.2 勾选 iCloud Drive
1. iCloud 控制面板中勾选：
   - ☑ iCloud Drive
   - ☑ Photos（可选，不影响 vault）
   - ☑ Passwords（可选）
2. 点击 `Apply` → 状态变为同步中

### 5.3 验证 iCloud Drive 可写入
1. 资源管理器侧栏出现 `iCloud Drive` 入口
2. 进入该目录，新建一文本文件 `__test_icloud.txt`
3. 等待 10-30 秒，文件图标右上角出现云图标（表示已上云）
4. 在 iPhone 设置 → Apple ID → iCloud → 管理存储 → 看到空间占用，或文件 App 中打开 iCloud Drive 看到测试文件

### 5.4 关键路径确认
- vault 路径必须为 `C:\Users\<你>\iCloudDrive\<你的目录>` 下的某个目录
- iCloud Drive 根目录有虚拟分身：`ObsidianVault` 文件夹内任何文件都会自动双向同步
- 如发现 vault 内部分 `.obsidian` 配置未同步：右键文件 → `Always keep on this device`

### 5.5 验收（阶段5）
- [ ] iCloud Drive 出现在资源管理器侧栏
- [ ] 测试文件在 iPhone 文件 App 内可见
- [ ] vault 内任意改动 → Windows 端状态栏 iCloud 转圈同步
- [ ] vault 内改动 → iPhone 端实时出现（≤30 秒延时属正常）

---

## 阶段 6 · Obsidian iOS App

### 6.1 安装与打开 vault
1. App Store 搜索 `Obsidian`（开发者：Dynalist Inc.）
2. 安装后启动 → 选择 `Open folder as vault`
3. 浏览到 iCloud Drive → `ObsidianVault` → 选择
4. vault 加载，显示与 Windows 端相同笔记

### 6.2 iOS 上启用插件
- iOS 版 Obsidian 自动同步插件代码，但需手动 `Settings → Community plugins → 启用`各插件
- Templater / Dataview 一样可用
- Citations 插件需在 iOS 端重新指向 BibTeX 文件位置（放 iCloud 内即可自动同步）

### 6.3 编辑体验优化建议
- 开启 `Settings → Editor → Default editing mode → Source mode`（移动端推荐）
- 开启 `Settings → Files & links → Default location → Same folder as current file`
- 字号建议 16-18（移动端阅读更轻松）

### 6.4 验收（阶段6）
- [ ] iOS 可打开同一 vault
- [ ] 在 iOS 改动笔记 → Windows 端出现（或反之）
- [ ] Dataview 视图可正常渲染
- [ ] Citations 插件可调用论文笔记模板

---

## 阶段 7 · 端到端联调验收

### 在 Windows 上执行一遍完整工作流
1. 浏览器打开一篇 arXiv 论文 → Connector 入库
2. 桌面端确认 PDF 已下载到条目
3. 将 PDF 拖入 NotebookLM 某主题 notebook → 生成摘要
4. 提问若干条 → 复制核心结论到 Obsidian 新建笔记
5. 在 Obsidian 套用论文笔记模板，填 yaml frontmatter

### 在 iOS 上验证同步
1. 打开 Zotero iOS → 看到刚入库条目 → 高亮一段
2. 打开 NotebookLM（Safari）→ 提问某段
3. 打开 Obsidian iOS → 看到 Windows 端新建的论文笔记
4. 在 iOS 端补充一句自己想法 → Windows 端出现更新

### 最终验收清单（全部勾选即视为部署完成）
- [ ] Zotero：Windows 入库，iOS 5 秒内出现条目
- [ ] Zotero：iOS 标注，Windows 端 PDF 同步标注
- [ ] NotebookLM：双端浏览器均可访问，跨源问答正常
- [ ] Obsidian：Windows 改动，iOS 30 秒内同步
- [ ] Obsidian：iOS 改动，Windows 端同步
- [ ] 阶段间无数据丢失
- [ ] 全部账号密码已存到密码管理器
- [ ] 已建立至少 2 个 NotebookLM 主题本 + 5 篇 Obsidian 论文笔记

---

## 阶段 8 · 常见问题与排错

### Zotero
| 症状 | 处理 |
|---|---|
| Connector 不抓 PDF | 改用 arXiv 等开放源；或手动下载拖入条目 |
| 同步冲突弹窗 | 选 `Pull from server` 覆盖本地，再 `Push` |
| iOS 端 PDF 无法下载 | Library → 长按条目 → `Download Attachment` |
| 存储已用满 | 进入 https://www.zotero.org/settings/storage 清理大 PDF |

### NotebookLM
| 症状 | 处理 |
|---|---|
| PDF 解析失败 | 用 Adobe Acrobat 或浏览器打印 → 重新保存后再传 |
| 50 源上限 | 按研究方向拆分多本 |
| 中文论文摘要失真 | 改用 prompt：`用中文总结，保留原文术语在引用括号内` |

### Obsidian + iCloud
| 症状 | 处理 |
|---|---|
| 文件图标一直转圈不上云 | 在 iCloud 控制面板"暂停 → 继续"；或检查 Apple ID 网络 |
| iOS vault 显示空 | 确保 iCloud Drive 在 iOS 设置中已开启 Obsidian 目录 |
| 改动被冲突覆盖 | 同时只在一端编辑；切换前 `Ctrl+S` 确保保存 |
| 图谱渲染慢 | 关闭 `.obsidian` 内 `graph.json` 的 `collapse-filter` |

### iCloud 同步延迟
- 默认上传小文件 5-30 秒；大文件 1-2 分钟；网络差时数小时
- 如发现内容断更：iCloud 控制面板 → `Sign out` → 再登录一次

---

## 部署后建议

- **第 1 周**：只跑核心流程，不装新插件，熟悉手感
- **第 2 周**：开始引入论文笔记模板，建立第一篇真正"完整沉淀"的笔记
- **第 1 个月末**：评估是否启用 Citations 插件联通 Zotero
- **第 3 个月**：评估是否需要引入图谱视图、Dataview 查询页面

---

## 实践笔记（部署后自行补充）

> 在此处记录你部署时遇到的真实问题、踩坑、个性化调整：
- 部署日期：____
- 实际耗时：____
- 踩坑记录：
- 个性化调整：