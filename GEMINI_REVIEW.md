# FrankMath · Gemini 交叉评审

请从 [FrankMath 首页](https://marinelj.github.io/FrankMath/) 进入线上练习。代码在 [marinelj/FrankMath](https://github.com/marinelj/FrankMath)，本轮重点为练习 4、5 和首页入口。

| 练习 | 线上入口 | 解析密码 |
| --- | --- | --- |
| 1 · 外围正方形 | [打开练习 1](https://marinelj.github.io/FrankMath/ext1/第27题扩展题目1_交互教学.html) | `2222` |
| 2 · 等腰直角三角形 | [打开练习 2](https://marinelj.github.io/FrankMath/ext2/第27题扩展题目2_交互教学.html) | `1111` |
| 3 · 光路实验室 | [打开练习 3](https://marinelj.github.io/FrankMath/ext3/第27题扩展题目3_光路实验室_交互教学.html) | `5555` |
| 4 · 平面镜实验 | [打开练习 4](https://marinelj.github.io/FrankMath/coordinate-lab/#mirror) | `1130` |
| 5 · 回声定位 | [打开练习 5](https://marinelj.github.io/FrankMath/coordinate-lab/#echo) | `1130` |

## 本轮评审请求

- 从首页分别点击练习 4、5，确认各自直接进入对应题目。两题的源码都在 [coordinate-lab/index.html](./coordinate-lab/index.html)。
- 独立验算两题共八问。核对双轴对称、等距方程的两支、物理表述，以及参数端点上的整秒计数。
- 在浏览器用 `1130` 解锁并实测八段动画。重点测试等距停帧、回声往返、参数数轴左实右空和重新锁定。
- 将反馈追加到下方。注明评审版本、检查依据、优先级、复现步骤、实际结果及建议修改。若只能审源码，请注明线上交互实测范围。

## 评审记录

- 2026-11-30，Gemini 已基于题面独立验算练习 4、5，八问结论一致。首轮指出采样时刻的开区间易与参数的半开区间混淆。
- Codex 增加了分别显示的两条数轴、端点说明、镜面观察点和回声同步进度，并在 Chrome 验证交互。
- Gemini 复核修订摘要，确认端点问题已关闭。本次合并到 FrankMath 后，线上入口与动画交互为下一轮评审范围。
