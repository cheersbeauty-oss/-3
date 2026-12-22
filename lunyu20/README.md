# 孔子杏坛问道 · 论语牌卡二十问

手机端仪式版 H5：静心呼吸 → 立正向意图 → 洗牌交出掌控 → 凭直觉从 3 张背面牌里选一张 → 3D 翻牌 → 读 · 感 · 联 · 行 → 收进卡册。

- 20 张论语牌，每张包含：原文、出处 / 说话者、哲思解读、信念赋能、行动提示。
- 每天 00:00（北京时间）重置，一天只能抽一张；每天先洗出 3 张候选，由用户凭直觉选择 1 张。
- 卡册记录日期、问题、抽到的牌、四步笔记。
- 当前是 H5，每日状态和卡册保存在浏览器 `localStorage`；清理浏览器数据会重置。
- Q版 52 张人物牌是另一套牌，入口在页面顶部品牌和「方法」里。

## 在线地址

https://cheersbeauty-oss.github.io/-3/lunyu20/

## 文件

- `index.html`：单文件 H5（无外部图片/脚本）。
- `data/cards.json`：20 张牌的原文、出处、哲思、信念赋能、行动提示。
- `template.html`：页面、样式与交互。
- `build.py`：把 `cards.json` 嵌入模板，生成 `index.html` 和 `论语牌卡-二十问.html`。
- `preview/`：流程截图。

## 引文说明

- 引文采用通行简体；《论语·子罕》“岁寒，然后知松柏之后凋也”古本多作“彫”，此处按常见引法作“凋”。
- “吾日三省吾身”“士不可以不弘毅”为曾子语，其余 18 张为孔子语。

## 截图

- [01-breath.png](preview/01-breath.png)
- [02-intention.png](preview/02-intention.png)
- [03-choose.png](preview/03-choose.png)
- [04-reveal.png](preview/04-reveal.png)
- [05-reading.png](preview/05-reading.png)
- [06-saved.png](preview/06-saved.png)
- [流程图](preview/flow.jpg)
- [二维码](preview/lunyu20-qr.png)
