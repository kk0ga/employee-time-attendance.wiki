Google Calendar API の API キーを作成する。

## Google Calendar API の有効化
1) 「Google Cloud Platform コンソール」画面へアクセスし、メニューから「APIとサービス > ライブラリ」を選択。
<img width="1000" height="500" alt="google-calendar-api-setup_01" src="https://github.com/user-attachments/assets/d9e7d2ec-57cf-45dc-bae7-cc71279403cf" />

2) 「API ライブラリ」画面に遷移するので、検索バーに`calendar`と入力し、検索結果に表示される「Google Calendar API」をクリック。
<img width="1000" height="500" alt="google-calendar-api-setup_02" src="https://github.com/user-attachments/assets/1480637f-2035-460f-a35b-cb7db84bb64a" />

3) 「Google Calendar API」を有効化する。
<img width="700" height="200" alt="google-calendar-api-setup_03" src="https://github.com/user-attachments/assets/abfce507-5c19-4e6b-a176-464750e33725" />

## 認証情報（APIキー）の作成
1) メニューから「APIとサービス > 認証情報」を選択。
<img width="1000" height="500" alt="google-calendar-api-setup_04" src="https://github.com/user-attachments/assets/562b2823-e984-4c8e-8037-71176e3d180a" />

2) 「認証情報を作成 > APIキー」を選択。
<img width="800" height="300" alt="google-calendar-api-setup_05" src="https://github.com/user-attachments/assets/463f03ec-398b-4c0f-a429-c2c3680ec59e" />

3) 「APIキーの作成」画面が表示されるので、下記を入力し「作成」ボタンをクリック。
- 名前：`任意`
- アプリケーションの制限：`ウェブサイト`
- ウェブサイトの制限：`公開ドメイン`
- APIの制限：`Google Calendar API`を選択

<img width="1100" height="1000" alt="google-calendar-api-setup_06" src="https://github.com/user-attachments/assets/3531b3af-4bd2-47c2-86b9-9441ba577a0f" />

4) 発行されたAPIキーが表示されるので、コピーして「閉じる」ボタンをクリック。
<img width="1000" height="500" alt="google-calendar-api-setup_07" src="https://github.com/user-attachments/assets/f92f9fd3-b0e1-4dfe-9ddd-00cbe97e3ed3" />

5) 「認証情報」画面に、作成した認証情報が表示されていることを確認。
<img width="800" height="300" alt="google-calendar-api-setup_08" src="https://github.com/user-attachments/assets/f7dfd89e-b079-4fa2-9246-c24fe8bf4686" />
