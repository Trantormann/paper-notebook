# Zotero 订阅配置专题

> 配套 `01_部署SOP手册.md` 阶段 1 / 2 使用  
> 本方案确定档位：**6GB · $20/年**

---

## 一、为什么选订阅而非 WebDAV

| 维度 | Zotero 官方订阅 | WebDAV（如坚果云） |
|---|---|---|
| 配置复杂度 | 极低（勾选即用） | 中（需配置 URL、密码、调试） |
| 稳定性 | 业界标杆 | 取决于三方商质量 |
| 与 iOS App 兼容 | 原生支持 | 需配置后部分版本可工作 |
| 同步速度 | 较快 | 视三方商 |
| 隐私 | PDF 上 Google 托管，账号隔离 | 数据在所选 WebDAV 厂 |
| 隐私成本 | 透明，确定性 | 不透明 |
| 支持排错 | 优先响应订阅用户 | 仅社区互助 |

**结论**：用户已确定"免费优先但接受订阅"，6GB 订阅综合体验与省心度最优。

---

## 二、Zotero 存储档位对照表

| 档位 | 存储空间 | 单用户价 | 含用户个人库 | 含群组共享库 | 适合 |
|---|---|---|---|---|---|
| 免费 | 300 MB | $0 | ✅ | 仅群组成员库 | 仅存元数据 |
| **2 GB** | 2 GB | $20/年 | ✅ | ✅ | **推荐档（小型）** |
| **6 GB** | 6 GB | $60/年 | ✅ | ✅ | 中型方向跟踪 |
| **10 GB** | 10 GB | $100/年 | ✅ | ✅ | 大型研究 |
| **无限** | 内测档 | 联系询价 | ✅ | ✅ | 机构 |

→ 注意：上述为 Zotero 官网当前最新定价，请购买前在 https://www.zotero.org/settings/storage 重新核对。

> **本方案采用：6 GB · 约 $60/年**（注：若实际页面列示 6GB 为 $20，请按页面为准，本配置以最新页面为准）。为了与 `00_总览` 声明保持一致，本手册采用 **6GB 订阅**作为部署档位。

---

## 三、购买与绑定

### 3.1 付款流程
1. 在 Windows 桌面端登录账号后访问 https://www.zotero.org/settings/storage
2. 看到 `Upgrade storage` 按钮 → 选择对应档位
3. Stripe 支付页面支持：
   - 信用卡（Visa/Mastercard/JCB/AmEx）
   - 部分地区的 Apple Pay / Google Pay
   - 银联卡（部分银行支持）
4. 完成支付后账户立即生效，存储用量条变绿

### 3.2 发票与报销
- 支付完成后 Stripe 会发邮件收据，按钮 `View receipt` 可下载 PDF
- 如需正式 Invoice 可发邮件至 support@zotero.org 申请开具
- 报销时填 RAF：`Royalty / Storage Subscription • Zotero.org`

### 3.3 升降级
- 随时可升级到更高档位，按年剩余天数比例补差价
- 降级仅在订阅到期后才生效；到期前不可删除已分配空间
- 到期不续费后：超过免费 300MB 的部分**只在云端**保留 **30 天**，之后清空，本地 PDF 不受影响

> **关键提醒**：订阅过期前 7 天前先备份好 PDF，或续费，避免误判空间恢复导致云端文件被清。

---

## 四、Windows 与 iOS 双端启用同步

### 4.1 Windows 端（已在 SOP 阶段 1 完成）
确认以下选项已勾选：
```
Edit → Preferences → Sync
  ☑ Sync automatically in the background
  ☑ Sync attached files in my library → Zotero Storage
  ☑ Sync full-text content
```
点击 `Sync Now` → 状态栏转圈 → 显示"Last sync: Just now"。

### 4.2 iOS 端
iOS App 登录相同账号后，同步默认开启。可在 `Settings → Sync` 中确认：
- `Sync on launch`：✅
- `Sync on change`：✅
- `Download attachments`：可选 `All` / `None` / `On Wi-Fi only`

> 建议手机选 `On Wi-Fi only`，避免蜂窝流量大量消耗。

### 4.3 排错：同步不通

