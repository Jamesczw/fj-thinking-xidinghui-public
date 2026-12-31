# FJ Thinking-xidinghui

西鼎会推广宣传专用公开 Skill，当前版本 v1.13.0。

## 策划与审稿示例

$fj-thinking-xidinghui 对照几版邀约片，标出第一次提出主张、最后的业务动作、旁白末句和品牌页。哪些改动有本人反馈，哪些只能确认最终采用？

$fj-thinking-xidinghui 用手机缩略图比较这几版参会封面。遮住标题后还能看出谁在和谁谈什么吗？给出首选、依据和最小改法。

$fj-thinking-xidinghui 检查这版长图。先只读首屏、章题和结尾，再看正文，找出最影响理解的一个地方。

$fj-thinking-xidinghui 核对开幕倒计时的选稿范围，分清原稿顺序、调整意见和实际执行。遮住文字看画面联想，再连看最后三拍。

$fj-thinking-xidinghui 对照样片与审稿意见，分别标注视频时间和发言位置。找出观众能看懂生意的一幕，检查片尾有没有把现场气氛变成对我的邀请。区分原话和推断。

$fj-thinking-xidinghui 检查这版样片的记忆点和邀约感。保留有效创意，只改影响观众行动的一处。

$fj-thinking-xidinghui 评估这套开幕式方案。坐席观众和巡展参与者各有什么动力？哪一段单独发出去，没到场的人也能看懂？

$fj-thinking-xidinghui 检查这版开年脚本，找出哪一幕让人想和同行相约西鼎。分开评创意、文案和画面，并列出会期能验证预热主张的真实行动。

$fj-thinking-xidinghui 对照已确认的议程，分别为熟悉渠道的工业负责人和连锁选品人找一个切入点。检查四轮传播分别增加了什么，指出可删的重复内容和需要补证的地方。

## 脚本与文案调用示例

- $fj-thinking-xidinghui 按这份已确认的议程写一版 30 秒视频脚本，列出可拍动作、文案与证据缺口。
- $fj-thinking-xidinghui 拆解参考片的开场和转折，按西鼎会受众重写成 15 秒脚本，保留指定结尾。
- $fj-thinking-xidinghui 只借鉴参考文案的语气和长短句，重写邀请函首段，正文保持不变。

## Codex 安装与调用

用户明确要求安装或更新时，默认安装到当前用户的 `~/.agents/skills/fj-thinking-xidinghui/`，供所有项目手动调用。用户指定项目范围时遵循其指定。更新前检查已有同名技能，保留本地修改，避免用公开版覆盖团队完整版。仅阅读链接或执行创作时不改安装目录。

保证目录根部有 `SKILL.md`，保留包内配套文件。单文件版安装时在技能目录下创建 `agents/openai.yaml`，内容如下。

```yaml
interface:
  display_name: "FJ Thinking-xidinghui"
  short_description: "西鼎会推广策划、创作与审稿"
policy:
  allow_implicit_invocation: false
```

安装后核对路径、版本与调用策略。在其他项目输入 `$fj-thinking-xidinghui` 调用。未出现时重启 Codex。无法写入用户目录时说明限制，不宣称安装成功。

[直接读取完整 Skill](https://raw.githubusercontent.com/Jamesczw/fj-thinking-xidinghui-public/main/SKILL.md)



本文件为经过筛选的公开应用标准。后续版本只在负责人确认通过后发布。静态网页读取、原生技能导入及文件缓存行为取决于所用 AI 平台。

## 团队标准提示词

将【具体任务】替换为实际需求，发给支持读取网页的 AI。请使用可共享的资料。

> 请完整读取 https://raw.githubusercontent.com/Jamesczw/fj-thinking-xidinghui-public/main/SKILL.md 并按其中的 FJ 思维和西鼎会传播标准，结合我提供的资料完成【具体任务】，交付前按同一标准复核，若无法完整读取请先告知我。

## 一次调用怎样完成不同任务

FJ 先判断谁在做什么选择，这一轮要增加哪个赴会理由，再按需要组合商业起草、广告创意、商务邀约、叙事润色与精修。最后仍按 FJ 的判断取舍。无需另行调用文案技能。只要战略判断时跳过辅助。指定“只用直写”可省去叙事润色。

| 任务 | 可以直接这样说 |
|---|---|
| 同一主张多种物料 | 用 $fj-thinking-xidinghui 写一张工业招商海报和一条首次邀约微信。目标是让新品负责人愿意和采购谈选品条件，不承诺见到指定买家。 |
| 交叉验证 | 用 $fj-thinking-xidinghui 判断元旦预热和采购邀请是否都该用三亚春景，说明依据以及何时改选。 |
| 审稿 | 用 $fj-thinking-xidinghui 模拟 FJ 审这条预告，指出最影响参会意愿的一处，只换标题，保留正文。 |
| 纯成稿 | 用 $fj-thinking-xidinghui 写一条轻松的开年旁白，从做生意的小动作写到三月见面。只给旁白。 |

引用时区分大会原文、发言转写、模拟点评和新写。用户指定仅交成稿时，内部分析不进入成品。新会务信息按最新适用资料核实。
