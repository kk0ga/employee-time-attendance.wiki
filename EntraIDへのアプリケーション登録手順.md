Microsoft Entra 管理センターへアクセスし下記手順をもとにアプリの登録作業を行う。

### 1. アプリケーションの新規登録
1) メニューから「アプリの登録」を選択し「新規登録」ボタンをクリック。
<img width="1000" height="500" alt="entra-id-application-setup_01" src="https://github.com/user-attachments/assets/a6359522-af56-44d5-99a2-1d7feeda4766" />


2) 「アプリケーション登録」画面が表示されるので下記項目を入力し「登録」ボタンをクリック。
- 名前：`任意`
- サポートされているアカウントの種類：`この組織ディレクトリに含まれるアカウント`
- リダイレクトURI：`公開ドメイン`

<img width="1000" height="700" alt="entra-id-application-setup_02" src="https://github.com/user-attachments/assets/bf6cf6ad-f6f5-467c-b998-761b3822a860" />

### 2. APIのアクセス許可登録
1) Sharepoint リストの参照/書込み権限を付与します。「APIのアクセス許可 > アクセス許可の追加」をクリックします。
<img width="1000" height="700" alt="entra-id-application-setup_03" src="https://github.com/user-attachments/assets/1557fa8a-8e35-4c2e-9d21-520e358f8aad" />

2) 「Microsoft Graph」を選択し、検索バーで`sites`と検索します。「アクセス許可」欄に表示される「`Sites.ReadWrite.All`」にチェックを入れ「アクセス許可の更新」ボタンをクリック。
<img width="1000" height="1000" alt="entra-id-application-setup_05" src="https://github.com/user-attachments/assets/6d081d88-a7ff-4fe6-a766-384e2d474702" />

3) 「API / アクセス許可の名前」欄に「`Sites.ReadWrite.All`」が追加されていればOKです。
<img width="1000" height="700" alt="entra-id-application-setup_06" src="https://github.com/user-attachments/assets/58084ccb-6e29-4f6a-af66-77eb9e78341b" />
