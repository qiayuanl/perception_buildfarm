```bash
echo "deb [trusted=yes] https://github.com/qiayuanl/perception_buildfarm/raw/noble-jazzy-amd64/ ./" | sudo tee /etc/apt/sources.list.d/qiayuanl_perception_buildfarm.list
echo "yaml https://github.com/qiayuanl/perception_buildfarm/raw/noble-jazzy-amd64/local.yaml jazzy" | sudo tee /etc/ros/rosdep/sources.list.d/1-qiayuanl_perception_buildfarm.list
```
