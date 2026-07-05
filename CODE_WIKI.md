# Payloader Code Wiki

> 渗透测试辅助平台 - 完整技术文档

---

## 目录

1. [项目概述](#1-项目概述)
2. [技术栈](#2-技术栈)
3. [项目架构](#3-项目架构)
4. [目录结构](#4-目录结构)
5. [核心模块详解](#5-核心模块详解)
6. [类型系统](#6-类型系统)
7. [数据层设计](#7-数据层设计)
8. [国际化系统](#8-国际化系统)
9. [主题系统](#9-主题系统)
10. [状态管理](#10-状态管理)
11. [关键功能实现](#11-关键功能实现)
12. [依赖关系](#12-依赖关系)
13. [项目运行](#13-项目运行)
14. [部署方式](#14-部署方式)

---

## 1. 项目概述

### 1.1 项目简介

**Payloader** 是一个中英双语的交互式安全载荷参考平台，面向安全研究人员、渗透测试工程师和红队成员。项目汇集了 300+ 条精心编排的攻防载荷，涵盖 Web 应用安全与内网渗透两大领域。

### 1.2 核心特性

| 特性 | 说明 |
|------|------|
| **178 条 Web 载荷** | 23 个分类 — 从经典 SQL 注入到 AI 安全 |
| **129 条内网载荷** | 11 个分类 — 信息搜集、凭据窃取、横向移动、域攻击 |
| **114 条工具命令** | Nmap、SQLMap、Burp Suite、Metasploit 等 |
| **完整攻击链** | 每条载荷包含侦察→识别→利用→后渗透步骤 |
| **WAF/EDR 绕过** | 专用绕过变体支持 |
| **语法高亮解析** | 19 种颜色标注类型 |
| **学习教程** | 概述/漏洞原理/利用方式/防御方案 |
| **中英双语** | 一键切换界面语言 |
| **暗黑/明亮模式** | 用户级主题偏好，自动保存 |
| **全局变量替换** | 定义变量后全平台自动替换 |

---

## 2. 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 19.2.0 | UI 框架 |
| TypeScript | 5.9.x | 类型安全 |
| Vite | 8.0 (beta) | 构建工具 |
| React DOM | 19.2.0 | DOM 渲染 |
| ESLint | 9.39.1 | 代码检查 |
| TypeScript ESLint | 8.48.0 | TypeScript 代码检查 |

> **零外部 UI 依赖** — 无任何 UI 库，纯手写 CSS，极致轻量。

---

## 3. 项目架构

### 3.1 整体架构图

```
┌──────────────────────────────────────────────────────────┐
│                        React App                          │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │  Header  │    │   Sidebar    │    │  MainContent  │  │
│  │  (顶栏)   │    │  (侧边栏)    │    │   (主内容)    │  │
│  └────┬─────┘    └──────┬───────┘    └───────┬───────┘  │
│       │                 │                    │          │
│       └─────────────────┼────────────────────┘          │
│                         │                               │
│              ┌──────────▼──────────┐                    │
│              │    AppContext        │                    │
│              │  (全局状态管理)      │                    │
│              └──────────┬──────────┘                    │
│                         │                               │
│    ┌────────────────────┼────────────────────┐         │
│    │                    │                    │         │
│ ┌──▼──┐          ┌──────▼──────┐       ┌─────▼─────┐   │
│ │i18n │          │  Data Layer │       │  Styles   │   │
│ │(双语)│          │ (数据层)    │       │ (样式层)  │   │
│ └─────┘          └─────────────┘       └───────────┘   │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### 3.2 架构设计原则

1. **组件化设计**：UI 拆分为独立可复用组件
2. **单向数据流**：通过 Context API 管理全局状态
3. **类型安全**：全面使用 TypeScript 类型定义
4. **数据驱动**：UI 渲染由数据结构驱动
5. **零 UI 依赖**：纯手写 CSS，无外部 UI 库

---

## 4. 目录结构

```
Payloader/
├── public/                         # 静态资源目录
│   └── .gitkeep
├── screenshots/                    # 项目截图
│   ├── 1-home.png
│   ├── 2-tutorial.png
│   ├── 3-attack-chain.png
│   ├── 4-commands.png
│   ├── 5-tools.png
│   └── 6-encoder.png
├── src/
│   ├── App.tsx                     # 入口组件 & 全局状态
│   ├── main.tsx                    # React 挂载点
│   ├── components/                 # UI 组件
│   │   ├── Header.tsx             # 顶栏组件
│   │   ├── Sidebar.tsx            # 侧边导航组件
│   │   ├── MainContent.tsx        # 主内容路由组件
│   │   ├── PayloadDetail.tsx      # 载荷详情组件
│   │   ├── ToolDetail.tsx         # 工具命令详情组件
│   │   ├── SyntaxModal.tsx        # 语法解析弹窗
│   │   └── EncodingTools.tsx      # 编解码工具组件
│   ├── data/                       # 数据层
│   │   ├── webPayloads.ts         # Web载荷数据
│   │   ├── intranetPayloads.ts    # 内网载荷数据
│   │   ├── toolCommands.ts        # 工具命令数据
│   │   └── navigation.ts          # 导航树定义
│   ├── i18n/                       # 国际化
│   │   └── index.ts               # 双语翻译系统
│   ├── types/                      # 类型定义
│   │   └── index.ts               # TypeScript 类型
│   └── styles/                     # 全局样式
│       └── global.css             # 全局样式 & 主题变量
├── index.html                      # HTML 入口
├── vite.config.ts                  # Vite 配置
├── tsconfig.json                   # TypeScript 配置
├── tsconfig.app.json               # 应用 TypeScript 配置
├── tsconfig.node.json              # Node TypeScript 配置
├── eslint.config.js                # ESLint 配置
├── package.json                    # 项目依赖
├── package-lock.json               # 依赖锁文件
├── Dockerfile                      # Docker 配置
├── .gitignore                      # Git 忽略文件
├── README.md                       # 项目说明
└── solicit.md                      # 需求征集
```

---

## 5. 核心模块详解

### 5.1 App.tsx - 应用入口与全局状态

**文件路径**: [src/App.tsx](file:///workspace/src/App.tsx)

#### 功能概述

应用的根组件，负责：
- 全局状态管理（通过 React Context）
- 主题初始化与持久化
- 语言设置与持久化
- 布局组织（Header + Sidebar + MainContent）

#### 核心类型定义

```typescript
interface AppContextType {
  globalVariables: GlobalVariable[];
  setGlobalVariables: React.Dispatch<React.SetStateAction<GlobalVariable[]>>;
  selectedPayloadId: string | null;
  setSelectedPayloadId: React.Dispatch<React.SetStateAction<string | null>>;
  selectedToolId: string | null;
  setSelectedToolId: React.Dispatch<React.SetStateAction<string | null>>;
  bypassMode: 'normal' | 'waf' | 'edr';
  setBypassMode: React.Dispatch<React.SetStateAction<'normal' | 'waf' | 'edr'>>;
  activeTab: 'payloads' | 'tools';
  setActiveTab: React.Dispatch<React.SetStateAction<'payloads' | 'tools'>>;
  theme: ThemeMode;
  setTheme: React.Dispatch<React.SetStateAction<ThemeMode>>;
  searchQuery: string;
  setSearchQuery: React.Dispatch<React.SetStateAction<string>>;
  language: Language;
  setLanguage: React.Dispatch<React.SetStateAction<Language>>;
}
```

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `App()` | 主应用组件，初始化全局状态 |
| `useAppContext()` | 自定义 Hook，获取全局上下文 |

#### 全局状态说明

| 状态 | 类型 | 说明 |
|------|------|------|
| `globalVariables` | `GlobalVariable[]` | 全局变量列表，用于 Payload 变量替换 |
| `selectedPayloadId` | `string \| null` | 当前选中的载荷 ID |
| `selectedToolId` | `string \| null` | 当前选中的工具 ID |
| `bypassMode` | `'normal' \| 'waf' \| 'edr'` | 绕过模式（标准/WAF绕过/EDR免杀） |
| `activeTab` | `'payloads' \| 'tools'` | 当前激活的标签页 |
| `theme` | `'dark' \| 'light'` | 主题模式 |
| `searchQuery` | `string` | 全局搜索查询词 |
| `language` | `'zh' \| 'en'` | 界面语言 |

#### 默认全局变量

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `TARGET_IP` | `192.168.1.100` | 目标IP地址 |
| `TARGET_DOMAIN` | `target.com` | 目标域名 |
| `ATTACKER_IP` | `10.10.14.5` | 攻击者IP |
| `USERNAME` | `admin` | 用户名 |
| `PASSWORD` | `password123` | 密码 |
| `DOMAIN` | `corp.local` | 域名 |

#### 持久化机制

- **主题**: 存储在 `localStorage` 的 `cyber-arsenal-theme` 键
- **语言**: 存储在 `localStorage` 的 `payloader-language` 键

---

### 5.2 Header.tsx - 顶栏组件

**文件路径**: [src/components/Header.tsx](file:///workspace/src/components/Header.tsx)

#### 功能概述

顶部导航栏组件，包含：
- Logo 与项目标题
- 全局搜索框
- 载荷/工具标签切换
- 语言切换按钮
- 主题切换按钮
- 编解码工具入口
- 绕过模式切换（标准/WAF/EDR）
- 全局变量面板

#### Props 接口

```typescript
interface HeaderProps {
  sidebarCollapsed: boolean;
  setSidebarCollapsed: (collapsed: boolean) => void;
}
```

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `updateVariable(key, value)` | 更新全局变量值 |
| `toggleTheme()` | 切换明暗主题 |
| `toggleLanguage()` | 切换中英文 |

#### 组件结构

```
Header
├── Header Left
│   ├── 菜单折叠按钮
│   ├── Logo
│   │   ├── 图标
│   │   ├── 标题文字
│   │   ├── 副标题
│   │   └── GitHub 链接
│   └── 搜索框
├── Header Center
│   ├── 搜索框
│   └── 标签切换器 (载荷/工具)
└── Header Right
    ├── 语言切换
    ├── 主题切换
    ├── 编解码按钮
    ├── 模式切换器 (标准/WAF/EDR)
    └── 全局变量下拉面板
```

---

### 5.3 Sidebar.tsx - 侧边导航组件

**文件路径**: [src/components/Sidebar.tsx](file:///workspace/src/components/Sidebar.tsx)

#### 功能概述

左侧树形导航栏，支持：
- 多级树形导航
- 搜索过滤与高亮
- 展开/折叠节点
- 载荷/工具分类切换

#### 子组件: TreeNode

递归渲染树形节点的组件。

```typescript
interface TreeNodeProps {
  item: NavItem;
  level: number;
  matchedIds: Set<string>;
  forceExpand: boolean;
}
```

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `TreeNode()` | 递归渲染树节点 |
| `hasDescendantMatch(item, matchedIds)` | 检查节点后代是否有搜索匹配 |
| `Sidebar()` | 侧边栏主组件 |

#### 搜索算法

搜索基于以下字段进行模糊匹配：
- 名称 (name)
- 描述 (description)
- 分类 (category)
- 子分类 (subCategory)
- 标签 (tags)
- 前置条件 (prerequisites)

---

### 5.4 MainContent.tsx - 主内容组件

**文件路径**: [src/components/MainContent.tsx](file:///workspace/src/components/MainContent.tsx)

#### 功能概述

主内容区域路由组件，根据当前状态渲染不同内容：
- 载荷详情页（选中载荷时）
- 工具详情页（选中工具时）
- 空状态提示页（未选中时）

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `MainContent()` | 主内容组件 |
| `renderContent()` | 根据状态渲染对应内容 |

#### 渲染逻辑

```
activeTab === 'payloads'
  ├── selectedPayloadId !== null → PayloadDetail
  └── selectedPayloadId === null → 空状态 (载荷提示)

activeTab === 'tools'
  ├── selectedToolId !== null → ToolDetail
  └── selectedToolId === null → 空状态 (工具提示)
```

---

### 5.5 PayloadDetail.tsx - 载荷详情组件

**文件路径**: [src/components/PayloadDetail.tsx](file:///workspace/src/components/PayloadDetail.tsx)

#### 功能概述

载荷详情展示组件，包含：
- 载荷基本信息（名称、描述、标签、分类）
- 前置条件
- 执行步骤（支持变量替换高亮）
- 攻击链可视化
- 结果分析
- 详细教程
- 语法解析弹窗
- 一键复制功能

#### Props 接口

```typescript
interface PayloadDetailProps {
  payloadId: string;
}
```

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `replaceVariables(text)` | 替换命令中的全局变量 |
| `renderCommandWithHighlights(command)` | 渲染带变量高亮的命令 |
| `copyToClipboard(text, index)` | 复制单条命令到剪贴板 |
| `copyAllCommands()` | 复制全部命令 |
| `getExecutionItems()` | 根据绕过模式获取执行步骤 |
| `getDifficultyColor(difficulty)` | 获取难度等级颜色 |

#### 标签页系统

| 标签页 | 说明 |
|--------|------|
| `execution` | 执行命令列表 |
| `chain` | 攻击链可视化 |
| `analysis` | 结果分析 & OpSec提示 & 参考资料 |
| `tutorial` | 详细教程（概述/漏洞原理/利用方法/防御措施） |

#### 攻击链可视化

以节点流程图形式展示攻击步骤，每个节点包含：
- 步骤编号
- 平台标识（全平台/Windows/Linux）
- 步骤标题
- 步骤描述
- 命令预览
- 复制按钮
- 语法解析按钮

---

### 5.6 ToolDetail.tsx - 工具详情组件

**文件路径**: [src/components/ToolDetail.tsx](file:///workspace/src/components/ToolDetail.tsx)

#### 功能概述

工具命令详情展示组件，包含：
- 工具基本信息
- 安装方法
- 常用命令列表
- 语法解析
- 参考资料

#### Props 接口

```typescript
interface ToolDetailProps {
  toolId: string;
}
```

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `replaceVariables(text)` | 替换命令中的全局变量 |
| `copyToClipboard(text, index)` | 复制命令到剪贴板 |

---

### 5.7 SyntaxModal.tsx - 语法解析弹窗

**文件路径**: [src/components/SyntaxModal.tsx](file:///workspace/src/components/SyntaxModal.tsx)

#### 功能概述

命令语法解析弹窗，将命令拆分为多个语法部分，每种类型用不同颜色标识。

#### Props 接口

```typescript
interface SyntaxModalProps {
  syntax: SyntaxPart[];
  title: I18nText;
  onClose: () => void;
}
```

#### 语法类型颜色映射

共支持 19 种语法类型，分为三大类：

**基础语法类**:
| 类型 | 颜色 | 说明 |
|------|------|------|
| `command` | 青色 | 命令 |
| `parameter` | 橙色 | 参数 |
| `value` | 绿色 | 值 |
| `operator` | 粉色 | 操作符 |
| `variable` | 黄色 | 变量 |

**Web安全类**:
| 类型 | 颜色 | 说明 |
|------|------|------|
| `header` | 橙色 | HTTP头 |
| `method` | 深橙色 | 方法 |
| `domain` | 青色 | 域名 |
| `path` | 黄绿色 | 路径 |
| `tag` | 紫色 | 标签 |
| `json` | 蓝绿色 | JSON |

**编码与技术类**:
| 类型 | 颜色 | 说明 |
|------|------|------|
| `encoding` | 金黄色 | 编码 |
| `technique` | 蓝紫色 | 技术 |
| `format` | 粉红色 | 格式 |
| `function` | 青色 | 函数 |
| `keyword` | 橙色 | 关键字 |
| `concept` | 淡紫色 | 概念 |
| `char` | 青绿色 | 字符 |
| `tool-mode` | 浅橙色 | 工具模式 |

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `getTypeColor(type)` | 获取语法类型对应的颜色 |
| `getTypeName(type)` | 获取语法类型的本地化名称 |

---

### 5.8 EncodingTools.tsx - 编解码工具组件

**文件路径**: [src/components/EncodingTools.tsx](file:///workspace/src/components/EncodingTools.tsx)

#### 功能概述

内置智能编解码器，支持 6 种编码格式互转。

#### 支持的编码类型

| 类型 | ID | 说明 |
|------|-----|------|
| URL 编码 | `url` | URL编码/解码 |
| Base64 | `base64` | Base64编码/解码 |
| Hex 十六进制 | `hex` | 十六进制编码/解码 |
| HTML 实体 | `html` | HTML实体编码/解码 |
| Unicode | `unicode` | Unicode编码/解码 |
| JWT 解码 | `jwt` | JWT Token解析（仅解码） |

#### 核心函数

| 函数名 | 说明 |
|--------|------|
| `encode()` | 执行编码操作 |
| `decode()` | 执行解码操作 |
| `swapInputOutput()` | 交换输入输出 |
| `copyToClipboard()` | 复制输出结果 |
| `clearAll()` | 清空所有内容 |

#### 编码实现细节

| 编码类型 | 编码方法 | 解码方法 |
|----------|----------|----------|
| URL | `encodeURIComponent()` | `decodeURIComponent()` |
| Base64 | `btoa(unescape(encodeURIComponent()))` | `decodeURIComponent(escape(atob()))` |
| Hex | `TextEncoder` + 十六进制转换 | 正则匹配 + `TextDecoder` |
| HTML | 字符替换法 | `textarea.innerHTML` 技巧 |
| Unicode | `charCodeAt()` + `\uXXXX` 格式 | 正则替换 + `String.fromCharCode()` |
| JWT | 不支持编码 | `atob()` 解析 Header 和 Payload |

---

## 6. 类型系统

**文件路径**: [src/types/index.ts](file:///workspace/src/types/index.ts)

### 6.1 核心类型定义

#### I18nText - 双语文本类型

```typescript
type I18nText = string | { zh: string; en: string };
```

支持两种形式：
- 纯字符串（视为中文）
- `{ zh: string, en: string }` 对象（双语）

#### PayloadItem - 载荷项

```typescript
interface PayloadItem {
  id: string;
  name: I18nText;
  description: I18nText;
  category: I18nText;
  subCategory?: I18nText;
  tags: string[];
  prerequisites?: I18nText[];
  execution: PayloadExecution[];
  analysis?: I18nText;
  opsecTips?: I18nText[];
  wafBypass?: PayloadExecution[];
  edrBypass?: PayloadExecution[];
  references?: string[];
  tutorial?: TutorialContent;
}
```

#### PayloadExecution - 执行步骤

```typescript
interface PayloadExecution {
  title: I18nText;
  command: string;
  syntaxBreakdown?: SyntaxPart[];
  description?: I18nText;
  platform?: 'windows' | 'linux' | 'all';
  requiresAdmin?: boolean;
}
```

#### SyntaxPart - 语法分解

```typescript
interface SyntaxPart {
  part: string;
  explanation: I18nText;
  type?: 'command' | 'parameter' | 'value' | 'operator' | 'variable' | 
        'header' | 'technique' | 'format' | 'function' | 'keyword' | 
        'encoding' | 'method' | 'domain' | 'tag' | 'path' | 'json' | 
        'concept' | 'char' | 'tool-mode';
}
```

#### TutorialContent - 教程内容

```typescript
interface TutorialContent {
  overview: I18nText;
  vulnerability: I18nText;
  exploitation: I18nText;
  mitigation: I18nText;
  difficulty: 'beginner' | 'intermediate' | 'advanced' | 'expert';
}
```

#### ToolCommand - 工具命令

```typescript
interface ToolCommand {
  id: string;
  name: I18nText;
  description: I18nText;
  category: I18nText;
  commands: ToolCommandItem[];
  installation?: I18nText;
  references?: string[];
}
```

#### ToolCommandItem - 工具命令项

```typescript
interface ToolCommandItem {
  name: I18nText;
  command: string;
  description: I18nText;
  syntaxBreakdown?: SyntaxPart[];
  examples?: I18nText[];
  platform?: 'windows' | 'linux' | 'all';
}
```

#### NavItem - 导航项

```typescript
interface NavItem {
  id: string;
  name: I18nText;
  icon?: string;
  children?: NavItem[];
  payloadId?: string;
  toolId?: string;
}
```

#### GlobalVariable - 全局变量

```typescript
interface GlobalVariable {
  key: string;
  value: string;
  description: I18nText;
}
```

#### TreeNode - 树节点（UI 状态）

```typescript
interface TreeNode {
  id: string;
  name: I18nText;
  children?: TreeNode[];
  isExpanded?: boolean;
  isSelected?: boolean;
  payloadId?: string;
  toolId?: string;
  icon?: string;
}
```

---

## 7. 数据层设计

### 7.1 数据文件概览

| 文件 | 说明 | 规模 |
|------|------|------|
| [webPayloads.ts](file:///workspace/src/data/webPayloads.ts) | Web 应用安全载荷 | 178 条，23 分类 |
| [intranetPayloads.ts](file:///workspace/src/data/intranetPayloads.ts) | 内网渗透载荷 | 129 条，11 分类 |
| [toolCommands.ts](file:///workspace/src/data/toolCommands.ts) | 工具命令 | 114 条，8 分类 |
| [navigation.ts](file:///workspace/src/data/navigation.ts) | 导航树定义 | 两棵导航树 |

### 7.2 Web 载荷分类 (23 类)

1. SQL/NoSQL 注入（17 条）
2. XSS 跨站脚本（12 条）
3. SSRF 服务端请求伪造（12 条）
4. RCE 远程代码执行（12 条）
5. XXE XML 外部实体注入（9 条）
6. SSTI 模板注入（10 条）
7. LFI/RFI 文件包含（12 条）
8. CSRF 跨站请求伪造（7 条）
9. API 安全（12 条）
10. 框架漏洞（18 条）
11. 认证漏洞（10 条）
12. 文件漏洞（8 条）
13. 缓存与CDN安全（3 条）
14. HTTP 请求走私（4 条）
15. 开放重定向（3 条）
16. 点击劫持（2 条）
17. 业务逻辑漏洞（5 条）
18. JWT 安全（4 条）
19. 供应链攻击（3 条）
20. 原型链污染（3 条）
21. 云安全（4 条）
22. WebSocket安全（3 条）
23. AI安全（4 条）

### 7.3 内网载荷分类 (11 类)

1. 信息收集（12 条）
2. 凭据窃取（16 条）
3. 横向移动（16 条）
4. 权限提升（16 条）
5. 权限维持（14 条）
6. 隧道与代理（13 条）
7. 域攻击（20 条）
8. 免杀与规避（14 条）
9. Exchange攻击（5 条）
10. SharePoint攻击（2 条）

### 7.4 工具命令分类 (8 类)

1. 信息收集工具（16 款）
2. Web渗透工具（14 款）
3. 漏洞利用工具（11 款）
4. 密码攻击工具（10 款）
5. 内网渗透工具（17 款）
6. 系统命令（10 类）
7. 反弹Shell（12 种语言）
8. 编码解码工具（6 种）

### 7.5 导航数据结构

`navigation.ts` 导出两个导航树：

- `navigationData`: 载荷导航树（Web + 内网）
- `toolNavigationData`: 工具导航树

导航树通过 `payloadId` 或 `toolId` 与具体数据关联。

---

## 8. 国际化系统

**文件路径**: [src/i18n/index.ts](file:///workspace/src/i18n/index.ts)

### 8.1 系统设计

自研轻量级 i18n 系统，支持：
- 中文/英文双语切换
- 变量插值
- 类型安全的翻译键

### 8.2 核心类型

```typescript
type Language = 'zh' | 'en';
type TranslationKey = keyof typeof translations;
```

### 8.3 核心函数

#### t() - 翻译函数

```typescript
function t(
  key: TranslationKey, 
  lang: Language, 
  params?: Record<string, string | number>
): string
```

- 根据 key 和语言获取翻译文本
- 支持变量插值（`{变量名}` 格式）
- 如果 key 不存在，返回 key 本身

#### getText() - 解析双语文本

```typescript
function getText(
  value: string | { zh: string; en: string } | undefined | null,
  lang: Language
): string
```

- 解析 `I18nText` 类型为纯字符串
- 支持字符串、双语对象、undefined、null
- 优先返回指定语言，回退到中文

### 8.4 翻译条目分类

翻译数据按模块组织：

| 分类 | 前缀 | 数量 |
|------|------|------|
| Header | `header.` | 20+ |
| Sidebar | `sidebar.` | 4 |
| MainContent | `main.` | 12 |
| PayloadDetail | `payload.` | 25+ |
| ToolDetail | `tool.` | 7 |
| EncodingTools | `encoding.` | 30+ |
| SyntaxModal | `syntax.` | 20+ |
| 全局变量 | `var.` | 6 |
| 语言切换 | `lang.` | 2 |

---

## 9. 主题系统

**文件路径**: [src/styles/global.css](file:///workspace/src/styles/global.css)

### 9.1 设计理念

基于 CSS Variables 的主题系统，通过 `data-theme` 属性切换。

### 9.2 主题变量

#### 颜色系统

| 变量名 | 用途 |
|--------|------|
| `--bg-primary` | 主背景色 |
| `--bg-secondary` | 次背景色 |
| `--bg-tertiary` | 三级背景色 |
| `--bg-card` | 卡片背景色 |
| `--bg-hover` | 悬停背景色 |
| `--text-primary` | 主要文字色 |
| `--text-secondary` | 次要文字色 |
| `--text-muted` | 弱化文字色 |
| `--border-color` | 边框色 |

#### 霓虹色（强调色）

| 变量名 | 颜色 | 用途 |
|--------|------|------|
| `--neon-cyan` | 青色 | 主强调色 |
| `--neon-green` | 绿色 | 成功/复制 |
| `--neon-red` | 红色 | 错误/危险 |
| `--neon-orange` | 橙色 | 警告/WAF |
| `--neon-yellow` | 黄色 | 变量/提示 |
| `--neon-purple` | 紫色 | 编解码 |
| `--neon-pink` | 粉色 | 装饰 |
| `--neon-blue` | 蓝色 | Windows平台 |

#### 字体

| 变量名 | 用途 |
|--------|------|
| `--font-display` | 展示字体（标题等） |
| `--font-body` | 正文字体 |
| `--font-mono` | 等宽字体（代码） |

#### 动画

| 变量名 | 用途 |
|--------|------|
| `--transition-fast` | 快速过渡 |
| `--transition-normal` | 正常过渡 |

#### 阴影

| 变量名 | 用途 |
|--------|------|
| `--shadow-card` | 卡片阴影 |
| `--shadow-neon` | 霓虹阴影 |

#### 渐变

| 变量名 | 用途 |
|--------|------|
| `--gradient-cyber` | 赛博朋克渐变（标题文字） |

### 9.3 主题切换机制

1. 初始加载时从 `localStorage` 读取主题偏好
2. 通过 `document.documentElement.setAttribute('data-theme', theme)` 应用主题
3. CSS 根据 `[data-theme="dark"]` 或 `[data-theme="light"]` 选择器切换变量值

---

## 10. 状态管理

### 10.1 状态架构

使用 React Context API 进行全局状态管理，避免 prop drilling。

### 10.2 Context 设计

```
AppContext
├── 导航状态
│   ├── selectedPayloadId
│   ├── selectedToolId
│   └── activeTab
├── 内容状态
│   ├── bypassMode
│   └── searchQuery
├── 偏好设置
│   ├── theme
│   └── language
└── 变量系统
    └── globalVariables
```

### 10.3 状态更新流

```
用户交互 → 调用 setXxx → React 重渲染 → 消费 Context 的组件更新
```

### 10.4 性能优化

- 使用 `useMemo` 缓存搜索结果
- 组件按需重渲染（Context 消费者仅在依赖变化时更新）
- 树形导航的递归组件保持轻量

---

## 11. 关键功能实现

### 11.1 全局变量替换系统

**实现位置**: [PayloadDetail.tsx](file:///workspace/src/components/PayloadDetail.tsx) 和 [ToolDetail.tsx](file:///workspace/src/components/ToolDetail.tsx)

#### 工作原理

1. 用户在 Header 的变量面板中设置变量值
2. 变量以 `{VARIABLE_NAME}` 格式出现在 Payload 命令中
3. `replaceVariables()` 函数使用正则替换所有变量
4. `renderCommandWithHighlights()` 高亮显示已替换的变量

#### 变量检测正则

```javascript
/\{([A-Z_]+)\}/g
```

### 11.2 搜索系统

**实现位置**: [Sidebar.tsx](file:///workspace/src/components/Sidebar.tsx)

#### 搜索流程

1. 用户在搜索框输入关键词
2. `searchQuery` 更新到全局状态
3. Sidebar 组件使用 `useMemo` 计算匹配项
4. 树形导航自动展开匹配节点
5. 匹配项高亮显示

#### 匹配字段

- 载荷：名称、描述、分类、子分类、标签、前置条件
- 工具：名称、描述、分类、命令名称、命令描述

### 11.3 攻击链可视化

**实现位置**: [PayloadDetail.tsx](file:///workspace/src/components/PayloadDetail.tsx)

#### 视觉设计

- 垂直节点流布局
- 第一个节点绿色边框（起点）
- 最后一个节点红色边框（终点）
- 中间节点青色边框
- 节点间渐变连接线
- 悬停时上浮效果 + 霓虹阴影

### 11.4 语法解析系统

**实现位置**: [SyntaxModal.tsx](file:///workspace/src/components/SyntaxModal.tsx)

#### 设计要点

- 19 种语法类型，三大分类
- 动态图例（只显示当前语法中用到的类型）
- 颜色编码一致（与代码块中颜色对应）
- 每条语法包含类型标签和详细解释

### 11.5 剪贴板操作

使用浏览器原生 `navigator.clipboard.writeText()` API。

#### 复制反馈

- 复制后按钮文字变为 "✓ 已复制"
- 2 秒后自动恢复
- 使用绿色高亮指示成功状态

---

## 12. 依赖关系

### 12.1 生产依赖

```json
{
  "react": "^19.2.0",
  "react-dom": "^19.2.0"
}
```

### 12.2 开发依赖

| 包名 | 版本 | 用途 |
|------|------|------|
| `@eslint/js` | ^9.39.1 | ESLint JavaScript 配置 |
| `@types/node` | ^24.10.1 | Node.js 类型定义 |
| `@types/react` | ^19.2.7 | React 类型定义 |
| `@types/react-dom` | ^19.2.3 | React DOM 类型定义 |
| `@vitejs/plugin-react` | ^5.1.1 | Vite React 插件 |
| `eslint` | ^9.39.1 | 代码检查工具 |
| `eslint-plugin-react-hooks` | ^7.0.1 | React Hooks ESLint 插件 |
| `eslint-plugin-react-refresh` | ^0.4.24 | React Refresh ESLint 插件 |
| `globals` | ^16.5.0 | 全局变量定义 |
| `typescript` | ~5.9.3 | TypeScript 编译器 |
| `typescript-eslint` | ^8.48.0 | TypeScript ESLint 插件 |
| `vite` | ^8.0.0-beta.13 | 构建工具 |

### 12.3 组件依赖图

```
App.tsx
├── Header.tsx
│   └── EncodingTools.tsx
├── Sidebar.tsx
│   └── (递归 TreeNode)
└── MainContent.tsx
    ├── PayloadDetail.tsx
    │   └── SyntaxModal.tsx
    └── ToolDetail.tsx
        └── SyntaxModal.tsx
```

### 12.4 数据依赖图

```
App.tsx
├── navigation.ts → Sidebar.tsx
├── webPayloads.ts
│   ├── types/index.ts
│   ├── Sidebar.tsx (搜索)
│   └── PayloadDetail.tsx
├── intranetPayloads.ts
│   ├── types/index.ts
│   ├── Sidebar.tsx (搜索)
│   └── PayloadDetail.tsx
└── toolCommands.ts
    ├── types/index.ts
    ├── Sidebar.tsx (搜索)
    └── ToolDetail.tsx
```

---

## 13. 项目运行

### 13.1 环境要求

- **Node.js** >= 18.0
- **npm** >= 8.0（或 pnpm / yarn）

### 13.2 安装与启动

```bash
# 1. 克隆项目
git clone https://github.com/3516634930/Payloader.git
cd Payloader

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev
```

启动后在浏览器打开 `http://localhost:5173` 即可使用。

### 13.3 可用脚本

| 命令 | 说明 |
|------|------|
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 类型检查 + 构建生产版本 |
| `npm run lint` | 运行 ESLint 代码检查 |
| `npm run preview` | 预览生产构建结果 |

### 13.4 构建输出

执行 `npm run build` 后：
- 产物在 `dist/` 目录
- 纯静态文件（HTML + CSS + JS）
- 可直接用浏览器打开 `dist/index.html`
- 可部署到任何静态文件服务器

---

## 14. 部署方式

### 14.1 Nginx 部署（推荐）

```nginx
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/payloader;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml;
}
```

### 14.2 Docker 部署

项目根目录已提供 `Dockerfile`：

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
# 构建镜像
docker build -t payloader .

# 启动容器
docker run -d -p 8080:80 --name payloader payloader
```

### 14.3 其他部署方式

- **Vercel / Netlify / GitHub Pages**: 导入仓库，构建命令 `npm run build`，输出目录 `dist`
- **Node.js 预览**: `npm run preview -- --host 0.0.0.0 --port 8080`

---

## 附录

### A. 配置文件说明

| 文件 | 说明 |
|------|------|
| `vite.config.ts` | Vite 构建配置（base: './' 支持相对路径） |
| `tsconfig.json` | TypeScript 根配置 |
| `tsconfig.app.json` | 应用源码配置 |
| `tsconfig.node.json` | Node 环境配置 |
| `eslint.config.js` | ESLint 规则配置 |
| `index.html` | HTML 入口模板 |

### B. 样式约定

- 所有组件使用 **CSS-in-JS**（`<style>` 标签内嵌样式）
- 使用 CSS Variables 实现主题
- 类名使用 BEM 风格（`block__element--modifier`）
- 动画使用 CSS transition 和 @keyframes

### C. 数据扩展指南

#### 添加新的载荷

1. 在 `webPayloads.ts` 或 `intranetPayloads.ts` 中添加 `PayloadItem`
2. 在 `navigation.ts` 的对应分类中添加导航节点
3. 确保 `id` 唯一且与导航中的 `payloadId` 对应

#### 添加新的工具命令

1. 在 `toolCommands.ts` 中添加 `ToolCommand`
2. 在 `navigation.ts` 的 `toolNavigationData` 中添加导航节点
3. 确保 `id` 唯一且与导航中的 `toolId` 对应

#### 添加新的翻译

1. 在 `i18n/index.ts` 的 `translations` 对象中添加条目
2. 使用 `t()` 函数引用翻译键
3. TypeScript 会自动提供类型提示

---

**文档版本**: 1.0
**最后更新**: 2026-07-05
