Welcome to Hochob Wiki!

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ xhost +SI:localuser:root
localuser:root being added to access control list
user@workstation:~$ xhost
access control enabled, only authorized clients can connect
SI:localuser:root
SI:localuser:user
```

```sh
user@workstation:~$ git clone https://github.com/hochob/hochob.git
```

```sh
user@workstation:~$ cd hochob
```

```sh
user@workstation:~/hochob$ docker-compose build
```

```sh
$ cd ~/hochob/homeassistant/
$ git clone https://github.com/hochob/www.git
```

```sh
$ mkdir ~/hochob/media/
$ cd ~/hochob/media/
$ git clone https://github.com/hochob/Amikoo.git
$ git clone https://github.com/hochob/Briko.git
$ git clone https://github.com/hochob/CarasYGestos.git
$ git clone https://github.com/hochob/DiaDeMuertos.git
$ git clone https://github.com/hochob/Drones.git
$ git clone https://github.com/hochob/Intel.git
$ git clone https://github.com/hochob/IntelGuadalajara.git
$ git clone https://github.com/hochob/Loteria.git
$ git clone https://github.com/hochob/LoteriaMexicana.git
$ git clone https://github.com/hochob/Navidad.git
$ git clone https://github.com/hochob/Papirolas.git
$ git clone https://github.com/hochob/Unidos.git
$ git clone https://github.com/hochob/VisitorsCenter.git
```

## Computer Vision

```sh
$ docker build -t xe1gyq/restricted-zone-notifier-cpp -f Dockerfile.restricted-zone-notifier-cpp .
```

```sh
$ docker run --privileged -it --rm --name applications-restricted-zone-notifier-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -e TARGET=cpu -e DEVICE=1 xe1gyq/restricted-zone-notifier-cpp
```

```sh
$ docker build -t xe1gyq/shopper-gaze-monitor-cpp -f Dockerfile.shopper-gaze-monitor-cpp .
```

```sh
$ docker run --privileged -it --rm --name applications-shopper-gaze-monitor-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -e TARGET=cpu -e DEVICE=1 xe1gyq/shopper-gaze-monitor-cpp
```

```sh
$ docker build -t xe1gyq/shopper-mood-monitor-cpp -f Dockerfile.shopper-mood-monitor-cpp .
```

```sh
$ docker run --privileged -it --rm --name applications-shopper-mood-monitor-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -e TARGET=cpu -e DEVICE=1 xe1gyq/shopper-mood-monitor-cpp
```

```sh
$ docker build -t xe1gyq/parking-lot-counter-cpp -f Dockerfile.parking-lot-counter-cpp .
```

```sh
$ docker run --privileged -it --rm --name applications-parking-lot-counter-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -v /home/user/ich/iikim/openvino/parking-lot-counter-cpp/video/:/home/user/video/ -e TARGET=cpu -e VIDEO=/home/user/video/MVI_0005.MP4 xe1gyq/parking-lot-counter-cpp -e ENTRANCE=b
```

```sh
$ ffmpeg -i video/VID_20190926_144239339_HDR.mp4 -c:v libx264 -s 1080x720 -preset slow -crf 22 -c:a copy video/output.mp4
```