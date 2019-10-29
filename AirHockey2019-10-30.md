# カメラ
- RollerBallBoltServerCallbackはサーバーのみなので、カメラの切り替えは外す
- NetworkSceneManagerのAwakeにカメラ選択を追加

## カメラの設定
- 2cameraのCameraとAudioListenerを無効化
- サーバーとクライアントの双方で、接続時にカメラの切り替え処理を呼ぶためのCameraSetterスクリプトを新規に作成

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

using RollerBallBolt;
namespace RollerBallBolt
{
    [BoltGlobalBehaviour("simple")]
    public class CameraSetter : Bolt.GlobalEventListener
    {
        public override void SceneLoadLocalDone(string map)
        {
            if (BoltNetwork.IsServer)
            {
                cameramaneger.setcamera(0);
            }
            else
            {
                cameramaneger.setcamera(1);
            }
        }
    }
}
```

以上。

# パック
`Ball`スクリプトがアタッチされていないので、プレハブにアタッチ。

# プレイヤー
## padのプレハブの修正
- **pad**のプレハブを修正
  - 不要な`controller.cs`を削除
  - 子供のオブジェクトからRigidbodyとMeshColliderを削除

## Playerスクリプトの修正
Player1と2でマウスとパッドの動きの対応が異なる。`SimulateController()`内で、以下に従った変換を行う。

## Player1(`BoltNetwork.IsServer`がtrueの時)
- 左=+Z / 右=-Z
- 奥=+X / 手前=-X

## Player2(`BoltNetwork.IsServer`がfalseの時)
- 左=-Z / 右=+Z
- 奥=-X / 手前=+X

## PollMouse()
マウスの値をそのまま_xと_yに記録するように戻す。

