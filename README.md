### 使用构建好的镜像去实现docker相关内容的运行

### docker ps确认构建的容器存在
docker exec -it mjlab bash

### 激活mjlab下面的虚拟环境
cd ../mjlab

### 如果只是单纯加载ref-motion的话
uv run play Mjlab-Tracking-Flat-Unitree-G1 \
  --agent zero \
  --no-terminations \
  --motion-file /workspace/project/artifacts/lafan_walk1_001:v0/motion.npz \
  --terrain-preset 

### 地形自适应 ref-motion（10s 片段 + Viser + 导出）
cd mjlab
uv run python scripts/clip_motion_npz.py \
  ../artifacts/lafan_walk1_001:v0/motion.npz \
  --duration 10 \
  --output ../artifacts/lafan_walk1_001:v0/motion_10s.npz

uv run play-adapt-motion Mjlab-Tracking-Flat-Unitree-G1 \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion_10s.npz \
  --terrain-preset g1_stairs_platform \
  --output ../artifacts/lafan_walk1_001:v0/motion_10s_terrain_adapted.npz \
  --viewer viser

### 复验 adapted npz（clearance 曲线）
uv run python -m mjlab.tasks.tracking.scripts.analyze_footfall \
  Mjlab-Tracking-Flat-Unitree-G1 \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion_10s_terrain_adapted.npz \
  --terrain-preset g1_stairs_platform \
  --ref-only \
  --output-dir logs/footfall_analysis/adapted_10s

### Mink 分脚 IK 地形 ref-motion 重算（Phase 1.5）
cd mjlab
uv sync --extra retarget

# 默认: landing-preview（touchdown 前 10 帧预查落点地形）、root_z=(L+R)/2、pelvis FrameTask；raycast 用脚实际 (x,y)
uv run mink-adapt \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion_10s.npz \
  --terrain-preset g1_stairs_platform \
  --output ../artifacts/lafan_walk1_001:v0/motion_10s_mink.npz \
  --meta-json logs/mink_adapt_meta.json

# 全长轨迹（约 4.3 分钟，离线 IK 需数分钟）
uv run mink-adapt \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion.npz \
  --terrain-preset g1_stairs_platform \
  --output ../artifacts/lafan_walk1_001:v0/motion_full_mink.npz \
  --meta-json logs/mink_adapt_full_meta.json

uv run play-mink-adapt Mjlab-Tracking-Flat-Unitree-G1 \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion_10s.npz \
  --mink-file ../artifacts/lafan_walk1_001:v0/motion_10s_mink.npz \
  --terrain-preset g1_stairs_platform \
  --viewer viser

uv run python -m mjlab.tasks.tracking.scripts.analyze_footfall \
  Mjlab-Tracking-Flat-Unitree-G1 \
  --motion-file ../artifacts/lafan_walk1_001:v0/motion_10s_mink.npz \
  --terrain-preset g1_stairs_platform \
  --ref-only \
  --output-dir logs/footfall_analysis/mink_10s


尝试进行了写入操作：
Module mujoco_warp._src.io bc8414b load on device 'cuda:0' took 1.49 ms  (cached)
[INFO] Ref-only mode: scanning 500/500 frames
[INFO] step_dt=0.0200s, duration≈10.0s
[INFO] Terrain seed: 0

[INFO] Wrote 500 rows to logs/footfall_analysis/mink_10s/footfall.csv
[INFO] Summary: logs/footfall_analysis/mink_10s/summary.json
+-------+--------+-------------+---------+-------------+-------------+---------+-------------+
| frame | time_s | L_terrain_z | L_ref_z | L_clearance | R_terrain_z | R_ref_z | R_clearance |
+-------+--------+-------------+---------+-------------+-------------+---------+-------------+
|   0   | 0.000  |    1.1095   |  0.0474 |   -1.0621   |    0.3770   |  0.0463 |   -0.3307   |
|   1   | 0.020  |    1.1097   |  0.0470 |   -1.0627   |    0.3762   |  0.0464 |   -0.3298   |
|   2   | 0.040  |    1.1098   |  0.0467 |   -1.0631   |    0.3754   |  0.0465 |   -0.3290   |
|   3   | 0.060  |    1.1096   |  0.0465 |   -1.0631   |    0.3749   |  0.0466 |   -0.3283   |
|   4   | 0.080  |    1.1093   |  0.0463 |   -1.0630   |    0.3745   |  0.0467 |   -0.3277   |
|   5   | 0.100  |    1.1090   |  0.0462 |   -1.0628   |    0.3741   |  0.0469 |   -0.3273   |
|   6   | 0.120  |    1.1087   |  0.0461 |   -1.0626   |    0.3739   |  0.0470 |   -0.3269   |
|   7   | 0.140  |    1.1085   |  0.0460 |   -1.0624   |    0.3736   |  0.0470 |   -0.3266   |
|   8   | 0.160  |    1.1083   |  0.0460 |   -1.0623   |    0.3733   |  0.0471 |   -0.3262   |
|   9   | 0.180  |    1.1081   |  0.0459 |   -1.0622   |    0.3730   |  0.0471 |   -0.3259   |
|  495  | 9.900  |    0.0000   |  0.0521 |    0.0521   |    0.0000   |  0.0895 |    0.0895   |
|  496  | 9.920  |    0.0000   |  0.0520 |    0.0520   |    0.0000   |  0.0901 |    0.0901   |
|  497  | 9.940  |    0.0000   |  0.0520 |    0.0520   |    0.0000   |  0.0907 |    0.0907   |
|  498  | 9.960  |    0.0000   |  0.0520 |    0.0520   |    0.0000   |  0.0912 |    0.0912   |
|  499  | 9.980  |    0.0000   |  0.0519 |    0.0519   |    0.0000   |  0.0918 |    0.0918   |
+-------+--------+-------------+---------+-------------+-------------+---------+-------------+
[INFO] Plots saved to logs/footfall_analysis/mink_10s/footfall_plots.png
(mjlab) root@5090:/workspace/project/mjlab# 

### 运行下面的命令
uv run play Mjlab-Tracking-Flat-Unitree-G1 \
  --checkpoint-file /home/eiri001/clling/tool/tap/logs/rsl_rl/g1_tracking/2026-06-21_03-58-31/model_29999.pt \
  --motion-file /home/eiri001/clling/tool/tap/artifacts/lafan_walk1_001:v0/motion.npz \
  --terrain-preset g1_stairs_platform \
  --viewer viser

### 