# 呼叫中心语音 AI 服务平台 PRD (详细版)

**版本**: v2.1
**状态**: 功能增强版
**最后更新**: 2025-02-01

---

## 文档说明

本文档在 v2.0 基础上新增5大核心功能模块,重点补充:
1. **功能间数据流向**: 明确每个功能的输入输出及依赖关系
2. **协作机制**: 描述功能模块如何协同工作
3. **实现细节**: 补充字段定义、状态转换、边界条件
4. **异常处理**: 每个功能的错误场景与降级策略
5. **新增模块**: 外呼管理、多语言支持、企业电话集成、CRM集成、预约系统

**v2.1 新增内容**:
- **外呼管理模块**: 批量外呼任务、联系人管理、执行引擎、合规控制
- **多语言支持模块**: 语言检测、ASR/TTS多语言、知识库多语言、UI国际化
- **企业电话集成**: Telephony Adapter框架、AWS Connect、NICE CXone、CTI协议
- **CRM集成框架**: 连接器框架、Salesforce Connector、通用HTTP连接器
- **预约系统模块**: 日历管理、预约流程、提醒通知、冲突检测

---

## 1. 产品概述

### 1.1 产品定位

面向呼叫中心场景的一体化语音 AI 服务平台,提供"语音渠道接入 + AI 语音代理 + 知识库 + 工作流编排 + 会话管理 + 数据分析 + 第三方集成"的全栈能力。

### 1.2 核心价值主张

1. **快速上线**: 4 小时内从零到第一通 AI 通话
2. **低代码配置**: 业务人员可独立配置 Agent、工作流、知识库
3. **生产级可靠**: 版本管理、灰度发布、一键回滚、故障降级
4. **全链路可观测**: 每通通话可追溯、每个成本可核算、每个决策可解释
5. **生态可扩展**: 插件化架构,支持多供应商、多渠道、多连接器

### 1.3 核心指标

| 指标类别 | 具体指标 | 目标值 | 计算方式 |
|---------|---------|--------|---------|
| 上线效率 | Time-to-First-Call | ≤ 4 小时 | 从创建项目到第一通通话成功 |
| 通话质量 | 自动解决率 | ≥ 60% | 完成会话数 / 总会话数 |
| 通话质量 | 转人工率 | ≤ 40% | 转人工会话数 / 总会话数 |
| 通话质量 | 中断率 | ≤ 2% | 异常结束会话数 / 总会话数 |
| 体验质量 | 端到端轮次延迟 | P95 < 3秒 | 用户说话到AI响应的时间 |
| 体验质量 | 首字响应时间 | P95 < 800ms | TTS开始播放的时间 |
| 运营可控 | 实时监控延迟 | < 5秒 | 通话发生到监控可见的时间 |
| 成本可控 | 成本分摊粒度 | 按会话/项目/渠道 | 三级成本核算 |

---

## 2. 平台架构与模块协作

### 2.1 模块依赖图

```
┌─────────────────────────────────────────────────────────────────┐
│                         认证与权限 (AUTH)                        │
│                      所有模块的基础依赖                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        v                   v                   v
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  项目管理      │   │  管理端       │   │  租户设置      │
│  (PROJECT)    │   │  (ADMIN)      │   │  (TENANT)     │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        v                   v                   v
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  知识库        │   │  渠道接入      │   │  集成连接器    │
│  (KNOWLEDGE)  │   │  (CHANNEL)    │   │  (INTEGRATION)│
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        v                   v                   v
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  Agent配置     │──▶│  工作流编排    │◀──│  语音能力      │
│  (AGENT)      │   │  (WORKFLOW)   │   │  (VOICE)      │
└───────┬───────┘   └───────┬───────┘   └───────────────┘
        │                   │
        └───────────┬───────┘
                    │
                    v
        ┌───────────────────────┐
        │   会话管理运行时        │
        │   (CONVERSATION)      │
        └───────────┬───────────┘
                    │
                    v
        ┌───────────────────────┐
        │   分析与报表           │
        │   (ANALYTICS)         │
        └───────────────────────┘
```

### 2.2 数据流向全景图

```
┌─────────────────────────────────────────────────────────────────┐
│                          外部触发                               │
│  [用户呼入] [外呼请求] [Web Widget] [API调用]                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────────┐
│                      渠道接入层 (CHANNEL)                        │
│  • 接收呼叫/消息                                                  │
│  • 建立音频流 WebSocket                                          │
│  • 路由到指定项目 (基于号码/时间/IVR按键)                         │
│  • 录音触发 (按配置)                                             │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────────┐
│                    会话初始化 (CONVERSATION)                      │
│  • 创建会话记录 (状态=CREATED)                                   │
│  • 关联项目、渠道、Agent、Workflow 版本                           │
│  • 初始化会话上下文 (变量池)                                     │
│  • 触发 Webhook: conversation.started                           │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────────┐
│                    语音处理循环 (VOICE)                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │   ASR       │──▶│   LLM       │──▶│   TTS       │          │
│  │  音频转文本  │    │  意图识别   │    │  文本转音频  │          │
│  │  • 实时流式  │    │  • 知识检索 │    │  • 打断检测  │          │
│  │  • VAD断句   │    │  • 工具决策 │    │  • 流式播放  │          │
│  │  • 热词增强  │    │  • 对话生成 │    │  • 音质优化  │          │
│  └─────────────┘    └──────┬──────┘    └─────────────┘          │
│                            │                                      │
│                            v                                      │
│                   ┌─────────────────┐                            │
│                   │  工作流引擎      │                            │
│                   │  (WORKFLOW)     │                            │
│                   │  • 节点执行      │                            │
│                   │  • 条件分支      │                            │
│                   │  • 策略判断      │                            │
│                   │  • 变量传递      │                            │
│                   └────────┬────────┘                            │
│                            │                                      │
│         ┌──────────────────┼──────────────────┐                  │
│         │                  │                  │                  │
│         v                  v                  v                  │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐           │
│  │知识检索     │   │工具调用     │   │转人工       │           │
│  │(KNOWLEDGE)  │   │(INTEGRATION)│   │(HANDOFF)    │           │
│  │• 向量检索   │   │• HTTP/Webhook│   │• 人工队列   │           │
│  │• QA匹配     │   │• 连接器调用  │   │• 工单创建   │           │
│  │• 脚本引用   │   │• 参数映射   │   │• 状态同步   │           │
│  └─────────────┘   └─────────────┘   └─────────────┘           │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────────┐
│                    会话结束处理 (CONVERSATION)                    │
│  • 更新会话状态 (ENDED/FAILED/HUMAN_ACTIVE)                      │
│  • 记录完整转写、事件、变量、成本                                 │
│  • 触发 Webhook: conversation.ended                             │
│  • 更新分析指标 (实时聚合到 Analytics)                            │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              v
┌─────────────────────────────────────────────────────────────────┐
│                      数据持久化与分析                             │
│  • 会话记录 → PostgreSQL (结构化数据)                            │
│  • 转写文本 → Elasticsearch (全文检索)                           │
│  • 录音文件 → S3/MinIO (对象存储)                                 │
│  • 事件日志 → Kafka → ClickHouse (时序数据)                      │
│  • 指标聚合 → Redis (实时) + PostgreSQL (T+1)                   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 关键集成点

| 集成点 | 源模块 | 目标模块 | 数据内容 | 触发条件 |
|-------|--------|---------|---------|---------|
| **知识库索引** | Knowledge Base | 向量数据库 | 文档向量、QA对 | 导入/更新时 |
| **工作流发布** | Workflow | Agent运行时 | 工作流JSON、版本号 | 发布到Prod |
| **Agent绑定** | Agent | Conversation | Agent配置、工具列表 | 会话创建 |
| **渠道路由** | Channel | Workflow | 路由规则、来电信息 | 呼入到达 |
| **工具调用** | Workflow | Integration | 工具参数、连接器凭证 | 节点执行 |
| **会话事件** | Conversation | Analytics | 事件类型、指标 | 事件发生 |
| **Webhook触发** | 所有模块 | Integration | 事件payload | 配置的事件发生 |
| **成本记录** | Voice/LLM | Conversation | 用量、单价 | 每次调用 |

---

## 3. 功能需求详细规格

### 3.1 认证与账号体系 (AUTH)

#### AUTH-01: Email + OTP 登录 (P0)

**功能描述**: 用户通过邮箱接收 OTP 验证码完成登录,无密码认证

**详细流程**:
```
1. 用户输入邮箱 → 前端格式校验
2. 后端验证邮箱域名 (可选白名单)
3. 生成 6 位数字 OTP (随机安全)
4. OTP 存储到 Redis (5分钟TTL)
5. 发送 OTP 到邮箱 (SES/SendGrid)
6. 用户输入 OTP → 后端验证
7. 验证成功 → 生成 JWT Token (24h有效期)
8. 返回 Token + 用户信息 + 租户列表
```

**字段定义**:
```json
{
  "email": "user@example.com",
  "otp_code": "123456",           // 仅传输,不存储
  "session_token": "eyJhbGci...",  // JWT
  "expires_in": 86400,             // 24小时
  "tenant_id": "tenant_123",
  "user_id": "user_123"
}
```

**安全规则**:
- OTP 生成: 使用 `crypto.randomBytes(3)` 转为6位数字
- OTP 存储: Redis Hash, Key=`otp:{email}`, Value=哈希后的OTP
- 哈希算法: `bcrypt.hash(otp, 10)`
- 重发限制: 同一邮箱 30 秒内只能发送一次
- 错误限制: 同一邮箱 15 分钟内最多 5 次错误
- IP 限流: 同一 IP 1 小时内最多 10 次请求

**错误处理**:
| 错误码 | 说明 | HTTP状态 | 用户提示 |
|-------|------|---------|---------|
| AUTH_INVALID_EMAIL | 邮箱格式无效 | 400 | 请输入有效的邮箱地址 |
| AUTH_RATE_LIMITED | 发送频率超限 | 429 | 发送过于频繁,请30秒后再试 |
| AUTH_OTP_EXPIRED | OTP已过期 | 401 | 验证码已过期,请重新获取 |
| AUTH_OTP_INVALID | OTP错误 | 401 | 验证码错误,还剩N次机会 |
| AUTH_ACCOUNT_LOCKED | 账户临时锁定 | 403 | 验证错误次数过多,请15分钟后再试 |

**数据流向**:
```
Email → Auth Service → Redis (OTP存储) → Email Service → 用户邮箱
                                   ↓
用户输入 OTP → Auth Service → Redis (验证) → JWT生成 → 返回Token
                                                     ↓
                          所有后续请求携带 Token → Auth中间件验证
```

**与其他模块集成**:
- **Tenant**: 登录成功后返回用户可访问的租户列表
- **RBAC**: Token中包含角色信息,用于权限校验
- **审计**: 记录登录事件 (时间/IP/设备)

---

#### AUTH-02: 多租户支持 (P0)

**功能描述**: 一个用户账号可属于多个租户,支持快速切换

**数据模型**:
```sql
-- 用户表
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  last_login_at TIMESTAMP
);

-- 租户表
CREATE TABLE tenants (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  plan VARCHAR(50),  -- free/pro/enterprise
  settings JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 用户-租户关联表
CREATE TABLE tenant_members (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  tenant_id UUID REFERENCES tenants(id),
  role VARCHAR(50),  -- owner/admin/builder/analyst/viewer
  joined_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, tenant_id)
);
```

**切换租户流程**:
```
1. 用户点击租户切换器 → 显示可访问租户列表
2. 选择目标租户 → POST /api/auth/switch-tenant
3. 后端验证用户是否属于该租户
4. 生成新的 JWT Token (包含新租户ID)
5. 返回新Token + 租户配置 (时区/语言/默认项目)
6. 前端刷新页面,使用新Token
```

**数据隔离规则**:
- 所有数据查询必须带 `tenant_id` 过滤
- 数据库 Row Level Security (RLS) 策略
- API 层中间件自动注入 `tenant_id` 条件
- 跨租户数据访问直接返回 403

**数据流向**:
```
用户请求 → Auth中间件提取tenant_id → 注入到查询上下文
                                              ↓
                          所有SQL查询自动加 WHERE tenant_id = ?
```

---

#### AUTH-03: RBAC权限模型 (P0)

**功能描述**: 基于角色的访问控制,支持模块级、资源级、操作级权限

**权限矩阵**:
```sql
-- 角色表
CREATE TABLE roles (
  id UUID PRIMARY KEY,
  name VARCHAR(50) UNIQUE,  -- owner/admin/builder/analyst/viewer
  permissions JSONB,         -- 权限列表
  is_system_role BOOLEAN    -- 系统内置角色不可删除
);

-- 权限定义表
CREATE TABLE permissions (
  id UUID PRIMARY KEY,
  resource VARCHAR(50),    -- projects/agents/workflows/kb/conversations
  action VARCHAR(50),      -- create/read/update/delete/publish
  scope VARCHAR(50)        -- global/project/self
);

-- 角色-权限关联表
CREATE TABLE role_permissions (
  role_id UUID REFERENCES roles(id),
  permission_id UUID REFERENCES permissions(id),
  PRIMARY KEY (role_id, permission_id)
);
```

**权限检查流程**:
```
1. 用户请求 → JWT Token解析 → user_id + role_id + tenant_id
2. 查询用户角色权限 (缓存到Redis, 1小时TTL)
3. 提取请求: resource + action + scope
4. 匹配权限列表:
   - 模块级: 用户可访问哪些导航
   - 资源级: 用户可访问哪些项目
   - 操作级: 用户可执行哪些操作
5. 权限不足 → 返回 403 + 记录审计日志
6. 权限通过 → 继续处理请求
```

**权限示例**:
```json
{
  "role": "builder",
  "permissions": [
    {
      "resource": "agents",
      "actions": ["read", "update"],
      "scope": "project",  // 仅自己参与的项目
      "projects": ["proj_123", "proj_456"]
    },
    {
      "resource": "workflows",
      "actions": ["read", "create", "update"],
      "scope": "project"
    },
    {
      "resource": "conversations",
      "actions": ["read"],
      "scope": "all"
    }
  ]
}
```

**敏感操作二次确认**:
| 操作 | 确认方式 | 原因 |
|-----|---------|------|
| 删除项目 | 弹窗确认 + 输入项目名 | 防止误删 |
| 生产发布 | 弹窗确认 + 变更说明 | 确保知情 |
| 删除知识库 | 弹窗确认 + 影响范围提示 | 关联影响 |
| 凭证管理 | 输入密码/重新验证 | 高敏感度 |

---

### 3.2 项目管理 (PROJ)

#### PROJ-01: 项目创建与配置 (P0)

**功能描述**: 项目是业务隔离单元,每个项目对应一条独立的AI线路

**详细字段定义**:
```json
{
  "id": "proj_123",
  "tenant_id": "tenant_123",
  "name": "客服热线-中文",
  "description": "处理中文客服咨询",
  "status": "active",  // active/suspended/archived

  // 基础配置
  "timezone": "Asia/Shanghai",
  "default_language": "zh-CN",
  "supported_languages": ["zh-CN", "en-US"],

  // 营业时间
  "business_hours": {
    "monday": [{"start": "09:00", "end": "18:00"}],
    "tuesday": [{"start": "09:00", "end": "18:00"}],
    "wednesday": [{"start": "09:00", "end": "18:00"}],
    "thursday": [{"start": "09:00", "end": "18:00"}],
    "friday": [{"start": "09:00", "end": "18:00"}],
    "saturday": [],  // 休息
    "sunday": [],
    "holidays": ["2025-01-01", "2025-02-10"],  // 法定假日
    "force_open": false  // 是否强制全天开放
  },

  // 录音与合规
  "recording": {
    "enabled": true,
    "announcement_enabled": true,
    "announcement_text": "通话将被录音用于质量保证",
    "announcement_timing": "before_greeting",  // before_greeting/after_greeting
    "retention_days": 90,
    "auto_delete_after_retention": true
  },

  // 数据保留
  "data_retention": {
    "transcript_days": 365,
    "event_logs_days": 90,
    "analytics_days": 730
  },

  // 默认配置
  "defaults": {
    "agent_id": "agent_123",
    "workflow_id": "wf_123",
    "voice_id": "voice_zh_female_01",
    "handoff_script_id": "script_handoff_01"
  },

  // 版本与发布
  "environments": {
    "dev": {
      "agent_version": "v2.1.0",
      "workflow_version": "v3.0.0",
      "kb_version": "v1.5.0",
      "last_updated": "2025-01-31T10:00:00Z"
    },
    "prod": {
      "agent_version": "v2.0.0",
      "workflow_version": "v2.9.0",
      "kb_version": "v1.4.0",
      "last_published": "2025-01-30T15:30:00Z",
      "published_by": "user_123"
    }
  },

  // 统计信息
  "stats": {
    "total_conversations": 15234,
    "this_month_conversations": 1234,
    "completion_rate": 0.68,
    "avg_duration_seconds": 285,
    "last_activity": "2025-01-31T12:30:00Z"
  },

  // 元数据
  "created_at": "2025-01-01T00:00:00Z",
  "created_by": "user_123",
  "updated_at": "2025-01-31T10:00:00Z",
  "updated_by": "user_123"
}
```

**创建向导流程**:
```
Step 1: 基本信息
  - 项目名称 (必填,2-50字符)
  - 项目描述 (选填,最多500字符)
  - 选择模板 (可选,跳过则空白项目)

Step 2: 渠道配置
  - 选择渠道类型 (Phone/Web Widget/WhatsApp)
  - 配置渠道参数 (电话号码/Webhook URL)
  - 测试连通性

Step 3: AI能力配置
  - 选择Agent模板或从零配置
  - 配置系统提示词
  - 选择模型与参数

Step 4: 知识库初始化
  - 上传文档或粘贴文本
  - 添加结构化QA
  - 配置脚本 (开场白/结束语等)

Step 5: 工作流编排
  - 选择工作流模板或从零设计
  - 配置对话流程
  - 设置转人工策略

Step 6: 测试与发布
  - 运行场景测试
  - 沙箱拨测
  - 发布到Prod
```

**与渠道集成**:
```
项目创建 → 关联Channel → Channel配置Webhook URL
                              ↓
                    呼入到达 → 匹配项目路由规则 → 进入项目工作流
```

**与知识库集成**:
```
项目创建 → 初始化空知识库 → 用户导入内容 → 自动索引
                                      ↓
                          会话开始 → 加载项目知识库版本 → 检索使用
```

**错误处理**:
| 错误场景 | 处理方式 | 用户提示 |
|---------|---------|---------|
| 项目名称重复 | 检测同名项目,提示修改 | "项目名称已存在,请使用其他名称" |
| 渠道测试失败 | 阻止创建,显示具体错误 | "渠道连接失败: Twilio认证失败" |
| 模板加载失败 | 允许跳过,从零开始 | "模板加载失败,是否从零开始?" |
| 发布失败 | Dev保存成功,Prod发布失败 | "Dev环境已保存,Prod发布失败: XXX" |

---

#### PROJ-02: 环境管理 (Dev/Prod) (P0)

**功能描述**: 每个项目支持 Dev 和 Prod 两套环境,独立配置、独立测试、一键发布

**环境隔离机制**:
```
数据库层面:
  - 所有资源表增加 environment 字段 ('dev' | 'prod')
  - 查询时自动根据当前环境过滤

资源版本化:
  - Agent: agent_versions (agent_id + version + environment)
  - Workflow: workflow_versions (workflow_id + version + environment)
  - KnowledgeBase: kb_versions (kb_id + version + environment)
  - 工作流节点引用的资源必须锁定版本

配置隔离:
  - Dev: 可随意修改,不影响Prod
  - Prod: 只能通过发布流程更新
  - 发布时生成快照,支持回滚
```

**发布流程**:
```
1. 用户点击"发布到Prod" → 检查Dev环境是否有变更
2. 显示变更Diff:
   - Agent: 提示词变更、模型参数变更
   - Workflow: 新增节点、删除节点、修改连线
   - KB: 新增文档、删除文档、更新QA
3. 用户确认发布 → 创建发布记录 (Release)
4. 执行发布事务:
   a. 复制Dev资源到Prod (生成新版本号)
   b. 更新项目环境的版本指针
   c. 记录发布日志 (谁/何时/变更内容)
   d. 触发发布后测试 (可选)
5. 发布失败 → 自动回滚到上一版本
6. 发布成功 → 发送通知 (邮件/钉钉)
```

**版本号规则**:
```
格式: major.minor.patch (语义化版本)

- major: 不兼容的API变更 (如工作流引擎升级)
- minor: 功能新增 (如新增节点类型)
- patch: Bug修复 (如修复工具调用错误)

示例:
  - v2.0.0 → v2.1.0 (新增功能)
  - v2.1.0 → v2.1.1 (Bug修复)
  - v2.1.1 → v3.0.0 (重大升级)
```

**回滚机制**:
```
1. 查看发布历史 (显示最近10次发布)
2. 选择目标版本 → 显示版本详情
3. 点击"回滚" → 弹窗确认:
   - 回滚影响: 当前Prod配置将被替换
   - 影响范围: 新会话将使用旧版本
   - 进行中会话: 不受影响 (继续使用当前版本)
4. 确认回滚 → 执行回滚事务
5. 回滚成功 → 记录回滚日志
```

**数据流向**:
```
Dev环境编辑 → 保存到 agent_versions (environment='dev')
                                          ↓
                            发布到Prod → 复制到 agent_versions (environment='prod')
                                          ↓
                            会话开始 → 读取 agent_versions WHERE environment='prod'
```

**与工作流协作**:
```
工作流发布 → 检查所有节点引用的资源版本
                      ↓
            如果引用Dev资源 → 阻止发布,提示用户
            如果引用Prod资源 → 允许发布
```

---

#### PROJ-03: 项目模板与快速复制 (P1)

**功能描述**: 提供项目模板,支持一键复制项目配置

**模板结构**:
```json
{
  "template_id": "tpl_customer_service",
  "name": "客服售后模板",
  "description": "适用于客服售后场景的预配置项目",
  "category": "customer_service",
  "tags": ["客服", "售后", "中文"],

  // 模板内容
  "config": {
    "project": {
      "name": "{{company_name}}客服热线",
      "timezone": "Asia/Shanghai",
      "default_language": "zh-CN"
    },
    "agent": {
      "system_prompt": "你是一个专业的客服助手...",
      "temperature": 0.7,
      "model": "gpt-4"
    },
    "workflow": {
      "nodes": [...],  // 工作流节点定义
      "edges": [...]   // 节点连线
    },
    "knowledge_base": {
      "qa_pairs": [
        {
          "question": "如何退换货?",
          "answer": "您可以在订单详情页申请退换货..."
        }
      ],
      "scripts": {
        "welcome": "您好,欢迎致电{{company_name}},请问有什么可以帮您?",
        "closing": "感谢您的来电,祝您生活愉快!"
      }
    },
    "channels": {
      "type": "phone",
      "placeholder": "需配置电话号码"
    }
  },

  // 模板变量
  "variables": [
    {
      "key": "company_name",
      "label": "公司名称",
      "type": "string",
      "required": true,
      "default": "XX公司"
    },
    {
      "key": "business_hours",
      "label": "营业时间",
      "type": "object",
      "required": false
    }
  ]
}
```

**应用模板流程**:
```
1. 用户选择模板 → 显示模板详情
2. 填写模板变量 (公司名称等)
3. 预览生成内容 (可调整)
4. 确认创建 → 生成项目 + Agent + Workflow + KB
5. 进入配置向导,完善剩余配置
```

**项目克隆**:
```
1. 选择源项目 → 显示克隆配置:
   - 克隆范围 (全选/Agent/Workflow/KB/Channel)
   - 环境选择 (仅Dev/Dev+Prod)
   - 名称前缀 (如"客服热线-副本")
