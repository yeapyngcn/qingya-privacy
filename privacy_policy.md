# 隐私政策 / Privacy Policy

**青芽计划 · Calm Habit & Life Planner**  
最后更新 / Last updated: 2026-06-08  
生效日期 / Effective date: 2026-06-08

---

## 中文版

### 1. 概述

青芽计划（以下简称「我们」或「本应用」）是一款帮助你建立习惯、规划目标的 App。我们认真对待你的隐私。本政策说明我们收集哪些信息、为何收集、如何使用和保护，以及你的权利。

如有疑问，请随时通过以下方式联系我们：**tc_claude@proton.me**

---

### 2. 我们收集的信息

#### 2.1 你主动提供的信息
- **账号信息**：注册时的电子邮件地址、你设置的昵称。
- **个人偏好**：性别、年龄段、性格类型（6 类 persona，可选填）。
- **目标与计划内容**：你输入的目标文字、AI 生成的计划任务、每日签到的精力/心情/专注状态。
- **搭子关系**：你主动添加的搭子（通过邀请码配对），以及与搭子共同创建的任务。

#### 2.2 自动收集的信息
- **使用数据**：任务完成记录、连续打卡天数、习惯追踪数据、成就/徽章、AI 配额使用量。
- **设备信息**：操作系统版本、App 版本号（用于故障排查，不收集设备唯一标识符 UDID）。
- **广告标识符（IDFA）**：仅在你在 iOS ATT 弹窗中明确授权后才会收集，用于广告效果归因。若你拒绝，仅展示非个性化广告，App 正常功能不受影响。

#### 2.3 我们不收集的信息
- 我们**不**收集你的位置信息。
- 我们**不**访问你的通讯录、相机或麦克风（App 不使用这些权限）。
- 我们**不**在你不知情的情况下收集任何敏感信息。

---

### 3. 信息的使用方式

| 目的 | 使用的信息 |
|---|---|
| 提供核心功能（计划生成、任务管理、成就系统） | 账号信息、目标内容、使用数据 |
| 个性化 AI 建议（今日教练、每周洞察） | persona、签到状态、streak 数据 |
| 搭子互动（互看打卡、断更提醒） | 搭子关系、打卡记录 |
| 广告展示与积分奖励（看广告换 AI 生成次数） | IDFA（仅在授权后）、广告互动记录 |
| 订阅与支付管理（Pro 订阅） | 订阅状态（由 RevenueCat 处理，我们不存储支付卡信息） |
| 故障排查与服务改进 | 设备信息、App 版本 |
| 响应你的反馈与支持请求 | 邮件内容 |

---

### 4. AI 功能与第三方 AI 服务

本 App 使用 AI 来生成个性化计划和建议。为此，你输入的目标文字会发送至第三方 AI 服务提供商进行处理。

**当前使用的 AI 服务：**
- **DeepSeek**（deepseek-chat）：用于生成计划。
- **智谱 AI**（GLM-4-Flash）：用于每周洞察、计划调整、任务缩小等辅助功能。

**重要说明：**
- 你的数据仅用于生成本次请求的结果，**不会用于第三方 AI 模型的训练**。
- 我们在向 AI 服务发送请求时，不附带你的姓名或邮箱等可识别个人身份的信息，仅发送目标文字和必要的上下文。
- AI 生成的内容仅供参考，不构成专业医疗、法律或心理健康建议。

---

### 5. 数据存储与安全

