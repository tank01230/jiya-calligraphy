# 第三方授权

本项目内联了以下第三方数据与字体。各自的授权全文如下。

---

## 1. 生僻字子集字体「Jiya Rare Han」

内联在 `index.html` 的 `@font-face` 中（116 个 CJK 扩展 B 字形，WOFF2，约 38KB）。

- **源字体**：花園明朝 HanaMinB.otf（[cjkvi/HanaMinAFDKO](https://github.com/cjkvi/HanaMinAFDKO) release 8.030）
- **版权**：Copyright 2007-2018 GlyphWiki. All Rights Reserved.
- **授权**：Hanazono Font License 与 SIL Open Font License 1.1 **双授权**（任选其一）
- **本项目属于修改版**（子集化）。按 OFL 条件 3，修改版不得使用保留字体名
  （`Hanazono Font` / `HanaMinA` / `HanaMinB` / `花園フォント` / `花園明朝A` / `花園明朝B`），
  因此子集改名为 **Jiya Rare Han**；字体内部 name 表的家族名同样是 `Jiya Rare Han`。
  保留字体名仅在署名说明中出现，不作为字体名使用。

### Hanazono Font License

```
This font is a free software.
Unlimited permission is granted to use, copy, and distribute it, with
or without modification, either commercially and noncommercially.
THIS FONT IS PROVIDED "AS IS" WITHOUT WARRANTY.
License of this document is same as the font.

Copyright 2008, 2009, 2010, 2011, 2012, 2013, 2014, 2016, 2017 GlyphWiki Project.
```

```
このﾌｫﾝﾄはﾌﾘｰ(自由な)ｿﾌﾄｳｴｱです。
あらゆる改変の有無に関わらず､また商業的な利用であっても､自由に利用､
複製､再配布することができますが､全て無保証とさせていただきます。
このﾗｲｾﾝｽ文書についても､ﾌｫﾝﾄと同様の扱いとします。

Copyright 2008, 2009, 2010, 2011, 2012, 2013, 2014, 2016, 2017 GlyphWiki Project.
```

### SIL Open Font License 1.1

```
Copyright (c) 2013, GlyphWiki Project (kamichi@ic.daito.ac.jp),
with Reserved Font Name "Hanazono Font", "HanaMinA", "HanaMinB",
"花園ﾌｫﾝﾄ", "花園明朝A", and "花園明朝B".

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org
```

---

SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE

The goals of the Open Font License (OFL) are to stimulate worldwide development of collaborative font projects, to support the font creation efforts of academic and linguistic communities, and to provide a free and open framework in which fonts may be shared and improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and redistributed freely as long as they are not sold by themselves. The fonts, including any derivative works, can be bundled, embedded, redistributed and/or sold with any software provided that any reserved names are not used by derivative works. The fonts and derivatives, however, cannot be released under any other type of license. The requirement for fonts to remain under this license does not apply to any document created using the fonts or their derivatives.

DEFINITIONS

"Font Software" refers to the set of files released by the Copyright Holder(s) under this license and clearly marked as such. This may include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the copyright statement(s).

"Original Version" refers to the collection of Font Software components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting, or substituting – in part or in whole – any of the components of the Original Version, by changing formats or by porting the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS

Permission is hereby granted, free of charge, to any person obtaining a copy of the Font Software, to use, study, copy, merge, embed, modify, redistribute, and sell modified and unmodified copies of the Font Software, subject to the following conditions:

1. Neither the Font Software nor any of its individual components, in Original or Modified Versions, may be sold by itself.

2. Original or Modified Versions of the Font Software may be bundled, redistributed and/or sold with any software, provided that each copy contains the above copyright notice and this license. These can be included either as stand-alone text files, human-readable headers or in the appropriate machine-readable metadata fields within text or binary files as long as those fields can be easily viewed by the user.

3. No Modified Version of the Font Software may use the Reserved Font Name(s) unless explicit written permission is granted by the corresponding Copyright Holder. This restriction only applies to the primary font name as presented to the users.

4. The name(s) of the Copyright Holder(s) or the Author(s) of the Font Software shall not be used to promote, endorse or advertise any Modified Version, except to acknowledge the contribution(s) of the Copyright Holder(s) and the Author(s) or with their explicit written permission.

5. The Font Software, modified or unmodified, in part or in whole, must be distributed entirely under this license, and must not be distributed under any other license. The requirement for fonts to remain under this license does not apply to any document created using the Font Software.

TERMINATION

This license becomes null and void if any of the above conditions are not met.

DISCLAIMER

THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER DEALINGS IN THE FONT SOFTWARE.

---

## 2. 楷体笔画轮廓与中线

- **来源**：[chanind/hanzi-writer-data](https://github.com/chanind/hanzi-writer-data)
- **授权**：Arphic Public License（文鼎 PL 简中楷，可商用，需保留声明）
- **用法**：82 个常用字的笔画轮廓（`strokes`）与中线（`medians`），内联在 `index.html`

## 3. 笔画名称与笔顺

- **来源**：[theajack/cnchar](https://github.com/theajack/cnchar)（`src/cnchar/plugin/order/dict/`）
- **授权**：MIT
- **用法**：32 种官方笔画名与笔顺字母序列，用于给运笔段标注笔画名

## 4. 《康熙字典》结构化数据

- **来源**：[shunshi-ai/kangxi-mcp](https://github.com/shunshi-ai/kangxi-mcp) 的 `shunshi-kangxi-core`
- **授权**：MIT
- **用法**：康熙原文（**公有领域**，1716 年成书）+ 笔画/部首/结构/拼音
- **未使用**：该库的现代释义 `defs`（来源未说明，有版权不确定性）
