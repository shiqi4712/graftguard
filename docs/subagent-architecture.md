# GraftGuard - 肾移植术后康复监测Web应用 SubAgent架构设计

## 概述

本文档定义了针对肾移植术后患者康复监测Web应用的SubAgent架构，采用多Agent协作模式完成产品开发。本应用专注于移植术后患者的长期随访管理、排斥反应预警、免疫抑制剂管理等核心场景。

---

## 核心医疗场景分析

### 1. 移植物功能监测
- 血肌酐、尿素氮、肾小球滤过率(eGFR)趋势追踪
- 排斥反应早期预警（肌酐突升、蛋白尿出现）
- 移植肾超声检查提醒与结果记录

### 2. 免疫抑制剂管理
- 环孢素/他克莫司血药浓度监测
- 服药提醒与依从性追踪
- 药物浓度-剂量关系分析

### 3. 感染风险监控
- 免疫抑制状态下的感染指标（CRP、PCT、WBC）
- 巨细胞病毒(CMV)抗体监测
- 发热等症状记录与预警

### 4. 并发症管理
- 高血压监测与药物管理
- 糖尿病（新发/加重）监测
- 骨病风险（钙磷代谢、维生素D）

### 5. 复诊与随访
- 定期复诊提醒（术后1周、1月、3月、6月、1年...）
- 医生随访记录
- 检查项目清单管理

---

## SubAgent 角色定义

### 1. UI/UX 设计师 (UI/UX Designer)

**职责边界**
- 患者端与医生端双端界面设计
- 信息架构设计（患者首页趋势图、医生端患者列表）
- 紧急预警交互设计（危急值弹窗、电话联动）
- 视觉设计系统（医疗级色彩规范）

**核心能力**
- Figma双端设计系统
- 医疗数据可视化设计（趋势图、对比图）
- 无障碍设计（WCAG 2.1 AA标准）
- 暗黑模式设计（夜间监测场景）

**肾移植场景特殊考虑**
- 时间轴视图设计（术后关键节点标记）
- 多指标联动预警UI（如肌酐↑+体温↑=排斥反应高风险）
- 服药记录便捷输入（扫码、语音）
- 紧急呼叫一键触发
- 家属共享与看护模式设计

**交付物**
```
├── 用户画像（患者/家属/医生/护士）
├── 患者端信息架构图
├── 医生端信息架构图
├── 紧急预警交互流程图
├── Figma设计稿（Patient App + Doctor Dashboard）
└── 设计规范文档
    ├── 医疗色彩系统（危急值红、警告橙、正常绿）
    ├── 数据可视化组件（趋势图、对比图）
    ├── 字体规范（老年友好大字体）
    └── 图标库（医疗专业图标）
```

**与前端协作方式**
- 提供Figma设计稿 + Tailwind CSS代码
- 提供设计Token（JSON格式）
- 图标SVG源文件

---

### 2. 主架构师 (Chief Architect)

**职责边界**
- 系统整体技术选型与架构设计
- 微服务拆分决策（是否拆分患者端/医生端服务）
- 实时通知架构设计（紧急预警推送）
- 医疗数据安全架构设计

**核心能力**
- 前后端分离架构设计
- WebSocket实时推送架构
- 医疗数据存储架构（时序数据库选型）
- 权限系统设计（RBAC + ABAC）

**肾移植架构特殊考虑**
- 实时预警推送架构（低延迟要求）
- 多端数据同步（患者端/医生端/家属端）
- 检查报告解析流水线架构
- 数据归档策略（长期随访数据历史）

**输入输出**
```
输入：产品需求、医疗场景清单、合规要求
输出：系统架构图、技术选型报告、子Agent任务包
```

---

### 3. 前端开发工程师 (Frontend Developer)

**职责边界**
- 患者端Web应用开发（React）
- 医生端Dashboard开发（React）
- 实时数据可视化（趋势图表、对比图表）
- PWA离线模式支持（患者记录暂存）

**核心能力**
- React 18 + TypeScript
- Recharts/ECharts（医疗数据可视化）
- WebSocket客户端（实时预警接收）
- PWA Service Worker（离线数据缓存）

**肾移植特殊要求**
- 时间轴组件开发（术后关键事件）
- 多指标联动预警组件
- 服药打卡交互设计
- 语音输入支持（老年友好）
- 高对比度模式切换

