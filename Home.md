Welcome to Hochob Wiki!

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ xhost
access control enabled, only authorized clients can connect
SI:localuser:user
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
$ git clone https://github.com/hochob/DiaDeMuertos.git
```