2. 执行克隆 → 深度复制所有关联资源
3. 生成新的项目ID和资源ID
4. 保持版本号不变
5. 克隆完成 → 进入新项目配置页
```

---

### 3.3 知识库 (KB)

#### KB-01: 文档导入与向量化 (P0)

**功能描述**: 支持多种方式导入知识库内容,自动切分、向量化、索引

**导入方式详解**:

##### 1. 文本粘贴
```
前端:
  - 富文本编辑器 (支持Markdown预览)
  - 实时字数统计
  - 语言检测

后端处理:
  1. 接收文本 → 清洗HTML标签 (如果有)
  2. 语言检测 (langdetect)
  3. 按段落切分 (识别\n\n或双换行)
  4. 生成chunk_id (UUID)
  5. 存储到 kb_items 表
  6. 异步向量化 (见下方)
```

##### 2. URL抓取
```
支持格式:
  - HTML网页 (新闻/博客)
  - PDF文档 (直接链接)
  - 纯文本文件

抓取流程:
  1. 用户输入URL → 前端校验格式
  2. 后端发起HTTP请求 (超时10秒)
  3. 解析内容:
     - HTML: 提取正文 (Readability算法)
     - PDF: 提取文本 (pdf2txt)
  4. 去除广告/导航/页脚
  5. 提取元数据 (标题/作者/发布时间)
  6. 切分 → 存储 → 向量化

错误处理:
  - URL不可达: "无法访问该URL,请检查链接是否有效"
  - 内容为空: "该页面没有可提取的文本内容"
  - 超时: "加载超时,请重试"
```

##### 3. 文件上传
```
支持格式:
  - PDF (.pdf)
  - Word (.docx)
  - 纯文本 (.txt)
  - Markdown (.md)
  - Excel (.xlsx, 仅读取第一个Sheet)

上传限制:
  - 单文件大小: ≤ 10MB
  - 批量上传: 最多20个文件
  - 病毒扫描: ClamAV扫描

处理流程:
  1. 文件上传到S3 (临时桶)
  2. 异步任务解析文件:
     - PDF: PyPDF2/pdfplumber
     - DOCX: python-docx
     - TXT/MD: 直接读取
     - XLSX: openpyxl
  3. 提取文本 → 切分 → 存储 → 向量化
  4. 更新任务状态 (processing/completed/failed)
  5. 发送WebSocket通知 (前端更新进度)
```

**文档切分策略**:
```python
def chunk_document(text, strategy='semantic', **kwargs):
    """
    文档切分函数

    Args:
        text: 原始文本
        strategy: 切分策略
            - 'fixed': 固定字符数
            - 'semantic': 语义切分 (推荐)
            - 'recursive': 递归切分

    Returns:
        List[Chunk]: 切分后的文本块
    """
    config = {
        'chunk_size': kwargs.get('chunk_size', 1000),
        'chunk_overlap': kwargs.get('chunk_overlap', 200),
        'separator': kwargs.get('separator', '\n\n'),
    }

    if strategy == 'fixed':
        # 固定字符数切分
        chunks = []
        start = 0
        while start < len(text):
            end = start + config['chunk_size']
            chunk = text[start:end]
            chunks.append(chunk)
            start = end - config['chunk_overlap']

    elif strategy == 'semantic':
        # 语义切分 (按段落)
        paragraphs = text.split(config['separator'])
        chunks = []
        current_chunk = ""

        for para in paragraphs:
            if len(current_chunk) + len(para) <= config['chunk_size']:
                current_chunk += para + config['separator']
            else:
                if current_chunk:
                    chunks.append(current_chunk.strip())
                current_chunk = para + config['separator']

        if current_chunk:
            chunks.append(current_chunk.strip())

    elif strategy == 'recursive':
        # 递归切分 (尝试多种分隔符)
        separators = ['\n\n', '\n', '. ', ' ']
        chunks = recursive_split(text, separators, config)

    return chunks
```

**向量化流程**:
```
1. 文档切分完成 → 触发向量化任务
2. 调用Embedding模型:
   - 中文: text-embedding-ada-002 / bge-large-zh
   - 英文: text-embedding-ada-002
3. 生成向量 (1536维)
4. 存储到向量数据库:
   - Pinecone / Weaviate / Milvus
   - Namespace: {tenant_id}_{project_id}
   - Metadata: chunk_id, document_id, tags
