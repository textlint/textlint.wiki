<!-- Please do not edit page title. It will change the url and break inbound link -->

A collection of textlint rules, plugins, and libraries.

Feel free to fix the content or to add new rules.

If you have a question, please create a [new discussion](https://github.com/textlint/textlint/discussions/new) with Q&A category.

## How to add rule?

You can fill the format and Edit this page!

```
#### [<rule-package-name>](<URL>)

Short description.
```

Note: ✔ is fixable mark. Some rules are fixable using the `--fix` command line flag.

## Contents

- [Rule List](#rule-list)
    - [Global](#rules-global)
    - [English](#rules-english)
    - [Japanese](#rules-japanese)
    - [Chinese](#rules-chinese)
    - [Arabic](#rules-arabic)
- [Rule Preset List](#rule-preset-list)
    - [English](#rule-presets-english)
    - [Japanese](#rule-presets-japanese)
- [Filter Rule List](#filter-rule-list)
- [Plugin List](#plugin-list)
- [Rule Libraries](#rule-libraries)
    - [Enviroments](#rule-libraries-enviroments)
    - [Global](#rule-libraries-global)
    - [Japanese](#rule-libraries-japanese)

## Rule List

A list of textlint rules.

### Rules: Global

#### [textlint-rule-no-todo](https://github.com/azu/textlint-rule-no-todo)

Check `- [ ]` TODO text.

#### [textlint-rule-no-start-duplicated-conjunction](https://github.com/azu/textlint-rule-no-start-duplicated-conjunction "textlint-rule-no-start-duplicated-conjunction")

This rule checks for sentences that start with a duplicated conjunction.

#### ✔[textlint-rule-prh](https://github.com/azu/textlint-rule-prh "textlint-rule-prh")

This rule is for [vvakame/prh](https://github.com/prh/prh "vvakame/prh") check the spell with `prh.yml`.

#### [textlint-rule-max-number-of-lines](https://github.com/azu/textlint-rule-max-number-of-lines "azu/textlint-rule-max-number-of-lines")

This rule checks for number of lines > `max`.

#### [textlint-rule-max-comma](https://github.com/azu/textlint-rule-max-comma "textlint-rule-max-comma")

Limit maximum comma(,) count in a sentence.

#### [textlint-rule-no-exclamation-question-mark](https://github.com/azu/textlint-rule-no-exclamation-question-mark "textlint-rule-no-exclamation-question-mark")

Disallow exclamation and question marks.

#### [textlint-rule-allowed-uris](https://github.com/lumirlumir/npm-textlint-rule-allowed-uris)

Check allowed or disallowed URI(URL)s in links and images of Markdown(`.md`, `.mdx`).

#### [textlint-rule-ng-word](https://www.npmjs.com/package/textlint-rule-ng-word "textlint-rule-ng-word")

Check NG words. Set NG words to options.

#### [textlint-rule-sjsj](https://github.com/azu/textlint-rule-sjsj "azu/textlint-rule-sjsj")

Check spelling using [SJSJ(Simplified JavaScript Jargon)](https://github.com/HugoGiraudel/SJSJ "HugoGiraudel/SJSJ"). It is joke rule :)

#### [textlint-rule-no-dead-link](https://github.com/nodaguti/textlint-rule-no-dead-link "nodaguti/textlint-rule-no-dead-link: textlint rule to check if all links are alive.")

Check if all links are available or not.

#### [textlint-rule-alive-link](https://github.com/fengma1992/textlint-rule-alive-link "fengma1992/textlint-rule-alive-link: textlint rule to check if all links are alive.")

Check if all links are available or not. Much more faster than `textlint-rule-no-dead-link` and more options provided.

#### ✔[textlint-rule-editorconfig](https://github.com/arrowrowe/textlint-rule-editorconfig "arrowrowe/textlint-rule-editorconfig")

Check if all files follow [EditorConfig](http://editorconfig.org/)'s configurations.

#### [textlint-rule-report-node-types](https://github.com/textlint/textlint-rule-report-node-types "textlint-rule-report-node-types")

Report error by node's type for debugging.

#### [textlint-rule-no-empty-section](https://github.com/azu/textlint-rule-no-empty-section "textlint-rule-no-empty-section")

Check for empty sections.

#### [textlint-rule-no-empty-element](https://github.com/AhmedElwerdany/textlint-rule-no-empty-element "textlint-rule-no-empty-element")

Check for empty elements.

#### ✔[textlint-rule-date-weekday-mismatch](https://github.com/azu/textlint-rule-date-weekday-mismatch "textlint-rule-date-weekday-mismatch")

textlint rule to find mismatches between date and weekday.

#### ✔[textlint-rule-terminology](https://github.com/sapegin/textlint-rule-terminology)

Check and fix correct terms spelling.

#### ✔[textlint-rule-period-in-list-item](https://github.com/azu/textlint-rule-period-in-list-item "textlint-rule-period-in-list-item")

Check with or without period in list item.

#### ✔[textlint-rule-period-in-header](https://github.com/ohakutsu/textlint-rule-period-in-header)

Check with or without period in header.

#### ✔[textlint-rule-no-nfd](https://github.com/azu/textlint-rule-no-nfd "textlint-rule-no-nfd")
> Disallow to use NFD well-known as UTF8-MAC

UTF8-MAC 濁点として知られるPDFからコピペなどで起きる濁点を見つけて修正するルール

#### ✔[@textlint-rule/textlint-rule-no-invalid-control-character](https://github.com/textlint-rule/textlint-rule-no-invalid-control-character "@textlint-rule/textlint-rule-no-invalid-control-character")

Check invalid control character in the document.

#### ✔[textlint-rule-no-surrogate-pair](https://github.com/lostandfound/textlint-rule-no-surrogate-pair)

Detects surrogate pairs in sentences.

#### [textlint-rule-languagetool](https://github.com/UFOMelkor/textlint-rule-languagetool "textlint-rule-languagetool")

Languagetool support for textlint

#### [@textlint-rule/textlint-rule-require-header-id](https://github.com/textlint-rule/textlint-rule-require-header-id "@textlint-rule/textlint-rule-require-header-id")

Check `{#id}` for each headers.

#### [@textlint-rule/textlint-rule-no-unmatched-pair](https://github.com/textlint-rule/textlint-rule-no-unmatched-pair)

Check unmatched pairs like "（" and ")".

#### ✔[textlint-rule-footnote-order](https://github.com/textlint-rule/textlint-rule-footnote-order)

Sort footnote identifier([^1]) order in Markdown.

#### [textlint-rule-max-doc-width](https://github.com/0Delta/textlint-rule-max-doc-width)

Check long line. Prevent writing on the desk.
長過ぎる行をチェックするルール

#### [textlint-rule-no-zero-width-spaces](https://github.com/hata6502/textlint-rule-no-zero-width-spaces)

textlint rule that disallow zero width spaces.

#### [textlint-rule-doubled-spaces](https://github.com/iwamatsu0430/textlint-rule-doubled-spaces)

Check doubled spaces.

#### [@textlint-rule/textlint-rule-no-duplicate-abbr](https://github.com/textlint-rule/textlint-rule-no-duplicate-abbr)

Avoid adding duplicated suffix word for Acronyms and Abbreviations.

#### [textlint-rule-aws-service-name](https://github.com/bun913/textlint-rule-aws-service-name)

This rule checks AWS product names.

#### [textlint-rule-gc-product-name](https://github.com/danishi/textlint-rule-gc-product-name)

This rule checks Google Cloud product names.

#### [@kmuto/textlint-rule-kmu-termcheck](https://github.com/kmuto/textlint-rule-kmu-termcheck)

The rule for checking for service and product name notation errors using `didyoumean`.

#### [textlint-rule-azure-product-name](https://github.com/dora56/textlint-rule-azure-product-name)

This rule checks the Azure product name.

#### [textlint-rule-header-levels](https://github.com/aborazmeh/textlint-rule-header-levels)

Specify the least and most allowed header levels.

#### [textlint-rule-no-bold-paragraph](https://github.com/aborazmeh/textlint-rule-no-bold-paragraph)

Sometimes fully-bolded paragraphs used as headers, this rule finds these paragraphs.

#### ✔[textlint-rule-numeral-systems](https://github.com/aborazmeh/textlint-rule-numeral-systems)

Unify the usage of Arabic, Arabic-Indic and Farsi numbers in a single text.

#### ✔[textlint-rule-no-curly-quotes](https://github.com/aborazmeh/textlint-rule-no-curly-quotes)

Prevents the usage of curly quotation marks (`“` or `‘`), and replace them to normal ascii ones (`"` and `'`).

----

<sub>[⇧ back to top](#contents)</sub>

---

### Rules: English

#### [@a11yfred/textlint-rule-neighbor](<https://github.com/a11yfred/neighbor/tree/main/packages/textlint "a11yfred/neighbor: textlint rules for accessibility and inclusive language">)

[A11yFred neighbor](https://github.com/a11yfred/neighbor/) helps you find exclusionary language, ableist terms, metaphors, complex idioms, and ensures your copy meets WCAG accessibility guidelines.

#### [textlint-rule-unexpanded-acronym](https://github.com/azu/textlint-rule-unexpanded-acronym "textlint-rule-unexpanded-acronym")

Check use of unexpanded acronym.

#### ✔[textlint-rule-spelling](https://github.com/ta2gch/textlint-rule-spelling "textlint-rule-spelling")

Check spellings with much more language dictionaries.

#### ✔[textlint-rule-abbr-within-parentheses](https://github.com/azu/textlint-rule-abbr-within-parentheses "textlint-rule-abbr-within-parentheses")

Check if abbreviations are written within parentheses.

#### [textlint-rule-rousseau](https://github.com/azu/textlint-rule-rousseau "azu/textlint-rule-rousseau: textlint rule check english sentence using rousseau")

Check English sentence using [rousseau](https://github.com/GitbookIO/rousseau).

#### [textlint-rule-alex](https://github.com/azu/textlint-rule-alex "azu/textlint-rule-alex: textlint rule for alex")

[Alex](http://alexjs.com/) helps you find gender favouring, polarising, race related, religion inconsiderate, or other unequal phrasing.

#### ✔[textlint-rule-common-misspellings](https://github.com/io-monad/textlint-rule-common-misspellings "io-monad/textlint-rule-common-misspellings: textlint rule to check common misspellings")

Check common misspellings from [Wikipedia: Lists of common misspellings](https://en.wikipedia.org/wiki/Wikipedia:Lists_of_common_misspellings).

#### ✔[textlint-rule-ginger](https://github.com/nodaguti/textlint-rule-ginger "nodaguti/textlint-rule-ginger: textlint rule to check your English grammar with Ginger Proofreading")

Proofreading with [Ginger Proof Reader](http://www.gingersoftware.com/proofreading). It checks misspellings and grammatical errors.

#### ✔[textlint-rule-spellchecker](https://github.com/nodaguti/textlint-rule-spellchecker "nodaguti/textlint-rule-spellchecker: textlint rule to check spellings with native spellchecker")

Check spellings with native spellchecker, i.e. [NSSpellChecker](https://developer.apple.com/library/mac/#documentation/cocoa/reference/ApplicationKit/Classes/NSSpellChecker_Class/Reference/Reference.html), [Hunspell](http://hunspell.github.io/), or the [Windows 8 Spell Check API](https://msdn.microsoft.com/en-us/library/windows/desktop/hh869853(v=vs.85).aspx), depending on your platform.

#### [textlint-rule-write-good](https://github.com/nodaguti/textlint-rule-write-good "nodaguti/textlint-rule-write-good: textlint rule to check your English styles with write-good")

Proofreading with [btford/write-good](https://github.com/btford/write-good "btford/write-good: Naive linter for English prose"). "write good" is a "naive linter for English prose for developers who can't write good and wanna learn to do other stuff good too."

#### [textlint-rule-en-max-word-count](https://github.com/azu/textlint-rule-en-max-word-count "textlint-rule-en-max-word-count")

> textlint rule to specify the maximum word count of a sentence.

It is an example of [Advanced: Paragraph rule](https://github.com/textlint/textlint/blob/master/docs/rule-advanced.md "Advanced: Paragraph rule") in textlint's documents.

#### ✔[textlint-rule-apostrophe](https://github.com/sapegin/textlint-rule-apostrophe)

Check and fix correct apostrophe usage (replace ' and ‘ with ’).

#### ✔[textlint-rule-diacritics](https://github.com/sapegin/textlint-rule-diacritics)

Check and fix the usage of diacritics (deja vu → déjà vu, doppelganger → doppelgänger).

#### ✔[textlint-rule-stop-words](https://github.com/sapegin/textlint-rule-stop-words)

Find filler words, buzzwords and clichés (like the month of, thick as a brick, utilize).

#### ✔[textlint-rule-en-capitalization](https://github.com/textlint-rule/textlint-rule-en-capitalization)

Check and fix capitalization.

#### ✔[textlint-rule-en-spell](https://github.com/blue-hood/textlint-rule-en-spell)

A textlint rule to check English spelling. The dictionary is included.

#### [textlint-rule-chunk-size](https://github.com/hoffination/textlint-rule-chunk-size)

Check if the text between two delimiters exceeds a desired length.

#### ✔[textlint-rule-ukraine](https://github.com/damian-buho/textlint-rule-ukraine)

A textlint rule that detects russified spellings of Ukrainian geographical and personal names.

----

<sub>[⇧ back to top](#contents)</sub>

---


### Rules: Japanese

#### [textlint-rule-ja-simple-user-dictionary](https://github.com/hata6502/textlint-rule-ja-simple-user-dictionary "textlint-rule-ja-simple-user-dictionary")

シンプルなユーザー辞書をもとに校正するtextlintルール。

#### [textlint-rule-max-ten](https://github.com/textlint-ja/textlint-rule-max-ten)

Specify the maximum `、`(ten) can be used in a sentence.
(一文に利用できる`、`の数をチェックするルール)

#### [textlint-rule-max-kanji-continuous-len](https://github.com/textlint-ja/textlint-rule-max-kanji-continuous-len "textlint-rule-max-kanji-continuous-len")

漢字が連続できる最大文字数を制限するルール

#### [textlint-rule-no-mix-dearu-desumasu](https://github.com/textlint-ja/textlint-rule-no-mix-dearu-desumasu)

JapaneseStyle rule that reports errors if the input file contains both “dearu” and “desu-masu” style.
(「ですます」調と「である」調の混在をチェックするルール)

#### [textlint-rule-no-doubled-joshi](https://github.com/textlint-ja/textlint-rule-no-doubled-joshi "textlint-rule-no-doubled-joshi")

文中に同じ助詞が複数出てくるのをチェックするtextlintルール

#### [textlint-rule-no-double-negative-ja](https://github.com/textlint-ja/textlint-rule-no-double-negative-ja "textlint-rule-no-double-negative-ja")

二重否定をチェックするルール

#### [textlint-rule-no-hankaku-kana](https://github.com/azu/textlint-rule-no-hankaku-kana "textlint-rule-no-hankaku-kana")

半角カタカナの使用を禁止するルール

#### [textlint-rule-ja-no-weak-phrase](https://github.com/textlint-ja/textlint-rule-ja-no-weak-phrase "textlint-rule-ja-no-weak-phrase")

"〜かもしれない" のような弱い表現の利用を禁止するルール

#### [textlint-rule-ja-no-redundant-expression](https://github.com/textlint-ja/textlint-rule-ja-no-redundant-expression "textlint-rule-ja-no-redundant-expression")

冗長な表現を禁止するルール

#### [textlint-rule-ja-no-abusage](https://github.com/textlint-ja/textlint-rule-ja-no-abusage "textlint-rule-ja-no-abusage")

よくある日本語の誤用をチェックするルール

#### [textlint-rule-no-mixed-zenkaku-and-hankaku-alphabet](https://github.com/textlint-ja/textlint-rule-no-mixed-zenkaku-and-hankaku-alphabet "textlint-rule-no-mixed-zenkaku-and-hankaku-alphabet")

全角と半角アルファベットの混在をチェックするtextlintルール

#### [textlint-rule-sentence-length](https://github.com/azu/textlint-rule-sentence-length "azu/textlint-rule-sentence-length")

センテンスの文字数をチェックするルール

#### [textlint-rule-first-sentence-length](https://github.com/azu/textlint-rule-first-sentence-length "textlint-rule-first-sentence-length")

セクションの**最初**のセンテンスの文字数をチェックするルール

#### [textlint-rule-no-dropping-the-ra](https://github.com/textlint-ja/textlint-rule-no-dropping-the-ra "azu/textlint-rule-no-dropping-the-ra")

ら抜き言葉か使われてないかをチェックするルール

#### [textlint-rule-no-doubled-conjunctive-particle-ga](https://github.com/takahashim/textlint-rule-no-doubled-conjunctive-particle-ga "textlint-rule-no-doubled-conjunctive-particle-ga")

逆接の接続助詞「が」は、特に否定の意味ではなくても安易に使われてしまいがちです。これが同一文中に複数回出現していないかどうかをチェックするためのtextlintルールです。

#### [textlint-rule-no-doubled-conjunction](https://github.com/takahashim/textlint-rule-no-doubled-conjunction "textlint-rule-no-doubled-conjunction")

同じ接続詞が連続して出現していないかどうかをチェックするためのtextlintルールです。

#### [textlint-rule-ja-no-mixed-period](https://github.com/textlint-ja/textlint-rule-ja-no-mixed-period "textlint-rule-ja-no-mixed-period")

文末の句点記号(。)の統一 と 抜けをチェックするtextlintルールです。

- 関連: [textlint-rule-period-in-list-item](https://github.com/azu/textlint-rule-period-in-list-item "textlint-rule-period-in-list-item")

#### [textlint-rule-ja-yahoo-kousei](https://www.npmjs.com/package/textlint-rule-ja-yahoo-kousei "textlint-rule-ja-yahoo-kousei")

Yahooの校正APIを叩くtextlintのルール

#### [textlint-rule-max-appearence-count-of-words](https://www.npmjs.com/package/textlint-rule-max-appearence-count-of-words "textlint-rule-max-appearence-count-of-words")

段落内の単語の出現回数をチェックします。内部的にはkuromoji.jsを使用しています。

#### [textlint-rule-max-length-of-title](https://www.npmjs.com/package/textlint-rule-max-length-of-title "textlint-rule-max-length-of-title")

タイトルの文字数をチェック

#### [textlint-rule-incremental-headers](https://github.com/matsu-chara/textlint-rule-incremental-headers "matsu-chara/textlint-rule-incremental-headers")

次の3つの規則を検査します。

- ページの始まりの見出しは#(h1)から始まる。
- ページの始まり以外の見出しで#(h1)が使われていない。(##, ###,...を利用する。)
- 見出しの深さ(h1, h2, h3など)は必ず１つずつ増加する。(h1, h3のように急に深くならない)


#### ✔[textlint-rule-ja-hiragana-keishikimeishi](https://github.com/lostandfound/textlint-rule-ja-hiragana-keishikimeishi)
>  Check easy-to-read Keishikimeishi(pronouns) written in Hiragana than Kanji.

漢字よりもひらがなで表記したほうが読みやすい形式名詞を指摘します

#### ✔[textlint-rule-ja-hiragana-fukushi](https://github.com/lostandfound/textlint-rule-ja-hiragana-fukushi)
>  Check easy-to-read Fukushi(adverbs) written in Hiragana than Kanji.

漢字よりもひらがなで表記したほうが読みやすい副詞を指摘します

#### ✔[textlint-rule-ja-hiragana-hojodoushi](https://github.com/lostandfound/textlint-rule-ja-hiragana-hojodoushi)
>  Check easy-to-read Hojodoushi(auxiliary verbs) written in Hiragana than Kanji.

漢字よりもひらがなで表記したほうが読みやすい補助動詞を指摘します

#### [textlint-rule-ja-unnatural-alphabet](https://github.com/textlint-ja/textlint-rule-ja-unnatural-alphabet "textlint-rule-ja-unnatural-alphabet")

IMEの入力ミスによるtypoなど不自然なアルファベットを指摘します。

#### ✔[@textlint-ja/textlint-rule-no-insert-dropping-sa](https://github.com/textlint-ja/textlint-rule-no-insert-dropping-sa "@textlint-ja/textlint-rule-no-insert-dropping-sa")

サ抜き、サ入れ表現の誤用を指摘します。

#### [textlint-rule-prefer-tari-tari](https://github.com/textlint-ja/textlint-rule-prefer-tari-tari "textlint-rule-prefer-tari-tari")

例示・並列・対表現の「〜たり〜たりする」をチェックするtextlintルール

#### [@textlint-ja/textlint-rule-no-synonyms](https://github.com/textlint-ja/textlint-rule-no-synonyms)

`リポジトリ`と`レポジトリ`といった同義語の表記ゆれをチェックするtextlintルール

#### [textlint-rule-ja-no-orthographic-variants](https://github.com/hata6502/textlint-rule-ja-no-orthographic-variants)

表記ゆれをチェックするtextlintルール

#### ✔[textlint-rule-general-novel-style-ja](https://github.com/io-monad/textlint-rule-general-novel-style-ja "textlint-rule-general-novel-style-ja")

日本の小説における一般的な作法に従うための textlint ルールです。以下のような作法をサポートしています。

- 各段落の先頭に全角スペースまたは開き括弧のみを許可
- 閉じ括弧の手前に句読点(。、)を置かない
- 疑問符(？)と感嘆符(！)の直後にスペースを置く
- 連続した三点リーダー(…)の数は偶数にする
- 連続したダッシュ(―)の数は偶数にする
- 連続した句読点(。、)を許可しない
- 連続した中黒(・)を許可しない
- 連続した長音符(ー)を許可しない
- マイナス記号(−)は数字の前にしか許可しない
- アラビア数字は最大桁数までしか許可しない

#### [textlint-rule-a3rt-proofreading](https://github.com/sters/textlint-rule-a3rt-proofreading)

[A3RT Proofreading API](https://a3rt.recruit-tech.co.jp/product/proofreadingAPI/) を実行した結果を指摘します。

#### [textlint-rule-use-si-units](https://github.com/kn1cht/textlint-rule-use-si-units)

- 国際単位系（SI）の単位以外の使用を禁止します。
- JTF日本語標準スタイルガイドにも単位についての規定がありますが、[textlint-rule-preset-jtf-style](https://github.com/textlint-ja/textlint-rule-preset-JTF-style)では「不可」となっていて実装がなかったため作成しました。

#### [textlint-rule-joyo-kanji](https://github.com/kongou-ae/textlint-rule-joyo-kanji)

常用漢字を使っているかチェックするtextlintルール

#### [textlint-rule-ja-joyo-or-jinmeiyo-kanji](https://github.com/hata6502/textlint-rule-ja-joyo-or-jinmeiyo-kanji)

常用漢字または人名用漢字であることをチェックするtextlintルール

#### [textlint-rule-ja-kyoiku-kanji](https://github.com/hata6502/textlint-rule-ja-kyoiku-kanji)

教育漢字であることをチェックするtextlintルール

#### [textlint-rule-ja-allowed-kanji](https://github.com/matori/textlint-rule-ja-allowed-kanji)

許可した漢字を使っているかチェックするtextlintルール

#### [textlint-rule-jis-charset](https://github.com/lostandfound/textlint-rule-jis-charset)

文章の中でJIS X 0213:2004（JIS2004）範囲外の文字が使われていると検出します。検出された文字は一部の電子書籍のリーディングシステムで表示ができないため注意が必要です。

#### ✔[textlint-rule-no-hoso-kinshi-yogo](https://github.com/blue-hood/textlint-rule-no-hoso-kinshi-yogo)

放送禁止用語をチェックするtextlintルール

#### [textlint-rule-ja-no-inappropriate-words](https://github.com/hata6502/textlint-rule-ja-no-inappropriate-words)

不適切表現をチェックするtextlintルール

#### [@textlint-ja/textlint-rule-no-filler](https://github.com/textlint-ja/textlint-rule-no-filler)

「ええと」「あの」「まあ」などのフィラー（つなぎ表現）を禁止するtextlintルール

#### ✔[textlint-rule-ja-overlooked-typo](https://github.com/GunseiKPaseri/textlint-rule-ja-overlooked-typo)

「ス二ーカー」等の形が同じで見逃しそうなタイプミスを検出します。

#### ✔[textlint-rule-ja-hiraku](https://github.com/akiomik/textlint-rule-ja-hiraku)

漢字を「ひらく」ためのtextlintルール

----

<sub>[⇧ back to top](#contents)</sub>

---

### Rules: Chinese

#### ✔[textlint-rule-zh-half-and-full-width-bracket](https://github.com/ylc395/textlint-rule-zh-half-and-full-width-bracket)

检测是否使用了指定的全角或半角括号。可配置三种规则：一律使用全角、一律使用半角、括号内有中文时全角否则半角。

#### ✔[textlint-rule-terminology-zh](https://github.com/fengma1992/textlint-rule-terminology-zh)

Check and fix terms, brands and technologies spelling in your tech writing in Chinese and English.
检测并修复中英文混写技术文档中的术语、品牌、技术名词的拼写。

----

<sub>[⇧ back to top](#contents)</sub>

---

### Rules: Arabic

#### ✔[textlint-rule-no-mixed-punctuations](https://github.com/aborazmeh/textlint-rule-no-mixed-punctuations)

Prevents the mixing of LTR and RTL punctuations.

#### ✔[textlint-rule-arabic-diacritics](https://github.com/aborazmeh/textlint-rule-arabic-diacritics)

Check for Arabic diacritics (Tashkeel) issues.

#### ✔[textlint-rule-no-kasheeda](https://github.com/aborazmeh/textlint-rule-no-kasheeda)

Prevents the usage of kasheeda (or Tatweel in Arabic) `ـ` `U+0640` symbol in languages like Arabic and Farsi.

#### ✔[textlint-rule-arabic-letter-forms](https://github.com/aborazmeh/textlint-rule-arabic-letter-forms)

Finds strict forms of letters (isolated, initial, medial, final) and normalizes them.

#### ✔[textlint-rule-no-isolated-waw](https://github.com/aborazmeh/textlint-rule-no-isolated-waw)

Ensures that the Arabic conjunction waw is properly connected to the following word and not written in isolation.

----

<sub>[⇧ back to top](#contents)</sub>

---

## Rule Preset List

### Rule Presets: English

#### [slopless](https://github.com/seochecks-ai/slopless)

Give it to your writing agent and it stops handing you AI-slop prose. Slopless is a deterministic linter - a textlint preset and a zero-config CLI - that flags the LLM tells (hollow framing, fake contrasts, hedging, em-dash tics, vacuous closers, and many more) so the agent rewrites until the text reads human. No model calls, no API key. Enable with `"preset-slopless": true`, or run `npx slopless`.

----

<sub>[⇧ back to top](#contents)</sub>

---

### Rule Presets: Japanese

#### ✔[textlint-rule-preset-ja-technical-writing](https://github.com/textlint-ja/textlint-rule-preset-ja-technical-writing "textlint-rule-preset-ja-technical-writing")

技術文書向けのtextlintルールプリセット

#### ✔[textlint-rule-preset-jtf-style](https://github.com/azu/textlint-rule-preset-JTF-style)

[JTF日本語標準スタイルガイド（翻訳用）](https://www.jtf.jp/tips/styleguide "JTF日本語標準スタイルガイド（翻訳用）")に従ったルールでチェックできるプリセット。

#### ✔[textlint-rule-preset-ja-spacing](https://github.com/textlint-ja/textlint-rule-preset-ja-spacing)

半角/全角スペースについてのルールプリセット。
次のようなルールがまとめられたもので、それぞれのルールを個別にインストールすることもできます。

- 半角文字と全角文字の間のスペースの有無
- インラインコードの周りにスペースの有無
- 全角文字同士の間のスペースの有無
- カタカナ語間の区切り文字
- かっこの外側、内側のスペースの有無
- 感嘆符後のスペースの有無
- 疑問符後のスペースの有無

#### [textlint-rule-preset-japanese](https://github.com/textlint-ja/textlint-rule-preset-japanese "textlint-rule-preset-japanese")

入門向け日本語のプリセット

- [ルールプリセットを使ってお手軽にtextlint入門 | Web Scratch](http://efcl.info/2015/12/30/textlint-preset/ "ルールプリセットを使ってお手軽にtextlint入門 | Web Scratch")

#### [textlint-rule-preset-ja-engineering-paper](https://github.com/kn1cht/textlint-rule-preset-ja-engineering-paper)

- 日本語の工学系論文のためのプリセット
- 句読点など、通常の日本語執筆ルールとは異なる慣習もありますので、他のルールとの競合にご注意ください

----

<sub>[⇧ back to top](#contents)</sub>

---

## Filter Rule List

### [textlint-filter-rule-allowlist](https://github.com/textlint/textlint-filter-rule-allowlist)

filters any word by allowing lists.

### [textlint-filter-rule-comments](https://github.com/textlint/textlint-filter-rule-comments "textlint-filter-rule-comments")

Filter error using comments directive.

```
<!-- textlint-disable -->

This is ignored text by rule.
Disables all rules between comments

<!-- textlint-enable -->
```

### [textlint-filter-rule-node-types](https://github.com/textlint/textlint-filter-rule-node-types "textlint-filter-rule-node-types")

Filter error by node type.

### [textlint-filter-rule-urls](https://github.com/hata6502/textlint-filter-rule-urls "textlint-filter-rule-urls")

textlint filter rule that ignore reported errors at URLs.

### [textlint-filter-rule-ja-named-entities](https://github.com/hata6502/textlint-filter-rule-ja-named-entities "textlint-filter-rule-ja-named-entities")

日本語の固有表現を取り除くtextlintフィルタールール

----

<sub>[⇧ back to top](#contents)</sub>

---

## Plugin List

### [textlint-plugin-html](https://github.com/textlint/textlint-plugin-html "textlint-plugin-html")

Add HTML support

### [textlint-plugin-review](https://github.com/orangain/textlint-plugin-review "textlint-plugin-review")

Add Re:VIEW support

### [textlint-plugin-rst](https://github.com/jimo1001/textlint-plugin-rst "textlint-plugin-rst")

Add reStructuredText(`*.rst`) support

### [textlint-plugin-satsuki](https://github.com/7pairs/textlint-plugin-satsuki "textlint-plugin-satsuki")

Add [Satsuki notation](http://adiary.org/v3man/Satsuki/) support

### [textlint-plugin-latex2e](https://github.com/ta2gch/textlint-plugin-latex2e)

Add LaTeX support

### [textlint-plugin-asciidoc-loose](https://github.com/azu/textlint-plugin-asciidoc-loose)

<del>Add [AsciiDoc](http://www.methods.co.nz/asciidoc/ "AsciiDoc")/[Asciidoctor](http://asciidoctor.org/ "Asciidoctor") **loose** support.</del> Deprecated.

### [textlint-plugin-asciidoctor](https://github.com/seikichi/textlint-plugin-asciidoctor)

Asciidoctor support for textlint using asciidoctor.js.

### [textlint-plugin-jsx](https://github.com/blue-hood/textlint-plugin-jsx)

JSX and TSX support for textlint. 

----

<sub>[⇧ back to top](#contents)</sub>

---

## Rule Libraries

A list of helper library for creating rule.

### Rule Libraries: Enviroments

#### [textlint/create-textlint-rule](https://github.com/textlint/create-textlint-rule)

Scaffolding command line tool.
It create textlint rule project with no configuration.
It is similar with [create-react-app](https://github.com/facebookincubator/create-react-app).

#### [textlint/textlint-scripts](https://github.com/textlint/textlint/tree/master/packages/textlint-scripts)

textlint npm-run-scripts CLI help to create textlint rule.
It contains build and test scripts.

### Rule Libraries: Global

#### [textlint-rule-helper](https://github.com/textlint/textlint-rule-helper "textlint-rule-helper")

This util provide `RuleHelper` and `IgnoreNodeManger`.
These help you to avoid unexpected result reported by rule.

#### [textlint-util-to-string](https://www.npmjs.com/package/textlint-util-to-string "textlint-util-to-string")

The util convert `Paragraph` Node to text with SourceMap.

#### [sentence-splitter](https://www.npmjs.com/package/sentence-splitter "sentence-splitter")

split {japanese, english} text into sentences.

#### [select-section](https://github.com/azu/text-testing/tree/master/packages/select-section "select-section")

create section from document node.

#### [check-ends-with-period](https://github.com/azu/check-ends-with-period "check-ends-with-period")

Check the text is ends with period mark.

Related rules

- [textlint-rule-ja-no-mixed-period](https://github.com/textlint-ja/textlint-rule-ja-no-mixed-period/ "textlint-rule-ja-no-mixed-period")

#### [textlint/structured-source](https://github.com/textlint/structured-source)

Provides StructuredSource and functionality for converting range and loc vice versa.

#### [Unist node utilties](https://github.com/syntax-tree/unist "Unist node utilties")

[Unist](https://github.com/syntax-tree/unist "Unist") is Universal Syntax Tree.
[TxtAST](https://github.com/textlint/textlint/blob/master/docs/txtnode.md "TxtAST interface") of textlint has a minimum of compatibility for unist.

Maybe, Unist node utilties can used in textlint's rule.

#### [unist-util-map](https://github.com/syntax-tree/unist-util-map "unist-util-map")

>  Create a new Unist tree with all nodes that mapped by the provided function.

#### [compromise](https://github.com/nlp-compromise/compromise "nlp-compromise/compromise: natural language processing, in javascript")

> natural language processing, in javascript

### Rule Libraries: Japanese

#### [kuromoji.js](https://github.com/takuyaa/kuromoji.js "kuromoji.js")

JavaScript implementation of Japanese morphological analyzer.(形態素解析器)

#### [kuromojin](https://github.com/azu/kuromojin "kuromojin")

Provide a high level wrapper for [kuromoji.js](https://github.com/takuyaa/kuromoji.js "kuromoji.js").

- Promise API
- Cache System
- Online Playground: <https://kuromojin.netlify.app/>

#### [morpheme-match](https://github.com/azu/morpheme-match "morpheme-match")

kuromojinのtoken同士を比較して、 形態素解析結果を元にしたtoken辞書による比較を行うライブラリです。
Websiteで形態素解析結果をリアルタイムに見ることができます。

- Online Playground: <https://azu.github.io/morpheme-match/>

#### [morpheme-match-all](https://github.com/azu/morpheme-match-all "azu/morpheme-match-all: A wrapper of morpheme-match API. Match all kuromoji&#39;s tokens.")

A wrapper of morpheme-match API. Match all kuromoji's tokens.
kuromojinのtoken同士を比較して、 形態素解析結果を元にしたtoken辞書による比較を行うライブラリです。

#### [azu/analyze-desumasu-dearu](https://github.com/azu/analyze-desumasu-dearu "azu/analyze-desumasu-dearu")

文の敬体(ですます調)、常体(である調)を解析するライブラリ

#### [sorted-joyo-kanji](https://www.npmjs.com/package/sorted-joyo-kanji "sorted-joyo-kanji")

常用漢字一覧

#### [sudachi-synonyms-dictionary](https://github.com/azu/sudachi-synonyms-dictionary)

[Sudachi 同義語辞書](https://github.com/WorksApplications/SudachiDict/blob/develop/docs/synonyms.md)を扱うパッケージ。