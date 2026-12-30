# realsense-ros

AMR 上 Intel RealSense D435i 深度相機的 ROS 2 驅動。本 repo fork 自 [realsenseai/realsense-ros](https://github.com/realsenseai/realsense-ros) 4.58.3，修改內容見 [CHANGELOG.md](CHANGELOG.md)。

原廠的 README 保留在 [README_upstream.md](README_upstream.md)，完整的參數、topic 與功能說明請見該文件。

## 已驗證環境

| 項目 | 版本 |
|---|---|
| 主機 | 研華 MIC-732（arm64） |
| BSP | JetPack 6.2（L4T 36.4.3，kernel `5.15.148-tegra`） |
| 主機 kernel patch | `uvcvideo` `1.1.1-realsense` |
| container 系統 | Ubuntu 22.04 |
| container ROS 2 | Humble |
| container librealsense | v2.58.3，V4L2 後端 |
| 相機 | Intel RealSense D435i ×2，USB 3，韌體 5.17.3.10 |

以上是我們實際編譯、執行並確認過 topic 的環境，驗證日期為 2026-12-29。文件內容以這個環境的實測結果為準；其他硬體、BSP、ROS 2 版本或參數組合沒有驗證過，使用前請自行測試。

## 主機需求

相機需要主機上的 kernel patch 和 udev 規則。kernel 和 udev 由主機管理，在 container 裡安裝沒有作用，所以這一節都在**主機上**執行。**開發版 AMR 交付時兩項都已經裝好，確認即可**；其他主機，或重刷 BSP 之後，要自己安裝。

### kernel patch

librealsense 使用 **V4L2 後端**，也就是編譯時的預設值。它透過主機的 kernel 驅動存取相機，所以主機的 kernel 要有 RealSense patch。檢查：

```bash
modinfo -F version uvcvideo
```

- 顯示 `1.1.1-realsense`：已經裝好，**不用再做**。
- 沒有 `-realsense`：還沒裝。相機仍然偵測得到，但 IMU 和影像的 metadata 可能讀不到。安裝步驟見 librealsense 的 [Jetson 安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation_jetson.md)，使用其中的 `patch-realsense-ubuntu-L4T.sh`。

### udev 規則

```bash
ls /etc/udev/rules.d/ | grep realsense
```

- 有 `99-realsense-libusb.rules`：已經裝好，**不用再做**。
- 沒有：還沒裝。照 librealsense [安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation.md)裡設定 udev 規則的步驟（`setup_udev_rules.sh`）安裝。

## 執行環境

除了[主機需求](#主機需求)和[備份設定檔](#備份設定檔)，以下指令都在 **container 裡**執行。container 的建立和進入方式見 [amr_dev_docker](https://github.com/adata-ai/amr_dev_docker) 的 README（本文件稱為 `docker` repo），進入後會自動 source ROS 2 和 workspace。clone 時請把資料夾改名成 `docker`：

```bash
git clone -b main https://github.com/adata-ai/amr_dev_docker.git ~/amr_dev/docker
```

已經照 `docker` repo 的 README 做到編譯完成時，直接從[執行](#執行)開始。標示「（選做）」的步驟預設收起來，符合說明的情況時才需要展開。

## 取得原始碼

`~/amr_dev` 是本專案的目錄名稱，由下面的第一個指令建立，裡面的 `ros2_ws` 是 ROS 2 workspace。本文件的原始碼、編譯、設定檔和 container 掛載路徑都以這個目錄為基準；要用別的名稱或位置時，這些路徑都要一起改。

```bash
mkdir -p ~/amr_dev/ros2_ws/src
cd ~/amr_dev/ros2_ws/src
git clone -b main https://github.com/adata-ai/realsense-ros.git
```

## 安裝相依套件

### librealsense

驅動需要 **librealsense v2.58.3**。先檢查已經裝了哪個版本：

```bash
pkg-config --modversion realsense2
dpkg -l | grep librealsense2
```

- 第一行顯示 `2.58.3`，第二行沒有輸出：已經從原始碼裝好，可以直接往下。
- 第一行沒有輸出或版本不同：先確認指令是在 container 裡執行，不是在主機上。確定沒有安裝時，從原始碼編譯安裝 v2.58.3，步驟見 librealsense 的[安裝說明](https://github.com/realsenseai/librealsense/blob/v2.58.3/doc/installation.md)。
- 第二行列出套件：那是用 apt 裝的另一份 SDK（例如 `ros-humble-librealsense2`），可能跟原始碼安裝的那份衝突，建議移除。

### 其他相依套件

`docker` repo 的 image 已經裝好相依套件，**不用再做**。編譯時出現缺少套件的錯誤才需要。

<details>
<summary>（選做）展開安裝步驟</summary>

用 rosdep 安裝，需要連網：

```bash
cd ~/amr_dev/ros2_ws
sudo apt-get update
rosdep update
rosdep install --from-paths src/realsense-ros --ignore-src -r -y --skip-keys=librealsense2
```

`--skip-keys=librealsense2` 不能省略，否則 apt 會再裝一份 SDK，可能和原始碼安裝的那份衝突。

</details>

## 編譯

```bash
cd ~/amr_dev/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

這會編譯 workspace 裡的所有套件。最後的 `Summary` 沒有 `failed` 或 `aborted` 就是成功；出現 `packages had stderr output` 是編譯警告，不影響使用。

## 執行

### 查相機序號

每顆相機用序號指定。列出目前接上的相機，以及它們的序號和韌體版本：

```bash
rs-enumerate-devices -s
```

韌體需為 **5.17.3.10 或更新**（librealsense v2.58.3 官方 release notes 的要求）。

一顆相機一次只能被一個程式開啟，請先關掉 `realsense-viewer` 和其他相機節點。

這時還不用填 `rs_camera.yaml`，序號是從相機本身讀出來的。先把列出的序號記下來：base 車型兩顆，nurse 車型多一顆上層相機，共三顆。

### 分辨前、後、上層相機

清單看不出每個序號裝在哪裡，要各別啟動來看畫面。已經知道的話，**不用再做**。

<details>
<summary>（選做）展開分辨步驟</summary>

1. 挑其中一個序號，單獨啟動那顆相機。這個指令不會讀 `rs_camera.yaml`：

   ```bash
   ros2 launch realsense2_camera rs_launch.py serial_no:=_<serial_number>
   ```

   把 `<serial_number>` 換成剛才查到的序號，前面的 `_` 要保留，它是為了讓序號以字串傳入。

2. 開另一個終端機，啟動 RViz：

   ```bash
   rviz2
   ```

   按 **Add**，在 **By display type** 選 **Image**，把 **Topic** 選成 `/camera/camera/color/image_raw`，用手輪流遮住每顆相機的鏡頭，畫面變暗的那一顆就是這個序號。nurse 的前相機和上層相機都朝車前，只看方向分不出來。

3. 記下這個序號的位置，在兩個終端機按 Ctrl-C 停掉，再換下一個序號。

</details>

### 用 YAML 啟動全部相機

`rs_camera.launch.py` 會啟動 YAML 檔裡列出的每一顆相機。第一顆立刻啟動，之後每一顆都比前一顆晚 `camera_start_delay_sec` 秒，避免多顆相機同時在 USB 上初始化。

設定檔是本 repo 的 `realsense2_camera/config/rs_camera.yaml`，前、後相機的內容如下。使用前，先把兩個 `serial_no` 換成上面查到的前、後相機序號，保留引號：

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

nurse 車型的上層相機 `top_stereo_camera` 寫在檔案最後，預設是註解。使用時把整段開頭的 `# ` 刪掉，讓 `- name` 和前兩顆對齊，再填入序號。設定和前相機相同。base 車型不用改。

`name`、`namespace`、`serial_no`、`resolution`、`depth_resolution` 以外的欄位，會直接當成參數傳給相機節點；沒寫的參數則用相機節點自己的預設值。`enable_infra1`、`enable_infra2` 一定要設成 `false`，否則紅外線串流會用預設的解析度和幀率，跟深度串流一起開，結果收不到影像。

上面的 YAML 裡，幾個可以依用途調整的設定：

- **點雲參數的名稱**：在 MIC-732（arm64）上要寫 `pointcloud__neon_.*`，不是原廠文件的 `pointcloud.*`，否則會被忽略，沒有點雲也不會報錯。
- **後相機點雲**：前、後相機都開點雲，用於前方和後方的避障。後相機如果只用來看 AprilTag，不需要後方避障，可以把後相機的 `pointcloud__neon_.enable` 改成 `false`，節省運算資源。
- **點雲上色**：`pointcloud__neon_.stream_filter: 2` 用彩色影像替點雲上色。沒設時點雲沒有顏色。
- **IMU 頻率**：`accel_fps`、`gyro_fps` 指定加速度計和陀螺儀的頻率（Hz），和影像的 `fps` 無關。
- **前相機 IMU**：只有後相機開 IMU。`enable_accel`、`enable_gyro` 在相機節點的預設值是 `true`，所以前相機要明確設成 `false`，不能省略。

啟動相機，預設會讀上面的 `rs_camera.yaml`：

```bash
ros2 launch realsense2_camera rs_camera.launch.py
```

照本文件用 `--symlink-install` 編譯時，改完 `rs_camera.yaml` 重新 launch 就生效，不用重新編譯。

要用別的設定檔時，用 `config_file` 指定，例如 `config_file:=$HOME/amr_dev/my_camera.yaml`。這裡不能用 `~`，接在 `:=` 後面的 `~` 不會展開成家目錄。

每顆相機比前一顆晚 5 秒啟動，避免互相干擾：第二顆在第 5 秒，第三顆在第 10 秒。這是 `camera_start_delay_sec` 的預設值，在 MIC-732 上用三顆相機連續重啟 8 次、冷開機 3 次都正常。相機啟動時當掉的話，把間隔加長，例如 `camera_start_delay_sec:=20.0`。

### 啟動後的輸出

**啟動的終端機**裡，每顆相機都會印出 `RealSense Node Is Up!`（以下是兩顆相機的節錄，序號以 `<...>` 代替）：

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

### 確認 topic

全部出現 `RealSense Node Is Up!` 之後，驅動保持執行，**開另一個終端機**確認。照上面的 YAML，主要的 topic 如下：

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

nurse 的上層相機有同樣的彩色、深度、對齊深度和點雲 topic，名稱開頭是 `/top_stereo_camera`。

```bash
ros2 topic hz /front_stereo_camera/color/image_raw
```

> **輸出範例（不用輸入）**
>
> ```text
> average rate: 5.686
> ```

設定是 6 Hz，量到的彩色影像和點雲頻率通常會略低。這兩種資料每筆約 700–900 KB，`ros2 topic hz` 用 best effort 接收，傳輸時會漏掉幾筆，不是相機掉幀。需要每一張都收到時，subscriber 的 QoS 改用 reliable。

### 用 RViz 查看

開另一個終端機，啟動 RViz：

```bash
rviz2
```

要同時看全部相機和車體，先啟動 [amr_description](https://github.com/adata-ai/amr_description)，再把 **Fixed Frame** 設成 `base_link`。

只看單顆相機時，把 **Fixed Frame** 設成該相機的 frame（例如 `front_stereo_camera_link`），按 **Add**，在 **By display type** 選 **PointCloud2**，再把它的 **Topic** 選成該相機的 `depth/color/points`，會看到用彩色影像上色的點雲。

前相機的點雲，左下角是彩色影像（Fixed Frame：`front_stereo_camera_link`）：

![前相機的點雲](rviz_front_camera.png)

後相機的點雲，左下角是彩色影像（Fixed Frame：`rear_stereo_camera_link`）：

![後相機的點雲](rviz_rear_camera.png)

## 備份設定檔

repo 裡的相機序號是空的，填好的序號只存在這台機器上。填好後請備份到 workspace 以外的地方，重新 clone 後才能還原：

```bash
mkdir -p ~/amr_dev_config_backup
cp ~/amr_dev/ros2_ws/src/realsense-ros/realsense2_camera/config/rs_camera.yaml ~/amr_dev_config_backup/
```

重新 clone 後還原：

```bash
cp ~/amr_dev_config_backup/rs_camera.yaml ~/amr_dev/ros2_ws/src/realsense-ros/realsense2_camera/config/rs_camera.yaml
```

重新 clone 之後請直接還原，不要先備份，否則空的範本會蓋掉備份。備份和還原都在**主機上**執行，放在 container 裡的話，移除 container 時會一起消失。

要更新程式時，在本 repo 裡執行 `git pull` 就好，改過的設定會保留。如果出現 `Your local changes to the following files would be overwritten by merge`，代表 repo 也改了同一個檔案：先備份，再比對兩邊的差異後手動合併。

## 疑難排解

| 症狀 | 處理方式 |
|---|---|
| 找不到相機，或主機沒有 `/dev/video*` | 先關掉其他使用相機的程式，再重新插拔相機，仍然沒有就重開機 |
| 相機被占用 | 可能是之前沒按 Ctrl-C 就關掉視窗，驅動還在執行，或有其他 container 正在使用。先停掉它們，也可以在主機上執行 `docker restart <container_name>` 清掉殘留的程式 |
| 某顆相機沒有出現 `RealSense Node Is Up!` | 確認 `serial_no` 已經填好，而且和 `rs-enumerate-devices -s` 列出的相同。序號正確時，按 Ctrl-C 停掉，再重新 launch |
| 有影像，但沒有 IMU | 檢查主機的 kernel patch，見「主機需求」 |
| 找不到 yaml（`No such file or directory`） | 接在 `:=` 後面的路徑不能用 `~`，要寫成 `$HOME`，並確認檔案存在 |
| RViz 開了，但沒有畫面或點雲 | **Fixed Frame** 還是 `map`，要改成 `front_stereo_camera_link` 或 `rear_stereo_camera_link` |

## 已知限制

- 只驗證過兩顆（base）和三顆（nurse）D435i，以及上面 `rs_camera.yaml` 的解析度與幀率。提高設定值會增加 USB 頻寬和運算量，請自行測試。
- 按 Ctrl-C 停止時，可能出現 `failed to terminate '5' seconds after receiving 'SIGINT'` 和 `process has died`，不影響下次啟動。
- 同一顆相機一次只能由一個程式使用。

## 授權

Apache License 2.0，條款見 [LICENSE](LICENSE)。

本軟體依授權條款以「現狀」提供，不附帶任何擔保。用在實際的機器人上之前，請自行評估並測試安全性。
