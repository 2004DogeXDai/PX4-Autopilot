# 多机器人Gazebo仿真环境启动说明（rl_sar狗+PX4无人机）

## 前置准备（首次配置）

1. 初始化PX4子模块和Gazebo依赖（只需做一次）：

   ```bash
   cd /home/dai/PX4-Autopilot
   git submodule update --init --recursive
   source /opt/ros/noetic/setup.bash
   source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
   ```

---

## 启动流程

### 终端1：编译并启动“狗+Gazebo世界”

```bash
cd /home/dai/PX4-Autopilot/workplace/rl_sar

# 如遇catkin_make/catkin build混用问题，先清理
rm -rf build devel

# 强制清理残留仿真进程和模型（可选）
pkill -9 gazebo
pkill -9 gzserver
pkill -9 gzclient
pkill -9 roslaunch
rm -rf ~/.gazebo/models/*
rm -rf ~/.gazebo/log/*
sleep 1

# 编译rl_sar（如已编译可跳过）
./build.sh

# 加载ROS和PX4仿真环境变量
source devel/setup.bash
source /home/dai/PX4-Autopilot/Tools/setup_gazebo.bash /home/dai/PX4-Autopilot /home/dai/PX4-Autopilot/build/px4_sitl_default

# 启动狗的Gazebo仿真世界
roslaunch rl_sar gazebo.launch rname:=go2w
```

---

### 终端2：启动PX4 SITL（iris无人机）

```bash
cd /home/dai/PX4-Autopilot/workplace/rl_sar
source devel/setup.bash
source /home/dai/PX4-Autopilot/Tools/setup_gazebo.bash /home/dai/PX4-Autopilot /home/dai/PX4-Autopilot/build/px4_sitl_default

cd /home/dai/PX4-Autopilot
PX4_SIM_MODEL=iris ./build/px4_sitl_default/bin/px4 ./ROMFS/px4fmu_common -s etc/init.d-posix/rcS
```

---

### 终端3：在狗的Gazebo世界中导入iris无人机

```bash
cd /home/dai/PX4-Autopilot/workplace/rl_sar
source devel/setup.bash
source /home/dai/PX4-Autopilot/Tools/setup_gazebo.bash /home/dai/PX4-Autopilot /home/dai/PX4-Autopilot/build/px4_sitl_default

rosrun gazebo_ros spawn_model \
  -sdf \
  -file /home/dai/PX4-Autopilot/Tools/sitl_gazebo/models/iris/iris.sdf \
  -model iris \
  -x 1 -y 1 -z 1
```

---

### 终端4：控制机器狗

```bash
cd /home/dai/PX4-Autopilot/workplace/rl_sar
source /opt/ros/noetic/setup.bash
source devel/setup.bash
rosrun rl_sar rl_sim
```

---

## 说明

- 每个终端都要先 `source devel/setup.bash`，涉及PX4模型/插件的终端还要 `source setup_gazebo.bash`。
- QGroundControl 可直接连接仿真无人机进行控制。
- 若需更改无人机初始位置，修改spawn_model命令的 `-x -y -z` 参数。
- 若遇模型加载异常，先清理 `~/.gazebo/models/*` 并重启Gazebo。

如有问题请反馈终端报错信息或QGC提示，便于进一步排查。
