# Never Die in Vain 日本語化パッチ

[**0.8.1-alpha 用 ZIP をダウンロード**](https://github.com/riyonasan/never-die-in-vain-ja/releases/download/v0.8.1-alpha/NDIV-0.8.1-alpha-ja.zip)　·　[ja.po 単体](https://github.com/riyonasan/never-die-in-vain-ja/releases/download/v0.8.1-alpha/ja.po)　·　[バージョン別の配布一覧](https://github.com/riyonasan/never-die-in-vain-ja/releases)

[『Never Die in Vain』](https://ndiv.itch.io/neverdieinvain) のメニュー、作戦説明、無線字幕、基地での会話、戦術機研究などを日本語化します。ゲームの翻訳機能を利用する非公式のファン翻訳です。ゲーム本体、実行プログラム、音声は含みません。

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

## 翻訳について

上のダウンロードリンクは 0.8.1-alpha の配布版です。翻訳ひな形全17,655件に対応し、差し込み文など7,914件を追加しています。マップの取り込み、救難ビーコン、衛士の救助に対応し、自販機の「押す」と作戦の「進撃」、対戦の「引き分け」と訓練の「抜刀」を訳し分けました。

`main` の開発版では設定の説明を短くし、再起動が必要な場合や次の出撃から反映される場合など、変更がすぐに反映されないときに時期を明記しました。ゲームが組み立てる設定文を57件追加し、ひな形外の項目は計7,971件です。この変更はまだ配布版に含まれません。

0.8.0-alpha をお使いの方は [旧版のダウンロードページ](https://github.com/riyonasan/never-die-in-vain-ja/releases/tag/v0.8.0-alpha) をご利用ください。

戦車と戦車級、駆逐艦と突撃級など、同じ英単語でも対象に合わせて訳し分けています。戦術機の操縦区画には「管制ユニット」、視点の名称には「コックピット視点」を使っています。

小隊名を変えたときの無線や第2小隊の帰投報告など、ゲームが組み立てる文章も収録しています。翻訳チェックで「No longer in the game」に数えられる追加項目は、そのまま残してください。

ゲーム側の処理により、一部のコールサインが一般名詞として訳されたり、作戦説明で選択した小隊名が反映されなかったりする場合があります。

誤訳や文字切れを見つけたら、[Issues](https://github.com/riyonasan/never-die-in-vain-ja/issues) でゲームのバージョンと表示された場面、気になった文を教えてください。AIを使って翻訳・校正し、プレイ中に見つかった問題を順次修正しています。

## クレジットと利用条件

- ゲームのオリジナル文章 © 2026 Cigar-Frog Games　[ゲーム配布元](https://ndiv.itch.io/neverdieinvain) / [利用条件](https://github.com/NeverDieInVain/never-die-in-vain/blob/0.8.1-alpha/LICENSE.txt)
- 日本語訳・校正　riyonasan。英語原文を翻訳し、既存の日本語字幕を一部改訂しています。ゲームのオリジナル文章には [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) が適用されます。
- 戦術機研究ツリーは Xinba 氏の制作です。関連する翻訳用テキストは許可を得て収録しています。研究ツリーは上記ライセンスの対象外です。再配布は作者にご確認ください。
- マブラヴおよび関連する知的財産の権利は各権利者に帰属します。

Unofficial Japanese translation for Never Die in Vain 0.8.1-alpha. Place `ja.po` in `user-dropbox` beside `NDIV.exe`, then select Japanese in Settings → Gameplay → Language. For translated radio subtitles, set Audio → Subtitles to English.
