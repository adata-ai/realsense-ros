# realsense-ros

AMR 上 Intel RealSense D435i 深度相機的 ROS 2 驅動。本 repo fork 自 [realsenseai/realsense-ros](https://github.com/realsenseai/realsense-ros) 4.58.3，修改內容見 [CHANGELOG.md](CHANGELOG.md)。

原廠的 README 保留在 [README_upstream.md](README_upstream.md)，完整的參數、topic 與功能說明請見該文件。

## 前提

本 repo 適用環境為 ROS 2 Humble。

驅動需要 **librealsense v2.58.3**。先檢查環境裡已經裝了哪個版本：

```bash
pkg-config --modversion realsense2
dpkg -l | grep librealsense2
```

- 第一行顯示 `2.58.3`：已經從原始碼裝好這個版本（例如 container 的 image 裡已經裝好），可以直接往下。
- 第一行沒有輸出或版本不同：從原始碼編譯安裝 v2.58.3，步驟見 librealsense 的[安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation.md)。
- 第二行列出套件：那是用 apt 裝的版本（例如 `ros-humble-librealsense2`），和 v2.58.3 不同，可能跟原始碼安裝的版本衝突，建議移除。

使用 container 時，這兩行要在 container 裡執行，因為 librealsense 裝在 image 裡。

D435i 的韌體需為 **5.17.3.10 或更新**（librealsense v2.58.3 官方 release notes 的要求）。韌體版本可以用 `rs-enumerate-devices` 查看。

## 在 container 裡使用

如果你在 Docker container 裡編譯和執行本 repo，各步驟的執行位置如下：

| 步驟 | 在哪裡執行 |
|---|---|
| 取得原始碼 | 主機。clone 到會掛載進 container 的 workspace，例如 `~/amr_dev/ros2_ws/src` |
| 安裝相依套件 | container 裡。image 已經裝好相依套件時可以略過 |
| 編譯、執行 | container 裡 |

需要另一個終端機時，從主機進入同一個 container：

```bash
docker exec -it -u $(id -u) <container_name> bash
```

把 `<container_name>` 換成你的 container 名稱（`docker ps` 可以查到）。加上 `-u $(id -u)` 是用你自己的使用者進入，避免編出來的檔案屬於 root。

進入後，先 source ROS 2 和 workspace 才能使用 `ros2` 指令；image 已經設定好自動 source 時可以略過：

```bash
source /opt/ros/humble/setup.bash
source /path/to/ros2_ws/install/setup.bash
```

`/path/to/ros2_ws` 請換成 workspace 在 container 裡的實際路徑。

相機的 udev 規則要裝在主機上：udev 由主機管理，container 裡沒有作用。在主機上檢查：

```bash
ls /etc/udev/rules.d/ | grep realsense
```

沒有輸出時，照 librealsense [安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation.md)裡設定 udev 規則的步驟（`setup_udev_rules.sh`），在主機上安裝。

下面用到的 YAML 設定檔要放在 container 看得到的位置，也就是掛載進 container 的資料夾裡。例如掛載的是 `~/amr_dev` 時，可以放在 `~/amr_dev/config/`。

## 取得原始碼

```bash
mkdir -p ~/amr_dev/ros2_ws/src
cd ~/amr_dev/ros2_ws/src
git clone -b main https://github.com/adata-ai/realsense-ros.git
```

## 安裝相依套件（選做）

環境裡已經裝好相依套件時（例如 container 的 image 已經裝好）可以略過。否則用 rosdep 安裝，並跳過 librealsense2，避免 apt 再裝一份 SDK：

```bash
cd ~/amr_dev/ros2_ws
rosdep install --from-paths src --ignore-src -r -y --skip-keys=librealsense2
```

## 編譯

```bash
cd ~/amr_dev/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-up-to realsense2_camera
source install/setup.bash
```

## 執行

### 查相機序號

每顆相機用序號指定。列出目前接上的相機：

```bash
rs-enumerate-devices -s
```

一顆相機一次只能被一個程式開啟，請先關掉 `realsense-viewer` 和其他相機節點。

### 單顆相機

```bash
ros2 launch realsense2_camera rs_launch.py serial_no:=_<serial_number>
```

把 `<serial_number>` 換成上一步查到的序號。序號前面的 `_` 是為了讓它以字串傳入。topic 會出現在 `/camera/camera/` 底下，例如 `/camera/camera/color/image_raw`。

### 用 YAML 啟動兩顆相機

`rs_camera.launch.py` 會啟動 YAML 檔裡列出的每一顆相機。第一顆立刻啟動，之後每一顆延後 `camera_start_delay_sec` 秒，避免多顆相機同時在 USB 上初始化。

把下面的內容存成 `rs_camera.yaml`，填入你的相機序號：

```yaml
cameras:
  - name: 'front_stereo_camera'
    namespace: ''
    serial_no: "<front_camera_serial_number>"
    resolution:            # color stream
      width: 640
      height: 480
      fps: 6
    depth_resolution:      # depth stream
      width: 424
      height: 240
      fps: 6
    pointcloud__neon_.enable: true
    pointcloud__neon_.stream_filter: 2   # color the points from the color stream
    align_depth.enable: true
    enable_infra1: false
    enable_infra2: false
    enable_motion: false
    enable_accel: false    # both default to true on a camera with an IMU
    enable_gyro: false

  - name: 'rear_stereo_camera'
    namespace: ''
    serial_no: "<rear_camera_serial_number>"
    resolution:
      width: 640
      height: 480
      fps: 6
    depth_resolution:
      width: 424
      height: 240
      fps: 6
    pointcloud__neon_.enable: true       # for rear obstacle avoidance; false if not needed
    pointcloud__neon_.stream_filter: 2
    align_depth.enable: true
    enable_infra1: false
    enable_infra2: false
    enable_motion: true
    enable_accel: true     # IMU: accelerometer
    enable_gyro: true      # IMU: gyroscope
    accel_fps: 200         # Hz, independent of the image fps
    gyro_fps: 200
    unite_imu_method: 2    # publish both on a single imu topic
```

`name`、`namespace`、`serial_no`、`resolution`、`depth_resolution` 以外的欄位，會直接當成參數傳給相機節點；沒寫的參數則用相機節點自己的預設值。`enable_infra1`、`enable_infra2` 一定要設成 `false`，否則紅外線串流會用預設的解析度和幀率，跟深度串流一起開，結果收不到影像。

啟動兩顆相機。一定要指定 `config_file`，因為 launch 檔的預設路徑在你的機器上不存在：

```bash
ros2 launch realsense2_camera rs_camera.launch.py \
    config_file:=/path/to/rs_camera.yaml \
    camera_start_delay_sec:=5.0
```

`/path/to/rs_camera.yaml` 請換成你存放 `rs_camera.yaml` 的實際路徑，例如 `~/amr_dev/config/rs_camera.yaml`。`camera_start_delay_sec` 預設是 20 秒。

> **ARM 上的點雲參數：** 在 MIC-732 這類 arm64 電腦上，點雲參數叫 `pointcloud__neon_.*`，不是 `pointcloud.*`。寫成 `pointcloud.enable` 會被直接忽略，不會報錯，也不會發布點雲。在 x86 上則是 `pointcloud.*`。

上面的 YAML 裡，幾個可以依用途調整的設定：

- **後相機點雲**：前、後相機都開點雲，用於前方和後方的避障。後相機如果只用來看 AprilTag，不需要後方避障，可以把後相機的 `pointcloud__neon_.enable` 改成 `false`，節省運算資源。
- **點雲上色**：`pointcloud__neon_.stream_filter: 2` 用彩色影像替點雲上色。沒設時點雲沒有顏色。
- **IMU 頻率**：`accel_fps`、`gyro_fps` 指定加速度計和陀螺儀的頻率（Hz），和影像的 `fps` 無關。
- **前相機 IMU**：只有後相機開 IMU。`enable_accel`、`enable_gyro` 在相機節點的預設值是 `true`，所以前相機要明確設成 `false`，不能省略。

### 確認 topic

照上面的 YAML，主要的 topic 如下：

| Topic | 內容 |
|---|---|
| `/front_stereo_camera/color/image_raw` | 前相機彩色影像 |
| `/front_stereo_camera/depth/image_rect_raw` | 前相機深度影像 |
| `/front_stereo_camera/aligned_depth_to_color/image_raw` | 前相機對齊到彩色影像的深度 |
| `/front_stereo_camera/depth/color/points` | 前相機點雲 |
| `/rear_stereo_camera/color/image_raw` | 後相機彩色影像 |
| `/rear_stereo_camera/depth/image_rect_raw` | 後相機深度影像 |
| `/rear_stereo_camera/aligned_depth_to_color/image_raw` | 後相機對齊到彩色影像的深度 |
| `/rear_stereo_camera/depth/color/points` | 後相機點雲 |
| `/rear_stereo_camera/imu` | 後相機 IMU |

```bash
ros2 topic hz /front_stereo_camera/color/image_raw
```

### 預期結果

（待補：兩顆相機都啟動後的 launch 輸出。）

（待補：RViz 截圖，含彩色影像、深度影像與點雲。）
