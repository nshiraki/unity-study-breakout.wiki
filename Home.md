# ボールについて

## ボールにRigidbodyを追加する

ボールに物理特性を与えて動かすのでBallにRigidbodyのコンポーネントを追加する

Rigidbodyを追加したら下記の設定をする

* Dragを0にする
* Angular Dragを0にする
* Use Gravityのチェックを外す
* Rigidbodyの制約を設定する
    * 手前となるy座標は動かさないので、Constraints > Freese Position の y にチェックをつける  
    * 回転は不要なのでConstraints > Freese Position の x, y, z にチェックをつける


## Ballの物理特性マテリアルを追加する

ボールが壁にあたった際に跳ね返るようにするためPhysic Materialを作る。
Assets > Create>Physic Material から追加。追加したら、下記のように設定。

* Bouncinessを 1 にする
    *  跳ね返り係数が1なので、減速しないという設定
* Friction Combine を Minimum にする
    * 衝突した2つの物体の摩擦を、衝突したゲームオブジェクト2つのうち小さい方とする
* Bounce Combine を Maximum にする
    * 衝突した2つの物体の跳ね返り係数を、衝突したゲームオブジェクト2つのうち大きい方とする




