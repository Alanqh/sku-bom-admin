# SKU 构成管理后台

硅基流动风格后台管理页面。SKU 构成不再是独立列表页，而是**嵌在某个 SKU 详情页的「商品构成」Tab 里** —— 详情页展示当前 SKU 的基本信息，该 Tab 展示「以当前 SKU 为上级」的全部构成关系，并支持在此创建、编辑、删除。

## 页面结构

自上而下：

1. **详情页头部** —— 返回按钮 + 当前 SKU 的 Code 作为标题 + sku-definition 标签
2. **基本信息卡** —— 商品类型 / 商品 Code / 商品名称（右侧「编辑」按钮，原型未实现）
3. **Tabs** —— 售卖空间 / 售卖单元 / 售卖计划 / 定价计划 / **商品构成** / 折算系数配置 / SLO 赔付规则配置
4. **商品构成面板** —— 面板标题、「新增构成」按钮、列名行、数据行、分页

除「商品构成」外的 Tab 为占位面板，提示该模块不在本次交付范围。

> 当前为演示用示例详情页：启动时自动挑选一个「下级构成数量最多」的上级 SKU 作为当前 SKU，一进页面就有内容可看。侧边栏「SKU 构成」菜单点击后会切回本详情页的商品构成 Tab（不再跳转独立页面）。

## 列顺序

`下级 SKU ID` → `下级 SKU Code` → `function` → `数量` → `创建时间` → `更新时间` → `操作`

**不再展示上级相关的任何列**（sku-definition / 上级 SKU ID / 上级 SKU Code）—— 因为上级恒等于当前详情页 SKU，每一行都相同，展示没有信息量。

## 数据模型

SKU **ID 与 Code 是同一个对象的两种属性**，不可分开编辑：选中一个 SKU，ID 和 Code 同时带入。

| 字段 | 说明 |
| --- | --- |
| `parentSkuId` / `parentSkuName` | 上级 SKU 的 ID 与 Code，始终成对 |
| `childSkuId` / `childSkuName` | 下级 SKU 的 ID 与 Code，始终成对 |
| `role` | 该下级在此组合中承担的 function |
| `qty` | 该下级在上级中的个数 |
| `createdAt` / `updatedAt` | 该条构成关系的创建 / 最近编辑时间 |

约束：

- 同一 `上级 + 下级 + function` 唯一。
- 上级与下级不能是同一个 SKU（新增时下拉候选会主动排除当前 SKU 自己）。
- 同一 SKU 的 ID 与 Code 在全表一一对应：同一个 Code 永远对应同一个 ID。

> 注：界面术语为 **Code**，但内部数据字段仍沿用 `parentSkuName` / `childSkuName` 命名，以兼容浏览器中已存在的 `localStorage` 数据，避免升级时丢失历史记录。

### sku-definition

SKU 的**类型定义**，是 SKU 自身的属性（不随构成关系变化），值由 SKU ID 稳定派生（同一 SKU ID 永远得到同一个值）。在详情页头部作为标签、在基本信息卡「商品类型」中展示。枚举值：

| 枚举值 | 说明 |
| --- | --- |
| `faas-instance-component` | FaaS 实例组件 |
| `faas-instance-type` | FaaS 实例规格 |
| `maas-batch-chat` | MaaS 批量对话 |
| `maas-fine-tune-chat` | MaaS 微调对话 |
| `maas-online-image` | MaaS 在线图像 |
| `maas-online-speech` | MaaS 在线语音 |
| `maas-online-text` | MaaS 在线文本 |
| `maas-online-video` | MaaS 在线视频 |
| `siliconflow.boost` | 加速套餐 |

标签按家族着色：`faas-*` 青色、`maas-*` 橙色、`siliconflow.*` 紫色。

## 功能

### 新增构成

- **上级 SKU 固定为当前详情页 SKU**，以只读块展示 `ID + Code`，提示「上级固定为当前 SKU，不可更换」—— 没有搜索框，也没有「更换」按钮
- **下级 SKU 通过搜索选择**：可输入 SKU ID 或 Code，下拉候选同时显示 ID 与 Code，并已排除当前 SKU 自己
- 选中后进入已选态，显示 `ID + Code`，两者一并确定，无法单独修改其中一个
- 可点「更换」重新选择
- 下拉底部支持**新建 SKU**：同时录入 ID（纯数字）与 Code，创建后直接带入
- 「function」为**下拉菜单**，预置项：`gpu` / `cpu` / `memory` / `disk` / `network` / `accelerator`
- 「数量」为正整数

### 编辑

**只能修改「function」与「数量」**。上级仍为当前 SKU（只读），下级 SKU 以只读方式展示，选择器被锁定，不提供搜索与「更换」。

### 删除

确认弹窗中展示该条构成的完整明细：上级 SKU（ID + Code）、上级 sku-definition、下级 SKU（ID + Code）、function、数量。

### 其他

- **无筛选**：面板顶部只保留「新增构成」按钮，不提供搜索框、下拉筛选与重置（v11 移除了整个筛选区）
- **SKU Code**：下级 Code 以蓝色链接样式显示，悬停提示「点击查看 SKU 详情」，点击弹出跳转提示（原型不实际跳转）
- **视图**：仅列表视图，逐行展示，无合并单元格、无树形结构
- **排序**：**默认按更新时间逆序**（默认态不显示箭头）。`下级 SKU ID` / `创建时间` / `更新时间` 三列表头可点击排序，循环为 升序 ↑ → 降序 ↓ → 取消（回默认更新时间逆序）。同值时以下级 ID 升序作为稳定次序
- **分页**：每页 10 / 20 / 50 / 200 条
- **数量**：纯数字展示，不带单位
- **持久化**：数据存于浏览器 `localStorage`（key `sku_bom_admin_v3`），刷新不丢

## 说明

纯前端单文件实现，无构建步骤、无外部依赖，数据仅保存在本地浏览器。
若要接入真实后端，将 `state.rows` 的读写替换为 API 调用即可，数据结构已分离。

注：旧版本（v1/v2）存在 `sku_bom_admin_v1` / `sku_bom_admin_v2` 下的数据会在首次加载时自动迁移并按新模型归一化。

## 在线访问

启用 GitHub Pages 后，通过仓库的 Pages 地址访问。
