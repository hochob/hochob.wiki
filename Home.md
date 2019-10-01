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
$ docker run --privileged -it --name applications-shopper-gaze-monitor-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev xe1gyq/shopper-gaze-monitor-cpp
```

```sh
$ docker run --privileged -it --rm --name applications-shopper-mood-monitor-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -e DEVICE=gpu xe1gyq/shopper-mood-monitor-cpp
```

```sh
$ docker run --privileged -it --rm --name applications-restricted-zone-notifier-cpp --device /dev/dri:/dev/dri -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev -e DEVICE=cpu xe1gyq/restricted-zone-notifier-cpp
```

```sh
$ /home/user/parking-lot-counter-cpp/build/monitor -m=/home/user/Transportation/object_detection/pedestrian-and-vehicle/mobilenet-reduced-ssd/dldt/pedestrian-and-vehicle-detector-adas-0001.bin -c=/home/user/Transportation/object_detection/pedestrian-and-vehicle/mobilenet-reduced-ssd/dldt/pedestrian-and-vehicle-detector-adas-0001.xml -b=2 -t=0 -i=/home/user/video/MVI_0005.MP4
```