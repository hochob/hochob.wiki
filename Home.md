Welcome to Hochob Wiki!
# Installation

```sh
user@workstation:~$ sudo apt-get install mosquitto mosquitto-clients
```

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ xhost +SI:localuser:root
localuser:root being added to access control list
```

```sh
user@workstation:~$ xhost
access control enabled, only authorized clients can connect
SI:localuser:root
SI:localuser:user
```

1.  Clone the repo
 
    ```sh
    user@workstation:~$ git clone https://github.com/hochob/hochob.git
    ```

2. Move to repo location
    ```sh
    user@workstation:~$ cd hochob
    ```

3. Build Docker Compose
    
    ```sh
    user@workstation:~/hochob$ docker-compose build
    ```

4. Download media content
    
    ```sh
    user@workstation:~/hochob$ sh setup_media.sh
    ```

5. Create secrets file for Home Assistant 
    
    ```sh
    user@workstation:~/hochob$ touch homeassistant/secrets.yaml
    ```

6. Populate *secrets.yaml* 

    The secrets file content can be found [here](https://github.com/hochob/hochob/wiki/Secrets)

7. Clone stream2chromecast

    ```sh
    user@workstation:~/hochob$ git clone https://github.com/dohliam/stream2chromecast.git services/streaming/stream2chromecast
    ```

## Running the system

Up the containers

```sh
user@workstation:~/hochob$ docker-compose up -d
```

## Configuration with V2

    To configure voice services in V2, refer to the [guide](https://github.com/hochob/hochob/wiki/Configuration)