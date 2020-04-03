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