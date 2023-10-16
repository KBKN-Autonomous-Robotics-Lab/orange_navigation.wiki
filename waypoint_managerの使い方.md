waypoint_manager は、[[waypoint_saver]] により記録したウェイポイントファイルをGUIで編集するためのPythonアプリケーションです。

ROS の map_server の機能を利用した保存した環境地図の画像と、地図の情報が記述された以下のフォーマットのyamlファイルを利用します。
```yaml
image: map.pgm  # 地図画像の絶対パスまたは相対パス。この例ではyamlファイルと同じディレクトリに map.pgm が必要
mode: trinary
resolution: 0.05
origin: [-1.6, -1.8, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

主に以下の機能を有します。

1. 環境地図の画像とウェイポイントの表示
2. 表示画面の移動や拡大・縮小
3. ウェイポイントの位置移動やパラメータの編集
4. Finish Pose（最終ゴール）の変更
5. 編集したウェイポイントファイルの上書き・別名保存

機能や操作方法の詳細は、以下のPDFファイルにまとめました。  
[waypoint_managerの使い方.pdf](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/files/12916231/waypoint_manager.pdf)

