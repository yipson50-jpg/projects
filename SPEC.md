# 个人记账 PWA 应用规格说明

## 1. 项目概述

- **项目名称**: 轻记账 (LightLedger)
- **项目类型**: 渐进式 Web 应用 (PWA)
- **核心功能**: 本地优先的个人收支记账工具，支持 OCR 截图识别、预算管理、数据可视化
- **目标用户**: 个人用户，需要简单、直观、隐私安全的记账体验

## 2. 技术栈

- **前端**: 纯 HTML5 + CSS3 + JavaScript (ES6+)
- **数据存储**: IndexedDB (Dexie.js 封装)
- **图表**: Chart.js 4.x (CDN)
- **OCR**: Tesseract.js 5.x (CDN)
- **PWA**: Service Worker + Web App Manifest
- **图标生成**: Canvas API 动态生成

## 3. 数据模型

### 3.1 记录结构 (Record)
```javascript
{
  id: string,           // UUID
  amount: number,       // 金额（正数）
  type: 'income' | 'expense',
  category: string,     // 分类名称
  date: string,         // ISO 日期时间
  note: string,         // 备注
  isOverBudget: boolean // 是否超预算
}
```

### 3.2 分类结构 (Category)
```javascript
{
  id: string,
  name: string,
  icon: string,         // Emoji 或图标名
  isBuiltin: boolean    // 内置分类不可删除
}
```

### 3.3 预算结构 (Budget)
```javascript
{
  daily: number | null,  // 每日限额（null 表示不限）
  monthly: number | null  // 每月限额（null 表示不限）
}
```

## 4. 预置数据

### 4.1 内置分类
| 分类 | 图标 |
|------|------|
| 餐饮 | 🍜 |
| 交通 | 🚗 |
| 购物 | 🛒 |
| 娱乐 | 🎮 |
| 居住 | 🏠 |
| 其他 | 📦 |

### 4.2 默认预算
- 每日限额: 未设置 (null)
- 每月限额: 未设置 (null)

## 5. 功能清单

### 5.1 核心功能
- [x] 添加收支记录
- [x] 编辑收支记录
- [x] 删除收支记录（带撤销）
- [x] 撤销恢复（30秒内）
- [x] 记录筛选（日期范围、分类、类型）
- [x] 分页加载

### 5.2 预算功能
- [x] 设置每日/每月预算
- [x] 实时超支检测
- [x] 超支弹窗提醒
- [x] 预算剩余进度条展示

### 5.3 统计功能
- [x] 今日概览卡片
- [x] 本月概览卡片
- [x] 近30天趋势图
- [x] 分类占比环形图

### 5.4 OCR 功能
- [x] 拍照上传
- [x] 相册选择
- [x] 本地 OCR 识别
- [x] 识别进度显示
- [x] 智能金额提取
- [x] 手动框选备选
- [x] 超时降级提示

### 5.5 数据管理
- [x] CSV 导出
- [x] CSV 导入（校验去重）
- [x] 分类增删改

### 5.6 PWA 功能
- [x] Web App Manifest
- [x] Service Worker 缓存
- [x] 离线支持
- [x] 安装提示
- [x] 启动画面

## 6. UI/UX 设计规范

### 6.1 视觉风格
- **设计语言**: 新拟态 + 柔和卡片
- **主色调**: #4F46E5 (Indigo)
- **辅助色**: #10B981 (Emerald/收入), #EF4444 (Red/支出)
- **背景色**: #F3F4F6 (浅灰白)
- **卡片色**: #FFFFFF
- **圆角**: 16px (卡片), 12px (按钮), 8px (输入框)

### 6.2 字体
- **主字体**: system-ui, -apple-system, sans-serif
- **数字字体**: ui-monospace, monospace

### 6.3 间距系统
- **基础单位**: 4px
- **卡片内边距**: 20px
- **元素间距**: 12px / 16px / 24px

### 6.4 动效
- **过渡时长**: 200ms / 300ms
- **缓动函数**: cubic-bezier(0.4, 0, 0.2, 1)
- **删除动画**: 向左滑出 + 淡出
- **弹窗动画**: 从底部滑入

## 7. 页面结构

### 7.1 单页应用路由
```
/ (首页)
  ├── 今日概览卡片
  ├── 本月概览卡片
  ├── 趋势图
  ├── 历史记录列表
  └── 底部导航

/add (添加记录)
  └── 表单 + OCR 入口

/edit/:id (编辑记录)

/stats (统计详情)

/settings (设置)
  ├── 预算设置
  ├── 分类管理
  ├── 数据导入/导出
  └── 关于
```

### 7.2 模态框
- 超支提醒模态框
- 删除确认模态框
- OCR 进度模态框
- 撤销 Toast

## 8. Service Worker 策略

### 8.1 缓存策略
- **App Shell**: Cache-First
- **CDN 资源 (Chart.js, Tesseract)**: Stale-While-Revalidate
- **用户数据**: 仅 IndexedDB，不缓存

### 8.2 预缓存资源
- index.html (应用本身)
- Chart.js CDN
- Tesseract.js CDN + 语言包

## 9. 验收标准

- [x] 可通过 Safari 添加到主屏幕
- [x] 离线状态下可正常打开和使用
- [x] 所有数据存储在 IndexedDB
- [x] OCR 功能可识别中文金额
- [x] 超支提醒正常工作
- [x] CSV 导入导出功能正常
- [x] 移动端适配 375px - 428px 宽度