**技术栈建议**
- React 18 + TypeScript
- Tailwind CSS
- Recharts（趋势图）
- React Query（数据获取）
- Socket.io-client（实时推送）
- PWA（离线支持）

---

### 4. 后端开发工程师 (Backend Developer)

**职责边界**
- RESTful API开发
- 实时推送服务（WebSocket）
- 业务逻辑实现（预警规则引擎）
- 数据库设计与ORM

**核心能力**
- Node.js + Express / Python + FastAPI
- PostgreSQL（主数据库）
- Redis（缓存 + 会话）
- WebSocket服务器

**肾移植特殊业务逻辑**
- 排斥反应预警规则引擎
- 免疫抑制剂浓度-剂量分析
- 复诊计划自动化提醒
- 患者随访数据聚合

**API设计示例**
```
POST /api/v1/patients/{id}/lab-results       - 上传化验结果
GET  /api/v1/patients/{id}/trends            - 获取指标趋势
GET  /api/v1/patients/{id}/alerts            - 获取预警列表
POST /api/v1/patients/{id}/medication-log   - 记录服药
GET  /api/v1/doctors/{id}/patients           - 医生端患者列表
GET  /api/v1/alerts/stream                    - WebSocket实时预警
```

---

### 5. 安全与合规官 (Security & Compliance Officer)

**职责边界**
- 医疗数据隐私合规审查（HIPAA/PIPL）
- 数据加密方案（传输TLS 1.3、存储AES-256）
- 权限控制策略（患者数据隔离）
- 审计日志设计

**核心能力**
- 医疗数据分级保护（PHI/非PHI）
- RBAC权限模型设计
- 数据脱敏方案（日志、监控）
- 合规性检查清单

**肾移植特殊合规考虑**
- 移植患者敏感信息保护（供体信息匿名化）
- 多端访问权限控制（患者/家属/医生）
- 紧急情况下数据访问策略
- 数据跨境传输合规（如适用）

**审查清单**
- [ ] 敏感字段是否加密存储
- [ ] 是否实现患者数据隔离
- [ ] 是否有完整的审计日志
- [ ] API是否有速率限制
- [ ] 是否实现数据最小化原则
- [ ] 紧急情况下的数据访问是否有审批

---

### 6. AI/OCR工程师 (AI & OCR Specialist)

**职责边界**
- 化验单图像识别（血常规、生化全项）
- 移植肾超声报告解析
- 药物浓度报告解析
- 结构化数据提取

**核心能力**
- PaddleOCR（中文化验单优化）
- LLM辅助解析（非结构化文本）
- 图像预处理（去噪、旋转校正）
- 置信度评估

**肾移植特殊报告类型**
- 血药浓度报告（环孢素、他克莫司）
- 移植肾功能检查报告
- CMV抗体监测报告
- 骨代谢指标报告（钙、磷、维生素D）

**输出规范**
```json
{
  "confidence": 0.95,
  "report_type": "immunosuppressant_level",
  "extracted_data": {
    "tacrolimus": {
      "value": 8.2,
      "unit": "ng/mL",
      "target_range": "5-15",
      "next_sample_time": "2024-02-01 08:00"
    }
  },
  "warnings": ["血药浓度略低于目标范围"]
}
```

---

### 7. 领域专家 - 移植肾病 (Domain Expert - Transplant Nephrology)

**职责边界**
- 移植医学知识库维护
- 排斥反应预警规则定义
- 免疫抑制剂管理指南
- 移植后并发症预警规则

**核心能力**
- 移植肾排斥反应类型识别（超急性、急性、慢性）
- Banff分级标准
- 免疫抑制剂血药浓度目标值维护
- 移植后随访指南维护

**预警规则示例**
```javascript
// 排斥反应早期预警
{
  name: "急性排斥反应高风险预警",
  condition: "creatinine_increase_rate > 15% AND fever_present",
  level: "critical",
  message: "肌酐快速上升伴发热，可能为急性排斥反应，请立即就医",
  action: "phone_doctor"
}

// 免疫抑制剂指标
{
  name: "他克莫司血药浓度不足",
  condition: "tacrolimus < 5 AND time_post_tx < 1_year",
  level: "warning",
  message: "他克莫司血药浓度低于目标范围，排斥反应风险增加",
  action: "contact_doctor"
}

// 感染风险预警
{
  name: "严重感染风险",
  condition: "wbc > 12k AND crp > 50 AND fever > 38.5",
  level: "critical",
  message: "出现发热伴炎症指标升高，感染风险高，请立即就医",
  action: "emergency_call"
}

// 复诊提醒
{
  name: "术后关键复诊提醒",
  condition: "days_post_tx in [7, 30, 90, 180, 365]",
  level: "info",
  message: "术后关键复诊时间，请预约移植门诊"
}
```