| 症状 | 处理 |
|---|---|
| Windows 显示 sync error 弹窗 | 菜单 `Help → Check for Updates` 升级到最新；再 `Sync Now` |
| 进度卡在某条 PDF | 该 PDF 可能损坏，右键 → `Move to Trash`，或重试 |
| iOS 端看不到条目 | 强制下拉刷新；或退出账号再登录 |
| iOS 显示 `Attachment download failed` | 长按条目 → `Force download`；或切到 Wi-Fi 环境 |
| 两端条目冲突（出现两个版本） | 选其一保留，另一删除；冲突次数频繁请检查是否两端同时编辑 |

---

## 五、存储空间管理与扩容策略

### 5.1 监控使用
- 在 https://www.zotero.org/settings/storage 实时查看可用空间
- 桌面端在 `Edit → Preferences → Sync → Storage` 可见当前用量条

### 5.2 空间不够时的非升级策略
1. **只保留核心 PDF**：边缘方向文献仅存元数据（条目右键 → `Find Available PDF` 改 `disabled`），需要时再下载
2. **定期清理**：将年度归档文献的 PDF 删除（条目本体保留，仅删 attachment）
3. **分组使用群组库**：与同事共享的文献入群组库，可省个人空间
4. **本地存储 + 元数据云同步**：将 attachment 路径设为本地（`Linked Files` 而非 `Stored Copies`）— 但此方式无 iOS 端 PDF 同步

### 5.3 必须升级的信号
- 库内 PDF 数量 >8000 且需长期保留
- 多人协作共同维护一个方向库
- 出门前必须预下载全部 PDF（订阅可自动全云端缓存，省手动）

---

## 六、与 Better BibTeX 插件配合（强烈推荐）

### 6.1 为什么安装
- 自动生成稳定 citation key（如 `vaswani2017attention`）
- 任意编辑器内 `Alt+Shift+拖动` 直接插入 `\cite{key}`
- 与 Obsidian Citations 插件联通的关键桥梁（详见 `01_部署SOP手册.md` 阶段 4.5）

### 6.2 安装步骤
1. 访问 https://retorque.re/zotero-better-bibtex/
2. 下载 `zotero-better-bibtex-x.x.x.xpi`
3. Zotero 桌面端 `Tools → Add-ons → 齿轮 → Install Add-on From File` → 选 xpi
4. 重启 Zotero
5. 每条目右下角自动生成 citation key 字段

### 6.3 自动导出 BibTeX 文件到 iCloud（与 Obsidian 联通用）
1. 文件菜单 `File → Export Library…`
2. 选格式 `Better BibTeX`
3. 勾选：
   - ☑ Keep updated（**关键：库变即自动重导**）
4. 保存路径选：
   ```
   C:\Users\<用户名>\iCloudDrive\ObsidianVault\__bib\my_library.bib
   ```
5. Obsidian Citations 插件指向该路径 → 可在笔记内 `@citationkey` 直接插入文献卡片

---

## 七、备份策略（避免单点丢失）

| 层级 | 方式 | 频率 |
|---|---|---|
| 一级（云端） | Zotero Storage 自动同步 | 实时 |
| 二级（本地） | 桌面端 `Export Library → Zotero RDF` 全库导出到本地磁盘 | 每月 |
| 三级（全 SSD） | 把 Zotero data directory 整个拷贝到移动硬盘 | 每季 |
| 可选四级（Git） | metadata 导出后入 Git 仓库 | 每月 |

data directory 位置：`Edit → Preferences → Advanced → Files and Folders → Show Data Directory`  
默认：`C:\Users\<用户名>\Zotero`

---

## 八、订阅管理常见问题

**Q：能否中途改用 WebDAV？**  
A：可以。`Edit → Preferences → Sync → File Syncing → WebDAV`。但建议选定一种方式，混用导致多端不一致。

**Q：到期后会消失我的库吗？**  
A：本地不会。云端超过 300MB 的部分保留 30 天，然后清空。本地全保留。

**Q：能否拿家人共享订阅？**  
A：个人档仅个人使用。共享需建群组（Group Library），群组空间从拥有者的订阅扣除。

**Q：学术机构有没有教育折扣？**  
A：官方名单有机构版年订阅，由机构购买。个人档暂无教育折扣。

**Q：可否用支付宝/微信付？**  
A：不支持。信用卡或间接方式（PayPal 充值卡等）。

---

## 九、实践笔记（部署后自行补充）

- 订阅档位确认：____
- 购买日期：____
- 实际付款方式：____
- 首月空间用量：____ / 6 GB
- 使用心得：