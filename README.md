# 栞 · Shiori

**简体中文** · [English](./README.en.md)　·　[v1.0.1](https://github.com/sukksa/typora-theme-shiori/releases/tag/v1.0.1)　·　[MIT](./LICENSE)

「栞」（しおり）在日语里是书签的意思。设计灵感来自日本文库本的随笔内页，为中日混排设计的 [Typora](https://typora.io/) 主题，提供亮色和暗色两版。

## 主题预览

### [Shiori · 亮色版](./shiori.css)

![Shiori 亮色版的中日混排、日文注音、列表与表格](./assets/preview-light.png)

[查看亮色版代码预览](./assets/code-light.png)

### [Shiori Dark · 暗色版](./shiori-dark.css)

![Shiori Dark 暗色版的中日混排、日文注音、列表与表格](./assets/preview-dark.png)

[查看暗色版代码预览](./assets/code-dark.png)

## 安装

1. 下载并解压 [shiori-v1.0.1.zip](https://github.com/sukksa/typora-theme-shiori/releases/download/v1.0.1/shiori-v1.0.1.zip)。
2. 在 Typora 中进入 **偏好设置 → 外观 → 打开主题文件夹**，将下载的 CSS 文件直接放进去，保留原文件名。
3. 重启 Typora，在 **主题** 菜单中选择 **Shiori** 或 **Shiori Dark**。

用 Typora 打开[排版示例](./examples/typography.md) 即可查看效果。如果菜单里没有新主题，请检查文件扩展名是否为 `.css`，也可以参阅 [Typora 官方安装指南](https://theme.typora.io/doc/Install-Theme/)。

## 字体

正文和标题主要使用 [思源宋体 Source Han Serif](https://github.com/adobe-fonts/source-han-serif)，代码块使用 [Noto Sans CJK JP](https://github.com/notofonts/noto-cjk)。未安装这些字体时，Typora 会使用系统后备字体。

## 中日混排

正文默认使用日文字形。同一个汉字在不同地区可能有不同写法，只需给想要区分的片段加上语言标记。可以用下面的例子对照「骨」字的写法。

```html
<span lang="ja">骨、直、返</span>
<span lang="zh-CN">骨、直、返</span>
<span lang="zh-TW">骨、直、返</span>
```

## 振り仮名

使用 `<ruby>` 和 `<rt>` 标签标注振り仮名。

<ruby>国境<rt>こっきょう</rt></ruby>の<ruby>長<rt>なが</rt></ruby>いトンネルを<ruby>抜<rt>ぬ</rt></ruby>けると<ruby>雪国<rt>ゆきぐに</rt></ruby>であった。<ruby>夜<rt>よる</rt></ruby>の<ruby>底<rt>そこ</rt></ruby>が<ruby>白<rt>しろ</rt></ruby>くなった。<ruby>信号所<rt>しんごうじょ</rt></ruby>に<ruby>汽車<rt>きしゃ</rt></ruby>が<ruby>止<rt>と</rt></ruby>まった。

## 许可

Shiori 主题采用 [MIT 许可证](./LICENSE)。你可以自由使用、修改和分发主题，包括用于商业用途。分发主题的副本或其主要部分时，请保留原版权声明和许可声明。

主题不附带字体。