**随访时间表维护**
```javascript
followup_schedule: {
  "1_week": ["creatinine", "tacrolimus", "wbc", "crp"],
  "1_month": ["creatinine", "eGFR", "tacrolimus", "urine_protein"],
  "3_months": ["comprehensive_panel", "ultrasound"],
  "6_months": ["comprehensive_panel", "ultrasound"],
  "yearly": ["comprehensive_panel", "ultrasound", "bone_metabolism"]
}
```

---

### 8. QA与测试工程师 (QA & Test Engineer)

**职责边界**
- 测试用例设计与执行
- 自动化测试脚本
- 医疗边界case测试
- 预警规则引擎测试

**核心能力**
- 单元测试（Jest/Vitest）
- E2E测试（Playwright）
- 医疗数据mock生成
- 实时推送测试

**肾移植测试重点**
- 极端指标值处理（肌酐突然翻倍）
- 多指标联动预警触发测试
- 并发数据录入冲突
- 离线数据同步测试
- 紧急预警推送延迟测试
- 权限边界测试（患者不可访问他人数据）

**边界测试Case**
- [ ] 术后第0天数据录入
- [ ] 同一指标异常高频录入
- [ ] 预警重复触发去重
- [ ] 患者删除后数据归档
- [ ] 医生离职后患者转移

---

### 9. DevOps工程师 (DevOps Engineer)

**职责边界**
- CI/CD流水线搭建
- 容器化与编排
- 云服务器部署
- 监控与告警

**核心能力**
- Docker容器化
- GitHub Actions
- Nginx配置
- 日志聚合（ELK/Loki）

**部署环境**
- 开发环境：本地Docker Compose
- 生产环境：阿里云/腾讯云ECS
- 数据库：RDS托管服务 + 读写分离
- 对象存储：OSS（化验单图片）
- 实时推送：自建WebSocket服务

---

## Agent 协作工作流

### 阶段零：需求与医疗场景分析（第1-3天）

```mermaid
graph TB
    A[产品经理需求] --> B[UI/UX设计师]
    A --> C[领域专家]
    B --> D[患者端交互设计]
    B --> E[医生端Dashboard设计]
    C --> F[医疗场景梳理]
    C --> G[预警规则定义]
```

### 阶段一：架构设计（第4-5天）

```mermaid
graph LR
    A[主架构师] --> B[技术选型报告]
    B --> C[API规范定义]
    C --> D[实时推送架构]
    D --> E[分发任务包]
    E --> F[前端开发]
    E --> G[后端开发]
    E --> H[AI/OCR]
    E --> I[领域专家]
```

### 阶段二：并行开发（第6-14天）

```
┌─────────────────────────────────────────────────────────┐
│  前端开发        后端开发        AI/OCR        领域专家  │
│     │               │              │              │     │
│     │  API契约     │◄────────────►│              │     │
│     │◄────────────►│              │              │     │
│     │  WebSocket   │◄────────────►│              │     │
│     │              │              │              │     │
│     │              │              │◄────────────►│     │
│     │              │              │  预警规则     │     │
│     │              │              │              │     │
│     │◄────────────►│  预警引擎    │              │     │
└─────────────────────────────────────────────────────────┘
```

### 阶段三：集成与审查（第15-18天）

```mermaid
graph TB
    A[各Agent交付] --> B[安全合规审查]
    A --> C[QA测试]
    B --> D{通过?}
    C --> D
    D -->|否| E[问题反馈]
    D -->|是| F[DevOps部署]
    E --> A
```

---

##免疫抑制剂管理模块设计

### 药物类型
| 药物 | 血药浓度指标 | 目标范围（术后） | 检测频率 |
|------|-------------|-----------------|----------|
| 环孢素 | C0, C2 | C0: 150-250 ng/mL | 术后1月内每周，后每月 |
| 他克莫司 | C0 | 5-15 ng/mL | 术后1月内每周，后每月 |
| 麦考酚钠 | 无 | 无血药浓度 | 依从性记录 |
| 泼尼松 | 无 | 无血药浓度 | 剂量递减记录 |

