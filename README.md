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
  --terrain-preset g1_stairs_platform

### 运行下面的命令
uv run play Mjlab-Tracking-Flat-Unitree-G1 \
  --checkpoint-file /home/eiri001/clling/tool/tap/logs/rsl_rl/g1_tracking/2026-06-21_03-58-31/model_29999.pt \
  --motion-file /home/eiri001/clling/tool/tap/artifacts/lafan_walk1_001:v0/motion.npz \
  --terrain-preset g1_stairs_platform \
  --viewer viser

### 