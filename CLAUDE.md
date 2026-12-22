# CLAUDE.md

Sonar Context (ICRA 2023): place recognition for forward-looking imaging sonar. One polar sonar image becomes a
patch-maximum descriptor (Sonar Context) and a ring-mean polar key; loops are found by a k-d tree on the keys and
a shifted column-cosine distance. No network, no training, no GPU. Upstream's own agent guide is `AGENTS.md`.

## Layout

- `python/sonar_context/`, `cpp/`: the version 2 library (Python and C++17/Eigen, same results).
- `applications/slam/`: SLAM back-end (GTSAM iSAM2, dense phase correlation) with ROS 1 and ROS 2 nodes;
  odometry from DISO (submodule, ROS 1).
- `applications/multi-session-slam/`, `applications/multi-robot-slam/`.
- Tag `v1.0.0`: the code of the ICRA 2023 paper (`generation/img2scpk.py`, `place_recognition/main.py`).

## Build and test

```bash
pip install -e . pytest && pytest -q python/tests
cmake -S cpp -B cpp/build && cmake --build cpp/build -j3 && cpp/build/test_sonar_context
```

## Docker (added for the replication)

- `docker/Dockerfile.demo`: CPU, no ROS. Runs the C++ and Python tests and `docker/demo_holoocean.py`, which compares
  the v1.0.0 code and the version 2 package with Fig. 4 of the paper on the authors' HoloOcean sample
  (`docker/fetch_holoocean.py`, about 60 MB from the README's Google Drive folder).
- `docker/aracati_extract.py` (inside the image of the upstream `docker/Dockerfile.slam`) and `docker/aracati_pr.py`
  (inside the demo image): precision-recall on Aracati 2017 (9.7 GB bag).
- The SLAM itself runs with the upstream `docker/Dockerfile.slam` and `aracati2017.launch`; clone the submodules first.