- **存储位置**：你的数据存储在 [Supabase](https://supabase.com/)（基于 PostgreSQL）提供的数据库中，服务器位于亚马逊云（AWS）。
- **传输加密**：所有数据传输均使用 HTTPS/TLS 加密。
- **访问控制**：数据库设置了行级安全策略（Row Level Security），每个用户只能访问自己的数据；搭子间互看的数据通过 SECURITY DEFINER 存储过程严格限制范围。
- **支付安全**：订阅和支付由 [RevenueCat](https://www.revenuecat.com/) 处理，我们不存储任何支付卡信息。

---

### 6. 数据共享

我们不出售你的个人信息。以下情况下可能共享数据：

- **服务提供商**：Supabase（数据库）、RevenueCat（订阅管理）、Google AdMob（广告）、DeepSeek/智谱 AI（AI 生成）。这些服务商仅被允许在提供服务所必需的范围内使用你的数据。
- **搭子功能**：若你和另一名用户配对为搭子，双方可见对方的昵称、头像、打卡状态和连续天数。你可以随时解除搭子关系。
- **法律要求**：若法律要求或为保护用户安全，我们可能依法披露信息。

---

### 7. 广告

本 App 使用 Google AdMob 展示激励广告（看广告换取 AI 生成次数）。

- 若你在 iOS ATT 弹窗中**授权**，AdMob 可使用 IDFA 投放个性化广告。
- 若你**拒绝授权**，仅展示非个性化广告，功能完全正常。
- 你可以随时在 iOS 系统设置 → 隐私与安全性 → 追踪 中修改此授权。
- AdMob 的隐私政策：[policies.google.com/privacy](https://policies.google.com/privacy)

---

### 8. 儿童隐私

本 App 不面向 13 岁以下（在部分地区为 16 岁以下）的儿童。我们不会故意收集儿童的个人信息。若你认为我们误收集了儿童的信息，请联系我们，我们将立即删除。

---

### 9. 你的权利

你可以随时：
- **查看和修改**：在 App 内的设置中查看和修改你的昵称、头像、偏好信息。
- **导出数据**：联系我们（tc_claude@proton.me）申请导出你的全部数据。
- **删除账号**：App 内 → 设置 → 账号 → 注销账号。注销后，你的账号信息、计划、任务、搭子关系等数据将在 30 天内从数据库永久删除（某些法律要求保留的记录除外）。
- **撤回广告授权**：iOS 设置 → 隐私与安全性 → 追踪，随时关闭。
- **取消订阅**：通过 App Store → 你的账号 → 订阅 管理和取消 Pro 订阅。

如需行使上述权利或有任何隐私相关问题，请发送邮件至 **tc_claude@proton.me**，我们将在 15 个工作日内回复。

---

### 10. 隐私政策的变更

我们可能会不时更新本隐私政策。变更后，我们会在 App 内或通过邮件通知你，并更新页面顶部的「最后更新」日期。继续使用本 App 即表示你接受更新后的政策。

---

### 11. 联系我们

如有任何问题或建议，请联系：  
📧 **tc_claude@proton.me**

---
---

## English Version

### 1. Overview

Calm Habit & Life Planner ("we," "us," or "the App") is a habit-building and goal-planning application. We take your privacy seriously. This policy explains what information we collect, why we collect it, how we use and protect it, and your rights.

If you have any questions, please contact us at: **tc_claude@proton.me**

---

### 2. Information We Collect

#### 2.1 Information You Provide
- **Account information**: Email address used to register, and the display name you set.
- **Personal preferences**: Gender, age range, and personality type (6 persona types, optional).
- **Goals and plan content**: Goal text you enter, AI-generated plans and tasks, and daily check-in data (energy/mood/focus levels).
- **Partner relationships**: Partners you actively add via invite codes, and shared tasks created with partners.

#### 2.2 Automatically Collected Information
- **Usage data**: Task completion records, streak days, habit tracking data, achievements/badges, and AI quota usage.
- **Device information**: OS version and App version (for troubleshooting; we do not collect UDID or persistent device identifiers).
- **Advertising Identifier (IDFA)**: Collected only after you explicitly grant permission through the iOS App Tracking Transparency (ATT) prompt. Used for ad attribution. Declining does not affect any App functionality.

#### 2.3 Information We Do NOT Collect
- We do **not** collect location data.
- We do **not** access your contacts, camera, or microphone.
- We do **not** collect any sensitive information without your knowledge.

---

### 3. How We Use Your Information

| Purpose | Information Used |
|---|---|
| Core features (plan generation, task management, achievements) | Account info, goal content, usage data |
| Personalized AI suggestions (Daily Coach, Weekly Insight) | Persona, check-in status, streak data |
| Partner interactions (check-in visibility, nudge reminders) | Partner relationships, check-in records |
| Ads and credit rewards (watching ads to earn AI credits) | IDFA (only if authorized), ad interaction records |
| Subscription management (Pro subscription) | Subscription status via RevenueCat; we do not store payment card details |
| Troubleshooting and service improvement | Device info, App version |
| Responding to your feedback and support requests | Email content |

---

### 4. AI Features and Third-Party AI Services

The App uses AI to generate personalized plans and advice. Your goal text is sent to third-party AI service providers for processing.

**Current AI providers:**
- **DeepSeek** (deepseek-chat): Used for plan generation.
- **Zhipu AI** (GLM-4-Flash): Used for weekly insights, plan adjustments, and task simplification.

**Important:**
- Your data is used solely to generate the result of your current request and **will not be used to train third-party AI models**.
- We do not include personally identifiable information (such as your name or email) in requests to AI services — only your goal text and necessary context.
- AI-generated content is for reference only and does not constitute professional medical, legal, or mental health advice.

---

### 5. Data Storage and Security

- **Storage location**: Your data is stored in a [Supabase](https://supabase.com/) database (PostgreSQL), hosted on Amazon Web Services (AWS).
- **Encryption in transit**: All data is transmitted over HTTPS/TLS.
- **Access control**: Row Level Security (RLS) policies ensure each user can only access their own data. Partner-shared data is strictly scoped via SECURITY DEFINER stored procedures.
- **Payment security**: Subscriptions and payments are handled by [RevenueCat](https://www.revenuecat.com/). We never store payment card information.

---

### 6. Data Sharing

We do not sell your personal information. We may share data in the following circumstances:

- **Service providers**: Supabase (database), RevenueCat (subscription management), Google AdMob (advertising), DeepSeek/Zhipu AI (AI generation). These providers are permitted to use your data only as necessary to provide their services.
- **Partner feature**: When you pair with another user as a "partner," both parties can see each other's display name, avatar, check-in status, and streak count. You can unpair at any time.
- **Legal requirements**: We may disclose information if required by law or to protect user safety.

---

### 7. Advertising

The App uses Google AdMob to display rewarded ads (watch an ad to earn AI generation credits).

- If you **grant permission** in the iOS ATT prompt, AdMob may use your IDFA to serve personalized ads.
- If you **decline**, only non-personalized ads will be shown. All App features remain fully functional.
- You can change this permission at any time in iOS Settings → Privacy & Security → Tracking.
- AdMob Privacy Policy: [policies.google.com/privacy](https://policies.google.com/privacy)

---

### 8. Children's Privacy

The App is not directed at children under 13 (or under 16 in certain jurisdictions). We do not knowingly collect personal information from children. If you believe we have inadvertently collected such information, please contact us and we will delete it promptly.

---

### 9. Your Rights

You may at any time:
- **View and edit**: Update your display name, avatar, and preferences within the App's settings.
- **Export your data**: Contact us at tc_claude@proton.me to request an export of your data.
- **Delete your account**: App → Settings → Account → Delete Account. Upon deletion, your account, plans, tasks, and partner relationships will be permanently removed from our database within 30 days (except where retention is required by law).
- **Withdraw ad tracking consent**: iOS Settings → Privacy & Security → Tracking, toggle off at any time.
- **Cancel subscription**: Manage and cancel your Pro subscription via App Store → your account → Subscriptions.

To exercise any of these rights or for any privacy-related questions, email **tc_claude@proton.me**. We will respond within 15 business days.

---

### 10. Changes to This Policy

We may update this Privacy Policy from time to time. We will notify you of significant changes in-app or by email, and update the "Last updated" date at the top. Continued use of the App after changes constitutes acceptance of the updated policy.

---

### 11. Contact Us

For any questions or concerns:  
📧 **tc_claude@proton.me**
