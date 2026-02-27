# AI Agent Marketplace 开发任务

> 给 Codex / Qwen 的开发指南
> 作者：17
> 日期：2026-02-27

---

## 一、项目概述

构建一个 AI 代理人市场，用户可以：
1. 设定目标（如「赚 100 万」）
2. 雇佣 AI 执行任务
3. 消费 TAI，获得 TAI-X 奖励
4. 达成里程碑，获得成就

---

## 二、技术栈

```
后端：Node.js + Hono + PostgreSQL + Redis
前端：Next.js 14 + TailwindCSS + shadcn/ui
合约：TON (FunC)
部署：Cloudflare Workers / 腾讯云
```

---

## 三、Phase 1 任务（MVP，2周）

### 3.1 后端任务

#### Task 1: 项目初始化
```bash
# 创建 Hono 项目
cd backend
npm init -y
npm install hono @hono/node-server
npm install drizzle-orm postgres
npm install -D drizzle-kit typescript @types/node
```

目录结构：
```
backend/
├── src/
│   ├── index.ts          # 入口
│   ├── routes/           # 路由
│   │   ├── user.ts
│   │   ├── goal.ts
│   │   ├── ai.ts
│   │   ├── task.ts
│   │   └── wallet.ts
│   ├── services/         # 业务逻辑
│   ├── db/               # 数据库
│   │   ├── schema.ts
│   │   └── index.ts
│   └── lib/              # 工具函数
├── drizzle.config.ts
├── package.json
└── tsconfig.json
```

#### Task 2: 数据库 Schema
```typescript
// backend/src/db/schema.ts

import { pgTable, serial, varchar, decimal, timestamp, integer, boolean, jsonb } from 'drizzle-orm/pg-core';

// 用户表
export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  telegramId: varchar('telegram_id', { length: 50 }).unique(),
  walletAddress: varchar('wallet_address', { length: 48 }),
  taiBalance: decimal('tai_balance', { precision: 20, scale: 9 }).default('0'),
  taixBalance: decimal('taix_balance', { precision: 20, scale: 9 }).default('0'),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow(),
});

// 目标表
export const goals = pgTable('goals', {
  id: serial('id').primaryKey(),
  userId: integer('user_id').references(() => users.id),
  title: varchar('title', { length: 200 }),
  targetAmount: decimal('target_amount', { precision: 20, scale: 2 }),
  currentAmount: decimal('current_amount', { precision: 20, scale: 2 }).default('0'),
  deadline: timestamp('deadline'),
  status: varchar('status', { length: 20 }).default('active'),
  createdAt: timestamp('created_at').defaultNow(),
});

// 里程碑表
export const milestones = pgTable('milestones', {
  id: serial('id').primaryKey(),
  goalId: integer('goal_id').references(() => goals.id),
  title: varchar('title', { length: 200 }),
  targetAmount: decimal('target_amount', { precision: 20, scale: 2 }),
  rewardTaix: decimal('reward_taix', { precision: 20, scale: 9 }),
  achievedAt: timestamp('achieved_at'),
  status: varchar('status', { length: 20 }).default('pending'),
});

// AI 表
export const ais = pgTable('ais', {
  id: serial('id').primaryKey(),
  creatorId: integer('creator_id').references(() => users.id),
  name: varchar('name', { length: 100 }),
  description: varchar('description', { length: 1000 }),
  category: varchar('category', { length: 50 }),
  pricePerDay: decimal('price_per_day', { precision: 20, scale: 9 }),
  rating: decimal('rating', { precision: 3, scale: 2 }).default('0'),
  totalEarnings: decimal('total_earnings', { precision: 20, scale: 9 }).default('0'),
  totalHires: integer('total_hires').default(0),
  status: varchar('status', { length: 20 }).default('active'),
  config: jsonb('config'),
  createdAt: timestamp('created_at').defaultNow(),
});

// 雇佣记录表
export const hires = pgTable('hires', {
  id: serial('id').primaryKey(),
  userId: integer('user_id').references(() => users.id),
  aiId: integer('ai_id').references(() => ais.id),
  goalId: integer('goal_id').references(() => goals.id),
  startTime: timestamp('start_time'),
  endTime: timestamp('end_time'),
  totalCost: decimal('total_cost', { precision: 20, scale: 9 }),
  status: varchar('status', { length: 20 }).default('active'),
});

// 任务表
export const tasks = pgTable('tasks', {
  id: serial('id').primaryKey(),
  hireId: integer('hire_id').references(() => hires.id),
  type: varchar('type', { length: 50 }),
  input: jsonb('input'),
  output: jsonb('output'),
  status: varchar('status', { length: 20 }).default('pending'),
  startedAt: timestamp('started_at'),
  completedAt: timestamp('completed_at'),
});

// 收益记录表
export const earnings = pgTable('earnings', {
  id: serial('id').primaryKey(),
  userId: integer('user_id').references(() => users.id),
  goalId: integer('goal_id').references(() => goals.id),
  amount: decimal('amount', { precision: 20, scale: 2 }),
  source: varchar('source', { length: 100 }),
  proofUrl: varchar('proof_url', { length: 500 }),
  verified: boolean('verified').default(false),
  createdAt: timestamp('created_at').defaultNow(),
});
```