5. 更新kb_items向量状态 (vectorized=true)
```

**数据模型**:
```sql
-- 知识库表
CREATE TABLE knowledge_bases (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  environment VARCHAR(10),  -- dev/prod
  name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 知识库条目表
CREATE TABLE kb_items (
  id UUID PRIMARY KEY,
  kb_id UUID REFERENCES knowledge_bases(id),
  type VARCHAR(20),  -- document/qa/script

  -- 文档字段
  source_type VARCHAR(20),  -- text/url/file
  source_url VARCHAR(500),
  file_name VARCHAR(255),
  file_path VARCHAR(500),

  -- 内容
  title VARCHAR(500),
  content TEXT,

  -- 切分信息
  chunk_index INTEGER,
  chunk_total INTEGER,

  -- 向量化
  vectorized BOOLEAN DEFAULT false,
  vector_id VARCHAR(255),  -- 向量数据库中的ID

  -- 元数据
  language VARCHAR(10),
  tags JSONB,
  metadata JSONB,

  -- 状态
  status VARCHAR(20),  -- processing/active/error
  error_message TEXT,

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- QA对表
CREATE TABLE kb_qa_pairs (
  id UUID PRIMARY KEY,
  kb_id UUID REFERENCES knowledge_bases(id),
  question TEXT NOT NULL,
  answer TEXT NOT NULL,
  priority INTEGER DEFAULT 0,
  enabled BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);
```

**与Agent集成**:
```
会话开始 → Agent加载知识库版本
                ↓
          用户提问 → LLM判断是否需要检索
                ↓
          向量检索 → 返回Top-K相关文档
                ↓
          LLM生成回答 (基于检索结果)
```

**与工作流集成**:
```
工作流节点 → 可引用知识库脚本
                    ↓
          节点执行 → 加载脚本内容
                    ↓
          替换变量 (如{company_name})
                    ↓
          传递给TTS合成
```

---

#### KB-02: 结构化QA管理 (P0)

**功能描述**: 管理高置信度的问答对,优先级高于向量检索

**QA对数据结构**:
```json
{
  "id": "qa_123",
  "kb_id": "kb_123",
  "question": "如何退换货?",
  "answer": "您可以在订单详情页申请退换货,支持7天无理由退货...",
  "aliases": ["退货流程", "怎么退货", "如何申请退款"],  // 问题变体
  "category": "售后政策",
  "priority": 10,  // 数字越大优先级越高
  "enabled": true,

  // 生效范围
  "scope": {
    "type": "project",  // project/channel/global
    "project_ids": ["proj_123"],
    "channel_ids": ["channel_123"]
  },

  // 统计
  "stats": {
    "hit_count": 1523,  // 命中次数
    "feedback_positive": 1420,
    "feedback_negative": 103,
    "last_hit_at": "2025-01-31T12:30:00Z"
  },

  // 版本
  "version": "1.2",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-31T10:00:00Z"
}
```

**检索策略**:
```
用户提问 → 1. QA精确匹配 (Fuzzy搜索)
           ↓ 匹配失败
           2. 向量检索 (RAG)
           ↓
           3. LLM生成 (基于上下文)

QA匹配算法:
  1. 预处理: 去除标点、转小写、分词
  2. 候选召回: Elasticsearch Fuzzy查询
  3. 精排: 计算相似度 (Levenshtein距离 + TF-IDF)
  4. 阈值过滤: 相似度 > 0.85 则命中
  5. 返回结果
```

**批量导入**:
```
支持格式: CSV / Excel / JSON

CSV格式:
question,answer,category,priority
"如何退换货?","您可以...","售后政策",10
"怎么查询物流?","请提供...","物流查询",8

导入流程:
  1. 上传文件 → 解析内容
  2. 数据校验:
     - 必填字段检查
     - 重复问题检测
     - 字符长度限制
  3. 显示预览 (前10条)
  4. 确认导入 → 批量插入数据库
  5. 返回导入结果 (成功/失败数量)
```

**反馈学习**:
```
用户反馈 → QA对优化
           ↓
  正反馈 → 提升优先级
  负反馈 → 标记需人工审核
           ↓
  后台定期统计 → 生成优化报告
           ↓
  管理员审核 → 更新QA对/添加变体
```

---

#### KB-03: 脚本管理 (P0)

**功能描述**: 管理强约束的话术脚本,支持变量、多语言、版本控制

**脚本类型与用途**:

| 脚本类型 | 用途 | 触发时机 | 示例 |
|---------|------|---------|------|
| welcome | 开场白 | 会话开始 | "您好,欢迎致电XX公司" |
| disclaimer | 免责声明 | 特定场景前 | "通话将被录音用于质量保证" |
| verification | 身份核验 | 需要验证身份 | "请提供您的订单号后四位" |
| handoff | 转人工话术 | 触发转人工 | "正在为您转接人工客服,请稍候" |
| closing | 结束语 | 会话正常结束 | "感谢您的来电,祝您生活愉快" |
| fallback | 降级话术 | AI无法处理 | "抱歉,我没有理解您的问题,转人工为您服务" |
| error | 错误提示 | 系统错误 | "系统繁忙,请稍后再试" |
| compliance | 合规提示 | 特定业务场景 | "投资有风险,入市需谨慎" |

**脚本数据结构**:
```json
{
  "id": "script_123",
  "kb_id": "kb_123",
  "type": "welcome",
  "name": "标准开场白",

  // 内容
  "content": {
    "zh-CN": "您好,欢迎致电{company_name},我是智能助手{agent_name},请问有什么可以帮您?",
    "en-US": "Hello, welcome to {company_name}..."
  },

  // 变量定义
  "variables": [
    {
      "key": "company_name",
      "type": "string",
      "required": true,
      "default": "XX公司"
    },
    {
      "key": "agent_name",
      "type": "string",
      "required": false,
      "default": "小助手"
    }
  ],

  // TTS配置
  "tts_config": {
    "voice_id": "voice_zh_female_01",
    "speed": 1.0,
    "pitch": 1.0,
    "enable_ssml": false
  },

  // 生效条件
  "conditions": {
    "time_range": {
      "start": "09:00",
      "end": "18:00"
    },
    "channel_ids": ["channel_123"]
  },

  // 版本
  "version": "1.0",
  "status": "active",  // draft/active/archived
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-31T10:00:00Z"
}
```

**变量替换机制**:
```python
def render_script(script_content, variables):
    """
    渲染脚本内容,替换变量

    Args:
        script_content: 脚本模板 (如"您好,欢迎{company_name}")
        variables: 变量字典
            - 系统变量: {current_time}, {agent_name}
            - 用户变量: {user.name}, {user.phone}
            - 上下文变量: {intent}, {order_id}

    Returns:
        str: 渲染后的文本
    """
    # 1. 替换系统变量
    system_vars = {
        'current_time': datetime.now().strftime('%H:%M'),
        'current_date': datetime.now().strftime('%Y-%m-%d'),
        'agent_name': variables.get('agent_name', '智能助手'),
    }

    # 2. 替换用户变量
    user_vars = variables.get('user', {})

    # 3. 替换上下文变量
    context_vars = variables.get('context', {})

    # 4. 合并所有变量
    all_vars = {**system_vars, **user_vars, **context_vars}

    # 5. 字符串格式化
    try:
        rendered = script_content.format(**all_vars)
    except KeyError as e:
        # 缺少必需变量,使用默认值或报错
        missing_var = str(e).strip("'")
        if missing_var in all_vars:
            rendered = script_content.replace('{' + missing_var + '}', all_vars[missing_var])
        else:
            # 记录错误并返回原始内容
            logger.error(f"Missing variable: {missing_var}")
            rendered = script_content

    return rendered
```

**多语言支持**:
```
项目默认语言 → 加载对应语言脚本
              ↓
        用户切换语言 → 动态加载脚本版本
              ↓
          脚本缺失 → 降级到默认语言
```

**与工作流集成**:
```
工作流节点 (Prompt节点)
  ↓
引用脚本ID
  ↓
节点执行 → 加载脚本内容
  ↓
替换变量 (从会话上下文)
  ↓
传递给TTS合成
  ↓
播放给用户
```

**预览与测试**:
```
脚本编辑器 → 实时预览
                ↓
          输入测试变量 (如company_name="XX公司")
                ↓
          渲染脚本内容
                ↓
          TTS合成 (点击试听按钮)
                ↓
          播放音频
```

---

### 3.4 工作流 (WF)

#### WF-01: 工作流编辑器 (P0)

**功能描述**: 图形化编辑对话流程,支持拖拽、连接、验证

**节点类型详解**:

##### 1. Prompt 节点 (消息发送)
```json
{
  "id": "node_123",
  "type": "prompt",
  "name": "询问订单号",
  "config": {
    "content": {
      "type": "script",  // script/custom
      "script_id": "script_123",  // 引用脚本
      "custom_text": "请提供您的订单号"  // 或自定义文本
    },
    "tts_config": {
      "voice_id": "voice_zh_female_01",
      "speed": 1.0,
      "enable_bargein": true  // 是否允许打断
    },
    "wait_for_input": true,  // 是否等待用户输入
    "timeout": 30,  // 超时时间(秒)
    "no_input_action": "repeat",  // 超时动作: repeat/handoff/end
    "max_retries": 3  // 最大重试次数
  },
  "position": {"x": 100, "y": 200}
}
```

##### 2. Input 节点 (等待输入)
```json
{
  "id": "node_124",
  "type": "input",
  "name": "等待用户输入",
  "config": {
    "prompt_text": "请告诉我您的需求",
    "input_type": "text",  // text/number/date/choice
    "validation": {
      "required": true,
      "pattern": "^\\d{6}$",  // 正则表达式
      "error_message": "请输入6位数字订单号"
    },
    "timeout": 30,
    "timeout_action": "handoff",
    "store_as": "order_id",  // 存储到会话变量
    "choices": [  // 如果是选择题
      {"value": "1", "label": "查询订单"},
      {"value": "2", "label": "退换货"}
    ]
  }
}
```

##### 3. Decision 节点 (条件分支)
```json
{
  "id": "node_125",
  "type": "decision",
  "name": "意图判断",
  "config": {
    "variable": "{intent}",  // 判断变量
    "rules": [
      {
        "condition": "{intent} == 'query_order'",
        "true_target": "node_126",  // 查询订单流程
        "false_target": "node_127"   // 其他流程
      },
      {
        "condition": "{user.vip_level} >= 3",
        "true_target": "node_128",  // VIP流程
        "false_target": "node_129"   // 普通流程
      }
    ],
    "default_target": "node_130"  // 默认分支
  }
}
```

##### 4. Tool Call 节点 (工具调用)
```json
{
  "id": "node_131",
  "type": "tool_call",
  "name": "查询订单",
  "config": {
    "tool_id": "tool_query_order",
    "parameters": {
      "order_id": "{order_id}",  // 从会话变量获取
      "phone": "{user.phone}"
    },
    "timeout": 5000,  // 毫秒
    "retry": 2,
    "on_success": {
      "action": "store",
      "store_as": "order_info",  // 存储结果
      "next_node": "node_132"
    },
    "on_failure": {
      "action": "fallback",
      "fallback_message": "查询失败,请稍后再试",
      "next_node": "node_133"
    }
  }
}
```

##### 5. Handoff 节点 (转人工)
```json
{
  "id": "node_134",
  "type": "handoff",
  "name": "转人工客服",
  "config": {
    "reason": "complex_issue",  // 转人工原因
    "queue": "vip_queue",  // 目标队列
    "handoff_script_id": "script_handoff_01",
    "create_ticket": true,  // 是否创建工单
    "ticket_data": {
      "summary": "用户咨询复杂问题",
      "description": "{conversation_summary}",
      "priority": "normal"
    },
    "notify": {
      "channels": ["email", "slack"],
      "recipients": ["support@company.com"]
    }
  }
}
```

##### 6. End 节点 (结束会话)
```json
{
  "id": "node_135",
  "type": "end",
  "name": "结束会话",
  "config": {
    "outcome": "completed",  // completed/failed/escalated
    "closing_script_id": "script_closing_01",
    "feedback_enabled": true,  // 是否收集反馈
    "feedback_question": "请问您对本次服务满意吗?",
    "satisfaction_store_as": "satisfaction_score",
    "tags": ["resolved", "order_query"]  // 会话标签
  }
}
```

**节点连接规则**:
```
1. 起始节点: 每个工作流必须有且仅有一个起始节点
2. 终止节点: 可以有多个End节点
3. 无环路: 节点不能形成循环 (验证时检测)
4. 无断路: 所有节点必须可达 (验证时检测)
5. 分支完整: Decision节点必须有默认分支
```

**工作流验证**:
```python
def validate_workflow(workflow_json):
    """
    验证工作流定义

    Returns:
        {
            "valid": true/false,
            "errors": ["错误列表"],
            "warnings": ["警告列表"]
        }
    """
    errors = []
    warnings = []

    nodes = workflow_json.get('nodes', [])
    edges = workflow_json.get('edges', [])

    # 1. 检查起始节点
    start_nodes = [n for n in nodes if n.get('is_start', False)]
    if len(start_nodes) == 0:
        errors.append("缺少起始节点")
    elif len(start_nodes) > 1:
        errors.append("起始节点多于一个")

    # 2. 检查环路
    if has_cycle(edges):
        errors.append("工作流存在环路")

    # 3. 检查断路
    reachable_nodes = get_reachable_nodes(start_nodes[0], edges)
    unreachable = set([n['id'] for n in nodes]) - set(reachable_nodes)
    if unreachable:
        warnings.append(f"以下节点不可达: {', '.join(unreachable)}")

    # 4. 检查Decision节点
    decision_nodes = [n for n in nodes if n['type'] == 'decision']
    for node in decision_nodes:
        if 'default_target' not in node['config']:
            errors.append(f"Decision节点 {node['name']} 缺少默认分支")

    # 5. 检查Tool Call节点
    tool_nodes = [n for n in nodes if n['type'] == 'tool_call']
    for node in tool_nodes:
        tool_id = node['config'].get('tool_id')
        if not tool_exists(tool_id):
            errors.append(f"工具 {tool_id} 不存在")

    return {
        "valid": len(errors) == 0,
        "errors": errors,
        "warnings": warnings
    }
```

**版本控制**:
```
工作流保存 → 生成新版本号
              ↓
        存储到 workflow_versions 表
              ↓
        更新 workflow.current_version_id
              ↓
        发布到Prod → 复制版本并标记为prod
```

---

#### WF-02: 场景测试 (P0)

**功能描述**: 为工作流定义测试场景,支持仿真执行和批量回归

**测试用例结构**:
```json
{
  "id": "scenario_123",
  "workflow_id": "wf_123",
  "name": "查询订单-正常流程",
  "type": "happy_path",  // happy_path/error_case/boundary
  "description": "用户查询订单,订单存在,返回成功",

  "steps": [
    {
      "step": 1,
      "node_id": "node_welcome",
      "input": "用户呼入",
      "expected": {
        "output_type": "prompt",
        "output_contains": "您好,欢迎致电",
        "next_node": "node_ask_intent"
      }
    },
    {
      "step": 2,
      "node_id": "node_ask_intent",
      "input": "我想查一下订单",
      "expected": {
        "intent": "query_order",
        "next_node": "node_ask_order_id"
      }
    },
    {
      "step": 3,
      "node_id": "node_ask_order_id",
      "input": "订单号是123456",
      "expected": {
        "action": "tool_call",
        "tool_name": "query_order",
        "tool_params": {"order_id": "123456"},
        "next_node": "node_show_result"
      }
    },
    {
      "step": 4,
      "node_id": "node_show_result",
      "expected": {
        "output_contains": "您的订单已发货",
        "outcome": "completed"
      }
    }
  ],

  // Mock配置
  "mocks": {
    "tool_query_order": {
      "response": {
        "status": "success",
        "order_status": "shipped",
        "tracking_number": "SF1234567890"
      }
    }
  },

  "created_at": "2025-01-31T10:00:00Z",
  "created_by": "user_123"
}
```

**测试执行引擎**:
```python
class WorkflowTestRunner:
    def run_test_scenario(self, scenario_id):
        """
        执行测试场景

        Returns:
            {
                "passed": true/false,
                "steps_executed": 4,
                "steps_passed": 4,
                "steps_failed": 0,
                "execution_log": [...],
                "diff": {...}
            }
        """
        scenario = load_scenario(scenario_id)
        workflow = load_workflow(scenario.workflow_id)

        results = {
            "passed": True,
            "steps_executed": 0,
            "steps_passed": 0,
            "steps_failed": 0,
            "execution_log": [],
            "diff": {}
        }

        # 初始化测试上下文
        context = {
            "variables": {},
            "current_node": workflow.start_node,
            "mocks": scenario.mocks
        }

        # 执行每个测试步骤
        for step in scenario.steps:
            result = self.execute_step(step, context, workflow)

            results["steps_executed"] += 1
            results["execution_log"].append({
                "step": step.step,
                "node_id": step.node_id,
                "input": step.input,
                "expected": step.expected,
                "actual": result.actual,
                "passed": result.passed
            })

            if result.passed:
                results["steps_passed"] += 1
            else:
                results["steps_failed"] += 1
                results["passed"] = False
                results["diff"][step.step] = {
                    "expected": step.expected,
                    "actual": result.actual
                }

            # 更新上下文
            context.update(result.context)

        return results

    def execute_step(self, step, context, workflow):
        """执行单个测试步骤"""
        node = workflow.get_node(step.node_id)

        # 根据节点类型执行
        if node.type == "prompt":
            actual = {
                "output_type": "prompt",
                "output": node.config.content,
                "next_node": context.get("next_node")
            }
        elif node.type == "tool_call":
            # 使用Mock数据
            tool_id = node.config.tool_id
            mock_data = context["mocks"].get(tool_id)
            actual = {
                "action": "tool_call",
                "tool_name": tool_id,
                "tool_result": mock_data
            }
        # ... 其他节点类型

        # 验证结果
        passed = self.validate_result(step.expected, actual)

        return StepResult(
            passed=passed,
            actual=actual,
            context=context
        )

    def validate_result(self, expected, actual):
        """验证实际结果是否符合预期"""
        # 简单验证逻辑
        for key, value in expected.items():
            if key == "output_contains":
                if value not in actual.get("output", ""):
                    return False
            elif key == "next_node":
                if actual.get("next_node") != value:
                    return False
            # ... 其他验证规则

        return True
```

**批量测试与CI集成**:
```
1. 工作流变更 → 触发CI流水线
2. CI执行测试套件:
   - 加载所有测试场景
   - 并行执行 (提高速度)
   - 生成测试报告
3. 测试失败 → 阻止发布到Prod
4. 测试通过 → 允许发布

Jenkins/GitLab CI配置示例:
```yaml
test_workflow:
  script:
    - npm run test:workflow --project-id=proj_123
    - npm run test:workflow --project-id=proj_456
  only:
    - master
```

---

#### WF-03: 变量与上下文管理 (P0)

**功能描述**: 管理会话级变量,支持变量在节点间传递、类型校验、默认值

**变量类型系统**:
```python
class VariableType:
    STRING = "string"
    NUMBER = "number"
    BOOLEAN = "boolean"
    DATE = "date"
    OBJECT = "object"
    ARRAY = "array"

class Variable:
    def __init__(self, key, value, type=VariableType.STRING):
        self.key = key
        self.value = value
        self.type = type
        self.required = False
        self.default = None

    def validate(self):
        """校验变量值类型"""
        if self.value is None:
            return self.required == False

        if self.type == VariableType.STRING:
            return isinstance(self.value, str)
        elif self.type == VariableType.NUMBER:
            return isinstance(self.value, (int, float))
        elif self.type == VariableType.BOOLEAN:
            return isinstance(self.value, bool)
        # ... 其他类型

        return True
```

**变量作用域**:
```
1. 系统变量 (System Variables)
   - 定义: 平台预定义
   - 作用域: 全局
   - 示例: {session_id}, {current_time}, {tenant_id}

2. 用户变量 (User Variables)
   - 定义: 渠道传入 / 用户输入
   - 作用域: 会话级
   - 示例: {user.phone}, {user.name}, {user.vip_level}

3. 上下文变量 (Context Variables)
   - 定义: 工作流节点设置
   - 作用域: 会话级
   - 示例: {intent}, {order_id}, {ticket_id}

4. 临时变量 (Temporary Variables)
   - 定义: 节点执行时创建
   - 作用域: 当前节点
   - 示例: {tool_result.query_order.status}
```

**变量传递机制**:
```
节点A执行 → 设置变量 context.set("order_id", "12345")
           ↓
     传递到节点B
           ↓
节点B执行 → 读取变量 context.get("order_id")
           ↓
     调用工具 tool.call(order_id=context.get("order_id"))
           ↓
     返回结果
           ↓
     存储结果 context.set("order_info", result)
```

**变量序列化**:
```json
{
  "session_id": "sess_123",
  "variables": {
    "system": {
      "session_id": "sess_123",
      "current_time": "2025-01-31T12:30:00Z",
      "tenant_id": "tenant_123",
      "project_id": "proj_123"
    },
    "user": {
      "phone": "+8613800138000",
      "name": "张三",
      "vip_level": 3
    },
    "context": {
      "intent": "query_order",
      "order_id": "123456",
      "order_info": {
        "status": "shipped",
        "tracking_number": "SF1234567890"
      }
    }
  },
  "updated_at": "2025-01-31T12:30:05Z"
}
```

**变量持久化**:
```
会话进行中 → 变量存储到Redis (快速读写)
              ↓
        会话结束 → 序列化变量到PostgreSQL
              ↓
        会话恢复 → 从PostgreSQL加载变量
```

---

#### WF-04: 策略引擎 (P0)

**功能描述**: 配置对话策略,包括低置信度处理、敏感词过滤、转人工策略等

**策略类型与执行顺序**:
```
策略优先级 (从高到低):
1. 安全策略 (敏感词/合规)
2. 降级策略 (系统错误/超时)
3. 对话策略 (低置信度/重复确认)
4. 业务策略 (转人工/结束会话)

每个LLM响应后执行策略检查
```

**策略定义**:
```json
{
  "workflow_id": "wf_123",
  "policies": [
    {
      "id": "policy_sensitive_words",
      "name": "敏感词过滤",
      "type": "security",
      "priority": 100,
      "enabled": true,
      "trigger": {
        "condition": "response_contains_sensitive_words",
        "words": ["暴力", "恐怖", "自杀", "炸弹"]
      },
      "action": {
        "type": "replace",
        "replacement": "抱歉,我无法回答该问题",
        "log_level": "warning"
      }
    },
    {
      "id": "policy_low_confidence",
      "name": "低置信度处理",
      "type": "dialogue",
      "priority": 50,
      "enabled": true,
      "trigger": {
        "condition": "llm_confidence < 0.6"
      },
      "action": {
        "type": "clarify",
        "message": "抱歉,我没有完全理解您的问题,能否重新描述?",
        "max_retries": 2
      }
    },
    {
      "id": "policy_llm_timeout",
      "name": "LLM超时降级",
      "type": "fallback",
      "priority": 90,
      "enabled": true,
      "trigger": {
        "condition": "llm_response_time > 10000"  // 10秒
      },
      "action": {
        "type": "use_fallback_script",
        "script_id": "script_fallback_01",
        "log_level": "error"
      }
    },
    {
      "id": "policy_handoff",
      "name": "转人工策略",
      "type": "business",
      "priority": 30,
      "enabled": true,
      "trigger": {
        "condition": "retry_count >= 3 OR user_requests_human"
      },
      "action": {
        "type": "handoff",
        "queue": "general_queue",
        "reason": "auto_handoff"
      }
    }
  ]
}
```

**策略执行引擎**:
```python
class PolicyEngine:
    def __init__(self, policies):
        self.policies = sorted(policies, key=lambda p: p.priority, reverse=True)

    def evaluate(self, context, llm_response):
        """
        评估策略并返回动作

        Args:
            context: 会话上下文
            llm_response: LLM响应

        Returns:
            {
                "action": "allow/replace/clarify/handoff/...",
                "message": "...",
                "next_node": "...",
                "log": {...}
            }
        """
        for policy in self.policies:
            if not policy.enabled:
                continue

            if self._check_trigger(policy.trigger, context, llm_response):
                # 记录策略命中
                self._log_policy_hit(policy, context)

                # 执行策略动作
                return self._execute_action(policy.action, context)

        # 默认: 允许通过
        return {"action": "allow"}

    def _check_trigger(self, trigger, context, llm_response):
        """检查策略触发条件"""
        if trigger.condition == "response_contains_sensitive_words":
            return any(word in llm_response.text for word in trigger.words)

        elif trigger.condition == "llm_confidence < 0.6":
            return llm_response.confidence < 0.6

        elif trigger.condition == "llm_response_time > 10000":
            return llm_response.response_time_ms > 10000

        # ... 其他条件

        return False

    def _execute_action(self, action, context):
        """执行策略动作"""
        if action.type == "replace":
            return {
                "action": "replace",
                "message": action.replacement
            }

        elif action.type == "clarify":
            context.increment_retry_count()
            return {
                "action": "clarify",
                "message": action.message,
                "max_retries": action.max_retries
            }

        elif action.type == "use_fallback_script":
            script = load_script(action.script_id)
            return {
                "action": "use_fallback_script",
                "message": script.content
            }

        elif action.type == "handoff":
            return {
                "action": "handoff",
                "queue": action.queue,
                "reason": action.reason
            }

        # ... 其他动作
```

**策略A/B测试** (P2):
```
同一策略定义多个版本
  ↓
随机分配用户到不同版本
  ↓
统计各版本效果 (完成率/转人工率)
  ↓
选择最优版本全量发布
```

---

### 3.5 Agent与工具 (AG)

#### AG-01: Agent配置与运行时 (P0)

**功能描述**: 配置LLM Agent,包括提示词、模型参数、知识库绑定、工具绑定

**Agent配置详解**:
```json
{
  "id": "agent_123",
  "project_id": "proj_123",
  "name": "客服助手",
  "description": "处理客服咨询的AI助手",

  // 提示词配置
  "prompt_config": {
    "system_prompt": "你是一个专业的客服助手,负责回答用户关于订单、物流、退换货等问题。请保持友好、专业的语气。",
    "system_prompt_template": null,  // 或使用模板
    "few_shots": [  // 少样本示例
      {
        "user": "我想查订单",
        "assistant": "好的,请提供您的订单号"
      },
      {
        "user": "订单号是123456",
        "assistant": "您的订单已发货,快递单号是SF1234567890"
      }
    ],
    "dynamic_variables": [
      {
        "key": "company_name",
        "value": "XX公司",
        "description": "公司名称"
      },
      {
        "key": "business_hours",
        "value": "9:00-18:00",
        "description": "营业时间"
      }
    ]
  },

  // 模型配置
  "model_config": {
    "provider": "openai",  // openai/anthropic/azure/cohere
    "model_name": "gpt-4",
    "api_key_id": "credential_openai_123",
    "temperature": 0.7,
    "max_tokens": 1000,
    "top_p": 1.0,
    "frequency_penalty": 0.0,
    "presence_penalty": 0.0,
    "stream": true,
    "timeout": 10000  // 毫秒
  },

  // 知识库配置
  "knowledge_config": {
    "enabled": true,
    "kb_ids": ["kb_123", "kb_456"],
    "retrieval_config": {
      "mode": "hybrid",  // vector/qa/hybrid
      "top_k": 3,
      "score_threshold": 0.7,
      "rerank_enabled": true,
      "rerank_model": "cross-encoder"
    },
    "citation_enabled": true,  // 是否在回答中引用来源
    "max_context_length": 2000  // 最大上下文字符数
  },

  // 工具配置
  "tools_config": {
    "enabled": true,
    "tool_ids": ["tool_query_order", "tool_create_ticket"],
    "tool_choice": "auto",  // auto/required/none
    "parallel_tool_calls": true,  // 是否支持并行调用
    "tool_execution_timeout": 5000
  },

  // 对话配置
  "conversation_config": {
    "max_turns": 20,  // 最大轮次
    "max_duration_seconds": 300,  // 最大会话时长
    "memory_enabled": true,  // 是否启用记忆
    "memory_window": 5,  // 记忆最近N轮对话
    "context_compression": true  // 是否压缩上下文
  },

  // 安全配置
  "safety_config": {
    "pii_detection_enabled": true,  // PII检测
    "pii_masking": true,  // 是否脱敏
    "content_filter_enabled": true,  // 内容过滤
    "jailbreak_detection_enabled": true  // 越狱攻击检测
  },

  // 版本
  "version": "2.1.0",
  "environment": "dev",  // dev/prod
  "status": "active",  // active/archived
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-31T10:00:00Z"
}
```

**Agent运行时流程**:
```
1. 会话开始 → 加载Agent配置 (版本锁定)
2. 用户输入 → ASR转文本
3. 构建消息上下文:
   - 系统提示词
   - 少样本示例
   - 历史对话 (memory_window)
   - 动态变量替换
4. 判断是否需要检索:
   - 如果启用知识库 → 向量检索
   - 如果启用QA → QA匹配
   - 合并检索结果到上下文
5. 判断是否需要工具:
   - LLM Function Calling
   - 提取工具参数
   - 执行工具调用
6. LLM生成回答
7. 安全检查:
   - PII检测与脱敏
   - 内容过滤
   - 越狱攻击检测
8. 策略检查 (见WF-04)
9. TTS合成
10. 播放给用户
```

**提示词模板引擎**:
```python
def render_prompt_template(template, variables):
    """
    渲染提示词模板

    支持变量:
    - {company_name}: 公司名称
    - {business_hours}: 营业时间
    - {faq}: 常见问题列表
    - {policies}: 政策文档
    """
    prompt = template

    # 替换动态变量
    for var in variables:
        prompt = prompt.replace(f"{{{var.key}}}", var.value)

    # 插入FAQ (如果有)
    if "{faq}" in prompt:
        faq_content = get_faq_content(variables.get("kb_ids"))
        prompt = prompt.replace("{faq}", faq_content)

    # 插入政策 (如果有)
    if "{policies}" in prompt:
        policy_content = get_policy_content(variables.get("kb_ids"))
        prompt = prompt.replace("{policies}", policy_content)

    return prompt
```

**知识库检索集成**:
```
用户提问 → LLM判断是否需要检索 (向量相似度阈值)
        ↓
      需要检索 → 并行执行:
                  - 向量检索 (Top-K文档)
                  - QA匹配 (精确问答)
        ↓
      合并结果 → 去重/重排序
        ↓
      构建上下文 → 插入到LLM提示词
        ↓
        LLM生成 → 基于检索结果回答
        ↓
      引用来源 → "根据文档XXX,..." (可选)
```

---

#### AG-02: 工具定义与执行 (P0)

**功能描述**: 定义Agent可调用的工具,支持参数校验、超时、重试、降级

**工具定义规范**:
```json
{
  "id": "tool_query_order",
  "name": "查询订单",
  "description": "根据订单号查询订单状态、物流信息",
  "category": "business",  // business/integration/system

  // 参数定义 (JSON Schema)
  "parameters": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string",
        "description": "订单号",
        "minLength": 6,
        "maxLength": 20,
        "pattern": "^\\d+$",
        "required": true
      },
      "phone": {
        "type": "string",
        "description": "手机号 (后4位验证)",
        "minLength": 11,
        "maxLength": 11,
        "pattern": "^1\\d{10}$",
        "required": false
      }
    },
    "required": ["order_id"]
  },

  // 连接器配置
  "connector": {
    "id": "connector_crm_123",
    "type": "http",
    "auth": {
      "type": "api_key",
      "api_key_id": "credential_crm_api_key"
    }
  },

  // 请求配置
  "request": {
    "method": "POST",
    "url": "https://api.crm.com/orders/query",
    "headers": {
      "Content-Type": "application/json",
      "Authorization": "Bearer {connector.api_key}"
    },
    "body_template": {
      "order_id": "{{tool_params.order_id}}",
      "phone_last4": "{{tool_params.phone|slice(-4)}}"
    },
    "timeout": 5000,
    "retry": 2,
    "backoff": "exponential"
  },

  // 响应处理
  "response": {
    "success_condition": "$.status == 'success'",
    "data_mapping": {
      "order_status": "$.data.order_status",
      "tracking_number": "$.data.tracking_number",
      "estimated_delivery": "$.data.estimated_delivery"
    },
    "error_mapping": {
      "order_not_found": "$.error_code == '404'",
      "invalid_order_id": "$.error_code == '400'"
    }
  },

  // 降级策略
  "fallback": {
    "enabled": true,
    "on_error": ["timeout", "5xx", "network_error"],
    "action": "use_fallback_message",
    "fallback_message": "查询订单失败,请稍后再试或转人工处理"
  },

  // 审计
  "audit": {
    "log_request": true,
    "log_response": true,
    "mask_sensitive_fields": ["phone"]
  },

  "created_at": "2025-01-01T00:00:00Z"
}
```

**工具执行引擎**:
```python
class ToolExecutor:
    def execute(self, tool_id, parameters, context):
        """
        执行工具调用

        Args:
            tool_id: 工具ID
            parameters: LLM提取的参数
            context: 会话上下文

        Returns:
            {
                "success": true/false,
                "result": {...},
                "error": "...",
                "duration_ms": 500
            }
        """
        tool = load_tool(tool_id)

        # 1. 参数校验
        validation_result = self._validate_parameters(tool, parameters)
        if not validation_result.valid:
            return {
                "success": False,
                "error": f"参数校验失败: {validation_result.error}"
            }

        # 2. 构建请求
        request = self._build_request(tool, parameters, context)

        # 3. 执行请求 (带重试)
        try:
            response = self._execute_with_retry(
                request,
                max_retries=tool.request.retry,
                backoff=tool.request.backoff
            )
        except TimeoutError:
            # 超时降级
            return self._handle_fallback(tool, "timeout")
        except HTTPError as e:
            # HTTP错误降级
            return self._handle_fallback(tool, f"http_{e.status_code}")

        # 4. 解析响应
        parsed_result = self._parse_response(tool, response)

        # 5. 记录审计日志
        self._audit_log(tool, parameters, parsed_result)

        return {
            "success": True,
            "result": parsed_result,
            "duration_ms": response.duration_ms
        }

    def _validate_parameters(self, tool, parameters):
        """校验参数"""
        schema = tool.parameters
        validator = jsonschema.Draft7Validator(schema)
        errors = []

        for error in validator.iter_errors(parameters):
            errors.append(f"{error.path}: {error.message}")

        return ValidationResult(
            valid=len(errors) == 0,
            errors=errors
        )

    def _execute_with_retry(self, request, max_retries, backoff):
        """带重试的执行"""
        last_error = None
        delay = 1000  # 初始延迟1秒

        for attempt in range(max_retries + 1):
            try:
                response = httpx.request(
                    method=request.method,
                    url=request.url,
                    headers=request.headers,
                    json=request.body,
                    timeout=request.timeout / 1000
                )
                response.raise_for_status()
                return response

            except (TimeoutError, HTTPError) as e:
                last_error = e
                if attempt < max_retries:
                    time.sleep(delay / 1000)
                    delay *= 2 if backoff == "exponential" else 1

        raise last_error

    def _handle_fallback(self, tool, error_type):
        """处理降级"""
        if not tool.fallback.enabled:
            return {
                "success": False,
                "error": f"工具调用失败: {error_type}"
            }

        if error_type in tool.fallback.on_error:
            if tool.fallback.action == "use_fallback_message":
                return {
                    "success": False,
                    "error": tool.fallback.fallback_message,
                    "fallback": True
                }

        return {
            "success": False,
            "error": f"工具调用失败: {error_type}"
        }
```

**内置工具库**:
```
1. create_ticket (创建工单)
   - 参数: summary, description, priority
   - 连接器: Zendesk/HubSpot/自定义

2. send_verification_code (发送验证码)
   - 参数: phone, type (login/verify)
   - 连接器: 短信服务商 (阿里云/腾讯云)

3. check_balance (查询余额)
   - 参数: user_id, account_type
   - 连接器: 支付系统API

4. schedule_appointment (预约)
   - 参数: date, time, service_type
   - 连接器: 预约系统API

5. query_faq (查询FAQ)
   - 参数: question
   - 连接器: 内置知识库
```

**与集成模块协作**:
```
工具定义 → 引用连接器ID
            ↓
      工具执行 → 加载连接器凭证
            ↓
      发起HTTP请求
            ↓
      连接器失败 → 触发降级策略
            ↓
      记录到审计日志
```

---

### 3.6 语音能力 (VO)

#### VO-01: ASR实时转写 (P0)

**功能描述**: 实时将语音流转换为文本,支持流式识别、VAD、标点、热词

**ASR配置详解**:
```json
{
  "project_id": "proj_123",
  "asr_config": {
    // 供应商选择
    "provider": "vendor_a",  // 支持多供应商
    "model": "general",  // 通用模型/电话模型/定制模型

    // 语言与格式
    "language": "zh-CN",
    "enable_punctuation": true,  // 是否添加标点
    "enable_numbers": true,  // 数字转换 (123 → 一百二十三)
    "format": "text",  // text/json/time_markers

    // VAD配置
    "vad_config": {
      "enabled": true,
      "silence_duration_ms": 800,  // 静音多久认为一句话结束
      "speech_threshold": 0.5,  // 语音检测阈值 (0-1)
      "padding_duration_ms": 200  // 句首句尾保留的音频
    },

    // 热词增强
    "hotwords": [
      {"word": "订单", "boost": 2.0},
      {"word": "退款", "boost": 1.5},
      {"word": "投诉", "boost": 1.5}
    ],

    // 流式配置
    "streaming": true,
    "chunk_size": 1024,  // 音频块大小 (字节)
    "interim_results": true,  // 是否返回中间结果

    // 后处理
    "post_processing": {
      "filter_disfluency": true,  // 过滤口语词 (嗯/啊)
      "normalize": true,  // 归一化 (日期/数字/单位)
      "redact_pii": false  // PII脱敏
    },

    // 性能优化
    "profanity_filter": false,  # 脏话过滤
    "auto_language_detection": false  # 自动语言检测
  }
}
```

**实时转写流程**:
```
1. Twilio音频流 → WebSocket连接
2. 接收音频块 (每100ms)
3. 累积音频缓冲区
4. VAD检测语音活动:
   - 检测到语音 → 开始转写
   - 检测到静音 → 结束当前句子
5. 调用ASR API:
   - 流式请求
   - 返回中间结果
   - 返回最终结果
6. 后处理:
   - 添加标点
   - 数字转换
   - 过滤口语词
7. 返回转写文本给Agent
```

**与Agent集成**:
```
ASR转写 → 传递给LLM
          ↓
    LLM生成回答 → TTS合成
          ↓
    用户打断 (Barge-in)
          ↓
    TTS停止 → ASR继续转写
```

**转写质量监控**:
```python
class ASRQualityMonitor:
    def __init__(self):
        self.metrics = {
            "total_duration_ms": 0,
            "silence_duration_ms": 0,
            "speech_duration_ms": 0,
            "interim_results": 0,
            "final_results": 0,
            "confidence_scores": []
        }

    def on_result(self, result):
        """处理转写结果"""
        if result.is_final:
            self.metrics["final_results"] += 1
            self.metrics["confidence_scores"].append(result.confidence)
        else:
            self.metrics["interim_results"] += 1

    def get_quality_report(self):
        """生成质量报告"""
        if self.metrics["final_results"] == 0:
            return None

        avg_confidence = sum(self.metrics["confidence_scores"]) / len(self.metrics["confidence_scores"])
        speech_ratio = self.metrics["speech_duration_ms"] / self.metrics["total_duration_ms"]

        return {
            "avg_confidence": avg_confidence,
            "speech_ratio": speech_ratio,
            "silence_ratio": 1 - speech_ratio,
            "interim_to_final_ratio": self.metrics["interim_results"] / self.metrics["final_results"]
        }
```

---

#### VO-02: TTS语音合成 (P0)

**功能描述**: 将文本转换为语音,支持流式播放、打断、多声线、SSML

**TTS配置详解**:
```json
{
  "project_id": "proj_123",
  "tts_config": {
    // 供应商选择
    "provider": "vendor_a",
    "model": "neural",  // standard/neural

    // 声音选择
    "voice_id": "voice_zh_female_01",
    "voice_name": "Xiaoxiao",
    "voice_gender": "female",
    "voice_language": "zh-CN",

    // 语音参数
    "speed": 1.0,  // 语速 (0.5 - 2.0)
    "pitch": 1.0,  // 音调 (0.5 - 2.0)
    "volume": 1.0,  // 音量 (0.0 - 1.0)

    // 高级功能
    "enable_ssml": false,  // 是否支持SSML
    "enable_style": false,  # 风格控制 (emotional/neutral)
    "style": "cheerful",  # 情感风格

    // 流式配置
    "streaming": true,
    "chunk_size": 1024,

    // 优化
    "optimize_latency": true  # 低延迟模式
  }
}
```

**流式合成与播放**:
```
1. LLM生成回答 (流式)
2. 分句处理 (按标点符号)
3. 逐句TTS合成:
   - 句子1 → TTS合成 → 音频块1 → 播放
   - 句子2 → TTS合成 → 音频块2 → 播放
   - ...
4. 打断检测:
   - 用户开始说话 → 停止当前播放
   - 放弃未合成部分
```

**打断机制**:
```
VAD检测到用户说话
        ↓
    判断能量阈值
        ↓
    超过阈值 → 停止TTS播放
        ↓
    清空播放队列
        ↓
    通知ASR开始转写
```

**与工作流集成**:
```
工作流节点 → 配置TTS参数
                ↓
          引用声线ID
                ↓
          节点执行 → 生成文本
                ↓
          传递给TTS服务
                ↓
          返回音频流
                ↓
          通过WebSocket发送给Twilio
```

---

### 3.7 会话管理 (CONV)

#### CONV-01: 会话生命周期管理 (P0)

**功能描述**: 管理会话的完整生命周期,从创建到结束的所有状态转换

**会话状态机详解**:
```
CREATED (已创建)
  ↓
RINGING (振铃中) - 用户呼入,等待接听
  ↓
CONNECTED (已接通) - 用户接听
  ↓
AI_ACTIVE (AI接管) - AI开始对话
  ↓
  ├─ TOOL_RUNNING (工具执行中) - 执行工具调用
  │   ↓
  │   └─ AI_ACTIVE (返回AI)
  │
  ├─ HANDOFF_PENDING (转人工中) - 等待人工接入
  │   ↓
  │   HUMAN_ACTIVE (人工接管) - 人工已接听
  │   ↓
  │   ENDED (已结束)
  │
  └─ ENDED (已结束) - 正常结束

FAILED (失败) - 任何阶段发生错误
```

**状态转换规则**:
```python
class ConversationStateMachine:
    def __init__(self, session_id):
        self.session_id = session_id
        self.state = "CREATED"
        self.state_history = []

    def transition_to(self, new_state, context):
        """状态转换"""
        # 检查转换是否合法
        if not self._is_valid_transition(self.state, new_state):
            raise InvalidTransitionError(
                f"Cannot transition from {self.state} to {new_state}"
            )

        # 记录历史
        self.state_history.append({
            "from": self.state,
            "to": new_state,
            "timestamp": datetime.now(),
            "context": context
        })

        # 执行转换
        old_state = self.state
        self.state = new_state

        # 触发事件
        self._on_state_changed(old_state, new_state, context)

    def _is_valid_transition(self, from_state, to_state):
        """检查状态转换是否合法"""
        valid_transitions = {
            "CREATED": ["RINGING", "FAILED"],
            "RINGING": ["CONNECTED", "FAILED", "ENDED"],
            "CONNECTED": ["AI_ACTIVE", "FAILED"],
            "AI_ACTIVE": ["TOOL_RUNNING", "HANDOFF_PENDING", "ENDED", "FAILED"],
            "TOOL_RUNNING": ["AI_ACTIVE", "HANDOFF_PENDING", "FAILED"],
            "HANDOFF_PENDING": ["HUMAN_ACTIVE", "ENDED", "FAILED"],
            "HUMAN_ACTIVE": ["ENDED"],
            "FAILED": ["ENDED"]
        }

        return to_state in valid_transitions.get(from_state, [])
```

**会话上下文管理**:
```json
{
  "session_id": "sess_123",
  "project_id": "proj_123",
  "channel_id": "channel_123",
  "agent_id": "agent_123",
  "workflow_id": "wf_123",

  // 状态
  "state": "AI_ACTIVE",
  "current_node_id": "node_123",
  "turn_count": 5,

  // 变量
  "variables": {
    "user": {
      "phone": "+8613800138000",
      "name": "张三"
    },
    "context": {
      "intent": "query_order",
      "order_id": "123456"
    }
  },

  // 统计
  "metrics": {
    "asr_duration_ms": 15000,
    "llm_duration_ms": 3000,
    "tts_duration_ms": 2000,
    "tool_call_count": 2,
    "handoff_count": 0
  },

  // 时间
  "created_at": "2025-01-31T10:00:00Z",
  "connected_at": "2025-01-31T10:00:05Z",
  "updated_at": "2025-01-31T10:05:30Z"
}
```

**与所有模块集成**:
```
会话创建 → 加载项目配置
          ↓
    加载Agent配置 (版本锁定)
          ↓
    加载工作流 (版本锁定)
          ↓
    加载知识库 (版本锁定)
          ↓
    初始化会话上下文
          ↓
    会话进行中:
      - ASR转写 → 更新转写记录
      - LLM推理 → 记录到事件日志
      - 工具调用 → 记录到工具调用日志
      - TTS合成 → 记录到TTS日志
      - 工作流节点执行 → 更新当前节点
          ↓
    会话结束:
      - 计算成本
      - 更新统计指标
      - 触发Webhook
      - 生成会话报告
```

---

#### CONV-02: 会话详情与回放 (P0)

**功能描述**: 查看单次会话的完整信息,支持转写、事件、成本的可视化

**会话详情数据结构**:
```json
{
  "session": {
    "id": "sess_123",
    "project_id": "proj_123",
    "channel": {
      "type": "phone",
      "phone_number": "+8613800138000",
      "direction": "inbound"
    },
    "status": "ended",
    "outcome": {
      "result": "completed",
      "intent": "query_order",
      "sentiment": "neutral",
      "satisfaction_score": null
    },
    "timing": {
      "created_at": "2025-01-31T10:00:00Z",
      "connected_at": "2025-01-31T10:00:05Z",
      "ended_at": "2025-01-31T10:05:30Z",
      "duration_seconds": 325
    }
  },

  // 转写文本
  "transcript": {
    "turns": [
      {
        "sequence": 1,
        "speaker": "agent",
        "text": "您好,欢迎致电XX公司,请问有什么可以帮您?",
        "timestamp": "2025-01-31T10:00:06Z",
        "confidence": 1.0
      },
      {
        "sequence": 2,
        "speaker": "user",
        "text": "我想查一下订单",
        "timestamp": "2025-01-31T10:00:10Z",
        "confidence": 0.95
      },
      {
        "sequence": 3,
        "speaker": "agent",
        "text": "好的,请提供您的订单号",
        "timestamp": "2025-01-31T10:00:11Z",
        "confidence": 1.0
      }
    ],
    "full_text": "AI: 您好,欢迎致电XX公司,请问有什么可以帮您?\nUser: 我想查一下订单\nAI: 好的,请提供您的订单号"
  },

  // 事件时间轴
  "events": [
    {
      "id": "evt_001",
      "type": "session_created",
      "timestamp": "2025-01-31T10:00:00Z",
      "data": {"channel": "phone", "phone_number": "+8613800138000"}
    },
    {
      "id": "evt_002",
      "type": "intent_detected",
      "timestamp": "2025-01-31T10:00:12Z",
      "data": {"intent": "query_order", "confidence": 0.92}
    },
    {
      "id": "evt_003",
      "type": "tool_called",
      "timestamp": "2025-01-31T10:00:15Z",
      "data": {
        "tool_name": "query_order",
        "parameters": {"order_id": "123456"},
        "result": {"status": "success", "order_status": "shipped"},
        "duration_ms": 500
      }
    },
    {
      "id": "evt_004",
      "type": "session_ended",
      "timestamp": "2025-01-31T10:05:30Z",
      "data": {"outcome": "completed"}
    }
  ],

  // 成本明细
  "cost": {
    "asr": {
      "duration_seconds": 180,
      "rate_per_hour": 0.5,
      "total": 0.025
    },
    "llm": {
      "input_tokens": 1500,
      "output_tokens": 800,
      "input_rate_per_1k": 0.0015,
      "output_rate_per_1k": 0.002,
      "total": 0.0037
    },
    "tts": {
      "characters": 2500,
      "rate_per_1k": 0.015,
      "total": 0.0375
    },
    "telephony": {
      "duration_minutes": 5.42,
      "rate_per_minute": 0.02,
      "total": 0.1084
    },
    "total": 0.1746
  },

  // 录音
  "recording": {
    "url": "https://storage.example.com/recordings/sess_123.mp3",
    "duration_seconds": 325,
    "file_size_bytes": 5200000
  }
}
```

**会话详情页面布局**:
```
┌─────────────────────────────────────────────────────────────┐
│ 会话详情: sess_123                        [导出] [录音] [返回]│
├─────────────────────────────────────────────────────────────┤
│ 基本信息                                                    │
│ • 来电号码: +8613800138000    • 时长: 5分25秒               │
│ • 意图: 查询订单              • 结果: 完成                  │
│ • 开始时间: 2025-01-31 10:00:00                            │
├─────────────────────────────────────────────────────────────┤
│ 成本分析                                                    │
│ ASR: $0.025  LLM: $0.004  TTS: $0.038  通话: $0.108        │
│ 总计: $0.174                                                │
├─────────────────────────────────────────────────────────────┤
│ 对话转写                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ [AI] 10:00:06                                          │  │
│ │ 您好,欢迎致电XX公司,请问有什么可以帮您?                │  │
│ │                                                       │  │
│ │ [用户] 10:00:10                                       │  │
│ │ 我想查一下订单                                         │  │
│ │                                                       │  │
│ │ [AI] 10:00:11                                         │  │
│ │ 好的,请提供您的订单号                                   │  │
│ │                                                       │  │
│ │ [用户] 10:00:15                                       │  │
│ │ 订单号是123456                                         │  │
│ └───────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│ 事件时间轴                                                  │
│ ● 10:00:00  会话开始                                        │
│ ● 10:00:12  意图识别: query_order (置信度: 0.92)            │
│ ● 10:00:15  工具调用: query_order (耗时: 500ms)             │
│ ● 10:05:30  会话结束                                        │
└─────────────────────────────────────────────────────────────┘
```

**录音播放器功能**:
```
- 播放/暂停
- 跳转到指定时间戳 (点击转写文本自动跳转)
- 变速播放 (0.5x / 1x / 1.5x / 2x)
- 下载 (需权限)
- 波形可视化 (可选)
```

---

### 3.8 分析与报表 (ANA)

#### ANA-01: 实时指标看板 (P0)

**功能描述**: 实时展示核心业务指标,支持按时间、项目、渠道聚合

**指标定义与计算**:
```python
class MetricsCalculator:
    def calculate_completion_rate(self, start_date, end_date, filters):
        """
        计算完成率

        Formula: 完成会话数 / 总会话数

        Returns:
            {
                "metric": "completion_rate",
                "value": 0.68,
                "total_conversations": 1000,
                "completed_conversations": 680,
                "trend": "+5%"  # 与上周对比
            }
        """
        query = """
        SELECT
            COUNT(*) as total,
            SUM(CASE WHEN outcome = 'completed' THEN 1 ELSE 0 END) as completed
        FROM conversations
        WHERE started_at BETWEEN %s AND %s
          AND project_id = %s
        """
        result = db.execute(query, [start_date, end_date, filters.project_id])

        completion_rate = result.completed / result.total if result.total > 0 else 0

        # 计算趋势
        last_week_value = self._get_last_week_metric("completion_rate", filters)
        trend = (completion_rate - last_week_value) / last_week_value if last_week_value > 0 else 0

        return {
            "metric": "completion_rate",
            "value": completion_rate,
            "total_conversations": result.total,
            "completed_conversations": result.completed,
            "trend": f"{trend:+.1%}"
        }

    def calculate_avg_handle_time(self, start_date, end_date, filters):
        """
        计算平均处理时长

        Formula: 总通话时长 / 完成会话数
        """
        query = """
        SELECT
            AVG(duration_seconds) as avg_duration,
            COUNT(*) as count
        FROM conversations
        WHERE started_at BETWEEN %s AND %s
          AND outcome = 'completed'
          AND project_id = %s
        """
        result = db.execute(query, [start_date, end_date, filters.project_id])

        return {
            "metric": "avg_handle_time",
            "value": result.avg_duration,
            "unit": "seconds",
            "count": result.count
        }

    def calculate_handoff_rate(self, start_date, end_date, filters):
        """
        计算转人工率

        Formula: 转人工会话数 / 总会话数
        """
        query = """
        SELECT
            COUNT(*) as total,
            SUM(CASE WHEN outcome = 'escalated' THEN 1 ELSE 0 END) as handoff
        FROM conversations
        WHERE started_at BETWEEN %s AND %s
          AND project_id = %s
        """
        result = db.execute(query, [start_date, end_date, filters.project_id])

        handoff_rate = result.handoff / result.total if result.total > 0 else 0

        return {
            "metric": "handoff_rate",
            "value": handoff_rate,
            "total_conversations": result.total,
            "handoff_conversations": result.handoff
        }
```

**实时指标聚合**:
```
会话事件 → Kafka消息队列
              ↓
        Flink实时计算
              ↓
        Redis聚合结果 (TTL: 5分钟)
              ↓
        前端轮询 (每5秒) 或 WebSocket推送
```

**看板布局**:
```
┌─────────────────────────────────────────────────────────────┐
│ 核心指标看板                    时间范围: [今日 ▼] [刷新]     │
├─────────────────────────────────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│ │  呼入量  │ │  完成率  │ │ 转人工率 │ │平均时长  │        │
│ │  1,234   │ │  68%    │ │  32%    │ │  4m 32s  │        │
│ │  ↑ 12%   │ │  ↑ 5%   │ │  ↓ 3%   │ │  ↓ 8s   │        │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘        │
├─────────────────────────────────────────────────────────────┤
│ 呼入量趋势 (24小时)                                         │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 150 │                    ●                            │  │
│ │ 100 │          ●       ● ●                           │  │
│ │  50 │    ●   ● ● ●   ●   ● ●   ●                     │  │
│ │   0 │─────────────────────────────────────            │  │
│ │     │  0  4  8  12  16  20  24                       │  │
│ └───────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│ 意图分布                                                   │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 查询订单     ████████████ 45%                         │  │
│ │ 退换货      ████████ 32%                             │  │
│ │ 投诉咨询    ████ 15%                                  │  │
│ │ 其他         ███ 8%                                   │  │
│ └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

#### ANA-02: 成本分析 (P0)

**功能描述**: 按项目、会话、渠道拆分成本,支持成本预算告警

**成本数据模型**:
```sql
-- 成本记录表
CREATE TABLE cost_records (
  id UUID PRIMARY KEY,
  session_id UUID REFERENCES conversations(id),
  project_id UUID REFERENCES projects(id),
  channel_id UUID REFERENCES channels(id),

  -- 成本类型
  cost_type VARCHAR(20),  -- asr/llm/tts/telephony

  -- 用量
  usage_quantity FLOAT,  -- 时长/字符数/token数/分钟数
  usage_unit VARCHAR(20),  -- seconds/characters/tokens/minutes

  -- 单价
  unit_price FLOAT,  -- 每单位价格

  -- 总成本
  total_cost FLOAT,

  -- 时间
  occurred_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 成本聚合表 (按项目/天聚合)
CREATE TABLE cost_aggregates (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  date DATE,

  -- 各类成本
  asr_cost FLOAT DEFAULT 0,
  llm_cost FLOAT DEFAULT 0,
  tts_cost FLOAT DEFAULT 0,
  telephony_cost FLOAT DEFAULT 0,
  total_cost FLOAT DEFAULT 0,

  -- 会话数
  conversation_count INTEGER,

  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(project_id, date)
);
```

**成本计算逻辑**:
```python
class CostCalculator:
    def calculate_asr_cost(self, duration_seconds, provider):
        """计算ASR成本"""
        pricing = {
            "vendor_a": {
                "rate_per_hour": 0.5,  # 每小时$0.5
                "min_charge": 0.001  # 最小计费单位
            }
        }

        rate = pricing[provider]["rate_per_hour"]
        cost = (duration_seconds / 3600) * rate
        return max(cost, pricing[provider]["min_charge"])

    def calculate_llm_cost(self, input_tokens, output_tokens, model):
        """计算LLM成本"""
        pricing = {
            "gpt-4": {
                "input_rate_per_1k": 0.03,
                "output_rate_per_1k": 0.06
            },
            "gpt-3.5-turbo": {
                "input_rate_per_1k": 0.0015,
                "output_rate_per_1k": 0.002
            }
        }

        model_pricing = pricing[model]
        input_cost = (input_tokens / 1000) * model_pricing["input_rate_per_1k"]
        output_cost = (output_tokens / 1000) * model_pricing["output_rate_per_1k"]
        return input_cost + output_cost

    def calculate_tts_cost(self, characters, provider):
        """计算TTS成本"""
        pricing = {
            "vendor_a": {
                "rate_per_1k": 0.015  # 每1000字符$0.015
            }
        }

        rate = pricing[provider]["rate_per_1k"]
        return (characters / 1000) * rate

    def calculate_telephony_cost(self, duration_minutes, provider):
        """计算通话成本"""
        pricing = {
            "twilio": {
                "rate_per_minute": 0.02
            }
        }

        rate = pricing[provider]["rate_per_minute"]
        return duration_minutes * rate
```

**成本预算告警**:
```
项目设置成本预算
    ↓
每月预算: $1000
    ↓
实时累计成本
    ↓
达到80% ($800) → 发送预警邮件
    ↓
达到90% ($900) → 发送告警邮件 + 钉钉
    ↓
达到100% ($1000) → 暂停服务 (可选)
```

**成本分析API**:
```
GET /api/analytics/costs
  ?project_id=proj_123
  &start_date=2025-01-01
  &end_date=2025-01-31
  &group_by=session  # session/project/channel

返回:
{
  "total_cost": 123.45,
  "breakdown": {
    "asr": 15.23,
    "llm": 45.67,
    "tts": 23.45,
    "telephony": 39.10
  },
  "by_session": [
    {"session_id": "sess_001", "cost": 0.25},
    {"session_id": "sess_002", "cost": 0.18},
    ...
  ],
  "trend": {
    "vs_last_month": "+12%",
    "forecast": 150.00  # 月底预测
  }
}
```

---
### 3.9 外呼管理模块

#### 3.9.1 模块概述

**业务价值**: 支持6笔交易，约$1,123K收入
- Asahi: 物流订单确认/催收
- AFL: 会员续费外呼
- Flamengo: 会员销售外呼
- Home Credit: 催收外呼
- Elo: 客户回访
- Manulife: 保单提醒

**核心能力**:
- 批量外呼任务管理
- 联系人列表管理
- 外呼执行引擎
- 结果追踪与分析
- 合规控制

---

#### 3.9.2 联系人列表管理

#### 功能描述
提供可视化的联系人列表管理，支持批量导入、字段自定义、分组管理。

#### 页面布局
```
导航路径: /projects/:id/outbound/contacts

┌─────────────────────────────────────────────────────────────┐
│ 联系人管理              [导入联系人] [新建联系人] [导出]    │
├─────────────────────────────────────────────────────────────┤
│ 筛选: [全部 ▼] [分组: 全部 ▼] [状态: 全部 ▼]  🔍 搜索    │
├─────────────────────────────────────────────────────────────┤
│ ☐  姓名          电话          分组    状态    最后外呼  操作 │
│ ☐  张三        +86138****    VIP客户   已呼叫  2天前  [详情]│
│ ☐  李四        +86139****    潜在客户  未呼叫  -      [详情]│
│ ☐  王五        +86137****    催收名单  呼叫失败 1天前 [详情]│
└─────────────────────────────────────────────────────────────┘
    共 1,234 条记录    已选: 0 条    [批量操作 ▼]
```

#### 数据模型
```json
{
  "contact_list_id": "list_123",
  "project_id": "proj_123",
  "name": "会员续费名单 - 2025年1月",
  "description": "需要续费的会员列表",
  "total_contacts": 1234,
  "created_at": "2025-01-31T10:00:00Z",
  "created_by": "user_123",

  // 自定义字段配置
  "custom_fields": [
    {
      "id": "field_1",
      "name": "会员等级",
      "type": "select",
      "options": ["VIP", "普通", "潜在"],
      "required": true
    },
    {
      "id": "field_2",
      "name": "会员到期日",
      "type": "date",
      "required": false
    },
    {
      "id": "field_3",
      "name": "上次消费金额",
      "type": "currency",
      "required": false
    }
  ],

  // 联系人记录
  "contacts": [
    {
      "id": "contact_1",
      "phone": "+8613800138000",
      "name": "张三",
      "email": "zhangsan@example.com",
      "custom_fields": {
        "field_1": "VIP",
        "field_2": "2025-03-15",
        "field_3": 5280.00
      },
      "tags": ["高优先级", "老客户"],
      "groups": ["VIP客户"],
      "status": "not_called",  // not_called/called/failed/do_not_call
      "last_call_date": null,
      "call_count": 0
    }
  ]
}
```

#### 功能规格

##### OC-01-01: 批量导入 (P0)

**功能描述**: 支持CSV/Excel批量导入联系人

**导入向导流程**:
```
Step 1: 上传文件
  - 支持格式: CSV, XLSX
  - 文件大小限制: 10MB
  - 最大记录数: 100,000

Step 2: 字段映射
  ┌─────────────────────────────────────────┐
  │ 系统字段         ← 文件列 (下拉选择)     │
  │─────────────────────────────────────────│
  │ 电话号码 *       ← 手机号              │
  │ 姓名            ← 客户姓名            │
  │ 邮箱            ← Email               │
  │ 自定义字段1      ← 会员等级            │
  │ 自定义字段2      ← 到期日期            │
  │ [添加自定义字段]                        │
  └─────────────────────────────────────────┘

Step 3: 数据验证
  - 必填字段检查
  - 电话号码格式验证
  - 重复记录检测
  - 显示验证结果:
    ✅ 有效记录: 1,200条
    ❌ 无效记录: 34条 (可下载错误报告)

Step 4: 预览与确认
  - 显示前10条记录预览
  - 确认导入

Step 5: 导入完成
  - 显示导入进度条
  - 导入完成后跳转到列表页
```

**API 接口**:
```
POST /api/outbound/contacts/import
  - file: 文件上传
  - mapping: 字段映射配置
  - options: {skip_duplicates: true, update_existing: false}

GET /api/outbound/contacts/import/:task_id/status
  - 返回导入进度和结果
```

##### OC-01-02: 字段管理 (P0)

**功能描述**: 可视化自定义字段管理

**配置界面**:
```
┌─────────────────────────────────────────────────────────────┐
│ 自定义字段管理                                    [+ 新建字段]│
├─────────────────────────────────────────────────────────────┤
│ 现有字段:                                                  │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 字段名称       | 类型    | 必填 | 显示顺序 | 操作      │  │
│ ├───────────────────────────────────────────────────────┤  │
│ │ 会员等级       | 下拉   | 是  | 1       | [编辑][删除]│  │
│ │ 会员到期日     | 日期   | 否  | 2       | [编辑][删除]│  │
│ │ 上次消费金额   | 货币   | 否  | 3       | [编辑][删除]│  │
│ │ 备注           | 文本   | 否  | 4       | [编辑][删除]│  │
│ └───────────────────────────────────────────────────────┘  │
│                                                           │
│ 新建字段:                                                  │
│ 字段名称: [_____________]                                 │
│ 字段类型: [文本 ▼] (文本/数字/日期/下拉/货币)            │
│ 是否必填: ☐                                               │
│ 下拉选项: (仅下拉类型)                                     │
│   - [选项1] [删除]                                        │
│   - [+ 添加选项]                                          │
│                                                           │
│          [取消] [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

**字段类型定义**:
```json
{
  "field_types": {
    "text": {
      "name": "文本",
      "validation": "max_length:255"
    },
    "number": {
      "name": "数字",
      "validation": "min, max"
    },
    "date": {
      "name": "日期",
      "validation": "date_format"
    },
    "select": {
      "name": "下拉选择",
      "validation": "options",
      "options": ["选项1", "选项2", "选项3"]
    },
    "currency": {
      "name": "货币",
      "validation": "currency_code",
      "default_currency": "USD"
    },
    "email": {
      "name": "邮箱",
      "validation": "email_format"
    },
    "phone": {
      "name": "电话",
      "validation": "phone_format"
    }
  }
}
```

##### OC-01-03: 分组与标签 (P0)

**功能描述**: 支持联系人分组和标签管理

**分组管理**:
```json
{
  "groups": [
    {
      "id": "group_1",
      "name": "VIP客户",
      "description": "高价值客户",
      "color": "#FF5722",
      "count": 156,
      "rules": {
        "type": "static",  // static/dynamic
        "conditions": []  // 动态分组的规则
      }
    },
    {
      "id": "group_2",
      "name": "即将到期",
      "description": "30天内到期的会员",
      "color": "#FFC107",
      "count": 89,
      "rules": {
        "type": "dynamic",
        "conditions": [
          {
            "field": "field_2",  // 会员到期日
            "operator": "between",
            "value": ["2025-02-01", "2025-03-01"]
          }
        ]
      }
    }
  ]
}
```

**标签系统**:
```
标签类型:
- 系统标签: (自动生成) 已呼叫、呼叫成功、呼叫失败、转人工
- 用户标签: (自定义) 高优先级、老客户、大客户、流失风险

标签操作:
- 标签颜色: 8种预设颜色
- 标签管理: 创建/编辑/删除/合并
- 批量打标签: 选中多条记录 → 应用标签
```

##### OC-01-04: 去重与验证 (P0)

**功能描述**: 自动检测和处理重复联系人

**去重策略**:
```
去重规则:
1. 完全重复: 所有字段都相同 → 跳过
2. 电话重复: 电话号码相同 → 合并或跳过
3. 邮箱重复: 邮箱相同 → 合并或跳过

处理方式:
- 跳过重复: 保留第一条，跳过后续
- 覆盖重复: 用新数据覆盖旧数据
- 合并记录: 合并自定义字段
- 标记重复: 添加"重复"标签，人工审核

配置选项:
┌─────────────────────────────────────┐
│ 去重策略                             │
│ ○ 仅检查电话号码                    │
│ ○ 检查电话 + 邮箱                  │
│ ○ 检查所有字段                      │
│                                     │
│ 遇到重复时:                          │
│ ○ 跳过重复记录                      │
│ ○ 覆盖旧记录                        │
│ ○ 标记为重复，人工审核              │
└─────────────────────────────────────┘
```

**API 接口**:
```
POST /api/outbound/contacts/deduplicate
  - strategy: "phone|phone_email|all"
  - action: "skip|overwrite|mark"

GET /api/outbound/contacts/duplicates
  - 返回重复记录列表
```

---

#### 3.9.3 外呼任务管理

#### 功能描述
提供向导式外呼任务创建，支持时间窗口、拨号策略、并发控制配置。

#### 任务创建向导

##### Step 1: 基本信息
```
┌─────────────────────────────────────────────────────────────┐
│ 创建外呼任务 - Step 1/5: 基本信息                          │
├─────────────────────────────────────────────────────────────┤
│ 任务名称 *                                                  │
│ [2025年1月会员续费外呼_______________]                     │
│                                                             │
│ 任务描述                                                    │
│ [针对2025年3月到期的VIP会员进行续费提醒外呼_________]      │
│                                                             │
│ 选择联系人列表 *                                            │
│ [会员续费名单 - 2025年1月 ▼] (1,234条记录)                │
│                                                             │
│ 或: [+ 新建联系人列表]                                      │
│                                                             │
│ 任务类型 *                                                  │
│ ○ 会员续费        ○ 催收      ○ 营销推广      ○ 客户回访   │
│                                                             │
│ 优先级                                                      │
│ ○ 高  ○ 中  ○ 低                                          │
│                                                             │
│          [取消]  [下一步: 配置时间窗口 →]                  │
└─────────────────────────────────────────────────────────────┘
```

##### Step 2: 时间窗口配置
```
┌─────────────────────────────────────────────────────────────┐
│ 创建外呼任务 - Step 2/5: 时间窗口                           │
├─────────────────────────────────────────────────────────────┤
│ 拨呼时间配置                                                │
│                                                             │
│ ○ 立即开始                                                  │
│ ○ 计划开始                                                  │
│   开始日期: [2025-02-01]                                    │
│   开始时间: [09:00]                                         │
│                                                             │
│ 营业时间                                                    │
│ 工作日: ☑周一 ☑周二 ☑周三 ☑周四 ☑周五                     │
│ 时间段: [09:00] - [18:00]                                  │
│                                                             │
│ 休息日: ☑周六 ☑周日                                        │
│                                                             │
│ 假期: [使用项目默认节假日设置]                              │
│                                                             │
│ 高级设置                                                    │
│ 每日最大呼叫数: [_____] 留空=无限制                       │
│ 每小时最大呼叫数: [500___]                                 │
│                                                             │
│          [← 上一步]  [下一步: 配置拨号策略 →]              │
└─────────────────────────────────────────────────────────────┘
```

##### Step 3: 拨号策略
```
┌─────────────────────────────────────────────────────────────┐
│ 创建外呼任务 - Step 3/5: 拨号策略                           │
├─────────────────────────────────────────────────────────────┤
│ 拨号模式                                                    │
│ ○ 预览式 (Preview)       - 人工确认后拨号                  │
│ ○ 渐进式 (Progressive)   - 根据坐席数自动调节              │
│ ○ 预测式 (Predictive)    - 最大化坐席利用率                │
│                                                             │
│ 并发控制                                                    │
│ 同时外呼线路数: [10___]                                     │
│                                                             │
│ 重试规则                                                    │
│ 忙线重试: ☐  重试次数: [2___]  重试间隔: [5___]分钟       │
│ 无应答重试: ☑  重试次数: [3___]  重试间隔: [10___]分钟      │
│                                                             │
│ 停止规则                                                    │
│ ☑ 达到预定结果后停止该联系人                               │
│ ☑ 达到最大重试次数后停止                                   │
│ ☐ 达到最大呼叫次数后停止整个任务                           │
│                                                             │
│ 高级配置                                                    │
│ 号码脱敏: ☐ 外呼时隐藏部分号码                              │
│ 录音提示: ☑ 播放合规提示语                                  │
│                                                             │
│          [← 上一步]  [下一步: 配置Agent与话术 →]          │
└─────────────────────────────────────────────────────────────┘
```

##### Step 4: Agent与话术配置
```
┌─────────────────────────────────────────────────────────────┐
│ 创建外呼任务 - Step 4/5: Agent与话术                       │
├─────────────────────────────────────────────────────────────┤
│ 选择 Agent *                                               │
│ [会员续费助手 ▼]                                           │
│                                                             │
│ 或: [+ 快速创建Agent]  [+ 从模板创建]                      │
│                                                             │
│ 开场白脚本 *                                               │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 您好，我是{company_name}的智能助手{agent_name}，     │  │
│ │ 提醒您您的会员资格将于{expiry_date}到期，为避免影响  │  │
│ │ 您的会员权益，建议您尽快续费。请问您现在方便了解一下 │  │
│ │ 续费优惠活动吗？                                     │  │
│ └───────────────────────────────────────────────────────┘  │
│ [预览] [从脚本库选择]                                      │
│                                                             │
│ 对话工作流                                                  │
│ [会员续费工作流 ▼] (已配置: 15个节点)                     │
│                                                             │
│ 期望结果                                                    │
│ ○ 确认续费         ○ 感兴趣       ○ 暂不需要      ○ 拒绝   │
│ ○ 转人工         ○ 预约回访                                  │
│                                                             │
│ 成功后的动作                                                │
│ ☑ 创建工单       ☑ 更新CRM记录       ☑ 发送确认短信      │
│ ☑ 添加到"已续费"分组                                       │
│                                                             │
│          [← 上一步]  [下一步: 确认并启动 →]               │
└─────────────────────────────────────────────────────────────┘
```

##### Step 5: 确认并启动
```
┌─────────────────────────────────────────────────────────────┐
│ 创建外呼任务 - Step 5/5: 确认并启动                        │
├─────────────────────────────────────────────────────────────┤
│ 任务配置总览                                                │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 任务名称: 2025年1月会员续费外呼                       │  │
│ │ 联系人数量: 1,234 条                                   │  │
│ │ 拨号时间: 2025-02-01 09:00 - 18:00                     │  │
│ │ 并发数: 10 线路                                       │  │
│ │ 预计完成: 2-3 天                                      │  │
│ │ 预计成本: $120 (基于$0.1/分钟估算)                    │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 启动前检查                                                  │
│ ✅ 联系人列表已验证                                       │
│ ✅ Agent配置已完成                                        │
│ ✅ 工作流已测试通过                                        │
│ ✅ 电话渠道已配置                                         │
│ ⚠️  100个联系人无邮箱，将跳过邮件通知                    │
│                                                             │
│ 启动选项                                                    │
│ ○ 立即启动                                                  │
│ ○ 计划启动 (已配置时间: 2025-02-01 09:00)                 │
│ ☑ 启动后发送通知到: [我的邮箱____] [钉钉群_____]          │
│                                                             │
│          [← 上一步]  [取消]  [确认并启动任务 →]           │
└─────────────────────────────────────────────────────────────┘
```

#### 数据模型
```json
{
  "campaign_id": "campaign_123",
  "project_id": "proj_123",
  "name": "2025年1月会员续费外呼",
  "status": "running",  // pending/running/paused/completed/cancelled

  // 联系人列表
  "contact_list_id": "list_123",
  "total_contacts": 1234,
  "completed_contacts": 456,
  "failed_contacts": 12,

  // 时间配置
  "schedule": {
    "start_mode": "scheduled",  // immediate/scheduled
    "start_time": "2025-02-01T09:00:00Z",
    "business_hours": {
      "weekdays": [1, 2, 3, 4, 5],
      "start_time": "09:00",
      "end_time": "18:00",
      "timezone": "Asia/Shanghai"
    },
    "max_calls_per_day": null,
    "max_calls_per_hour": 500
  },

  // 拨号策略
  "dial_strategy": {
    "mode": "progressive",  // preview/progressive/predictive
    "concurrent_channels": 10,
    "retry_rules": {
      "busy": {
        "enabled": false,
        "max_retries": 2,
        "retry_interval_minutes": 5
      },
      "no_answer": {
        "enabled": true,
        "max_retries": 3,
        "retry_interval_minutes": 10
      }
    }
  },

  // Agent配置
  "agent_id": "agent_123",
  "workflow_id": "wf_123",
  "opening_script_id": "script_opening_01",

  // 结果配置
  "expected_outcomes": ["renewed", "interested", "not_interested", "call_back"],
  "success_actions": {
    "create_ticket": true,
    "update_crm": true,
    "send_sms": true,
    "add_to_group": "group_renewed"
  },

  // 统计
  "stats": {
    "total_calls": 456,
    "connected_calls": 342,
    "success_calls": 156,
    "failed_calls": 12,
    "conversion_rate": 0.34,
    "estimated_cost": 120.00,
    "actual_cost": 45.50
  },

  "created_at": "2025-01-31T10:00:00Z",
  "created_by": "user_123",
  "updated_at": "2025-01-31T12:30:00Z"
}
```

#### API 接口
```
POST /api/outbound/campaigns
  - 创建外呼任务

GET /api/outbound/campaigns
  - 获取任务列表

GET /api/outbound/campaigns/:id
  - 获取任务详情

PATCH /api/outbound/campaigns/:id
  - 更新任务配置

POST /api/outbound/campaigns/:id/pause
  - 暂停任务

POST /api/outbound/campaigns/:id/resume
  - 恢复任务

POST /api/outbound/campaigns/:id/cancel
  - 取消任务

GET /api/outbound/campaigns/:id/progress
  - 获取任务进度

GET /api/outbound/campaigns/:id/results
  - 获取任务结果
```

---

#### 3.9.4 外呼执行引擎

#### 功能描述
后台服务，负责批量外呼的执行、状态管理、结果记录。

#### 执行流程
```
外呼任务启动 → 初始化执行引擎
                ↓
    加载联系人列表 (分批加载，每批1000条)
                ↓
    根据拨号策略和并发控制，创建外呼任务
                ↓
    对每个联系人:
      1. 检查合规规则 (黑名单/频率限制)
      2. 发起外呼 (通过 Telephony Adapter)
      3. 监控呼叫状态
      4. 呼叫接通 → 执行工作流
      5. 记录结果
      6. 根据重试规则决定是否重试
                ↓
    更新任务统计
                ↓
    所有联系人完成 → 任务结束
```

#### 状态管理
```python
class OutboundCallStateMachine:
    """外呼状态机"""

    STATES = {
        "pending": "待呼叫",
        "dialing": "正在呼叫",
        "ringing": "振铃中",
        "connected": "已接通",
        "completed": "已完成",
        "busy": "忙线",
        "no_answer": "无应答",
        "failed": "失败",
        "do_not_call": "请勿呼叫"
    }

    TRANSITIONS = {
        "pending": ["dialing", "do_not_call"],
        "dialing": ["ringing", "busy", "failed"],
        "ringing": ["connected", "no_answer", "busy"],
        "connected": ["completed", "failed"],
        "busy": ["pending"],  # 可以重试
        "no_answer": ["pending"],  # 可以重试
        "failed": ["pending"],  # 可以重试
        "completed": [],  # 终态
        "do_not_call": []  # 终态
    }
```

#### 合规控制
```json
{
  "compliance": {
    "frequency_capping": {
      "enabled": true,
      "max_calls_per_day": 3,
      "max_calls_per_week": 10,
      "reset_time": "00:00"
    },
    "do_not_call_list": {
      "enabled": true,
      "list_id": "dnc_list_123",
      "check_before_dial": true
    },
    "time_restrictions": {
      "enabled": true,
      "no_call_hours": {
        "start": "22:00",
        "end": "08:00"
      },
      "no_call_days": ["sunday"]
    },
    "recording_compliance": {
      "enabled": true,
      "announcement": "通话将被录音",
      "play_before_connect": true
    }
  }
}
```

#### 重试策略
```json
{
  "retry_strategy": {
    "busy": {
      "enabled": true,
      "max_retries": 2,
      "retry_interval_minutes": 5,
      "backoff": "fixed"  // fixed/exponential
    },
    "no_answer": {
      "enabled": true,
      "max_retries": 3,
      "retry_interval_minutes": 10,
      "backoff": "fixed"
    },
    "failed": {
      "enabled": true,
      "max_retries": 1,
      "retry_interval_minutes": 60,
      "backoff": "exponential"
    }
  }
}
```

---

#### 3.9.5 外呼结果分析

#### 功能描述
提供外呼任务的结果分析、效果评估、ROI计算。

#### 分析页面
```
导航路径: /projects/:id/outbound/campaigns/:id/analytics

┌─────────────────────────────────────────────────────────────┐
│ 外呼任务分析: 2025年1月会员续费外呼                        │
├─────────────────────────────────────────────────────────────┤
│ 核心指标                                                    │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│ │ 总外呼数  │ │ 接通率   │ │ 成功率   │ │ 转化率   │       │
│ │  1,234   │ │  75.5%   │ │  34.2%   │ │  45.6%   │       │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├─────────────────────────────────────────────────────────────┤
│ 结果分布                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 续费成功    ████████████  35% (432条)                │  │
│ │ 感兴趣      ██████        20% (247条)                │  │
│ │ 暂不需要    ████           15% (185条)                │  │
│ │ 拒绝        ███            12% (148条)                │  │
│ │ 忙线/无回应  █              8%  (99条)                │  │
│ │ 失败        █              10% (123条)                │  │
│ └───────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│ 时间趋势                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 150 │                   ●                             │  │
│ │ 100 │         ●       ● ● ●                         │  │
│ │  50 │    ●                        ●                 │  │
│ │   0 │────┼────────┼────────┼────────┼────→            │  │
│ │     │  9   11   13    15    17    19    21            │  │
│ └───────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│ 成本与ROI                                                   │
│ • 总成本: $45.50                                           │
│ • 平均每通成本: $0.10                                      │
│ • 预计续费收入: $45,000                                    │
│ • ROI: 989x                                               │
└─────────────────────────────────────────────────────────────┘
```

#### 数据导出
```
支持导出格式:
- CSV: 联系人明细、呼叫记录、结果汇总
- Excel: 带格式化图表
- PDF: 执行报告

导出内容:
- 联系人信息
- 呼叫记录
- 转写文本
- 结果分类
- 成本明细
- 时间戳
```

---

#### 3.9.6 与现有模块集成

#### 与渠道模块 (Channels) 集成
```json
{
  "outbound_integration": {
    "channel_adapter": "TelephonyAdapter",
    "supported_providers": [
      "twilio",      // Twilio Programmable Voice
      "aws_connect", // Amazon Connect
      "sip_trunk",   // SIP Trunk
      "custom"       // 自定义提供商
    ],
    "outbound_api": {
      "method": "POST",
      "endpoint": "/api/channels/voice/outbound",
      "parameters": {
        "phone_number": "+8613800138000",
        "campaign_id": "campaign_123",
        "contact_id": "contact_123"
      }
    }
  }
}
```

#### 与Agent模块集成
```json
{
  "agent_integration": {
    "agent_selection": "从外呼任务配置获取agent_id",
    "context_injection": {
      "campaign_name": "2025年1月会员续费外呼",
      "contact_info": {
        "name": "张三",
        "phone": "+8613800138000",
        "membership_level": "VIP",
        "expiry_date": "2025-03-15"
      },
      "call_variables": {
        "call_type": "outbound",
        "previous_attempts": 0
      }
    }
  }
}
```

#### 与会话管理模块集成
```json
{
  "conversation_integration": {
    "session_creation": {
      "project_id": "proj_123",
      "channel_id": "channel_123",
      "agent_id": "agent_123",
      "workflow_id": "wf_123",
      "call_direction": "outbound",  // 新增字段
      "campaign_id": "campaign_123",  // 新增字段
      "contact_id": "contact_123"     // 新增字段
    },
    "outcome_mapping": {
      "renewed": "completed",
      "interested": "follow_up_required",
      "not_interested": "completed",
      "refused": "completed"
    }
  }
}
```

---

### 3.10 多语言支持模块

#### 3.10.1 模块概述

**业务价值**: 支持6笔交易，约$1,080K收入
- Asahi: 澳大利亚英语
- Rede D'or: 巴西葡萄牙语
- Home Credit: 他加禄语
- PJNHK: 印尼语
- SWSLHD: 多语言翻译
- AFL: 澳大利亚英语（体育专用）

**核心能力**:
- 自动语言检测
- 多语言ASR/TTS
- 多语言知识库
- UI国际化
- 口音适配

---

#### 3.10.2 语言检测

#### 功能描述
实时检测用户说话语言，支持混合语言场景。

#### 配置界面
```
导航路径: /projects/:id/settings/languages

┌─────────────────────────────────────────────────────────────┐
│ 语言配置                                                    │
├─────────────────────────────────────────────────────────────┤
│ 默认语言                                                    │
│ [中文 (简体) ▼]                                             │
│                                                             │
│ 启用自动语言检测                                            │
│ ☑ 启用                                                      │
│                                                             │
│ 支持的语言                                                  │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 语言        ASR支持  TTS支持  知识库  状态    操作    │  │
│ ├───────────────────────────────────────────────────────┤  │
│ │ 中文(简体)   ✅       ✅       ✅      ☑      [配置] │  │
│ │ 英语(美国)   ✅       ✅       ✅      ☑      [配置] │  │
│ │ 英语(澳洲)   ✅       ✅       ✅      ☑      [配置] │  │
│ │ 葡萄牙语(巴西) ✅       ✅       ✅      ☐      [启用]│  │
│ │ 他加禄语     ✅       ✅       ✅      ☐      [启用]│  │
│ │ 印尼语       ✅       ✅       ✅      ☐      [启用]│  │
│ │ 西班牙语     ✅       ✅       ✅      ☐      [启用]│  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ [+ 添加语言]                                                │
│                                                             │
│ 检测配置                                                    │
│ 检测阈值: [0.85___] (置信度阈值，超过才切换语言)          │
│ 最小检测时长: [3___] 秒 (最短检测时长)                      │
│ 支持混合语言: ☑ (同一对话中切换语言)                         │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 技术实现
```python
class LanguageDetector:
    """语言检测器"""

    def __init__(self):
        self.model = load_language_detection_model()
        self.threshold = 0.85
        self.min_duration = 3  # 秒

    def detect(self, audio_stream, current_language="zh-CN"):
        """
        检测音频流的语言

        Args:
            audio_stream: 音频流
            current_language: 当前语言

        Returns:
            {
                "detected_language": "en-AU",
                "confidence": 0.92,
                "should_switch": true
            }
        """
        duration = len(audio_stream) / sample_rate

        if duration < self.min_duration:
            return {
                "detected_language": current_language,
                "confidence": 0.0,
                "should_switch": False
            }

        # 调用语言检测模型
        result = self.model.detect(audio_stream)

        # 判断是否需要切换语言
        should_switch = (
            result["language"] != current_language and
            result["confidence"] > self.threshold
        )

        return {
            "detected_language": result["language"],
            "confidence": result["confidence"],
            "should_switch": should_switch
        }
```

#### API 接口
```
POST /api/speech/detect-language
  - audio: 音频文件或流
  - current_language: 当前语言

GET /api/projects/:id/languages
  - 获取项目支持的语言列表

POST /api/projects/:id/languages
  - 添加语言支持

PATCH /api/projects/:id/languages/:language_code
  - 更新语言配置
```

---

#### 3.10.3 多语言ASR配置

#### 功能描述
为每种语言配置专用的ASR模型和参数。

#### 配置界面
```
点击某语言的 [配置] 按钮:

┌─────────────────────────────────────────────────────────────┐
│ 配置语言: 英语(澳洲)                                        │
├─────────────────────────────────────────────────────────────┤
│ ASR配置                                                     │
│                                                             │
│ 提供商: [Azure Speech ▼]                                   │
│                                                             │
│ 模型选择                                                    │
│ [Azure Speech to Text - Australian English ▼]              │
│                                                             │
│ 模型参数                                                    │
│ 说话人适配: ☑ (适配澳洲口音和词汇)                           │
│ 自定义词汇:                                                 │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ "AFL" → 澳大利亚足球联盟                               │  │
│ │ "Footy" → 澳式橄榄球                                   │  │
│ │ "G'day" → 澳洲问候语                                   │  │
│ │ [+ 添加词汇]                                           │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 高级设置                                                    │
│ 语言代码: [en-AU____]                                       │
│ 领域适配: [General ▼] (General/Finance/Sports/Medical)   │
│ 格式化: ☑ 添加标点符号                                     │
│ 数字模式: ☐ 转换为数字 (123 → one hundred twenty-three)    │
│                                                             │
│ 测试                                                        │
│ [上传测试音频]  [播放检测结果]                             │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 供应商支持矩阵
```json
{
  "asr_providers": {
    "azure_speech": {
      "languages": {
        "zh-CN": {"supported": true, "model": "zh-CN"},
        "en-US": {"supported": true, "model": "en-US"},
        "en-AU": {"supported": true, "model": "en-AU"},
        "pt-BR": {"supported": true, "model": "pt-BR"},
        "tl-PH": {"supported": true, "model": "tl-PH"},
        "id-ID": {"supported": true, "model": "id-ID"}
      },
      "features": ["custom_vocabulary", "domain_adaptation", "formatting"]
    },
    "google_speech": {
      "languages": {
        "zh-CN": {"supported": true},
        "en-US": {"supported": true},
        "pt-BR": {"supported": true},
        "tl-PH": {"supported": true}
      },
      "features": ["automatic_punctuation", "speaker_diarization"]
    },
    "deepgram": {
      "languages": {
        "en-US": {"supported": true},
        "en-AU": {"supported": true},
        "en-GB": {"supported": true}
      },
      "features": ["ultra_low_latency", "number_normalization"]
    }
  }
}
```

---

#### 3.10.4 多语言TTS配置

#### 功能描述
为每种语言配置专用的TTS声线库。

#### 配置界面
```
┌─────────────────────────────────────────────────────────────┐
│ 配置语言: 英语(澳洲)                                        │
├─────────────────────────────────────────────────────────────┤
│ TTS配置                                                     │
│                                                             │
│ 提供商: [Azure Speech ▼]                                   │
│                                                             │
│ 声线选择                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 声线名称              性别    年龄    预览    默认      │  │
│ ├───────────────────────────────────────────────────────┤  │
│ │ Australian Female   女      中     [▶]    ○         │  │
│ │ Australian Male     男      中     [▶]    ○         │  │
│ │ Natasha (Neural)    女      年轻   [▶]    ●         │  │
│ │ William (Neural)    男      中年   [▶]              │  │
│ └───────────────────────────────────────────────────────┘  │
│ [+ 获取更多声线]                                            │
│                                                             │
│ 语音参数                                                    │
│ 语速: [1.0___] (0.5 - 2.0)                                 │
│ 音调: [1.0___] (0.5 - 2.0)                                 │
│ 音量: [1.0___] (0.0 - 1.0)                                 │
│                                                             │
│ 高级设置                                                    │
│ SSML支持: ☑ (支持语音控制标记)                             │
│ 风格调整: ☐ (语气、情感)                                   │
│                                                             │
│ 预览                                                        │
│ [输入测试文本] [G'day, mate! How are you going?]         │
│ [播放]                                                      │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 声线库管理
```json
{
  "voice_library": {
    "en-AU": {
      "azure": {
        "voices": [
          {
            "id": "en-AU-NatashaNeural",
            "name": "Australian Female",
            "gender": "Female",
            "age": "Young",
            "description": "Australian English, Neural voice",
            "sample_url": "https://...",
            "is_neural": true
          },
          {
            "id": "en-AU-WilliamNeural",
            "name": "Australian Male",
            "gender": "Male",
            "age": "Middle",
            "description": "Australian English, Neural voice",
            "sample_url": "https://...",
            "is_neural": true
          }
        ]
      },
      "google": {
        "voices": [
          {
            "id": "en-AU-Wavenet-A",
            "name": "Australian English - Female",
            "gender": "Female",
            "sample_url": "https://..."
          }
        ]
      }
    },
    "pt-BR": {
      "azure": {
        "voices": [
          {
            "id": "pt-BR-FranciscaNeural",
            "name": "Portuguese (Brazil) Female",
            "gender": "Female",
            "description": "Brazilian Portuguese, Neural voice"
          }
        ]
      }
    }
  }
}
```

---

#### 3.10.5 多语言知识库

#### 功能描述
支持按语言组织知识库内容，实现跨语言检索。

#### 知识库配置
```
┌─────────────────────────────────────────────────────────────┐
│ 知识库语言配置                                              │
├─────────────────────────────────────────────────────────────┤
│ 当前知识库: 客服知识库                                     │
│                                                             │
│ 支持的语言                                                  │
│ [中文(简体) 🇨🇳] [英语(美国) 🇺🇸] [葡萄牙语(巴西) 🇧🇷]    │
│ [+ 添加语言]                                                │
│                                                             │
│ 语言切换策略                                                │
│ ○ 自动检测并切换 (推荐)                                    │
│ ○ 用户手动选择                                             │
│ ○ 使用默认语言                                            │
│                                                             │
│ 内容管理                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 文档/条目     中文(简体)  英语    葡萄牙语  翻译状态  │  │
│ ├───────────────────────────────────────────────────────┤  │
│ │ 退换货政策     ✅          ✅       ✅       ✅        │  │
│ │ 会员权益       ✅          ✅       ⚠️      [翻译]    │  │
│ │ 常见问题       ✅          ✅       ✅       ✅        │  │
│ │ 产品介绍       ✅          ⚠️      ❌       [翻译]    │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 图例: ✅ 已完成  ⚠️ 部分完成  ❌ 未完成                    │
│                                                             │
│ 批量翻译                                                    │
│ [选择未翻译内容] → 选择目标语言 → [开始翻译]              │
│                                                             │
│ 翻译API                                                    │
│ 翻译服务: [Google Translate ▼]                             │
│   - Google Translate                                       │
│   - DeepL                                                   │
│   - Azure Translator                                       │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 数据模型
```json
{
  "kb_id": "kb_123",
  "languages": ["zh-CN", "en-US", "pt-BR"],
  "default_language": "zh-CN",

  // 文档的多语言版本
  "documents": [
    {
      "id": "doc_1",
      "content": {
        "zh-CN": "退换货政策：支持7天无理由退货...",
        "en-US": "Return Policy: 7-day return policy...",
        "pt-BR": "Política de Devolução: 7 dias para devolução..."
      },
      "translation_status": {
        "zh-CN": "completed",
        "en-US": "completed",
        "pt-BR": "completed"
      }
    }
  ],

  // QA对的多语言版本
  "qa_pairs": [
    {
      "id": "qa_1",
      "question": {
        "zh-CN": "如何退换货？",
        "en-US": "How to return items?",
        "pt-BR": "Como devolver itens?"
      },
      "answer": {
        "zh-CN": "您可以在订单详情页申请退换货...",
        "en-US": "You can request returns on the order details page...",
        "pt-BR": "Você pode solicitar devoluções na página de detalhes do pedido..."
      }
    }
  ]
}
```

#### 跨语言检索
```python
class MultiLingualKnowledgeRetriever:
    """多语言知识库检索器"""

    def retrieve(self, query: str, detected_language: str, kb_id: str):
        """
        跨语言检索

        Args:
            query: 用户查询
            detected_language: 检测到的语言
            kb_id: 知识库ID

        Returns:
            {
                "results": [...],
                "language": detected_language,
                "fallback_language": "zh-CN"
            }
        """
        # 1. 先用检测到的语言检索
        results = self.search(
            query=query,
            language=detected_language,
            kb_id=kb_id
        )

        # 2. 如果结果不足，用默认语言检索并翻译
        if len(results) < 3:
            fallback_results = self.search(
                query=query,
                language="zh-CN",  # 默认语言
                kb_id=kb_id
            )

            # 翻译结果到目标语言
            translated_results = self.translate_results(
                fallback_results,
                target_language=detected_language
            )

            results.extend(translated_results)

        return {
            "results": results[:3],  # Top-3
            "language": detected_language
        }

    def translate_results(self, results, target_language):
        """翻译检索结果"""
        translation_api = load_translation_api()

        translated = []
        for result in results:
            translated_text = translation_api.translate(
                text=result["content"],
                target_language=target_language
            )

            translated.append({
                "content": translated_text,
                "original_language": result["language"],
                "confidence": result["confidence"] * 0.9  # 翻译降低置信度
            })

        return translated
```

---

#### 3.10.6 UI国际化

#### 功能描述
系统界面的多语言支持，包括前端国际化、日期/货币格式化。

#### 语言切换
```
顶部导航栏右侧:
[语言选择器: 中文简体 🇨🇳 ▼]
  - 中文简体 🇨🇳
  - English US 🇺🇸
  - Português 🇧🇷
  - Bahasa Indonesia 🇮🇩
```

#### 翻译文件管理
```
翻译文件结构:
/locales
  /zh-CN.json
  /en-US.json
  /pt-BR.json
  /id-ID.json

翻译文件格式 (zh-CN.json):
{
  "nav": {
    "overview": "概览",
    "projects": "项目",
    "agents": "代理",
    "workflows": "工作流",
    "knowledge": "知识库",
    "channels": "渠道",
    "conversations": "会话",
    "analytics": "分析",
    "integrations": "集成",
    "admin": "管理"
  },
  "buttons": {
    "save": "保存",
    "cancel": "取消",
    "delete": "删除",
    "edit": "编辑",
    "create": "创建",
    "confirm": "确认"
  },
  "messages": {
    "success": "操作成功",
    "error": "操作失败",
    "confirm_delete": "确认要删除吗？",
    "loading": "加载中..."
  },
  "formats": {
    "date": "YYYY-MM-DD",
    "time": "HH:mm:ss",
    "datetime": "YYYY-MM-DD HH:mm:ss",
    "currency": "¥{amount}"
  }
}
```

#### 日期/货币本地化
```json
{
  "locale_formats": {
    "zh-CN": {
      "date": "YYYY年MM月DD日",
      "time": "HH:mm",
      "datetime": "YYYY年MM月DD日 HH:mm",
      "currency": {
        "symbol": "¥",
        "position": "before",
        "precision": 2
      }
    },
    "en-US": {
      "date": "MM/DD/YYYY",
      "time": "hh:mm A",
      "datetime": "MM/DD/YYYY hh:mm A",
      "currency": {
        "symbol": "$",
        "position": "before",
        "precision": 2
      }
    },
    "pt-BR": {
      "date": "DD/MM/YYYY",
      "time": "HH:mm",
      "datetime": "DD/MM/YYYY HH:mm",
      "currency": {
        "symbol": "R$",
        "position": "before",
        "precision": 2
      }
    },
    "id-ID": {
      "date": "DD/MM/YYYY",
      "time": "HH:mm",
      "datetime": "DD/MM/YYYY HH:mm",
      "currency": {
        "symbol": "Rp",
        "position": "before",
        "precision": 0
      }
    }
  }
}
```

---

### 3.11 企业电话系统集成

#### 3.11.1 模块概述

**业务价值**: 支持4笔交易，约$1,305K收入
- Asahi: 现有呼叫中心集成
- Rede D'or: AWS Connect集成
- Captain Cook: Twilio + CRM集成
- AFL: CRM集成 + 外呼

**核心能力**:
- AWS Connect集成
- NICE CXone集成
- 标准SIP集成
- CTI协议适配
- 坐席状态同步

---

#### 3.11.2 Telephony Adapter 框架

#### 功能描述
插件化的电话系统适配器框架，支持多种企业电话平台。

#### 架构设计
```python
class TelephonyAdapter(ABC):
    """电话系统适配器抽象基类"""

    @abstractmethod
    def initiate_call(self, phone_number: str, campaign_id: str):
        """发起外呼"""
        pass

    @abstractmethod
    def hangup_call(self, call_sid: str):
        """挂断通话"""
        pass

    @abstractmethod
    def get_call_status(self, call_sid: str):
        """获取通话状态"""
        pass

    @abstractmethod
    def handle_inbound_call(self, webhook_data):
        """处理呼入"""
        pass

    @abstractmethod
    def transfer_call(self, call_sid: str, target_number: str):
        """转接通话"""
        pass


class TwilioAdapter(TelephonyAdapter):
    """Twilio适配器"""

    def __init__(self, config):
        self.account_sid = config["account_sid"]
        self.auth_token = config["auth_token"]
        self.client = Client(self.account_sid, self.auth_token)

    def initiate_call(self, phone_number, campaign_id):
        """发起外呼"""
        call = self.client.calls.create(
            to=phone_number,
            from_=self.config["twilio_number"],
            url=f"{self.base_url}/voice/outbound/callback",
            status_callback=f"{self.base_url}/voice/outbound/events"
        )
        return {
            "call_sid": call.sid,
            "status": call.status
        }


class AWSConnectAdapter(TelephonyAdapter):
    """AWS Connect适配器"""

    def __init__(self, config):
        self.instance_id = config["instance_id"]
        self.region = config["region"]
        self.client = boto3.client('connect', region_name=self.region)

    def initiate_call(self, phone_number, campaign_id):
        """发起外呼"""
        response = self.client.start_outbound_voice_contact(
            DestinationPhoneNumber=phone_number,
            ContactFlowId=self.config["contact_flow_id"],
            InstanceId=self.instance_id,
            Attributes={
                "campaign_id": campaign_id,
                "source": "ai_platform"
            }
        )
        return {
            "contact_id": response["ContactId"],
            "status": "initiated"
        }


class NICECXoneAdapter(TelephonyAdapter):
    """NICE CXone适配器"""

    def __init__(self, config):
        self.api_key = config["api_key"]
        self.base_url = config["base_url"]

    def initiate_call(self, phone_number, campaign_id):
        """发起外呼"""
        # NICE CXone OpenMessaging API
        response = requests.post(
            f"{self.base_url}/api/v1/campaigns",
            headers={"Authorization": f"Bearer {self.api_key}"},
            json={
                "destination": phone_number,
                "campaign_id": campaign_id
            }
        )
        return response.json()
```

#### 配置界面
```
┌─────────────────────────────────────────────────────────────┐
│ 电话系统集成配置                                            │
├─────────────────────────────────────────────────────────────┤
│ 选择电话系统                                                │
│ ○ Twilio                                                    │
│ ○ Amazon Connect                                           │
│ ○ NICE CXone                                                │
│ ○ SIP Trunk                                                 │
│ ○ 自定义 (Webhook)                                          │
│                                                             │
│ 连接配置                        [测试连接]                      │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ Account SID: [ACXXXXXXXXXXXXX___________]             │  │
│ │ Auth Token:  [•••••••••••••••••••••••••]                   │  │
│ │ Phone Number: [+8613800138000____________]               │  │
│ │ Webhook URL: [https://api.example.com/voice/inbound]    │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 高级配置                                                    │
│ 录音同步: ☑ 将通话录音同步到平台存储                       │
│ 实时转录: ☑ 实时转录并发送到Agent                          │
│ 坐席集成: ☐ 需要集成坐席桌面 (CTI)                          │
│                                                             │
│ CTI配置 (如启用坐席集成)                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ CTI Protocol: [Standard CSTA ▼]                        │  │
│ │ Agent Desktop: [AWS Connect Streams ▼]                 │  │
│ │ Screen Pop: ☑ 来电时弹屏显示客户信息                    │  │
│ │ Call Control: ☐ 呼叫控制 (保持/转接/会议)               │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│          [取消]  [保存并启用]                               │
└─────────────────────────────────────────────────────────────┘
```

---

#### 3.11.3 AWS Connect 集成

#### 功能描述
与Amazon Connect的深度集成，支持录音同步、Lambda触发、坐席桌面集成。

#### 配置向导
```
┌─────────────────────────────────────────────────────────────┐
│ AWS Connect 集成向导                                        │
├─────────────────────────────────────────────────────────────┤
│ Step 1: AWS 认证配置                                       │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ AWS Access Key ID: [AKIAIOSFODNN7EXAMPLE______]        │  │
│ │ AWS Secret Access Key: [•••••••••••••••••••••••••]      │  │
│ │ Region: [ap-southeast-1 ▼]                              │  │
│ │ Instance ID: [a1b2c3d4-5678-90ab-cdefg123456_______]    │  │
│ └───────────────────────────────────────────────────────┘  │
│ [验证连接]                                                  │
│                                                             │
│ Step 2: S3 存储桶配置 (录音同步)                            │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ S3 Bucket Name: [my-call-recordings_______________]    │  │
│ │                                                               │
│ │ 录音文件前缀: [recordings/_______________]                 │
│ │                                                               │
│ │ 同步策略: ☑ 实时同步  ☑ 定期扫描                        │
│ │           ☐ 手动触发                                        │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 3: Lambda 函数配置 (触发Agent)                          │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ Lambda 函数 ARN: [arn:aws:lambda:...:function:Outbound____│
│ │                                                               │
│ │ 触发事件: ☑ 通话开始  ☑ 通话结束  ☑ 转接事件           │
│ │                                                               │
│ │ 功能: 检测到通话事件时，调用平台Agent处理                │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 4: Contact Flow 配置                                  │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ Contact Flow ID: [a1b2c3d4-5678-90ab-cdefg123456_______]│  │
│ │                                                               │
│ │ 集成模式: ☑ 流式音频 (推荐)  ☐ 仅事件通知              │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 5: 坐席桌面集成 (可选)                                 │
│ ☐ 集成 AWS Connect Streams 坐席桌面                        │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ CCP URL: [https://instance.awsapps.com/connect/ccp/#__]│  │
│ │                                                               │
│ │ 功能: 显示来电信息、通话控制、状态同步                   │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│          [← 上一步]  [完成配置 →]                           │
└─────────────────────────────────────────────────────────────┘
```

#### 数据流
```
AWS Connect通话 → S3存储录音 → Lambda触发
                            ↓
                    调用平台API
                            ↓
            ┌─────────────────────────────┐
            │ 1. 创建会话记录              │
            │ 2. 拉取录音文件              │
            │ 3. 执行Agent工作流            │
            │ 4. 获取TTS音频                │
            │ 5. 流式返回音频               │
            │ 6. 更新通话结果              │
            └─────────────────────────────┘
                            ↓
              平台处理完成后通知Lambda
                            ↓
              AWS Connect继续通话流程
```

---

#### 3.11.4 NICE CXone 集成

#### 功能描述
与NICE CXone的集成，支持OpenMessaging API、Analytics API、Recording API。

#### 配置界面
```
┌─────────────────────────────────────────────────────────────┐
│ NICE CXone 集成配置                                         │
├─────────────────────────────────────────────────────────────┤
│ API配置                                                     │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ API Key: [ni-cxone-api-key-123456_______________]         │  │
│ │ Tenant ID: [tenant_123_______________________]             │  │
│ │ Base URL: [https://api.nice.com/cxone/___________]      │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 启用的API                                                   │
│ ☑ OpenMessaging API (实时消息传递)                        │
│ ☑ Analytics API (质量监控数据)                            │
│ ☑ Recording API (录音查询与下载)                           │
│ ☑ Agent State API (坐席状态同步)                          │
│                                                             │
│ OpenMessaging 配置                                        │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ Channel ID: [channel_123_______________]                 │  │
│ │ Provider: [OpenMessaging ▼]                             │  │
│ │                                                               │
│ │ 事件订阅:                                                    │
│ │ ☑ 通话开始  ☑ 通话结束  ☑ 转接  ☑ 持保持有            │  │
│ │ ☑ 坐席状态变更                                           │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

---

#### 3.11.5 CTI 协议适配

#### 功能描述
支持标准CTI协议，实现屏幕弹屏、呼叫控制、坐席状态同步。

#### CTI事件流
```json
{
  "cti_events": [
    {
      "event": "RINGING",
      "call_id": "call_123",
      "ani": "+8613800138000",  // 主叫号码
      "dnis": "4008001234",       // 被叫号码
      "caller_name": "张三",
      "timestamp": "2025-01-31T10:00:00Z"
    },
    {
      "event": "ANSWERED",
      "call_id": "call_123",
      "agent_id": "agent_123",
      "timestamp": "2025-01-31T10:00:05Z"
    },
    {
      "event": "HELD",
      "call_id": "call_123",
      "reason": "user_request",
      "timestamp": "2025-01-31T10:05:30Z"
    },
    {
      "event": "TRANSFERRED",
      "call_id": "call_123",
      "target_agent": "agent_456",
      "timestamp": "2025-01-31T10:06:00Z"
    },
    {
      "event": "COMPLETED",
      "call_id": "call_123",
      "duration_seconds": 360,
      "timestamp": "2025-01-31T10:06:30Z"
    }
  ]
}
```

#### 屏幕弹窗 (Screen Pop)
```json
{
  "screen_pop": {
    "trigger": "on_ringing",
    "layout": "side_panel",  // side_panel/modal/new_tab
    "display_info": {
      "caller_info": {
        "name": true,
        "phone": true,
        "email": false,
        "crm_data": true
      },
      "interaction_history": {
        "show_last_calls": 5,
        "show_previous_tickets": true
      },
      "call_context": {
        "campaign_name": true,
        "call_attempt": true
      }
    }
  }
}
```

#### 呼叫控制
```json
{
  "call_control": {
    "operations": {
      "hold": {
        "enabled": true,
        "icon": "pause",
        "label": "保持"
      },
      "unhold": {
        "enabled": true,
        "icon": "play",
        "label": "取消保持"
      },
      "transfer": {
        "enabled": true,
        "icon": "transfer",
        "label": "转接",
        "config": {
          "target_types": ["agent", "queue", "external"],
          "require_note": false
        }
      },
      "conference": {
        "enabled": true,
        "icon": "users",
        "label": "会议",
        "max_participants": 5
      },
      "hangup": {
        "enabled": true,
        "icon": "phone-slash",
        "label": "挂断",
        "require_reason": false
      }
    }
  }
}
```

---

#### 3.11.6 与现有模块集成

#### 与会话管理模块集成
```json
{
  "integration_points": {
    "session_creation": {
      "trigger": "call_started",
      "mapping": {
        "call_id": "external_call_id",
        "ani": "caller_number",
        "dnis": "called_number",
        "direction": "call_direction"  // inbound/outbound
      }
    },
    "recording_sync": {
      "trigger": "call_ended",
      "action": "sync_recording",
      "source": "S3/CTI",
      "storage": "platform_storage"
    },
    "agent_state_sync": {
      "trigger": "state_change",
      "states": [
        "READY", "NOT_READY", "TALKING",
        "WORK_NOT_READY", "OFFLINE"
      ]
    }
  }
}
```

---

### 3.12 CRM集成框架

#### 3.12.1 模块概述

**业务价值**: 支持7笔交易，约$1,600K收入
- Salesforce: 3笔 (Asahi, Flamengo, AFL)
- D365: 1笔 (Geneco)
- HIS: 1笔 (PJNHK)
- ServiceNow: 1笔 (Rede D'or)
- 其他自定义CRM: 多笔

**核心能力**:
- 连接器框架
- 低代码字段映射
- OAuth认证模板
- 双向数据同步
- Webhook事件订阅

---

#### 3.12.2 连接器框架架构

#### 架构设计
```python
class Connector(ABC):
    """连接器抽象基类"""

    @abstractmethod
    def authenticate(self):
        """认证"""
        pass

    @abstractmethod
    def test_connection(self):
        """测试连接"""
        pass

    @abstractmethod
    def fetch_objects(self, object_type):
        """获取对象列表"""
        pass

    @abstractmethod
    def create_record(self, object_type, data):
        """创建记录"""
        pass

    @abstractmethod
    def update_record(self, object_type, record_id, data):
        """更新记录"""
        pass


class ConnectorRegistry:
    """连接器注册表"""

    _connectors = {}

    @classmethod
    def register(cls, name: str, connector_class):
        """注册连接器"""
        cls._connectors[name] = connector_class

    @classmethod
    def get(cls, name: str):
        """获取连接器实例"""
        if name not in cls._connectors:
            raise ValueError(f"Connector {name} not found")
        return cls._connectors[name]


# 注册内置连接器
ConnectorRegistry.register("salesforce", SalesforceConnector)
ConnectorRegistry.register("d365", D365Connector)
ConnectorRegistry.register("servicenow", ServiceNowConnector)
```

---

#### 3.12.3 Salesforce Connector

#### 功能描述
开箱即用的Salesforce连接器，支持OAuth 2.0认证、对象映射、Bulk API。

#### 配置向导
```
┌─────────────────────────────────────────────────────────────┐
│ Salesforce 连接器配置向导                                  │
├─────────────────────────────────────────────────────────────┤
│ Step 1: OAuth 2.0 认证                                      │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ [连接到 Salesforce]                                   │  │
│ │                                                               │  │
│ │ 授权范围:                                                    │  │
│ │ ☑ 读取权限 (查看记录)                                    │  │
│ │ ☑ 写入权限 (创建/更新记录)                               │  │
│ │ ☑ 删除权限 (删除记录)                                    │  │
│ │ ☑ Bulk API (批量操作)                                    │  │
│ │                                                               │  │
│ │ [授权]                                                       │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 2: 对象映射                                            │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 选择要同步的Salesforce对象:                             │  │
│ │                                                             │  │
│ │ ☑ Lead (线索)    ☑ Contact (联系人)                     │  │
│ │ ☑ Account (客户)  ☑ Opportunity (商机)                   │  │
│ │ ☑ Case (工单)    ☑ Task (任务)                          │  │
│ │                                                             │  │
│ │ 字段映射:                                                   │  │
│ │ Salesforce字段         ←  平台字段                       │  │
│ │ ─────────────────────────────────────────────────        │  │
│ │ FirstName             ←  caller_name                      │  │
│ │ LastName              ←  caller_last_name                 │  │
│ │ Phone                 ←  phone_number                     │  │
│ │ Email                 ←  email_address                    │  │
│ │ Description           ←  conversation_summary             │  │
│ │ CallOutcome           ←  call_result                      │  │
│ │ CallNotes             ←  call_notes                        │  │
│ │                                                             │  │
│ │ [+ 添加映射]                                                │  │
│ │ [高级映射配置]                                              │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 3: 同步策略                                            │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 同步方向:                                                    │  │
│ │ ○ 双向同步 (推荐)                                       │  │
│ │ ○ 仅推送 (平台 → Salesforce)                            │  │
│ │ ○ 仅拉取 (Salesforce → 平台)                            │  │
│ │                                                             │  │
│ │ 同步触发:                                                  │  │
│ │ ☑ 会话结束时推送通话记录                                 │  │
│ │ ☑ 工单创建时推送工单信息                                 │  │
│ │ ☑ 每小时同步一次客户信息                                 │  │
│ │                                                             │  │
│ │ 冲突处理:                                                  │  │
│ │ ○ 平台优先  ○ Salesforce优先  ○ 以最新为准            │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ Step 4: Webhook 配置                                       │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 接收Salesforce事件:                                      │  │
│ │ ☑ Lead created  ☑ Lead updated                         │  │
│ │ ☑ Opportunity created  ☑ Opportunity won/lost         │  │
│ │                                                             │  │
│ │ Webhook URL:                                              │  │
│ │ [https://api.example.com/integrations/salesforce/     │  │
│ │  webhook_____end_____                                    │  │
│ │                                                             │  │
│ │ [验证Webhook]                                              │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│          [← 上一步]  [完成配置 →]                           │
└─────────────────────────────────────────────────────────────┘
```

#### 数据模型
```json
{
  "connector_id": "connector_salesforce_123",
  "type": "salesforce",
  "name": "Salesforce生产环境",
  "auth": {
    "type": "oauth2",
    "config": {
      "access_token": "00D...xxx",
      "refresh_token": "5Aep...xxx",
      "instance_url": "https://yourinstance.my.salesforce.com",
      "token_url": "https://login.salesforce.com/services/oauth2/token",
      "expires_at": "2025-02-01T10:00:00Z"
    }
  },
  "objects": [
    {
      "sf_object": "Lead",
      "sync_direction": "bidirectional",
      "field_mapping": {
        "FirstName": {"type": "direct", "source": "caller_name"},
        "LastName": {"type": "direct", "source": "caller_last_name"},
        "Phone": {"type": "direct", "source": "phone_number"},
        "Email": {"type": "direct", "source": "email_address"},
        "Description": {
          "type": "template",
          "template": "通话总结: {conversation_summary}"
        },
        "CallOutcome": {
          "type": "mapping",
          "source": "call_result",
          "mapping": {
            "completed": "Contacted - Success",
            "interested": "Follow-up Required",
            "refused": "Not Interested",
            "failed": "Contact Failed"
          }
        }
      }
    }
  ],
  "sync_schedule": {
    "enabled": true,
    "interval": "hourly",
    "conflict_resolution": "platform_wins"
  },
  "webhook": {
    "enabled": true,
    "url": "https://api.example.com/integrations/salesforce/webhook",
    "events": ["lead.created", "lead.updated", "opportunity.created"],
    "secret": "webhook_secret_key"
  }
}
```

#### API 接口
```
POST /api/integrations/salesforce/auth
  - OAuth 2.0 授权流程

GET /api/integrations/salesforce/objects
  - 获取对象列表

POST /api/integrations/salesforce/objects/:object_type
  - 创建记录

PATCH /api/integrations/salesforce/objects/:object_type/:id
  - 更新记录

GET /api/integrations/salesforce/webhook
  - 处理Salesforce Webhook
```

---

#### 3.12.4 通用连接器 (Generic HTTP)

#### 功能描述
低代码配置的通用HTTP连接器，支持任何REST API集成。

#### 配置界面
```
┌─────────────────────────────────────────────────────────────┐
│ 通用HTTP连接器配置                                         │
├─────────────────────────────────────────────────────────────┤
│ 基本信息                                                    │
│ 连接器名称: [自定义CRM系统_______________]                   │
│ 描述: [连接到我们内部CRM系统_______________]                   │
│                                                             │
│ API配置                                                      │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 基础URL: [https://api.crm.example.com/v2_______]       │  │
│ │                                                             │  │
│ │ 认证方式: [API Key ▼]                                    │  │
│ │                                                             │  │
│ │ API Key (Header): [x-api-key]                           │  │
│ │ 值: [sk_live_1234567890abcdefghijklmnop____________] │  │
│ │                                                             │  │
│ │ 或: [OAuth 2.0 ▼] (支持OAuth认证)                        │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 端点配置 (可以配置多个端点)                                │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 端点1: 创建工单                                           │  │
│ │ 方法: [POST ▼]                                           │  │
│ │ 路径: [/tickets________________]                           │  │
│ │                                                             │  │
│ │ 请求头:                                                    │  │
│ │ Content-Type: [application/json ▼]                       │  │
│ │ x-api-key: [{{api_key}}]                                 │  │
│ │                                                             │  │
│ │ 请求体模板:                                                │  │
│ │ {                                                          │  │
│ │   "title": "{subject}",                                  │  │
│ │   "description": "{conversation_summary}",               │  │
│ │   "priority": "{priority}",                              │  │
│ │   "customer_name": "{caller_name}",                      │  │
│ │   "customer_phone": "{phone_number}"                     │  │
│ │ }                                                          │  │
│ │                                                             │  │
│ │ 响应映射:                                                  │  │
│ │ ticket_id: $.data.id                                     │  │
│ │ status: $.data.status                                    │  │
│ │                                                             │  │
│ │ [测试端点]  [删除]                                        │  │
│ └───────────────────────────────────────────────────────┘  │
│ [+ 添加端点]                                                │
│                                                             │
│ 变量来源                                                    │
│ ☑ 会话变量 (caller_name, phone_number, ...)                │
│ ☑ 系统变量 (current_time, current_date, ...)                │
│ ☑ 自定义变量 (可配置静态值)                               │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 变量映射引擎
```python
class VariableMapper:
    """变量映射引擎"""

    def __init__(self, context):
        self.context = context
        self.mappings = {}

    def render_template(self, template: str) -> str:
        """
        渲染模板字符串，替换变量

        Args:
            template: 模板字符串，如 "你好{caller_name}"

        Returns:
            渲染后的字符串
        """
        import re

        # 查找所有 {variable} 格式的变量
        pattern = r'\{([^}]+)\}'
        matches = re.findall(pattern, template)

        result = template
        for var_name in matches:
            value = self.get_variable_value(var_name)
            if value is not None:
                result = result.replace(f"{{{var_name}}}", str(value))

        return result

    def get_variable_value(self, var_name: str):
        """获取变量值"""
        # 从会话上下文获取
        if var_name in self.context.get("session_variables", {}):
            return self.context["session_variables"][var_name]

        # 从系统变量获取
        if var_name in self.context.get("system_variables", {}):
            return self.context["system_variables"][var_name]

        # 从自定义变量获取
        if var_name in self.context.get("custom_variables", {}):
            return self.context["custom_variables"][var_name]

        return None
```

---

### 3.13 预约系统模块

#### 3.13.1 模块概述

**业务价值**: 支持4笔交易，约$817K收入
- Aus Cardio: 医疗预约
- PJNHK: 医院预约 + HIS集成
- Rede D'or: 医疗预约
- NUHS@Home: 家庭护理预约

**核心能力**:
- 日历管理
- 时间槽管理
- 预约流程
- 冲突检测
- 多渠道提醒

---

#### 3.13.2 日历管理

#### 功能描述
可视化的日历管理，支持工作日历、时间槽、容量配置。

#### 配置界面
```
┌─────────────────────────────────────────────────────────────┐
│ 预约日历管理                                               │
├─────────────────────────────────────────────────────────────┤
│ 日历视图: [月视图 ▼] [周视图] [日视图]                      │
│                                                             │
│        2025年2月                                            │
│ ┌─────────────────────────────────────────────────────┐   │
│ │ 日 一 二 三 四 五 六 日                                 │   │
│ │  1  2  3  4  5  6  7  8  9 10 11 12 13 14           │   │
│ │                                                              │   │
│ │ 1              [5个可用]  [3个已预约]               │   │
│ │ 2              [5个可用]  [2个已预约]               │   │
│ │ 3              [5个可用]  [4个已预约]               │   │
│ │ ...                                                          │   │
│ │                                                              │   │
│ │ 点击日期查看详情或配置时间槽                              │   │
│ └─────────────────────────────────────────────────────┘   │
│                                                             │
│ 工作时间配置                                                │
│ [配置工作时间和节假日]                                       │
│                                                             │
│ 时间槽管理                                                  │
│ [管理时间槽] [批量创建时间槽]                                │
│                                                             │
│ 容量控制                                                    │
│ [设置容量规则]                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 工作日历配置
```json
{
  "calendar_id": "calendar_123",
  "project_id": "proj_123",
  "name": "医疗预约日历",
  "timezone": "Asia/Shanghai",

  "business_hours": {
    "monday": [
      {"start": "09:00", "end": "12:00", "capacity": 5},
      {"start": "14:00", "end": "18:00", "capacity": 5}
    ],
    "tuesday": [
      {"start": "09:00", "end": "12:00", "capacity": 5},
      {"start": "14:00", "end": "18:00", "capacity": 5}
    ],
    "wednesday": [
      {"start": "09:00", "end": "12:00", "capacity": 5},
      {"start": "14:00", "end": "18:00", "capacity": 5}
    ],
    "thursday": [
      {"start": "09:00", "end": "12:00", "capacity": 5},
      {"start": "14:00", "end": "18:00", "capacity": 5}
    ],
    "friday": [
      {"start": "09:00", "end": "12:00", "capacity": 5},
      {"start": "14:00", "end": "18:00", "capacity": 5}
    ],
    "saturday": [],
    "sunday": []
  },

  "holidays": [
    {"date": "2025-02-10", "name": "春节", "type": "public"},
    {"date": "2025-02-11", "name": "春节", "type": "public"}
  ],

  "time_slots": [
    {
      "id": "slot_1",
      "name": "上午场",
      "start_time": "09:00",
      "end_time": "12:00",
      "duration_minutes": 30,
      "capacity": 5,
      "buffer_minutes": 15
    },
    {
      "id": "slot_2",
      "name": "下午场",
      "start_time": "14:00",
      "end_time": "18:00",
      "duration_minutes": 30,
      "capacity": 5,
      "buffer_minutes": 15
    }
  ]
}
```

---

#### 3.13.3 预约流程

#### 功能描述
完整的预约流程，包括查询、创建、取消、改期。

#### 预约工作流
```
用户: "我想预约下周三下午3点"

┌─────────────────────────────────────────────────────────┐
│ 步骤1: 意图识别                                        │
│   - LLM识别意图: appointment_booking                     │
│   - 提取实体: 时间="下周三下午3点"                        │
└─────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────┐
│ 步骤2: 查询可用时间                                  │
│   - 解析时间: 2025-02-05 15:00                            │
│   - 检查工作日历: 2月5日是星期三                         │
│   - 检查时间槽: 15:00-18:00可用                          │
│   - 检查容量: 该时段还有3个可用位置                        │
│   - 返回: "2月5日下午有以下时间可选:                       │
│           • 15:00-15:30                                         │
│           • 15:30-16:00                                         │
│           • 16:00-16:30"                                       │
└─────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────┐
│ 步骤3: 用户选择                                        │
│   - 用户: "那就16:00吧"                                  │
│   - LLM确认: "好的，为您预约2月5日16:00，                   │
│               请问您的姓名和联系方式？"                     │
└─────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────┐
│ 步骤4: 收集信息                                        │
│   - 收集姓名: "张三"                                      │
│   - 收集电话: "+8613800138000"                           │
│   - 收集症状: "头痛" (医疗场景)                           │
│   - 验证信息: (根据业务规则)                                │
└─────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────┐
│ 步骤5: 创建预约                                        │
│   - 冲突检测: 检查该时间段是否还有空位                     │
│   - 创建预约记录:                                         │
│     {                                                       │
│       "appointment_id": "apt_123",                         │
│       "date": "2025-02-05",                                  │
│       "time": "16:00",                                     │
│       "duration": 30,                                     │
│       "patient_name": "张三",                              │
│       "phone": "+8613800138000",                           │
│       "symptoms": "头痛",                                  │
│       "doctor": "王医生",                                  │
│       "status": "confirmed"                                │
│     }                                                       │
│   - 同步到HIS系统: (如果配置了集成)                         │
│   - 减少容量: 该时段剩余容量从3变为2                        │
└─────────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────────┐
│ 步骤6: 确认通知                                        │
│   - 发送确认短信: "您已成功预约2月5日16:00，        │
│                   请携带身份证准时到达。"             │
│   - 发送提醒通知: (预约前24小时)                            │
│   - 同步到日历: (Google Calendar/Outlook)                   │
└─────────────────────────────────────────────────────────┘
```

#### 数据模型
```json
{
  "appointment_id": "apt_123",
  "project_id": "proj_123",
  "calendar_id": "calendar_123",
  "slot_id": "slot_1",

  // 预约信息
  "date": "2025-02-05",
  "start_time": "16:00",
  "end_time": "16:30",
  "duration_minutes": 30,
  "timezone": "Asia/Shanghai",

  // 用户信息
  "customer_info": {
    "name": "张三",
    "phone": "+8613800138000",
    "email": "zhangsan@example.com",
    "custom_fields": {
      "symptoms": "头痛",
      "member_id": "VIP123"
    }
  },

  // 预约详情
  "appointment_type": "consultation",
  "notes": "复诊患者",
  "doctor": "王医生",
  "department": "神经内科",
  "priority": "normal",

  // 状态
  "status": "confirmed",  // confirmed/pending/cancelled/completed/no_show
  "created_at": "2025-01-31T10:00:00Z",
  "created_by": "user_123",

  // 集成
  "integrations": {
    "his": {
      "enabled": true,
      "external_id": "apt_ext_456",
      "sync_status": "synced"
    },
    "calendar": {
      "enabled": true,
      "google_calendar_event_id": "event_789",
      "outlook_calendar_event_id": "event_101"
    }
  }
}
```

---

#### 3.13.4 提醒通知系统

#### 功能描述
多渠道预约提醒，支持外呼、WhatsApp、短信、邮件。

#### 提醒配置
```
┌─────────────────────────────────────────────────────────────┐
│ 提醒通知配置                                                │
├─────────────────────────────────────────────────────────────┤
│ 提醒规则                                                    │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ 提醒1: 预约前24小时                                     │  │
│ │ 渠道: ☑ 短信  ☑ WhatsApp  ☑ 外呼  ☐ 邮件         │  │
│ │ 内容模板: [您好，您已预约{date} {time}，      │  │
│ │           请准时到达。如需改期请致电...]        │  │
│ │          [编辑模板]                                     │  │
│ │                                                             │  │
│ │ 提醒2: 预约前2小时                                      │  │
│ │ 渠道: ☑ 短信  ☑ WhatsApp  ☐ 外呼  ☑ 邮件         │  │
│ │ 内容模板: [您好，您预约的{service}将在2小时后开始，│  │
│ │           请准时到达...]                             │  │
│ │          [编辑模板]                                     │  │
│ │                                                             │  │
│ │ [+ 添加提醒]                                                │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│ 智能提醒                                                    │
│ ☑ 自动调整提醒时间 (如用户已到过则跳过)                   │
│ ☑ 根据用户偏好选择渠道 (优先WhatsApp，其次短信)            │
│ ☑ 提醒失败时尝试备用渠道                                  │
│                                                             │
│          [取消]  [保存]                                     │
└─────────────────────────────────────────────────────────────┘
```

#### 提醒执行引擎
```python
class ReminderScheduler:
    """提醒调度器"""

    def __init__(self):
        self.schedulers = {
            "sms": SMSReminder(),
            "whatsapp": WhatsAppReminder(),
            "call": CallReminder(),
            "email": EmailReminder()
        }

    def schedule_reminders(self, appointment):
        """调度提醒"""
        reminders = appointment.reminders

        for reminder in reminders:
            # 计算提醒时间
            remind_time = self.calculate_remind_time(
                appointment["start_time"],
                reminder["before_hours"]
            )

            # 调度任务
            scheduler = self.schedulers[reminder["channel"]]
            scheduler.schedule(
                at=remind_time,
                appointment_id=appointment["id"],
                template_id=reminder["template_id"],
                recipients=[appointment["phone"]]
            )

    def calculate_remind_time(self, appointment_time, before_hours):
        """计算提醒时间"""
        appointment_dt = parse_datetime(appointment_time)
        remind_dt = appointment_dt - timedelta(hours=before_hours)
        return remind_dt
```

---

#### 3.13.5 与现有模块集成

#### 与工作流模块集成
```json
{
  "workflow_integration": {
    "appointment_nodes": [
      {
        "type": "check_availability",
        "config": {
          "calendar_id": "{calendar_id}",
          "date": "{user_provided_date}",
          "time": "{user_provided_time}"
        }
      },
      {
        "type": "create_appointment",
        "config": {
          "calendar_id": "{calendar_id}",
          "slot_id": "{slot_id}",
          "customer_info": "{user_info}"
        }
      },
      {
        "type": "cancel_appointment",
        "config": {
          "appointment_id": "{appointment_id}",
          "reason": "{cancel_reason}"
        }
      },
      {
        "type": "reschedule_appointment",
        "config": {
          "appointment_id": "{appointment_id}",
          "new_date": "{new_date}",
          "new_time": "{new_time}"
        }
      }
    ]
  }
}
```

#### 与外呼模块集成
```json
{
  "outbound_integration": {
    "reminder_calls": {
      "trigger": "appointment_reminder",
      "campaign": "预约提醒外呼",
      "script": "您好，提醒您已预约{date} {time}，请问能准时到达吗？"
    },
    "confirmation_calls": {
      "trigger": "appointment_confirmation",
      "campaign": "预约确认外呼",
      "script": "您好，确认您的预约信息..."
    },
    "followup_calls": {
      "trigger": "no_show",
      "campaign": "未按时到达外呼",
      "script": "您好，我们注意到您预约的时间已过..."
    }
  }
}
```

---

### 3.14 可配置化设计原则

#### 3.14.1 低代码配置

#### 配置模板系统
```
每个功能模块都提供以下配置方式:

1. 快速开始模板 (Quick Start Templates)
   - 预配置的模板
   - 一键应用到项目
   - 可根据业务调整

2. 向导式配置 (Wizard-based Configuration)
   - 分步骤引导
   - 每步都有说明和示例
   - 支持保存草稿，随时继续

3. 可视化编辑器 (Visual Editor)
   - 拖拽式界面
   - 实时预览
   - 所见即所得

4. 高级配置 (Advanced Configuration)
   - JSON/YAML编辑
   - 供技术人员使用
   - 支持版本控制
```

#### 配置层次
```
Layer 1: 业务用户 (Business User)
  - 使用模板
  - 填写表单
  - 选择预设选项
  - 无需编程知识

Layer 2: 配置员 (Configurator)
  - 自定义字段
  - 配置工作流
  - 设置集成
  - 需要培训

Layer 3: 开发者 (Developer)
  - 修改高级配置
  - 自定义脚本
  - API集成
  - 扩展功能
```

---

#### 3.14.2 可扩展架构

#### 插件化设计
```
每个模块都支持插件扩展:

外呼管理:
  - 插件: 自定义拨号策略
  - 插件: 自定义数据源
  - 插件: 自定义合规规则

多语言:
  - 插件: 新语言支持
  - 插件: 翻译服务
  - 插件: 语言检测模型

CRM集成:
  - 插件: 新CRM连接器
  - 插件: 自定义字段映射
  - 插件: 自定义OAuth流程

预约系统:
  - 插件: 新日历集成 (Google/Outlook/Apple)
  - 插件: 自定义提醒渠道
  - 插件: 自定义业务规则
```

#### API优先
```
所有功能都提供:
1. UI操作界面
2. RESTful API
3. Webhook支持
4. SDK (Python/JavaScript)

确保:
- UI和API功能对等
- API先于UI实现
- 支持自动化集成
```

---

#### 3.14.3 易用性设计

#### 帮助系统
```
每个配置页面都有:
- [?] 帮助图标 (悬停显示说明)
- [📖] 使用指南 (打开文档)
- [🎥] 视频教程 (嵌入视频)
- [💬] 示例模板 (加载示例配置)
```

#### 错误提示
```
用户友好的错误提示:
❌ "Invalid configuration"
✅ "电话号码格式不正确，请输入格式: +8613800138000"

❌ "Connection failed"
✅ "连接失败，请检查:
   - API Key 是否正确
   - 网络是否可访问
   - 服务器地址是否正确"
```

#### 进度引导
```
首次使用时显示:
- 欢迎页面
- 功能介绍
- 配置向导
- 完成庆祝动画
```

---

### 3.15 数据流向图

#### 3.15.1 外呼模块数据流

```
[CSV上传]
    ↓
[联系人管理] → [去重验证] → [分组标签]
    ↓
[外呼任务] → [时间窗口] → [拨号策略]
    ↓
[外呼执行引擎]
    ├─→ [合规检查] → [黑名单] → [频率限制]
    ├─→ [电话适配器] → [发起外呼]
    ├─→ [Agent模块] → [执行对话]
    ├─→ [会话管理] → [记录结果]
    └─→ [CRM集成] → [结果回写]
    ↓
[外呼分析] → [统计报表] → [ROI计算]
```

#### 3.15.2 多语言模块数据流

```
[用户说话]
    ↓
[ASR检测] → [语言识别]
    ↓
[切换语言] → [加载对应ASR模型]
    ↓
[LLM处理] → [加载对应知识库]
    ↓
[TTS合成] → [使用对应声线]
    ↓
[回答用户]
```

#### 3.15.3 企业集成数据流

```
[通话事件] → [CTI协议]
    ↓
[电话适配器] → [转换为平台事件]
    ↓
[屏幕弹窗] → [显示CRM信息]
    ↓
[坐席操作] → [呼叫控制]
    ↓
[通话结束] → [同步录音]
    ↓
[数据回写] → [CRM记录更新]
```

---

### 3.16 API接口汇总

### 新增API接口

#### 外呼管理
```
POST   /api/outbound/contacts/import              导入联系人
GET    /api/outbound/contacts                     获取联系人列表
POST   /api/outbound/contacts                     创建联系人
PATCH  /api/outbound/contacts/:id                更新联系人
DELETE /api/outbound/contacts/:id                删除联系人
POST   /api/outbound/contacts/deduplicate         去重检查
GET    /api/outbound/contacts/groups              获取分组列表
POST   /api/outbound/contacts/groups              创建分组

POST   /api/outbound/campaigns                  创建外呼任务
GET    /api/outbound/campaigns                  获取任务列表
GET    /api/outbound/campaigns/:id              获取任务详情
PATCH  /api/outbound/campaigns/:id              更新任务
POST   /api/outbound/campaigns/:id/pause        暂停任务
POST   /api/outbound/campaigns/:id/resume      恢复任务
POST   /api/outbound/campaigns/:id/cancel      取消任务
GET    /api/outbound/campaigns/:id/progress   获取任务进度
GET    /api/outbound/campaigns/:id/results     获取任务结果

POST   /api/outbound/calls                       发起外呼
GET    /api/outbound/calls/:id                   获取外呼详情
POST   /api/outbound/calls/:id/hangup          挂断外呼
```

#### 多语言支持
```
GET    /api/projects/:id/languages               获取支持的语言
POST   /api/projects/:id/languages               添加语言
PATCH  /api/projects/:id/languages/:code         更新语言配置
DELETE /api/projects/:id/languages/:code         删除语言
POST   /api/speech/detect-language              检测语言
GET    /api/speech/asr/voices                   获取ASR声线
GET    /api/speech/tts/voices                   获取TTS声线
POST   /api/speech/tts/preview                  预览TTS

POST   /api/knowledge/translate                翻译知识库
GET    /api/knowledge/translate/status         获取翻译状态
```

#### 企业集成
```
POST   /api/integrations/salesforce/auth         Salesforce认证
GET    /api/integrations/salesforce/objects      获取对象列表
POST   /api/integrations/salesforce/objects/:type 创建记录
PATCH  /api/integrations/salesforce/objects/:type/:id 更新记录
GET    /api/integrations/salesforce/webhook       处理Webhook

POST   /api/integrations/aws-connect/auth        AWS Connect认证
POST   /api/integrations/aws-connect/configure     配置连接
GET    /api/integrations/aws-connect/sync         同步录音

POST   /api/integrations/generic                  创建通用连接器
POST   /api/integrations/generic/test              测试连接
POST   /api/integrations/generic/execute          执行API调用
```

#### 预约系统
```
GET    /api/calendars                            获取日历列表
POST   /api/calendars                             创建日历
PATCH  /api/calendars/:id                         更新日历
DELETE /api/calendars/:id                         删除日历

GET    /api/calendars/:id/slots                 获取时间槽
POST   /api/calendars/:id/slots                 创建时间槽
DELETE /api/calendars/:id/slots/:id            删除时间槽

POST   /api/appointments                         创建预约
GET    /api/appointments                         获取预约列表
GET    /api/appointments/:id                     获取预约详情
PATCH  /api/appointments/:id                     更新预约
POST   /api/appointments/:id/cancel             取消预约
POST   /api/appointments/:id/reschedule         改期预约

POST   /api/reminders                             调度提醒
GET    /api/reminders/:id                       获取提醒状态
POST   /api/reminders/:id/send                 手动发送提醒
```

---

### 3.17 实施优先级与时间估算

### Phase 1: P0功能 (4-6周)

| 功能 | 工作量 | 依赖 | 优先级 |
|-----|-------|------|-------|
| 外呼联系人管理 | 1周 | - | P0 |
| 外呼任务管理 | 1.5周 | 联系人管理 | P0 |
| 外呼执行引擎 | 1.5周 | 任务管理, Telephony Adapter | P0 |
| 语言检测与切换 | 1周 | Voice模块 | P0 |
| ASR/TTS多语言 | 1周 | 语言检测 | P0 |
| AWS Connect集成 | 1.5周 | Telephony Adapter | P0 |

**小计**: 8.5周 (可并行开发，实际 4-6周)

### Phase 2: P1功能 (3-4周)

| 功能 | 工作量 | 依赖 | 优先级 |
|-----|-------|------|-------|
| Salesforce Connector | 1周 | 连接器框架 | P1 |
| 通用连接器框架 | 1.5周 | - | P1 |
| 预约日历管理 | 1周 | - | P1 |
| 预约流程 | 1.5周 | 日历管理, Agent | P1 |

**小计**: 5周 (可并行开发，实际 3-4周)

### Phase 3: P2功能 (2-3周)

| 功能 | 工作量 | 依赖 | 优先级 |
|-----|-------|------|-------|
| NICE CXone集成 | 1周 | Telephony Adapter | P2 |
| 提醒通知系统 | 1周 | 预约系统 | P2 |
| UI国际化 | 0.5周 | 多语言模块 | P2 |

**小计**: 2.5周

---

### 3.18 总结

### 核心补充内容

本文档补充了 **5大核心模块**，共 **20+ 子功能**:

1. **外呼管理模块** (5个子功能)
   - 联系人管理 (批量导入/字段管理/分组标签/去重)
   - 外呼任务管理 (向导式配置/时间窗口/拨号策略)
   - 外呼执行引擎 (状态机/合规控制/重试策略)
   - 外呼结果分析 (统计报表/ROI计算)
   - 与渠道模块集成

2. **多语言支持模块** (5个子功能)
   - 语言检测 (自动检测/混合语言)
   - ASR多语言 (模型切换/口音适配)
   - TTS多语言 (声线库/语音参数)
   - 知识库多语言 (分语言存储/跨语言检索)
   - UI国际化 (翻译文件/日期货币本地化)

3. **企业电话集成** (4个子功能)
   - Telephony Adapter 框架 (插件化架构)
   - AWS Connect集成 (S3/Lambda/录音同步)
   - NICE CXone集成 (OpenMessaging/Analytics)
   - CTI协议适配 (屏幕弹窗/呼叫控制)

4. **CRM集成框架** (3个子功能)
   - 连接器框架 (注册表/抽象基类)
   - Salesforce Connector (OAuth/对象映射/Bulk API)
   - 通用HTTP连接器 (低代码配置/变量映射)

5. **预约系统模块** (5个子功能)
   - 日历管理 (工作日历/时间槽/容量)
   - 预约流程 (查询/创建/取消/改期)
   - 冲突检测 (容量检查/时间冲突)
   - 提醒通知 (多渠道/智能调度)
   - 与工作流集成

### 关键设计原则

✅ **可配置化**
- 向导式配置 (5步向导)
- 模板系统 (20+ 预设模板)
- 可视化编辑 (拖拽式界面)
- 低代码操作 (无需编程)

✅ **可扩展性**
- 插件化架构 (每个模块都支持插件)
- API优先 (UI和API功能对等)
- 连接器框架 (轻松添加新集成)
- 抽象基类 (统一接口规范)

✅ **易于上手**
- 帮助系统 (帮助图标/文档/视频)
- 错误提示 (用户友好的错误信息)
- 进度引导 (首次使用引导)
- 模板示例 (一键应用)

✅ **数据互通**
- 与现有模块无缝集成
- 统一的数据模型
- 标准化API接口
- 完整的事件流

### 预期效果

补充这些功能后，PRD可以满足:
- ✅ **90% 的交易需求** (18/20笔)
- ✅ **$8M+ 的潜在收入**
- ✅ **所有大客户** (Rede D'or $650K, Asahi $560K, Geneco $260K, Elo $250K)
- ✅ **所有垂直行业** (医疗、体育、金融、保险、房地产、物流)

---

**文档状态**: ✅ 功能补充完成，可立即开始开发。
## 4. 跨模块协作场景

### 4.1 场景: 用户呼入到AI解决订单查询

**完整流程**:
```
1. [渠道] 用户呼入
   - Twilio接收呼叫
   - Webhook触发: POST /channels/voice/inbound
   - 携带参数: CallSid, From, To

2. [渠道] 路由到项目
   - 根据来电号码匹配项目路由规则
   - 确定目标项目: proj_123
   - 加载项目配置 (Dev/Prod环境)

3. [会话] 创建会话
   - 生成session_id
   - 初始化状态: CREATED
   - 关联资源:
     * project_id: proj_123
     * agent_id: agent_123 (Prod版本)
     * workflow_id: wf_123 (Prod版本)
     * kb_id: kb_123 (Prod版本)
   - 初始化会话上下文 (变量池)
   - 插入PostgreSQL

4. [会话] 更新状态
   - 状态转换: CREATED → RINGING
   - 播放振铃音
   - 等待用户接听

5. [语音] 用户接听
   - 状态转换: RINGING → CONNECTED
   - 建立WebSocket音频流
   - 启动ASR实时转写

6. [工作流] 执行开场白节点
   - 加载脚本: script_welcome_01
   - 替换变量: {company_name} → "XX公司"
   - 传递给TTS合成
   - 播放: "您好,欢迎致电XX公司,请问有什么可以帮您?"

7. [语音] ASR转写
   - 用户说话: "我想查一下订单"
   - ASR实时转写
   - 返回文本: "我想查一下订单"
   - 置信度: 0.95

8. [Agent] LLM意图识别
   - 加载Agent配置 (agent_123)
   - 构建提示词 (系统提示词 + 历史对话)
   - 判断是否需要检索 (向量相似度: 0.6, 不需要)
   - LLM Function Calling (判断意图)
   - 返回意图: query_order, 置信度: 0.92

9. [工作流] 执行Decision节点
   - 条件: {intent} == "query_order"
   - 匹配成功 → 跳转到"询问订单号"节点

10. [工作流] 执行询问订单号节点
    - 脚本: "请提供您的订单号"
    - TTS合成并播放

11. [语音] ASR转写
    - 用户说话: "订单号是123456"
    - ASR转写: "订单号是123456"
    - 提取订单号: "123456" (NER或正则)

12. [工作流] 存储变量
    - context.set("order_id", "123456")

13. [工作流] 执行Tool Call节点
    - 工具: tool_query_order
    - 参数: {order_id: "123456"}
    - 调用集成模块
    - 执行HTTP请求到CRM
    - 返回结果: {status: "shipped", tracking_number: "SF1234567890"}

14. [工作流] 执行Prompt节点
    - 脚本模板: "您的订单{order_status},快递单号{tracking_number}"
    - 替换变量:
      * {order_status} → "已发货"
      * {tracking_number} → "SF1234567890"
    - 最终文本: "您的订单已发货,快递单号是SF1234567890"

15. [语音] TTS合成与播放
    - 调用TTS服务
    - 流式合成
    - 通过Twilio播放

16. [工作流] 执行End节点
    - 标记会话结果: completed
    - 播放结束语: "感谢您的来电"
    - 状态转换: AI_ACTIVE → ENDED

17. [会话] 结束处理
    - 更新会话状态: ENDED
    - 计算总时长
    - 记录结束时间

18. [成本] 计算成本
    - ASR成本: 时长 × 单价
    - LLM成本: tokens × 单价
    - TTS成本: 字符数 × 单价
    - 通话成本: 分钟数 × 单价
    - 总成本: $0.25
    - 插入cost_records表

19. [分析] 更新指标
    - 实时聚合到Redis
    - 完成率 +1
    - 总会话数 +1
    - 意图分布: query_order +1

20. [集成] 触发Webhook
    - 事件: conversation.ended
    - Payload: {session_id, outcome, cost, ...}
    - POST到客户配置的Webhook URL
```

**数据流图**:
```
Twilio → Channel Module → Conversation Module
                                  ↓
                          Load Project Config
                                  ↓
                          Load Agent (Prod)
                          Load Workflow (Prod)
                          Load KB (Prod)
                                  ↓
                          Initialize Context
                                  ↓
                    ┌─────────────────┘
                    │
                    v
          Voice Module (ASR)
                    │
                    v
          Agent Module (LLM)
                    │
                    ├─→ KB Module (检索,未触发)
                    │
                    v
          Workflow Module (节点执行)
                    │
                    ├─→ Integration Module (工具调用)
                    │        ↓
                    │    CRM API
                    │        ↓
                    └─→ Voice Module (TTS)
                             ↓
                       Twilio (播放)
                             ↓
          Conversation Module (更新状态)
                             ↓
          Cost Module (计算成本)
                             ↓
          Analytics Module (聚合指标)
                             ↓
          Integration Module (Webhook)
```

---

### 4.2 场景: 工具调用失败后的降级处理

**完整流程**:
```
1. [工作流] Tool Call节点执行
    - 工具: tool_query_order
    - 参数: {order_id: "123456"}

2. [集成] 加载连接器配置
    - 连接器: connector_crm_123
    - 凭证: API Key
    - URL: https://api.crm.com/orders/query

3. [集成] 发起HTTP请求
    - Method: POST
    - Headers: {Authorization: "Bearer XXX"}
    - Body: {order_id: "123456"}
    - Timeout: 5000ms

4. [集成] 请求超时
    - 等待5000ms后未收到响应
    - 抛出TimeoutError

5. [集成] 重试机制
    - 第1次重试: 延迟1000ms
    - 第2次重试: 延迟2000ms (指数退避)
    - 仍然超时

6. [集成] 降级策略触发
    - 检查工具配置:
      * fallback.enabled: true
      * fallback.on_error: ["timeout"]
    - 满足降级条件

7. [工作流] 执行降级动作
    - 动作类型: use_fallback_message
    - 降级话术: "查询订单失败,请稍后再试或转人工处理"

8. [Agent] LLM生成响应
    - 使用降级话术
    - 询问用户是否转人工

9. [策略] 转人工策略评估
    - 检查策略: policy_handoff
    - 条件: tool_failure_count >= 2
    - 当前: 第1次失败
    - 不触发转人工

10. [语音] TTS播放降级话术
    - "抱歉,查询订单失败,请稍后再试"

11. [会话] 记录失败事件
    - 事件类型: tool_call_failed
    - 工具: tool_query_order
    - 原因: timeout
    - 重试次数: 2

12. [分析] 更新失败指标
    - 工具失败率 +1
    - 超时次数 +1
    - 触发告警 (如连续失败>5次)
```

---

### 4.3 场景: 知识库发布到Prod后的会话使用

**完整流程**:
```
1. [知识库] Dev环境更新
    - 用户上传新文档
    - 文档切分 → 向量化
    - 保存到kb_items (environment='dev')
    - 版本号: v1.5.0

2. [项目] 发布到Prod
    - 用户点击"发布到Prod"
    - 显示变更Diff:
      * KB: v1.4.0 → v1.5.0 (新增10个文档)
      * Agent: v2.0.0 (无变更)
      * Workflow: v2.9.0 (无变更)
    - 用户确认

3. [项目] 执行发布
    - 创建发布记录 (releases表)
    - 复制kb_items到Prod环境
    - 更新项目配置:
      * environments.prod.kb_version: "v1.5.0"
    - 发布成功

4. [会话] 新会话开始
    - 创建会话
    - 加载项目配置 (Prod环境)
    - 读取: environments.prod.kb_version
    - 版本: v1.5.0

5. [知识库] 加载知识库
    - 查询kb_items:
      WHERE kb_id = 'kb_123'
        AND version = 'v1.5.0'
        AND environment = 'prod'
    - 加载所有文档和QA

6. [Agent] LLM检索
    - 用户提问: "如何退换货?"
    - 向量检索:
      * 查询向量数据库
      * Namespace: {tenant_id}_{project_id}
      * Filter: version = 'v1.5.0'
      * Top-K: 3
    - 返回相关文档 (包含新上传的文档)

7. [Agent] 生成回答
    - LLM基于检索结果生成回答
    - 引用来源: "根据最新政策,您可以在订单详情页申请退换货..."

8. [分析] 记录知识库命中
    - 事件: kb_hit
    - kb_version: v1.5.0
    - document_id: doc_new_001 (新文档)
    - confidence: 0.89
```

**版本隔离保证**:
```
Dev环境编辑 → kb_items (environment='dev', version='v1.5.0')
              ↓
        Prod环境发布 → kb_items (environment='prod', version='v1.5.0')
              ↓
        向量数据库 → 不同Namespace/Filter
              ↓
        会话查询 → WHERE environment='prod' AND version='v1.5.0'
              ↓
        完全隔离,互不影响
```

---

## 5. API接口规范

### 5.1 RESTful API设计原则

**URL规范**:
```
资源命名: 复数名词
层级关系: 最多3层
示例:
  GET    /api/projects                    # 列表
  GET    /api/projects/:id               # 详情
  POST   /api/projects                   # 创建
  PATCH  /api/projects/:id               # 更新
  DELETE /api/projects/:id               # 删除
  POST   /api/projects/:id/publish       # 发布 (自定义动作)
  GET    /api/projects/:id/conversations # 子资源
```

**响应格式**:
```json
{
  "success": true,
  "data": {...},
  "error": null,
  "meta": {
    "request_id": "req_123",
    "timestamp": "2025-01-31T10:00:00Z",
    "pagination": {
      "page": 1,
      "per_page": 20,
      "total": 100,
      "total_pages": 5
    }
  }
}
```

**错误响应**:
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "参数校验失败",
    "details": [
      {"field": "email", "message": "邮箱格式无效"}
    ]
  },
  "meta": {
    "request_id": "req_123",
    "timestamp": "2025-01-31T10:00:00Z"
  }
}
```

### 5.2 核心API列表

| 方法 | 路径 | 说明 |
|-----|------|------|
| POST | /api/auth/send-otp | 发送OTP |
| POST | /api/auth/verify-otp | 验证OTP登录 |
| GET | /api/projects | 获取项目列表 |
| POST | /api/projects | 创建项目 |
| GET | /api/projects/:id | 获取项目详情 |
| PATCH | /api/projects/:id | 更新项目 |
| POST | /api/projects/:id/publish | 发布到Prod |
| GET | /api/agents | 获取Agent列表 |
| POST | /api/agents | 创建Agent |
| GET | /api/workflows | 获取工作流列表 |
| POST | /api/workflows | 创建工作流 |
| POST | /api/workflows/:id/validate | 验证工作流 |
| GET | /api/knowledge/items | 获取知识库条目 |
| POST | /api/knowledge/import | 导入知识库 |
| POST | /api/tools | 创建工具 |
| POST | /api/tools/:id/test | 测试工具 |
| GET | /api/conversations | 获取会话列表 |
| GET | /api/conversations/:id | 获取会话详情 |
| WS | /api/conversations/monitoring | 实时监控WebSocket |
| GET | /api/analytics/metrics | 获取分析指标 |
| GET | /api/analytics/costs | 获取成本分析 |

---

## 6. 数据库设计

#### 3.14.1 核心表结构

```sql
-- 租户表
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  plan VARCHAR(50) DEFAULT 'free',
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- 用户表
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  last_login_at TIMESTAMP
);

-- 项目表
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id),
  name VARCHAR(255) NOT NULL,
  status VARCHAR(20) DEFAULT 'active',
  config JSONB DEFAULT '{}',
  environments JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Agent版本表
CREATE TABLE agent_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  agent_id UUID NOT NULL,
  project_id UUID REFERENCES projects(id),
  version VARCHAR(20) NOT NULL,
  environment VARCHAR(10),  -- dev/prod
  config JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(agent_id, version, environment)
);

-- 工作流版本表
CREATE TABLE workflow_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workflow_id UUID NOT NULL,
  project_id UUID REFERENCES projects(id),
  version VARCHAR(20) NOT NULL,
  environment VARCHAR(10),
  definition JSONB NOT NULL,  -- 节点和边
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(workflow_id, version, environment)
);

-- 知识库表
CREATE TABLE knowledge_bases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  environment VARCHAR(10),
  name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 知识库条目表
CREATE TABLE kb_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  kb_id UUID REFERENCES knowledge_bases(id),
  type VARCHAR(20),  -- document/qa/script
  content TEXT,
  metadata JSONB DEFAULT '{}',
  vectorized BOOLEAN DEFAULT false,
  vector_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 会话表
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  channel_id UUID,
  agent_id UUID,
  workflow_id UUID,
  caller_number VARCHAR(50),
  status VARCHAR(20),
  outcome JSONB,
  started_at TIMESTAMP,
  ended_at TIMESTAMP,
  duration_seconds INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 转写表
CREATE TABLE transcripts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES conversations(id),
  sequence INTEGER,
  speaker VARCHAR(20),  -- user/agent
  text TEXT,
  confidence FLOAT,
  timestamp TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 事件表
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES conversations(id),
  type VARCHAR(50),
  data JSONB,
  timestamp TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- 成本记录表
CREATE TABLE cost_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES conversations(id),
  project_id UUID REFERENCES projects(id),
  cost_type VARCHAR(20),
  usage_quantity FLOAT,
  usage_unit VARCHAR(20),
  unit_price FLOAT,
  total_cost FLOAT,
  occurred_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### 3.14.2 索引设计

```sql
-- 会话表索引
CREATE INDEX idx_conversations_project ON conversations(project_id);
CREATE INDEX idx_conversations_status ON conversations(status);
CREATE INDEX idx_conversations_started_at ON conversations(started_at);
CREATE INDEX idx_conversations_outcome ON conversations USING GIN(outcome);

-- 转写表索引
CREATE INDEX idx_transcripts_session ON transcripts(session_id);
CREATE INDEX idx_transcripts_timestamp ON transcripts(timestamp);

-- 事件表索引
CREATE INDEX idx_events_session ON events(session_id);
CREATE INDEX idx_events_type ON events(type);
CREATE INDEX idx_events_timestamp ON events(timestamp);
CREATE INDEX idx_events_data ON events USING GIN(data);

-- 成本记录表索引
CREATE INDEX idx_costs_session ON cost_records(session_id);
CREATE INDEX idx_costs_project ON cost_records(project_id);
CREATE INDEX idx_costs_type ON cost_records(cost_type);
CREATE INDEX idx_costs_occurred_at ON cost_records(occurred_at);
```

---

## 7. 版本历史

| 版本 | 日期 | 变更内容 |
|-----|------|---------|
| v2.0 | 2025-01-31 | 大幅扩展,补充功能细节、数据流向、协作场景 |
| v1.0 | 2025-01-31 | 初始版本 |

---

**文档状态**: ✅ 已完成详细PRD,可直接用于开发评审、排期与实现。
