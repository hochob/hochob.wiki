Welcome to Hochob Wiki!
# Installation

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
user@workstation:~/hochob$ sh setup_media.sh
```

```sh
user@workstation:~/hochob$ docker-compose up -d
```