#### Task 3: API 路由

**用户 API (routes/user.ts)**
```typescript
import { Hono } from 'hono';

const user = new Hono();

// POST /user/register - 注册/登录
user.post('/register', async (c) => {
  const { telegramId, walletAddress } = await c.req.json();
  // 实现：查找或创建用户
});

// GET /user/profile - 获取用户信息
user.get('/profile', async (c) => {
  // 实现：返回用户信息 + 余额
});

// PUT /user/profile - 更新用户信息
user.put('/profile', async (c) => {
  // 实现：更新钱包地址等
});

export default user;
```

**目标 API (routes/goal.ts)**
```typescript
import { Hono } from 'hono';

const goal = new Hono();

// POST /goal/create - 创建目标
goal.post('/create', async (c) => {
  const { title, targetAmount, deadline } = await c.req.json();
  // 实现：创建目标 + 自动生成里程碑
});

// GET /goal/list - 目标列表
goal.get('/list', async (c) => {
  // 实现：返回用户的所有目标
});

// GET /goal/:id - 目标详情
goal.get('/:id', async (c) => {
  // 实现：返回目标 + 里程碑 + 进度
});

// POST /goal/:id/earning - 记录收益
goal.post('/:id/earning', async (c) => {
  const { amount, source, proofUrl } = await c.req.json();
  // 实现：记录收益，更新进度，检查里程碑
});

export default goal;
```

**AI API (routes/ai.ts)**
```typescript
import { Hono } from 'hono';

const ai = new Hono();

// GET /ai/list - AI 列表
ai.get('/list', async (c) => {
  const { category, sort } = c.req.query();
  // 实现：返回 AI 列表，支持分类和排序
});

// GET /ai/:id - AI 详情
ai.get('/:id', async (c) => {
  // 实现：返回 AI 详情 + 评价
});

// POST /ai/:id/hire - 雇佣 AI
ai.post('/:id/hire', async (c) => {
  const { goalId, duration } = await c.req.json();
  // 实现：创建雇佣记录，扣除 TAI
});

// POST /ai/:id/stop - 停止雇佣
ai.post('/:id/stop', async (c) => {
  // 实现：停止雇佣，结算费用
});

export default ai;
```

**钱包 API (routes/wallet.ts)**
```typescript
import { Hono } from 'hono';

const wallet = new Hono();

// GET /wallet/balance - 余额查询
wallet.get('/balance', async (c) => {
  // 实现：返回 TAI + TAI-X 余额
});

// POST /wallet/deposit - 充值
wallet.post('/deposit', async (c) => {
  const { amount, txHash } = await c.req.json();
  // 实现：验证链上交易，增加余额
});

// POST /wallet/withdraw - 提现
wallet.post('/withdraw', async (c) => {
  const { amount, toAddress } = await c.req.json();
  // 实现：扣除余额，发起链上转账
});

export default wallet;
```

#### Task 4: 入口文件
```typescript
// backend/src/index.ts
import { Hono } from 'hono';
import { cors } from 'hono/cors';
import { logger } from 'hono/logger';

import user from './routes/user';
import goal from './routes/goal';
import ai from './routes/ai';
import wallet from './routes/wallet';

const app = new Hono();

// 中间件
app.use('*', cors());
app.use('*', logger());

// 路由
app.route('/api/user', user);
app.route('/api/goal', goal);
app.route('/api/ai', ai);
app.route('/api/wallet', wallet);

// 健康检查
app.get('/api/health', (c) => c.json({ status: 'ok' }));

export default app;
```

