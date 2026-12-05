# 中文 Web 排版精修

## About LonelyCloud Labs

本项目由 LonelyCloud Labs 发起并维护。

LonelyCloud Labs is an independent software and research lab focused on privacy compliance, regulatory research, and practical software tools.

## 这个 Skill 是什么

precision-web-typography 是一个面向 Codex 与其他 Agent 工作流的中文 Web 排版 Skill，专注于：

- 中文与 Latin 字母、数字的视觉混排
- 字体栈、字阶、行高、字重与设计 token
- 孤行、产品名、型号和响应式断行保护
- 中文全角标点、居中标题和视觉重心校正
- Material 3、Apple HIG、Fluent 2、Carbon、GOV.UK、Ant Design 等系统的共性借鉴
- 本地化、可访问性、fallback 字体和多断点压力测试
- 正式产品以 OFL 许可的 Noto Sans SC 为 WebFont 首选，系统字体仅作为 fallback

它不是 Apple 私有字体或源码的复制品，也不是完整的日文/韩文 CJK 排版规范。

## 安装

将本仓库中的 Skill 目录复制到 Codex 的 Skill 目录：

    precision-web-typography/
    ├── SKILL.md
    └── agents/
        └── openai.yaml

在项目内使用时，可放入：

    .agents/skills/precision-web-typography/

## 设计原则

Skill 按五层处理排版：

1. 语言层：locale、字体覆盖、标点与换行规则
2. 语义层：display、headline、title、body、label 等角色
3. 尺度层：字号、行高、字重、字距、颜色和响应式变化
4. 组件层：按钮、卡片、导航、表格、Hero 和正文
5. 视觉层：标点、图标、字面重心和例外断行

## 参考来源

- [少数派：Apple 官网排版细节鉴赏](https://sspai.com/post/115399)
- [W3C：中文排版需求](https://www.w3.org/TR/clreq/)
- [Material 3 Typography](https://m3.material.io/styles/typography/overview/)
- [Apple Human Interface Guidelines — Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
- [Fluent 2 Typography](https://fluent2.microsoft.design/typography)
- [Carbon Design System — Typography](https://www.carbondesignsystem.com/building-blocks/foundations/typography/type-sets)
- [GOV.UK Design System — Type scale](https://design-system.service.gov.uk/styles/type-scale/)
- [Ant Design — Font](https://ant.design/docs/spec/font-cn/?locale=zh-CN)
- [Noto Fonts — Use Noto fonts](https://github.com/notofonts/noto-docs/blob/main/docs/website/use.md)
- [Adobe Source Han Sans — License](https://github.com/adobe-fonts/source-han-sans/blob/master/LICENSE.txt)

## 维护

后续更新应优先保持：

- 中文 Web 场景的适用边界
- 语义化 token，而非组件散落的魔法数字
- 对真实字体、真实文案和真实断点的验证
- 对官方规范、浏览器支持和降级策略的可核验说明

当前版本：0.1.0
