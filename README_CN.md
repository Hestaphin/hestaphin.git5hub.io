# COPKU + Supabase 后台版（纯后台操作，不用本地 CLI）

这次更新包含：

1. internal 系统已升级为两层：
   - 管理员公告 / 文件下发
   - internal 用户之间的聊天式消息
2. 管理员可开启或禁用某个 internal 用户的“成员互联”权限
   - 禁用后，该用户联络列表里只保留管理员
3. membership 入口已从 login 中拆出
   - login 只负责登录
   - `/membership/` 专门负责 membership 介绍、支付、支付后激活
4. 全站品牌文案已改为 `COPKU / Chamber orchestra of Peking unnamed`
5. 首页原 “Opportunity” 区块改为 “Join”
6. 新增 `/ourcost/` 页面

## 你必须重新执行的内容

因为这次新增了聊天表、权限字段、RLS 规则，所以你不能只替换前端文件，**还必须重新执行 `site/supabase/schema.sql`**。

建议做法：
- 在 Supabase Dashboard → SQL Editor
- 新建一个 query
- 把 `site/supabase/schema.sql` 全部粘贴进去执行

## 关于你提到的“管理员发给 mozart 但 mozart 登录后没看到”

旧版本只有“管理员下发公告/文件”，不是真正的双向聊天系统。
而且如果数据库结构或 RLS 没完整同步，定向消息就可能显示不完整。
这次更新后：
- 公告和聊天分开
- 聊天支持文字 / 图片 / 文件
- internal 用户可回复管理员
- internal 用户之间也可私聊（前提是管理员没禁用该用户的成员互联权限）

## 主要页面

- `/login/`：共享登录页（左边 orchestra internal，右边 membership）
- `/opportunities/`：Join the orchestra 详情页
- `/membership/`：membership 介绍、购买、支付后激活
- `/ourcost/`：介绍会员费用用途
- `/portal/internal/`：internal 后台
- `/portal/membership/`：membership 后台

## 主要数据库变化

- `profiles.can_contact_members`
- `internal_chat_messages`
- 更新后的 RLS
- 更新后的 storage 权限

## 管理员可做的事

- 创建 internal 账号
- 删除除自己外的 internal 账号
- 发送公告 / 文件 / 图片给指定成员或群发
- 开启 / 禁用某个成员的成员互联权限
- 与任何 internal 用户聊天

## internal 成员可做的事

- 登录后看管理员公告与文件
- 下载附件
- 修改密码
- 与管理员聊天
- 如果权限开启，还可以在联络列表里看到其他 internal 用户并私聊

## membership 流程

- 用户在 `/membership/` 选项目并付款
- 只有 Stripe webhook 收到支付成功后，系统才创建 membership 账号
- 系统发激活邮件
- 用户回到 `/membership/` 设置密码
- 然后到 `/login/` 用 membership 窗口登录
