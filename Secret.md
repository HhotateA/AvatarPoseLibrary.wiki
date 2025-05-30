# 🌟 隠し機能

このページでは、通常の使い方では気づきにくい **APLの隠し機能・裏オプション** を紹介します。  
特に自分でメニューを組むことも出来るみなさん向けの、用途が限定的な機能になります。  

** ※ これらの機能は全てサポート対象外です。**  
** 予告なく使えなくなったり、バージョンアップにより設定方法が変更になる可能性があります。**  
** これらの機能は、個人利用の範囲にとどめていただけると助かります。**
** よろしくお願いします！ **  


## メニューの階層化

- メニューのRoot以外にAPLを入れたい需要に対し、プロ向けの対策を実装しました。  

- 最低限Menu Installerの挙動がわかる方向けです。  

※ メニュー統合の対象外となります。  

※ target先をAvatarに属さないMenuにすることで、Menuを消すこともできます。

### 手順

① Inspector を DebugMode へ  

② APL コンポーネントのtargetの項目へ、VRC_Expression_Menu を指定  

③ 同様のVRC_Expression_Menuを用いて、サブメニューを作成します。  

Data.target : APLメニュー自体の位置変更  
Data.setting : APL設定フォルダーのメニュー位置  
Category.target : カテゴリーのメニュー位置  
Pose.target : ポーズのメニュー位置  

![secret_4](https://github.com/user-attachments/assets/288f49ab-cf54-4176-8da4-5977f1616e85)
![secret_5](https://github.com/user-attachments/assets/9e866188-ba3a-44ed-ba05-90790377c9dd)


## アニメーションのイントロ、アウトロ

- ポーズに入る前のアニメーション、ポーズ終了時のアニメーションを設定できます。  

- アニメーションして座る。などの挙動を再現できます。

- 挙動が不安定なため、Resetと併用してください。

- メインのAnimationClipが空の場合、ポーズ内のBeforeAnimationClipの最終フレームかAfterAnimationClipの最初のフレームがコピーされます。（「BeforeAnimationClipの再生後に停止」のような挙動を実現します。）

### 手順

① Inspector を DebugMode へ  

② APL コンポーネントの各pose項目の`BeforeAnimationClip`と`AfterAnimationClip`を設定する。

③ `BeforeAnimationClip`=>`AnimationClip`=>`AfterAnimationClip`の順に再生されます。

※（`BeforeAnimationClip`と`AfterAnimationClip`の再生はReset以外で中断できません。）

## サムネイル解像度を変更する

- サムネイルの撮影設定を変更できます。

- アップデート時に設定がリセットされる可能性があります。

**※ ローカル設定のため、再配布時は反映されません。**

### 手順

① `Packages/AvatarPoseLibrary/Resources/Settings`を開く。  

② `TexSize`の項目を変更する。

**他の設定項目は、**  
   **MotionLong** : NaturalMotion機能のモーション時間  
   **MotionDuration** : NaturalMotion機能のアニメーション品質  
   **MotionNoiseScale** : NaturalMotion機能の強さ  
   **LookAtFace** : サムネイル撮影時の顔フォーカスの強さ  
   **FieldOfView** : サムネイル撮影カメラの視野角  
   **CameraDistance** : サムネイル撮影カメラの距離  
   **CameraOffset** : サムネイル撮影カメラの位置（アバターの脚と顔の中心からのオフセット）  
   **DefaultAnimation** : なにも設定されてない時用のアニメーション  

![secret_6](https://github.com/user-attachments/assets/16183fb7-0599-41d2-886c-ed26d87d601b)
![secret_7](https://github.com/user-attachments/assets/39f898a3-137a-4ac7-992d-0c492bfbf67c)

## メニュー項目の文字列変更

- ラディアルメニュー内の項目名を変更できます。

- アップデート時に設定がリセットされる可能性があります。

**※ ローカル設定のため、再配布時は反映されません。**

① `Packages/AvatarPoseLibrary/Resources/MenuContext_○○`を開く。（○○は言語ごと）  

② 各項目を変更する。

![secret_8](https://github.com/user-attachments/assets/2a03138b-55aa-45ef-ae65-c8f9213008e3)


## メインアイコンの変更
![secret_1](https://github.com/user-attachments/assets/1f5841bc-6470-4c20-8ef7-a10d5bb477df)  

- メインメニューのアイコンを変更することができます。  

- 再配布時にはできるだけ変更しないでいただきたい項目ですが、一応出来るので……  

### 手順

① **Inspector を DebugMode へ。**  

② **APL コンポーネントのiconの項目を差し替える。**  

![secret_2](https://github.com/user-attachments/assets/f2449f76-dc85-4793-b5de-43656536034d)
![secret_3](https://github.com/user-attachments/assets/3bf2fc12-80f4-499f-b030-ce701770f00f)  

## TrackingSettingの非表示  

レガシー機能で後方互換性のためにDebugから使えるようにしています。  

① **Inspector を DebugMode へ。**  

② **APL コンポーネントのenableTrackingParamを無効化する。**  
