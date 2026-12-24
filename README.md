# chatgpt-credit-churn-planner

一个 Claude skill：规划每个月用哪张 Amex Business Gold 或 Platinum 付 ChatGPT Business，让每张卡的 ChatGPT Business 年度 statement credit 刚好盖住账单。同时生成本地 tracker 页面和换卡日历提醒。

适合轮流开关 Amex 商业卡的人，帮你算好什么时候在关卡前把账单换到下一张卡。

## 功能

- 记录每张卡的开卡日、年费日、关卡日和已用 credit。
- 按月排出轮换方案。默认目标：不自己掏钱，尽量多的 premium 月份，每个月都有 credit 覆盖，换卡次数最少。
- 生成 tracker 页面（`tracker/index.html`）和 `.ics` 日历文件，每一步都有提醒。
- 可选：只读的 AwardWallet 连接器，用来读取 Amex 交易记录；还有一个 macOS app 外壳。

## 默认假设（请自己核对，规则会变）

- 每张卡每个日历年 $300 credit，需要 enroll，credit 入账时卡必须还开着。
- Amex 要求同一笔交易买 2 个或以上 seats。
- 默认价格是 standard seat $25、premium seat $125（每月，税前）。很多人是半价促销价，请在 `tracker/data.js` 里改成自己的 seat 价格和实际销售税。
- 混合购买（1 个 premium + 1 个 standard）能不能拿到 credit 还没验证。skill 里把它列为待确认项，需要看账单确认。

## 使用方法

需要 Claude。下载 `chatgpt-credit-churn-planner.skill`，在 Claude 里添加为 skill，然后让它帮你规划 ChatGPT Business credit。`.skill` 文件其实是 zip，也可以先解压看一遍里面的内容。

## 隐私

模板里所有卡的数据都是假的。只会保存卡号后五位。不要分享你自己的 tracker 文件夹，里面有你的卡片信息。如果用 AwardWallet 连接器，API key 只存在本地文件里，不会进 tracker。

和 Amex、OpenAI、AwardWallet 没有关系。优惠和 credit 规则会变，使用前请自己核对。
