waypoint_manager は、[[waypoint_saver]] により記録したウェイポイントファイルをGUIで編集するためのPythonアプリケーションです。

<br>

## 1. 必要な環境地図

ROS の map_server の機能を利用した保存した環境地図の画像と、地図の情報が記述された以下のフォーマットのyamlファイルを利用します。
```yaml
image: map.pgm  # 地図画像の絶対パスまたは相対パス。この例ではyamlファイルと同じディレクトリに map.pgm が必要
mode: trinary
resolution: 0.05
origin: [-1.6, -1.8, 0]  # 右方向にx軸、上方向にy軸をとったときの、原点からみた画像左下のxy座標（3つ目の要素は回転だが無視）
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

origin で原点の位置が決まります。3つ目の要素は地図画像の回転角を表しますが、move_base の costmap はこの回転に対応していないようなので無視します。

<br>

## 2. 環境構築と実行
Python ライブラリのバージョンが異なるとエラーが発生する可能性があるため、venv による仮想環境の利用を推奨しています。環境構築については、[README.md の Setup](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation#setup) をご覧ください。
[run_app.sh](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/blob/5752ed7c6efaba4a2085ba8b0f1ee44738e254a5/waypoint_manager/run_app.sh) を実行することで、構築した仮想環境内の Python インタープリタを利用してアプリケーションを起動できます。

※ 仮想環境を利用しない場合、[requirements.txt](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/blob/5752ed7c6efaba4a2085ba8b0f1ee44738e254a5/waypoint_manager/requirements.txt) を利用してローカルにライブラリをインストールし、python コマンドで [manager_GUI.py](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/blob/5752ed7c6efaba4a2085ba8b0f1ee44738e254a5/waypoint_manager/manager_GUI.py) を実行してください。

<br>

## 3. 機能について
主に以下の機能を有します。

1. 環境地図の画像とウェイポイントの表示
2. 表示画面の移動や拡大・縮小
3. ウェイポイントの位置移動やパラメータの編集
4. Finish Pose（最終ゴール）の変更
5. 編集したウェイポイントファイルの上書き・別名保存

機能や操作方法の詳細は、以下のPDFファイルにまとめたのでご覧ください。  

[waypoint_managerの使い方.pdf](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/files/12916231/waypoint_manager.pdf)




