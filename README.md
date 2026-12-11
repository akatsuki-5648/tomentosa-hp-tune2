# SANSEIパウロウニア・トメントサ｜TUNE2

京都皇帝早生桐のWebサイト制作版です。元のTUNE版を土台に、ヘッダー、写真、文字位置に応じたCSSキーフレームと下層47ページの動きを調整しています。

- [サイトを開く](https://akatsuki-5648.github.io/tomentosa-hp-tune2/)
- [元のTUNE版](https://github.com/akatsuki-5648/tomentosa-hp-tune)

## 構成

トップと下層47ページの全48HTML、画像・映像、CSS・JavaScriptを収録しています。静的サイトとして配信します。

動きはOSの「動きを減らす」とサイト内の停止操作に対応します。フォームの送信、WordPress本番への適用はこの静的プレビューに含みません。

## 開発

ローカル確認はリポジトリ直下で `python -m http.server 8000` を起動し、`http://127.0.0.1:8000/` を開きます。ブラウザの直接ファイル表示ではなくHTTPで確認してください。

`assets/css/tune2-visual.css` と `assets/js/tune2-visual.js` がTUNE2の視覚層です。元のsite/tune資産とplus資産の後に読み込みます。

## 表記とライセンス

既存TUNEの表記・原文・第三者コンポーネントのライセンス表記を保持しています。Animistaの参考ライセンスは[原文](assets/research/ANIMISTA_FREEBSD_LICENSE.txt)を収録しています。画像・映像等の権利を一括して別のライセンスへ変更するものではありません。