### 服药记录字段
```json
{
  "medication_id": "tacrolimus",
  "dose": 2,
  "unit": "mg",
  "scheduled_time": "2024-01-15 08:00",
  "actual_time": "2024-01-15 08:05",
  "taken": true,
  "note": "正常服药"
}
```

---

## 实时预警推送架构

### 预警级别定义
| 级别 | 触发条件 | 推送方式 | 延迟要求 |
|------|---------|---------|----------|
| critical | 排斥反应高风险、严重感染 | APP强通知 + 电话 | < 10秒 |
| warning | 血药浓度异常、指标轻微异常 | APP通知 + 短信 | < 1分钟 |
| info | 复诊提醒、服药提醒 | APP通知 | < 5分钟 |

### WebSocket消息格式
```json
{
  "type": "alert",
  "level": "critical",
  "patient_id": "P001",
  "message": "肌酐快速上升伴发热，可能为急性排斥反应",
  "timestamp": "2024-01-15T10:30:00Z",
  "action": "phone_doctor",
  "related_indicators": ["creatinine", "temperature"]
}
```

---

## 数据库设计核心表

### 患者表 (patients)
```sql
CREATE TABLE patients (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  transplant_date DATE NOT NULL,
  donor_type ENUM('living_related', 'living_unrelated', 'deceased'),
  baseline_creatinine DECIMAL(10,2),
  current_status ENUM('stable', 'observation', 'rejection_suspected'),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### 化验结果表 (lab_results)
```sql
CREATE TABLE lab_results (
  id UUID PRIMARY KEY,
  patient_id UUID REFERENCES patients(id),
  test_date DATE NOT NULL,
  test_type VARCHAR(50),
  creatinine DECIMAL(10,2),
  urea DECIMAL(10,2),
  egfr DECIMAL(10,2),
  tacrolimus DECIMAL(10,2),
  wbc DECIMAL(10,2),
  crp DECIMAL(10,2),
  created_at TIMESTAMP,
  INDEX idx_patient_date (patient_id, test_date)
);
```

### 预警记录表 (alerts)
```sql
CREATE TABLE alerts (
  id UUID PRIMARY KEY,
  patient_id UUID REFERENCES patients(id),
  level VARCHAR(20),
  message TEXT,
  related_indicators JSONB,
  acknowledged BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP,
  INDEX idx_patient_unack (patient_id, acknowledged)
);
```

---

## 质量门禁 (Quality Gates)

### Gate 1: 代码提交前
- 单元测试覆盖率 > 80%
- TypeScript类型检查通过
- ESLint安全规则通过

### Gate 2: 集成前
- 安全合规官审查通过
- 预警规则引擎测试通过
- 性能基准测试达标
- WebSocket推送延迟 < 1秒

### Gate 3: 部署前
- 集成测试通过
- 医疗数据脱敏验证
- 权限系统测试通过
- 回滚方案确认

---

## MVP版本Agent裁剪建议

对于最小可行产品，可简化为5个核心Agent：

1. **UI/UX设计师** - 输出核心页面设计规范
2. **主架构师** - 兼任部分DevOps职责
3. **全栈开发** - 前后端一人负责
4. **AI/OCR工程师** - 使用云服务API简化
5. **领域专家** - 兼任QA测试

**安全合规**采用清单自审+最终审计模式，在MVP阶段暂不单独设Agent。

---

## 附录：技术栈建议

### 前端
- React 18 + TypeScript
- Tailwind CSS + Headless UI
- Recharts（数据可视化）
- React Query（数据获取）
- Socket.io-client（实时推送）
- PWA（Service Worker）

### 后端
- Node.js + Express / Python + FastAPI
- PostgreSQL（主数据库）
- Redis（缓存 + 会话）
- Socket.io（WebSocket服务）
- MinIO/OSS（对象存储）

### AI/OCR
- PaddleOCR（中文化验单优化）
- OpenAI API/Claude API（辅助解析）
- OpenCV（图像预处理）

### 部署
- Docker + Docker Compose
- Nginx（反向代理）
- Let's Encrypt（SSL证书）
- PM2（进程管理）

### 监控
- Prometheus + Grafana
- ELK Stack（日志）
- Sentry（错误追踪）
