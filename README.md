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

在 MIC-732 上，librealsense 使用 **V4L2 後端**（從原始碼編譯時設定 `-DFORCE_RSUSB_BACKEND=false`，也是預設值），透過 kernel 驅動存取相機，所以 kernel 要先打 RealSense patch。檢查：

```bash
modinfo -F version uvcvideo
```

- 顯示 `1.1.1-realsense`：已經裝好。
- 沒有 `-realsense`：還沒裝。相機仍然偵測得到，但讀不到 IMU 和影像的 metadata。安裝步驟見 librealsense 的 [Jetson 安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation_jetson.md)，使用其中的 `patch-realsense-ubuntu-L4T.sh`。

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
docker exec -it <container_name> bash
```

把 `<container_name>` 換成你的 container 名稱（`docker ps` 可以查到）。container 用 root 執行時，編譯產生的 `build/`、`install/`、`log/` 在主機上會屬於 root，要用 `sudo` 才能刪。

進入後，先 source ROS 2 和 workspace 才能使用 `ros2` 指令；image 已經設定好自動 source 時可以略過：

```bash
source /opt/ros/humble/setup.bash
source /path/to/ros2_ws/install/setup.bash
```

`/path/to/ros2_ws` 請換成 workspace 在 container 裡的實際路徑。

kernel patch 和相機的 udev 規則都要裝在主機上，因為 kernel 和 udev 由主機管理，在 container 裡安裝沒有作用。`modinfo` 也要在主機上執行。檢查 udev 規則：

```bash
ls /etc/udev/rules.d/ | grep realsense
```

沒有輸出時，照 librealsense [安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation.md)裡設定 udev 規則的步驟（`setup_udev_rules.sh`），在主機上安裝。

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
colcon build --symlink-install --packages-up-to realsense2_camera
source install/setup.bash
```

## 執行

### 查相機序號

每顆相機用序號指定。列出目前接上的相機：

```bash
rs-enumerate-devices -s
```

一顆相機一次只能被一個程式開啟，請先關掉 `realsense-viewer` 和其他相機節點。

接了兩顆相機時，清單看不出哪個序號是前、哪個是後。用下一節的指令啟動其中一個序號，在 RViz 按 **Add**，在 **By display type** 選 **Image**，把 **Topic** 選成它的彩色影像，看拍的是車前還是車後，就能分辨。

### 單顆相機

```bash
ros2 launch realsense2_camera rs_launch.py serial_no:=_<serial_number>
```

把 `<serial_number>` 換成上一步查到的序號。序號前面的 `_` 是為了讓它以字串傳入。topic 會出現在 `/camera/camera/` 底下，例如 `/camera/camera/color/image_raw`。

### 用 YAML 啟動兩顆相機

`rs_camera.launch.py` 會啟動 YAML 檔裡列出的每一顆相機。第一顆立刻啟動，之後每一顆延後 `camera_start_delay_sec` 秒，避免多顆相機同時在 USB 上初始化。

設定檔是本 repo 的 `realsense2_camera/config/rs_camera.yaml`，內容如下。使用前，先把兩個 `serial_no` 換成你的相機序號，保留引號：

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
    config_file:=$HOME/amr_dev/ros2_ws/src/realsense-ros/realsense2_camera/config/rs_camera.yaml
```

repo 放在別的位置時，請改成實際路徑。這裡不能用 `~`，接在 `:=` 後面的 `~` 不會展開成家目錄。改完 `rs_camera.yaml` 重新 launch 就生效，不用重新編譯。

第二顆相機預設會晚 20 秒啟動。可以用 `camera_start_delay_sec:=<seconds>` 調整，但不要太短：前相機約需 7 秒才會就緒，還沒就緒就啟動第二顆，可能互相干擾。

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

> **輸出範例（不用輸入）**
>
> ```text
> average rate: 5.686
> ```

設定是 6 Hz，量到的彩色影像和點雲頻率通常會略低。這兩種資料每筆約 700–900 KB，`ros2 topic hz` 用 best effort 接收，傳輸時會漏掉幾筆，不是相機掉幀。需要每一張都收到時，subscriber 的 QoS 改用 reliable。

### 預期結果

兩顆相機都會印出 `RealSense Node Is Up!`，第二顆在第一顆之後 20 秒才啟動（節錄，序號以 `<...>` 代替）：

> **輸出範例（不用輸入）**
>
> ```text
> [front_stereo_camera]: RealSense ROS v4.58.3
> [front_stereo_camera]: Built with LibRealSense v2.58.3
> [front_stereo_camera]: Running with LibRealSense v2.58.3
> [front_stereo_camera]: Device USB type: 3.2
> [front_stereo_camera]: Device Serial No: <front_camera_serial_number>
> [front_stereo_camera]: Device FW version: 5.17.3.10
> [front_stereo_camera]: Open profile: stream_type: Depth(0), Format: Z16, Width: 424, Height: 240, FPS: 6
> [front_stereo_camera]: Open profile: stream_type: Color(0), Format: RGB8, Width: 640, Height: 480, FPS: 6
> [front_stereo_camera]: RealSense Node Is Up!
> [RealSense] starting rear_stereo_camera after USB settling
> [rear_stereo_camera]: Device USB type: 3.2
> [rear_stereo_camera]: Device Serial No: <rear_camera_serial_number>
> [rear_stereo_camera]: Open profile: stream_type: Depth(0), Format: Z16, Width: 424, Height: 240, FPS: 6
> [rear_stereo_camera]: Open profile: stream_type: Color(0), Format: RGB8, Width: 640, Height: 480, FPS: 6
> [rear_stereo_camera]: Open profile: stream_type: Accel(0)Format: MOTION_XYZ32F, FPS: 200
> [rear_stereo_camera]: Open profile: stream_type: Gyro(0)Format: MOTION_XYZ32F, FPS: 200
> [rear_stereo_camera]: RealSense Node Is Up!
> ```

- `Device USB type` 要是 `3.x`。顯示 `2.1` 代表接到 USB 2，請換連接埠或線材。
- 每顆相機啟動時會出現 `No valid configuration file found` 和 `re-enable the stream for the change to take effect`，開 IMU 的相機還會出現 `IMU Calibration is not available`。這些警告在實測時都有出現，影像和 IMU 仍正常發布。

在 RViz 加入 **PointCloud2**，**Topic** 選該相機的 `depth/color/points`，會看到用彩色影像上色的點雲。

前相機的點雲，左下角是彩色影像（Fixed Frame：`front_stereo_camera_link`）：

![前相機的點雲](rviz_front_camera.png)

後相機的點雲，左下角是彩色影像（Fixed Frame：`rear_stereo_camera_link`）：

![後相機的點雲](rviz_rear_camera.png)
