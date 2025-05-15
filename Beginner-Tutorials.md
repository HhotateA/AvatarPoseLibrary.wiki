# 🔰 初めての方向けチュートリアル

～Avatar Pose Library（APL）の導入と基本操作～

このチュートリアルでは、「Avatar Pose Library」（以下APL）の導入から、Unity上での設定、そしてVRChatでの使用まで、できる限り詳しくご案内します。
Unityやアバターの改変に慣れていない方でも安心して進められるよう、画像つきで解説します。

動画チュートリアル：https://youtu.be/So2hPgaFGbo

## APLのインストール

## ① VCCにAPLを追加する

1. [APLの公式サイト](https://hhotatea.github.io/AvatarPoseLibrary/)にアクセス

2. 「VCCに追加」ボタンをクリック

3. 「Creator Companion を開く」を選択

4. 内容を確認し、「I Understand、AddRepository」をクリック

![manual1](https://github.com/user-attachments/assets/882a09f4-b844-459e-87a9-612dd8bf9e89)
![manual2](https://github.com/user-attachments/assets/8b068f31-2bfa-4035-853e-d66c86d958db)

## ② プロジェクトにAPLを追加する

1. アバターをアップロードするUnityプロジェクトの、「ManageProject」をクリック

2. AvatarPoseLibraryを探し、右側の「＋」ボタンをクリック

これで、VCCのパッケージリストにAPLが追加されます。
あとは、対象アバターのプロジェクトを開いて「Manage Project」からAPLを追加しましょう。

![manual3](https://github.com/user-attachments/assets/8f6dd658-2b8b-4de4-aacb-c80a647dec03)
![manual4](https://github.com/user-attachments/assets/6f38faff-92fc-4487-923d-d2898c9652c6)

## Unityでの操作

### ① APLの設定を始める

1. アバターのPrefabをHierarchyウィンドウへドラッグ＆ドロップします。

2. Hierarchy上で右クリックし、

3. 「Create Empty」を選択します。

4. 作成されたGameObjectがHierarchyにあることを確認してください。

![unity_1](https://github.com/user-attachments/assets/e347a58f-fb18-4a89-a212-a7cd21a8dad4)

### ② APLコンポーネントを追加する

5. 作成したGameObjectを選択します。

6. Inspectorウィンドウで「Add Component」ボタンをクリック。

7. 検索欄に「Avatar Pose Library」と入力。

8. 表示されたコンポーネントを選択します。

![unity_2](https://github.com/user-attachments/assets/5b632f6f-411f-4db4-b90c-502d4fb7ebd7)

### ③ APLの設定方法

9. 「Avatar Pose Library」コンポーネントが追加されます。

10. カテゴリーを追加するには、右上の「＋」ボタンをクリックします。

![unity_3](https://github.com/user-attachments/assets/22e3746b-dc77-45f0-a2bb-77c52b54765f)

### ④ ポーズの登録方法

新しく追加されたカテゴリー内に、ポーズを登録していきます：

① Library Name：ライブラリの名前（自由に記入）

② Mode Settings：上記の各種有効・無効を選択

③ Category Icon：カテゴリ用のアイコン画像（任意）

④ Category Name：カテゴリ名（例：立ちポーズ、座りポーズ）

⑤ Pose Name：ポーズごとの名前

⑥ Pose Icon：個別ポーズのアイコン（任意）

⑦ Auto Thumbnail：チェックを入れると自動でサムネイルを生成します

⑧ Animation Clip：ここにポーズのアニメーションクリップを登録

⑨ Tracking Settings：トラッキングのON/OFF設定

⑩ Is Loop：ポーズのループ再生有無

⑪ Motion Speed：再生速度を指定

⑫ Drop Area：AnimationClipをドラッグ＆ドロップして追加できます

![unity_4](https://github.com/user-attachments/assets/5ac99c3f-638e-4aab-a4aa-297f60cf4b77)

## 🎮 VRChatでの操作

### ポーズを呼び出す手順

1. アクションメニューを開く  
　VRChat内でメニューを開きます。  
　Questの場合は、左手のメニューから「表情」や「パラメータ」を選ぶところから。  

2. APLのメニューを探す  
　APLで設定したライブラリ名またはカテゴリ名が表示されます。  
　例えば「PoseLibrary」や「立ちポーズ集」など、自分で設定した名前で探します。  

3. カテゴリを開くと、登録されたポーズ一覧が表示されます  
　登録したサムネイル画像と共に、各ポーズが並んでいるはずです。  
　アイコンで視覚的に選べるので、目的のポーズをすぐに見つけられます。  

4. ポーズを選択すると即時再生されます  
　AnimationClipの内容に応じて、ポーズが適用されます。  

![vrc_1](https://github.com/user-attachments/assets/8f9972b7-11ac-4963-84e5-23bbac4f21d2)

### 使用中のオプション機能（Unityで設定した内容が反映）

APLには、ポーズ再生中に有効となる以下の機能があります：

- Reset:  
　現在再生中のポーズアニメーションを中断し、設定をリセットします。

- Height（高さ調整）が有効な場合:  
　アバターの足元の高さを自動で調整。地面にめり込んだり浮いたりするのを防ぎます。

- Speed（再生速度）調整が有効な場合:  
　アニメーションの速度を指定できます。  
　静止アニメーションの場合は、ここの数値を高めるとアニメーションにノイズが乗り、人間らしい動きになります。  
  ※ 50% が初期設定速度、100%で初期設定速度の2倍速となります。

- Mirror（左右反転）が有効な場合:  
　同じポーズを左右反転して再生可能です。  
　右向きのポーズを左向きに変えるなど、バリエーションを増やせます。

![vrc_2](https://github.com/user-attachments/assets/e070ad64-3e7d-4977-a35b-2fec278f126d)
