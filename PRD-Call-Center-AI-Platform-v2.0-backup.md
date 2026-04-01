# 呼叫中心语音 AI 服务平台 PRD (详细版)

**版本**: v2.0
**状态**: MVP 阶段
**最后更新**: 2025-01-31

---

## 文档说明

本文档在 v1.0 基础上大幅扩展,重点补充:
1. **功能间数据流向**: 明确每个功能的输入输出及依赖关系
2. **协作机制**: 描述功能模块如何协同工作
3. **实现细节**: 补充字段定义、状态转换、边界条件
4. **异常处理**: 每个功能的错误场景与降级策略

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

### 6.1 核心表结构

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

### 6.2 索引设计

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
