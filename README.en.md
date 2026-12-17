# Shiori · 栞

[简体中文](./README.md) · **English**　·　[v1.0.1](https://github.com/sukksa/typora-theme-shiori/releases/tag/v1.0.1)　·　[MIT](./LICENSE)

栞 (*shiori*) means “bookmark” in Japanese. Inspired by the page layouts of Japanese paperback essay collections, Shiori is a [Typora](https://typora.io/) theme for writing in Chinese and Japanese side by side. It comes in light and dark versions.

## Theme previews

### [Shiori · Light](./shiori.css)

![Chinese and Japanese text, furigana, lists and a table in Shiori](./assets/preview-light.png)

[View the light theme’s code sample](./assets/code-light.png)

### [Shiori Dark](./shiori-dark.css)

![Chinese and Japanese text, furigana, lists and a table in Shiori Dark](./assets/preview-dark.png)

[View the dark theme’s code sample](./assets/code-dark.png)

## Installation

1. Download and extract [shiori-v1.0.1.zip](https://github.com/sukksa/typora-theme-shiori/releases/download/v1.0.1/shiori-v1.0.1.zip).
2. In Typora, go to **Preferences → Appearance → Open Theme Folder**. Copy the CSS files directly into that folder, keeping their original names.
3. Restart Typora and choose **Shiori** or **Shiori Dark** from the **Themes** menu.

Open the [typography sample](./examples/typography.md) in Typora to preview the theme. If the theme doesn’t appear in the menu, check that the filename ends in `.css`. For more help, see [Typora’s installation guide](https://theme.typora.io/doc/Install-Theme/).

## Fonts

Shiori uses [Source Han Serif](https://github.com/adobe-fonts/source-han-serif) for body text and headings and [Noto Sans CJK JP](https://github.com/notofonts/noto-cjk) for Chinese and Japanese characters in code blocks. If these fonts are unavailable, Typora falls back to system fonts.

## Mixing Chinese and Japanese

Shiori uses Japanese glyphs by default. Some characters have different forms across regions. Add a `lang` attribute to any passage that needs a particular regional form. Compare the shape of 骨 in the examples below.

```html
<span lang="ja">骨、直、返</span>
<span lang="zh-CN">骨、直、返</span>
<span lang="zh-TW">骨、直、返</span>
```

## Furigana

Use `<ruby>` to mark the text you want to annotate and `<rt>` to place the reading above it.

<ruby>国境<rt>こっきょう</rt></ruby>の<ruby>長<rt>なが</rt></ruby>いトンネルを<ruby>抜<rt>ぬ</rt></ruby>けると<ruby>雪国<rt>ゆきぐに</rt></ruby>であった。<ruby>夜<rt>よる</rt></ruby>の<ruby>底<rt>そこ</rt></ruby>が<ruby>白<rt>しろ</rt></ruby>くなった。<ruby>信号所<rt>しんごうじょ</rt></ruby>に<ruby>汽車<rt>きしゃ</rt></ruby>が<ruby>止<rt>と</rt></ruby>まった。

## License

Shiori is available under the [MIT License](./LICENSE). You may use, modify and distribute the theme, including for commercial purposes. Include the original copyright and permission notices in all copies or substantial portions of the theme.

Fonts are not bundled.