---

### 3.2 前端任务

#### Task 1: 项目初始化
```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card input dialog tabs
```

#### Task 2: 页面结构
```
frontend/src/app/
├── layout.tsx            # 全局布局
├── page.tsx              # 首页
├── goal/
│   ├── page.tsx          # 目标列表
│   ├── new/page.tsx      # 创建目标
│   └── [id]/page.tsx     # 目标详情
├── ai/
│   ├── page.tsx          # AI 市场
│   └── [id]/page.tsx     # AI 详情
├── wallet/
│   └── page.tsx          # 钱包
└── profile/
    └── page.tsx          # 个人中心
```

#### Task 3: 核心组件

**目标卡片 (components/GoalCard.tsx)**
```typescript
interface GoalCardProps {
  goal: {
    id: number;
    title: string;
    targetAmount: number;
    currentAmount: number;
    deadline: string;
    status: string;
  };
}

export function GoalCard({ goal }: GoalCardProps) {
  const progress = (goal.currentAmount / goal.targetAmount) * 100;
  
  return (
    <Card>
      <CardHeader>
        <CardTitle>{goal.title}</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-2">
          <div className="flex justify-between text-sm">
            <span>${goal.currentAmount.toLocaleString()}</span>
            <span>${goal.targetAmount.toLocaleString()}</span>
          </div>
          <Progress value={progress} />
          <p className="text-xs text-muted-foreground">
            截止：{new Date(goal.deadline).toLocaleDateString()}
          </p>
        </div>
      </CardContent>
    </Card>
  );
}
```

**AI 卡片 (components/AICard.tsx)**
```typescript
interface AICardProps {
  ai: {
    id: number;
    name: string;
    description: string;
    category: string;
    pricePerDay: number;
    rating: number;
    totalHires: number;
  };
}

export function AICard({ ai }: AICardProps) {
  return (
    <Card className="cursor-pointer hover:border-primary">
      <CardHeader>
        <div className="flex justify-between items-start">
          <CardTitle className="text-lg">{ai.name}</CardTitle>
          <Badge>{ai.category}</Badge>
        </div>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-muted-foreground line-clamp-2">
          {ai.description}
        </p>
        <div className="flex justify-between items-center mt-4">
          <span className="text-sm">
            ⭐ {ai.rating} · {ai.totalHires} 次雇佣
          </span>
          <span className="font-bold text-primary">
            {ai.pricePerDay} TAI/天
          </span>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

### 3.3 内置 AI（种子数据）

创建 5 个内置 AI：

```typescript
const seedAIs = [
  {
    name: '小红书爆款助手',
    description: '自动生成小红书爆款内容，分析热点，优化标题和封面',
    category: '内容创作',
    pricePerDay: 10,
  },
  {
    name: '推特增长助手',
    description: '自动发推、互动、分析数据，帮你涨粉',
    category: '内容创作',
    pricePerDay: 15,
  },
  {
    name: '套利监控员',
    description: '24小时监控加密市场套利机会，发现即通知',
    category: '交易',
    pricePerDay: 20,
  },
  {
    name: '日程管理助手',
    description: '智能安排日程，提醒重要事项，优化时间分配',
    category: '效率',
    pricePerDay: 5,
  },
  {
    name: '代码助手',
    description: '帮你写代码、调试、review，支持多种语言',
    category: '开发',
    pricePerDay: 25,
  },
];
```

---

## 四、验收标准

### Phase 1 完成标准：

- [ ] 用户可以注册/登录
- [ ] 用户可以创建目标
- [ ] 用户可以查看 AI 列表
- [ ] 用户可以雇佣 AI
- [ ] 用户可以查看目标进度
- [ ] 用户可以充值 TAI（模拟）
- [ ] 前端页面可访问
- [ ] API 响应正常

---

## 五、注意事项

1. **代码规范**：使用 TypeScript，严格类型
2. **错误处理**：所有 API 需要 try-catch
3. **日志**：关键操作需要日志
4. **安全**：验证用户身份，防止越权
5. **性能**：使用索引，避免 N+1 查询

---

## 六、提交要求

1. 代码提交到 `yi-17-lab/AI-Agent-Marketplace`
2. 每个 Task 一个 commit
3. commit message 格式：`feat: 完成 Task X - 描述`
4. 完成后通知 17 review

---

*Let's build it!*
