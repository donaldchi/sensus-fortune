# Fortune for the Sensus（非公式）

韓国の運勢サイト [unsin.co.kr](https://www.unsin.co.kr/) の「今日の運勢」を、Volvo の Sensus（IHU 3.2）で見るための個人制作アプリです。
unsin.co.kr、Volvo Cars とは関係ありません。運勢の本文はサイトのもので、このリポジトリには含まれません。

**試験版です。** 0.1.1 までは実車（XC90 2022、IHU 3.2）で動作しました。0.1.2 はPC上のエミュレーターでは動作しましたが、実車ではまだ確認していません。使用は自己責任でお願いします。

0.1.2：本文の漢字（四字熟語など）が□になっていたのを直しました。

0.1.1：ホーム画面で開いた小さい枠の中だけで、本文を最後まで読めて、前日・翌日にも移れるようになりました。

## インストール

1. 車に [Homebrew（SPAppstore）](https://github.com/aaayd/SPAppstore) が入っていることが前提です
2. Homebrewの **Repositories** → **Add repository** に次を入力します

       github.com/donaldchi/sensus-fortune/tree/main/car

3. **Fortune** を選んでインストールし、ホーム画面のタイルから開きます

インストールや設定、長い文章を読むのは停車中に行ってください。

## できること

- 今日の点数・ひとこと・愛情運・願望運・仕事運・金運・方角（本文は韓国語）
- 7日間のグラフと、日付を選んでの表示
- 4人まで登録。名前はハングル・ひらがな・カタカナ・英字で入力できます

## 送信・保存する情報

- 名前・生年月日・性別・出生時刻は車の中に保存し、占うときに unsin.co.kr へHTTPSで送ります。ほかへは送りません
- 動作ログ（`\HDD3\homebrew\logs\Fortune`）には、名前・生年月日・選んだ日付・運勢の本文を書きません

## ライセンス

[SPAppstore](https://github.com/aaayd/SPAppstore) のコードを使っているため、**非商用限定**です（[LICENSE.md](LICENSE.md)、[NOTICE.md](NOTICE.md)）。
