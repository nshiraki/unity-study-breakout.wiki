# ボールについて

## ボールにRigidbodyを追加する

ボールに物理特性を与えて動かすのでBallにRigidbodyのコンポーネントを追加する  

Rigidbodyを追加したら下記の設定を行う　　
* Dragを0にする
* Angular Dragを0にする
* Use Gravityのチェックを外す
* Rigidbodyの制約を設定する
    * 手前となるy座標は動かさないので、Constraints > Freese Position の y にチェックをつける  
    * 回転は不要なのでConstraints > Freese Position の x, y, z にチェックをつける


## ボールの物理特性マテリアルを追加する

ボールが壁にあたった際に跳ね返るようにするためPhysic Materialを作る。
Assets > Create>Physic Material から追加。追加したら、下記のように設定。

* Bouncinessを 1 にする
    *  跳ね返り係数が1なので、減速しないという設定
* Friction Combine を Minimum にする
    * 衝突した2つの物体の摩擦を、衝突したゲームオブジェクト2つのうち小さい方とする
* Bounce Combine を Maximum にする
    * 衝突した2つの物体の跳ね返り係数を、衝突したゲームオブジェクト2つのうち大きい方とする

## 初回のボールの打ち出し

下のようにScriptで初回だけAddForceを実行してボールを打ち出す

```
	Rigidbody rb;

	void Start()
	{
		rb = GetComponent<Rigidbody>();
		rb.AddForce((Vector3.forward + Vector3.right) * speed, ForceMode.VelocityChange);
	}
```

AddForceで設定しているパラメータについて  
| パラメータ| 説明 |
|---- | ---- |
| Vector3.forward| 上 （Vector3(0, 0, 1) と同じ意味） |
| Vector3.right| 右 （Vector3(1, 0, 0) と同じ意味） |
| ForceMode.VelocityChange | 質量を無視して瞬間的に力を加える |

## 衝突時にボールが水平・垂直方向にしか跳ね返らなくなってしまう対策をする

衝突時に velocityの x または z が0になると水平・垂直方向にしか跳ね返らなくなってしまうので下記のコードのようにvelocityを調節する

```
	private void OnCollisionEnter(Collision collision)
	{
		// ボールが水平方向にしか跳ね返らなくなってしまう対策
		float limit = 5f;
		if (Mathf.Abs(rb.velocity.z) < limit)
		{
			float vec = rb.velocity.z > 0 ? 5 : -5;
			rb.velocity += new Vector3(0f, 0f, vec);
		}
		// ボールが垂直方向にしか跳ね返らなくなってしまう対策
		if (Mathf.Abs(rb.velocity.x) < limit)
		{
			float vec = rb.velocity.x > 0 ? 5 : -5;
			rb.velocity += new Vector3(vec, 0f, 0f);
		}
	}
```

## ボールの移動の一時停止、再開

ゲームの状態に応じてボールの移動を一時停止、再開したい場合はRigitBodyに対して以下の処理を行う

一時停止時  
* velocityを保存しておく
* angularVelocityを保存しておく
* isKinematicをtrueにする

再開時  
* isKinematic を falseにする
* 保存しておいた velocity の値を設定
* 保存しておいた angularVelocity の値を設定

実装例

```
	private void Update()
	{
		if (ポーズ状態の場合)
		{
			if (!rb.isKinematic)
			{
				preVelocity = rb.velocity;
				preAngularVelocity = rb.angularVelocity;
				rb.isKinematic = true;
			}
		}
		else
		{
			if (rb.isKinematic)
			{
				rb.isKinematic = false;
				rb.velocity = preVelocity;
				rb.angularVelocity = preAngularVelocity;
			}
		}
	}

```



