# CLAUDE.md

## What this is
InGVIO (Liu, Jiang, Wang, RA-L 2023): an invariant (right-invariant, extended-pose) EKF fusing
monocular or stereo camera features, IMU and raw GNSS pseudorange/Doppler measurements.
Key-frame marginalization, MSCKF-style visual updates (no SLAM features by default), and a
batch GNSS-VIO aligner that estimates the ENU anchor and yaw offset before GNSS updates begin.
The repository is the `src/` folder of a ROS 1 (Noetic) catkin workspace.

## Packages
- `camera_model/` - camera models (pinhole, MEI) from VINS.
- `feature_tracker/` - `mono_tracker` / `stereo_tracker` nodes (KLT), publish `MonoFrame`/`StereoFrame` msgs.
- `gnss_comm/` - vendored copy of HKUST gnss_comm (GNSS msgs, ephemeris, SPP); needs glog.
- `ingvio_estimator/` - the filter (`ingvio` node, `src/IngvioFilter.cpp` entry; `GvioAligner`,
  `GnssUpdate`, `KeyframeUpdate`, `SwMargUpdate`, `StateManager`...). Needs SuiteSparse (SPQR) and OpenCV.
  Also builds gtest unit tests (`test_*`).
- `config/sportsfield` (GVINS datasets) and `config/fw_zed2i_f9p` (authors' fixed-wing data).
  The `ingvio_*.yaml` files hard-code `/home/lcw/VIO/ws_ingvio/src/...` camera config paths.

## Build
```
mkdir -p ~/ws/src && cp -r . ~/ws/src/InGVIO && cd ~/ws && catkin_make -DCMAKE_BUILD_TYPE=Release
```
Deps: ROS Noetic (roscpp, cv_bridge, image_transport, tf, tf_conversions, eigen_conversions,
nav_msgs, message_filters), Eigen3, SuiteSparse, glog, Boost, OpenCV 4.

## Run
`roslaunch ingvio_estimator ingvio_{mono,stereo}_{sf,fw}.launch` (starts tracker + filter + RViz),
then `rosbag play sports_field.bag`. Outputs on `/ingvio_estimator/`: `pose_w`/`path_w` (filter),
`pose_gt` (RTK `/ublox_driver/receiver_lla` transformed into the GVIO world frame after alignment),
`pose_spp` (single point positioning). GNSS/IMU time sync uses wall time (`ros::Time::now()`), so play
bags in real time without `--clock`.

## Docker (replication)
- `Dockerfile` (ros:noetic-ros-base-focal) builds the workspace in `/ws`; symlinks
  `/home/lcw/VIO/ws_ingvio/src -> /ws/src/InGVIO` so the upstream configs work unchanged.
- `docker/fetch_sample.sh` - HTTP range download of the first 1.9 GB of GVINS `sports_field.bag` (22 GB).
- `docker/run_demo.bash` (default CMD) - reindexes the truncated bag if needed, starts roscore,
  `docker/ingvio_headless.launch` (no RViz) and `docker/evaluate.py`, plays the bag, then prints
  GNSS alignment info, ATE vs. RTK, SPP RMSE and `[demo] RESULT: PASS|FAIL`. Env: MODE, RATE, DURATION, BAG, OUT_DIR.
```
docker build -t osrr/changwuliu__ingvio:demo .
docker run --rm --name osrr_ingvio -e ROS_MASTER_URI=http://localhost:11393 -v $DATA:/data osrr/changwuliu__ingvio:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/changwuliu__ingvio:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/changwuliu__ingvio:demo osrr/changwuliu__ingvio:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
