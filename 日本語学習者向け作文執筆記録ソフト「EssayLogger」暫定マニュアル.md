こちらのマニュアルは暫定版です。URL・体裁ともに大きく変更される予定です。
# 1. EssayLoggerの概要
- EssayLoggerは作文執筆時のマウス・キーボードによる操作を記録するWindows/MacOS用アプリケーションです。  
- 日本語作文・母語作文・メモの3つの入力エリアを有することで、執筆時のメモや母語との対照も可能です。
- 本アプリケーションは、国立国語研究所機関拠点型基幹研究プロジェクト「多様な言語資源に基づく日本語非母語話者の言語運用の応用的研究」（サブプロジェクト「日本語学習者の作文の縦断コーパス研究」）および科研費JP21H04417の研究成果です。
# 3. アプリケーションのダウンロード
- [『EssayLogger』配布ページ(構築中)](https://example.com)より入手してください。
- 本パッケージの使用条件
  - 『EssayLogger』<span style="color: red; ">公開に当たってのライセンス周りを責任者に確認して記載する</span>
  - 本アプリケーションを利用したことにより直接的・間接的に生じるいかなる損害も保証しません。
# 4. 利用方法
## 4.1 インストールと実行
1. アプリケーションをダウンロードしてください。
2. ダウンロードした.zipファイルを解凍してください。
3. - Windowsの場合   
    解凍したディレクトリ内のEssayLogger.exeをダブルクリックしてアプリケーションを起動します。  
    起動しない場合はWindows セキュリティもしくはご利用のセキュリティソフトの設定ご確認ください。  
   - MacOSの場合  
   解凍したディレクトリ内のEssayLogger.appをダブルクリックしてアプリケーションを起動します。  
   起動しない場合は、以下のURLよりご利用のOSでのサードパーティー製アプリの利用方法をご確認ください。  
   参考:[開発元が不明なMacアプリを開く](https://support.apple.com/ja-jp/guide/mac-help/mh40616/15.0/mac/15.0)
## 4.2 作文の執筆
1. 過去の執筆記録の削除  
「ファイル」→「エディタのリセット」を選択
<img width="497" height="371" alt="image" src="https://github.com/user-attachments/assets/c4a7487c-fbe2-4fd4-864d-bfb7af484a8f" />  
※作文をはじめから書く際は必ずこの手順を行ってください。
執筆途中の作文の続きから書く際には必要ありません。

2. ID・執筆者名・テーマ番号を入力  
ID・執筆者名は、必須入力項目となっています。  
調査に合わせてID・執筆者の識別名(ニックネームなど)を入力してください。  
テーマ番号は、2桁の半角数字で指定可能です。
<img width="492" height="371" alt="image" src="https://github.com/user-attachments/assets/a6f1ffa7-fc9f-46be-941e-2cfc5d3e209f" />
  
3. 日本語作文（タイトル・作文）を書く
<img width="497" height="371" alt="image" src="https://github.com/user-attachments/assets/9ee96650-40ac-4d2a-a9b9-555110da7aee" />
  
4. 母語作文（タイトル・作文）を書く
<img width="496" height="371" alt="image" src="https://github.com/user-attachments/assets/84b74d91-a1b8-4c71-8e1f-1e8d0378ecdf" />

5. 文字数を確認する
<img width="492" height="371" alt="image" src="https://github.com/user-attachments/assets/d3b40d9a-1cb6-4a22-b2dd-0a78750ce40f" />

6. 執筆が終わったら「保存」ボタンを選択する
<img width="492" height="371" alt="image" src="https://github.com/user-attachments/assets/6076ddf0-e297-4310-b810-faa727895c6f" />

7. ファイル名・保存場所を確認し「OK」ボタンを選択  
<img width="342" height="123" alt="image" src="https://github.com/user-attachments/assets/d7b0bde1-e96b-4ce0-b4dd-b130b7178eb5" />

   - Windowsの場合  
   執筆記録はEssayLogger.exeと同ディレクトリに保存されます
   - MacOSの場合  
   執筆記録はデスクトップに保存されます

## 4.3 そのほかの機能
- 表示言語の変更  
    画面上部「言語」メニューより選択可能してください。デフォルトはOSの設定と同じ言語となります
<img width="492" height="371" alt="image" src="https://github.com/user-attachments/assets/a7a6fc48-9163-4041-ae69-e729e498b6df" />

- 編集機能  
    コピーは不可、切り取り・貼り付けは同一入力エリア内でのみ可能となっております  

### 「貼り付け」機能の利用制限の例 
| コピー元   | 切り取り元   | 貼り付け先 | 可否 | 
| ---------- | ---------- |  ---------- | ---- | 
| 外部アプリ | - | 日本語作文 | 不可 | 
| 日本語作文 | - | 母語作文   | 不可 | 
| - | 日本語作文 | 日本語作文 | 可能 | 

## 4.3 執筆ログ
保存される執筆記録は以下の通りとなります。  
ログデータはエクセル等の表計算ソフトやPython, Rといったのプログラミング言語などからご活用ください。
### 出力されるファイル
|                | 本文             | 執筆ログ                              | 
| -------------- | ---------------- | ------------------------------------- | 
| 種別           | テキストファイル | タブ区切りテキストファイル            | 
| 日本語タイトル | essay-title.txt  | log-essayyyyy-MM-ddTHHmmss.sss.txt    | 
| 日本語作文     | essay.txt        | log-essayyyyy-MM-ddTHHmmss.sss.txt    | 
| 母語タイトル   | L1-title.txt     | log-L1-essayyyyy-MM-ddTHHmmss.sss.txt | 
| 母語作文       | L1-essay.txt     | log-essayyyyy-MM-ddTHHmmss.sss.txt    | 
| メモ           | memo.txt         | log-memoyyyy-MM-ddTHHmmss.sss.txt     | 

執筆ログの内容の詳細につきましては井上(2025)をご確認ください。

### 4.5 設定ファイルを編集したカスタマイズ(上級者向け)
- UI文言・プレイスホルダーの変更  
    - resources\locales\locale.settings.json
    - resources\locales\内の各言語フォルダ  
を編集することで、表示言語の削除・追加を行えます。  
また、調査の用途に合わせて文言を変更できます。

```json:en\panel.jsonより英語版文言表示を抜粋
{
  "日本語作文": "Japanese Essay",
  "日本語で作文を書く": "Write an Essay in Japanese (Write Japanese Essay First)",
  "日本語タイトル": "Japanese Title [Mandatory]",
  "母語作文": "Native Language Essay",
  "自分の国のことばで作文を書く": "Write an Essay in Your Native Language (English) (Write Your Native Language Later)",
  "母語タイトル": "Your Native Language Title [Mandatory]",
  "メモ": "Memo",
}
```

- 詳細設定の変更←これいるかな  
config.jsonを編集することで、ウィンドウのサイズや出力ファイル名、コピー・ペーストの可否など詳細な設定を変更可能です。不要なテキストエリアの表示を隠すことなども可能です。

```json:ウィンドウ表示設定の例
"window": {
    "width": 800,
    "height": 600,
    "maximize": false,
    "panel": {
      "layouts": [
        {
          "colScales": 70,
          "rowScales": 50
        }
      ]
    }
  }
```


## 5.3 利用の際に参考になるドキュメント
- 井上雄太(2025)「入力インターフェイスの開発―EssayLoggerとMoodle―」	小木曽智信・山崎誠監、石黒圭・烏日哲編著『学習者コーパスの設計と構築』研究社ページ番号あとで入れる
# 謝辞
本アプリケーション作成にあたり渡邊弘喜氏(一橋大学)にご協力を頂きましたこと、深く感謝いたします。

# こまりごと
githubのwikiは、編集が簡単&可読性が高く設定のコピーもしやすいのですが、コメント機能がないのでなんかいい方法ないものか。流石にQiitaに置くわけにもいかない……
最悪Formsの[お問い合わせフォームへのリンク](https://forms.office.com/r/PAbz23LQRu)を置くしかないか？