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

```sh
$ ffmpeg -i video/VID_20190926_144239339_HDR.mp4 -c:v libx264 -s 1080x720 -preset slow -crf 22 -c:a copy video/output.mp4
```

```sh
user@demo:~/hochob$ git merge openmind
Updating a37dcea..86dc65c
Fast-forward
 applications/openmind/robotina.sh                                                          | 195 ++++++++++++++++++++++
 applications/openvino/demos.yaml                                                           | 108 +++++++++++++
 applications/openvino/parking-lot-counter-cpp/Dockerfile.parking-lot-counter-cpp           |  53 ++++++
 applications/openvino/parking-lot-counter-cpp/main.cpp                                     | 758 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 applications/openvino/parking-lot-counter-cpp/main.sh                                      |  46 ++++++
 applications/openvino/restricted-zone-notifier-cpp/Dockerfile.restricted-zone-notifier-cpp |  51 ++++++
 applications/openvino/restricted-zone-notifier-cpp/main.sh                                 |  45 ++++++
 applications/openvino/shopper-gaze-monitor-cpp/Dockerfile.shopper-gaze-monitor-cpp         |  52 ++++++
 applications/openvino/shopper-gaze-monitor-cpp/main.sh                                     |  47 ++++++
 applications/openvino/shopper-mood-monitor-cpp/Dockerfile.shopper-mood-monitor-cpp         |  51 ++++++
 applications/openvino/shopper-mood-monitor-cpp/main.sh                                     |  48 ++++++
 applications/techie/toyota.sh                                                              |  30 ++++
 config/homeassistant/Dockerfile.homeassistant                                              |  27 ++--
 docker-compose.yml                                                                         |  14 +-
 homeassistant/components/scripts/openvino_demos.yaml                                       |  30 ++++
 homeassistant/components/scripts/robotina.yaml                                             |  63 ++++++++
 homeassistant/components/scripts/techie.yaml                                               |   5 +
 homeassistant/components/shell_commands/openvino_demos.yaml                                |  10 ++
 homeassistant/components/shell_commands/robotina.yaml                                      |  21 +++
 homeassistant/components/shell_commands/techie.yaml                                        |   3 +-
 homeassistant/lovelace/home.yaml                                                           |  78 +++++++--
 homeassistant/lovelace/techie.yaml                                                         |  17 +-
 homeassistant/ui-lovelace.yaml                                                             |   1 -
 services/docker-compose.yml                                                                |  34 ++++
 services/mjpeg-streamer/Dockerfile.mjpeg-streamer                                          |  41 +++++
 services/mjpeg-streamer/main.sh                                                            |  21 +++
 services/opencv/Dockerfile.opencv                                                          |  84 ++++++++++
 services/openvino/Dockerfile.openvino                                                      |  78 +++++++++
 services/openvino/main.sh                                                                  |  29 ++++
 services/voice/espeak.sh                                                                   |  16 +-
 services/voice/voice.sh                                                                    |   3 +-
 31 files changed, 2005 insertions(+), 54 deletions(-)
 create mode 100755 applications/openmind/robotina.sh
 create mode 100755 applications/openvino/demos.yaml
 create mode 100644 applications/openvino/parking-lot-counter-cpp/Dockerfile.parking-lot-counter-cpp
 create mode 100644 applications/openvino/parking-lot-counter-cpp/main.cpp
 create mode 100755 applications/openvino/parking-lot-counter-cpp/main.sh
 create mode 100644 applications/openvino/restricted-zone-notifier-cpp/Dockerfile.restricted-zone-notifier-cpp
 create mode 100644 applications/openvino/restricted-zone-notifier-cpp/main.sh
 create mode 100644 applications/openvino/shopper-gaze-monitor-cpp/Dockerfile.shopper-gaze-monitor-cpp
 create mode 100644 applications/openvino/shopper-gaze-monitor-cpp/main.sh
 create mode 100644 applications/openvino/shopper-mood-monitor-cpp/Dockerfile.shopper-mood-monitor-cpp
 create mode 100644 applications/openvino/shopper-mood-monitor-cpp/main.sh
 create mode 100755 applications/techie/toyota.sh
 create mode 100644 homeassistant/components/scripts/openvino_demos.yaml
 create mode 100644 homeassistant/components/scripts/robotina.yaml
 create mode 100644 homeassistant/components/scripts/techie.yaml
 create mode 100644 homeassistant/components/shell_commands/openvino_demos.yaml
 create mode 100644 homeassistant/components/shell_commands/robotina.yaml
 create mode 100644 services/docker-compose.yml
 create mode 100644 services/mjpeg-streamer/Dockerfile.mjpeg-streamer
 create mode 100644 services/mjpeg-streamer/main.sh
 create mode 100644 services/opencv/Dockerfile.opencv
 create mode 100644 services/openvino/Dockerfile.openvino
 create mode 100644 services/openvino/main.sh
```