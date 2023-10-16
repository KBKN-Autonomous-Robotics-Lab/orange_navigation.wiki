このノードは、SLAMを行ないながらウェイポイントを記録・保存するためのものです。ただし、ノード自体にSLAMを行なう機能はありません。
既存のSLAMパッケージ利用して、グローバル座標系からロボット座標系へのTFを発行しておく必要があります。

<br>

### 1. Subscribed Topics
- waypoints_joy ([sensor_msgs/Joy](http://docs.ros.org/en/api/sensor_msgs/html/msg/Joy.html))  
~save_joy_button で指定したボタンが押された地点をウェイポイントとして記録する。

- waypoints_vis ([geometry_msgs/PointStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/PointStamped.html))  
rviz の "Publish Point" でクリックした地点をウェイポイントとして記録する。

- finish_pose ([geometry_msgs/PoseStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/PoseStamped.html))  
rviz の "2D Nav Pose" で指定した地点をゴールとして記録し、ウェイポイント情報をファイルとして出力する。

<br>

### 2. Published Topics
- waypoints ([visualization_msgs/MarkerArray](https://docs.ros.org/en/api/visualization_msgs/html/msg/MarkerArray.html))  
すでに記録したウェイポイントをrviz上に表示する。

<br>

### 3. Parameters
- ~filename (string, default: "waypoints.yaml")  
記録したウェイポイントを保存するyamlファイルのパス。

- ~save_joy_button (int, default: 0)  
sensor_msgs/Joy のフィールド buttons のインデックス。

- ~robot_frame (string, default: "base_footprint")  
ロボット本体のフレーム名。

- ~world_frame (string, default: "map")  
マップのフレーム名

- ~default_rad (float, default: 0.8)  
ナビゲーション時に用いる、ウェイポイントへの到達判定距離 (m)。

<br>

### 4. Required tf Transforms
- (value of "~world_frame" parameter) → (value of "~robot_frame" parameter)

<br>

### 5. Output YAML Format
以下の形式のYAMLファイルを出力します。

```yaml
waypoints:
- point: {x: 1.0, y: 0.0, z: 0.0, vel: 1.0, rad: 0.8, stop: false}
- point: {x: 2.0, y: 0.0, z: 0.0, vel: 1.0, rad: 0.8, stop: false}
- point: {x: 3.0, y: 0.0, z: 0.0, vel: 1.0, rad: 0.8, stop: false}
finish_pose:
  header: {seq: 0, stamp: 113.132, frame_id: map}
  pose:
    position: {x: 4.0, y: 0.0, z: 0.0}
    orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
```

各ウェイポイントには、座標といくつかのパラメータが含まれます。
パラメータの説明については、[waypoint_nav/Required YAML Format](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/wiki/waypoint_nav#6-required-yaml-format) をご覧ください。


