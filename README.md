# Never Die in Vain 日本語化パッチ

[『Never Die in Vain』](https://ndiv.itch.io/neverdieinvain) の非公式日本語化パッチです。

メニューや設定画面をはじめ、作戦説明、戦闘中の無線字幕、基地での会話、戦術機の研究ツリーなどを日本語化します。

[**0.8.1-alpha 用 ZIP をダウンロード**](https://github.com/riyonasan/never-die-in-vain-ja/releases/download/v0.8.1-alpha-r2/NDIV-0.8.1-alpha-ja-r2.zip)　·　[ja.po 単体](https://github.com/riyonasan/never-die-in-vain-ja/releases/download/v0.8.1-alpha-r2/ja.po)　·　[過去のバージョン](https://github.com/riyonasan/never-die-in-vain-ja/releases)

## 翻訳の特徴

### 『マブラヴ』の世界観を大切に

原作でおなじみの用語や表記をできる限り取り入れ、原作ファンにも馴染みのある日本語を目指しています。

| 英語 | 日本語訳 |
|---|---|
| Laserjagd | 光線級吶喊 |
| Gun Sweeper | 強襲掃討 |
| Storm Vanguard | 突撃前衛 |
| Cockpit | 管制ユニット |
| Hardsuit | 強化装備 |

### 場面に応じた訳し分け

同じ英単語でも、兵器を指す場合とBETAを指す場合で「戦車」と「戦車級」、「駆逐艦」と「突撃級」を使い分けています。

### 戦況に応じて変化する無線にも対応

選択した小隊名を呼ぶ無線や、戦果に応じて内容が変わる第2小隊の帰投報告など、プレイ中に変化する文章も日本語で楽しめます。

## 導入方法

1. ゲームを終了し、ゲームのバージョンに合う ZIP をダウンロードします。すでに `user-dropbox/ja.po` がある場合は、ゲームの外に退避してください。
2. ZIP を展開し、`user-dropbox` フォルダを `NDIV.exe` と同じ場所にコピーします。単体版を選んだ場合は、下の位置に `ja.po` を置くだけです。
3. ゲームを起動し、**SETTINGS → GAMEPLAY → LANGUAGE** で日本語（JAPANESE）を選びます。

```text
ゲームフォルダ/
├── NDIV.exe
└── user-dropbox/
    └── ja.po
```

**無線にこのパッチの字幕を使う場合は「設定 → 音声 → 字幕」を「英語」にしてください。** 英語側の台詞にこの訳が適用されます。「日本語」を選ぶとゲーム内蔵の日本語字幕が表示されます。

元に戻すときは、ゲームの言語を英語に切り替えて終了し、上記の `ja.po` を外してください。退避したファイルがある場合は元の場所に戻します。

## 注意事項

- ゲーム本体、実行プログラム、音声は含まれていません。
- ゲーム側の仕様により、一部のコールサインが一般名詞として翻訳されたり、作戦説明に選択した小隊名が反映されなかったりする場合があります。
- 本パッチはAIを活用して翻訳・校正しています。

誤訳や文字切れなどを見つけた場合は、[Issues](https://github.com/riyonasan/never-die-in-vain-ja/issues) からお知らせください。

## クレジットと利用条件

- ゲームのオリジナル文章 © 2026 Cigar-Frog Games　[ゲーム配布元](https://ndiv.itch.io/neverdieinvain) / [利用条件](https://github.com/NeverDieInVain/never-die-in-vain/blob/0.8.1-alpha/LICENSE.txt)
- 日本語訳・校正　riyonasan。英語原文を翻訳し、既存の日本語字幕を一部改訂しています。ゲームのオリジナル文章には [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) が適用されます。
- 戦術機研究ツリーは Xinba 氏の制作です。関連する翻訳用テキストは許可を得て収録しています。研究ツリーは上記ライセンスの対象外です。再配布は作者にご確認ください。
- マブラヴおよび関連する知的財産の権利は各権利者に帰属します。
