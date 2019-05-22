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

## Sandbox

```sh
$ sed -i 's/geteuid/getppid/' /usr/bin/vlc
```

From

```sh
user@workstation:~/hochob$ docker run -it  -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix --privileged  --device /dev/dri/ --device /dev/snd  --cap-add=ALL --uts=host --net=host --pid=host --ipc=host --device=/dev/dri/card1:/dev/dri/card0 --device=/dev/dri/renderD129:/dev/dri/renderD128   -e PULSE_SERVER=unix:${XDG_RUNTIME_DIR}/pulse/native     -v ${XDG_RUNTIME_DIR}/pulse/native:${XDG_RUNTIME_DIR}/pulse/native -e QT_X11_NO_MITSHM=1  -e XAUTHORITY=$XAUTH -v $XAUTH:$XAUTH  -v ~/.config/pulse/cookie:/root/.config/pulse/cookie homeassistant/home-assistant /bin/bash
```

To

```sh
docker run -it  -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix --privileged --device /dev/s--ipc=host --device=/dev/dri/card1:/dev/dri/card0 --device=/dev/dri/renderD129:/dev/dri/renderD128   -e PULSE_SERVER=unix:${XDG_RUNTIME_DIR}/pulse/native     -v ${XDG_RUNTIME_DIR}/pulse/native:${XDG_RUNTIME_DIR}/pulse/native -e XAUTHORITY=$XAUTH -v $XAUTH:$XAUTH  -v ~/.config/pulse/cookie:/root/.config/pulse/cookie homeassistant/home-assistant /bin/bash
```