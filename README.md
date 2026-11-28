# 小豆邀请码 · 1小时新鲜码

仿 [xiaodou.pro](https://xiaodou.pro/) 风格的小豆邀请码分享网站，唯一区别：**只罗列最近 1 小时内分享的邀请码**，过期自动消失。

线上地址：<https://qiangsi.github.io/xiaodou-codes/>

## 特性

- 🕐 时效 60 分钟：每条邀请码自带时间戳，倒计时结束自动从列表消失
- 📋 最新码大字块 + 全部新鲜码列表，点击即可复制
- 👍👎 能用 / 失效反馈，失效反馈多的码自动置灰
- ✍️ 分享可署名 X 账号，重复码自动判重
- 📡 纯静态 + 公共 MQTT（EMQX → HiveMQ → Mosquitto 容灾），码池状态存 retained topic，无需后端
- 📱 移动端适配，单文件 `index.html`（内联 mqtt.js，双击本地打开也能用）

## 数据机制

码池 JSON 存于公共 MQTT retained topic `xdcodes/v1/pool`：

```json
{ "v": 1, "t": 1700000000000, "codes": [{ "c": "AB12CD", "at": 1700000000000, "rv": 1700000000000, "x": "someone", "ok": 1, "bad": 0 }] }
```

任何人分享/反馈都会读改写并重发 retained 消息；客户端只展示 `now - eff < 1h` 的码（`eff = min(at, rv)`，防本机时钟超前）。加 `?t=1` 走测试 topic `xdcodes-test/v1/pool`。

## 本地运行

直接双击 `index.html`，或：

```
python -m http.server 8418
```

## 免责声明

独立社区项目，与字节无隶属关系。邀请码由社区成员分享，请自行甄别。
