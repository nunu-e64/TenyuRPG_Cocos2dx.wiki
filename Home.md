# 2016年7月11日
- cocos2dxプロジェクト作った
- とうぜんながらビルドエラーまみれでゲームサイクルどうするか途方に暮れた
- いったん全部ビルド対象ターゲットからはずして、SceneManagerとTitleだけ作ってビルド通した。わーい。

<a href="https://gyazo.com/99c37161dec89c056ff3d26df5c1a450"><img src="https://i.gyazo.com/99c37161dec89c056ff3d26df5c1a450.png" alt="https://gyazo.com/99c37161dec89c056ff3d26df5c1a450" width="300px"/></a>
<a href="https://gyazo.com/1dfea29636aa9160fc085bf573e705c9"><img src="https://i.gyazo.com/1dfea29636aa9160fc085bf573e705c9.png" alt="https://gyazo.com/1dfea29636aa9160fc085bf573e705c9" width="300px"/></a>
<a href="https://gyazo.com/f873d809e4c2fab465d0be8b8e1fb56b"><img src="https://i.gyazo.com/f873d809e4c2fab465d0be8b8e1fb56b.png" alt="https://gyazo.com/f873d809e4c2fab465d0be8b8e1fb56b" width="300px"/></a>
<a href="https://gyazo.com/bfdee5a1c1dbd418d05b235b05f62f4d"><img src="https://i.gyazo.com/bfdee5a1c1dbd418d05b235b05f62f4d.png" alt="https://gyazo.com/bfdee5a1c1dbd418d05b235b05f62f4d" width="300px"/></a>

## 方針メモ

#### 大きな構造 

##### Model
使い回す
- 内部ロジック
- 内部データ
- 読み込んだデータの処理
修正
- データ読み込み部

##### Controller
書き直す
- イベント受け取り
    - Listenerで整備

##### View
cocos2dx式に書き直す
- 画像描画
- 文字出力
- 音楽再生

#### クラスについて

##### SceneManager
シーンの切り替えをする。とりあえずシングルトン。

##### Title, Field, Battle
Layerを継承して実装する。CreateSceneでSceneも作る。

### 今日の目標
Done ビルド通す


