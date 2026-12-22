**МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ РОССИЙСКОЙ ФЕДЕРАЦИИ**

_ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ АВТОНОМНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ_

_НАЦИОНАЛЬНЫЙ ИССЛЕДОВАТЕЛЬСКИЙ УНИВЕРСИТЕТ ИТМО_

_Факультет прикладной информатики_

**ОТЧЕТ по практической работе №5**

**по дисциплине «Введение в ОС Linux»**

**Тема: «Основы контейнеризации в Linux: Docker»**

**Выполнил:**
Кетов Александр Антонович
Поток TIP 1.1

**Проверил:**
Береснев Артем Дмитриевич

**Санкт-Петербург - 2026**

---

## Цель работы

Получить практические навыки работы с Docker: установить Docker Engine, управлять контейнерами, понять различие образа и контейнера, собрать собственный образ из Dockerfile, подключить хранилище и сеть, развернуть связку WordPress + MySQL. Доработать скрипт инвентаризации так, чтобы он обнаруживал Docker и описывал его состояние.

---

## Ход работы

### Часть 1. Установка и проверка Docker

#### 1.1. Подготовка стенда

Перед установкой был сделан снимок виртуальной машины. Затем сделанss проброс портов VirtualBox (2222 => 22, 8080 => 8080) и выполнено подключение к ВМ по SSH с основного компьютера.

```bash

```

#### 1.2. Установка Docker Engine

Docker установлен из официального репозитория по инструкции для Debian. Установлены пакеты `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`.

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### 1.3. Проверка службы

```bash
sudo systemctl status docker
```

Вывод:

```
● docker.service - Docker Application Container Engine  
    Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)  
    Active: active (running) since Tue 2026-12-22 00:53:20 +03; 56s ago
```

#### 1.4. Тестовый контейнер hello-world

```bash
sudo docker run hello-world
```

Вывод:

```
Hello from Docker!
```

При запуске клиент Docker передал запрос демону. Демон не нашёл образ `hello-world` локально, скачал его из Docker Hub, создал из него контейнер и запустил. Программа внутри контейнера вывела сообщение, демон передал его клиенту, после чего контейнер завершил работу.

#### 1.5. Версия и сводная информация

```bash
sudo docker version

sudo docker system info | grep -i storage
sudo docker system info | grep -i image
sudo docker system info | grep -i containers
```

Вывод:

```
Client: Docker Engine - Community  
Version:           29.10.2  
API version:       1.57  
Go version:        go1.27.5  
Git commit:        57d3ebd  
Built:             Thu Dec 10 20:26:19 2026  
OS/Arch:           linux/amd64  
Context:           default  
  
Server: Docker Engine - Community  
Engine:  
 Version:          29.10.2  
 API version:      1.57 (minimum version 1.40)  
 Go version:       go1.27.5  
 Git commit:       d47b472  
 Built:            Thu Dec 10 20:26:11 2026  
 OS/Arch:          linux/amd64  
 Experimental:     false  
containerd:  
 Version:          v2.4.3  
 GitCommit:        4c315d1b6e22360ebab31214e9e4302f503988df  
runc:  
 Version:          1.5.3  
 GitCommit:        v1.5.3-0-g46365c62  
docker-init:  
 Version:          0.19.0  
 GitCommit:        de40ad0
```

```
Storage Driver: overlayfs
```

```
Images: 1
```

```
Containers: 1
```

| Параметр               | Значение  |
| ---------------------- | --------- |
| Версия Docker Engine   | 29.10.2   |
| Storage Driver         | overlayfs |
| Количество образов     | 1         |
| Количество контейнеров | 1         |

**Чек-лист части 1:**

- [x] Служба docker активна
- [x] hello-world выполнился успешно
- [x] Найдены версия Docker Engine и драйвер хранения

---

### Часть 2. Первые контейнеры

#### 2.1. Загрузка образов

Скачаны образы `nginx` и `ubuntu`, проверены их теги и размеры.

```bash
sudo docker pull nginx
sudo docker pull ubuntu

sudo docker images
```

Вывод:

```
IMAGE                ID             DISK USAGE   CONTENT SIZE  
hello-world:latest   8c1bdbe92e92       25.9kB         9.49kB    
nginx:latest         d7651a0bea49        244MB         66.9MB         
ubuntu:latest        a8417def3fc3        163MB         45.9MB
```

#### 2.2. Жизненный цикл контейнера

Контейнер `web1` сначала создан без запуска (состояние created), затем запущен (running) и остановлен (exited).

```bash
sudo docker create --name web1 nginx
sudo docker start web1
sudo docker ps
sudo docker stop web1
```

Вывод:

```
CONTAINER ID  IMAGE  COMMAND                CREATED         STATUS  PORTS NAMES  
778d287dd55e  nginx  "/docker-entrypoint.…" 48 seconds ago  Created       web1
```

```
CONTAINER ID  IMAGE  COMMAND          CREATED       STATUS       PORTS  NAMES  
778d287dd55e  nginx  "/docker-ent..." 3 minutes ago Up 5 seconds 80/tcp web1
```

```
CONTAINER ID  IMAGE  COMMAND        CREATED       STATUS           PORTS  NAMES  
778d287dd55e  nginx  "/docker-ent." 6 minutes ago Exited (0) 8 seconds ago  web1
```

Команда `docker create` только создаёт контейнер из образа. Команда `docker run` создаёт контейнер и сразу запускает его, а при отсутствии образа предварительно скачивает его.

#### 2.3. Способы запуска

Контейнеры запущены в фоне (`web2`), интерактивно (`u1`), одноразово с автоматическим удалением и с ограничением ресурсов (`web3`: 256 МБ памяти, 0.5 CPU).

```bash
sudo docker run -d --name web2 nginx
sudo docker run -it --name u1 ubuntu bash
sudo docker run --rm ubuntu echo "Hello, Docker!"  # removed
sudo docker run -d --name web3 --memory=256m --cpus=0.5 nginx
```

Выполним команду `docker ps -a` и убедимся, что среди выводимых контейнеров нет контейнера с командой запуска `echo "Hello, Docker!"`, а значит соответствующий контейнер был удален сразу после завершения процесса.

#### 2.4. Процессы контейнера и хоста

Для контейнера `web2` просмотрены логи и процессы, найден главный процесс nginx на хосте, определены оба его PID и построена цепочка родителей.

```bash
sudo docker logs web2
sudo docker top web2
sudo docker exec web2 bash
    grep -H "" /proc/[0-9]*/comm
grep NSpid /proc/64182/status
pstree -sp 64182
```

Вывод:

```
2026/12/21 22:44:13 [notice] 1#1: using the "epoll" event method  
2026/12/21 22:44:13 [notice] 1#1: nginx/1.31.11  
2026/12/21 22:44:13 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)    
2026/12/21 22:44:13 [notice] 1#1: OS: Linux 6.12.116+deb13-amd64  
2026/12/21 22:44:13 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1024:524288  
2026/12/21 22:44:13 [notice] 1#1: start worker processes  
2026/12/21 22:44:13 [notice] 1#1: start worker process 29
```

```
UID   PID    PPID   C   STIME   TTY    TIME       CMD  
root  64182  64158  0   01:44   ?      00:00:00   nginx: master process nginx -g daemon off;  
tss   64218  64182  0   01:44   ?      00:00:00   nginx: worker process
```

```
/proc/1/comm:nginx  
/proc/22/comm:nginx
```

```
NSpid:  64182   1
```

| Процесс               | PID на хосте | PID в контейнере |
| --------------------- | ------------ | ---------------- |
| nginx: master process | 64182        | 1                |

Цепочка родителей:

```
systemd(1)───containerd-shim(64158)───nginx(64182)───nginx(64218)
```

Два номера объясняются пространствами имён PID. Контейнер имеет собственное пространство, где его главный процесс получает PID 1. Хост находится в корневом пространстве и видит тот же процесс под другим номером. Процесс виден на хосте, потому что это обычный процесс общего ядра.

#### 2.5. Команды внутри контейнера

Выполнена разовая команда в работающем контейнере и открыта интерактивная оболочка.

```bash
sudo docker exec web2 ls /
sudo docker exec -it web2 bash
```

Вывод:

```
bin  
boot  
dev  
docker-entrypoint.d  
docker-entrypoint.sh  
etc  
home  
lib  
lib64  
media  
mnt  
opt  
proc  
root  
run  
sbin  
srv  
sys  
tmp  
usr  
var
```

```
root@c33dbec5841a:/#
```

#### 2.6. Статистика и свойства контейнера

```bash
sudo docker stats --no-stream
sudo docker inspect web3
```

Вывод:

```
CONTAINER ID NAME CPU %  MEM USAGE/LIMIT   MEM %  NET I/O     BLOCK I/O    PIDS  
4869b9836527 web3 0.00%  2.613MiB/256MiB   1.02%  2.81kB/126B 0B / 4.1kB   2  
c33dbec5841a web2 0.00%  2.707MiB/1.928GiB 0.14%  4.17kB/126B 0B / 12.3kB  2
```

| Параметр web3 | Значение        |
| ------------- | --------------- |
| IP-адрес      | 172.17.0.3      |
| Лимит памяти  | 268435456  байт |
| Лимит CPU     | 500 мс          |

#### 2.7. Удаление всех контейнеров

Перед массовой очисткой проверены имя машины и список контейнеров, затем все контейнеры удалены.

```bash
sudo docker rm -f $(sudo docker ps -aq)
sudo docker ps -a
```

Вывод:

```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

#### 2.8. Однострочник с подтверждением

Однострочник запрашивает строку `I AM SURE` и удаляет контейнеры только при точном совпадении. При другом вводе выводится `CANCELED`. Пустой список контейнеров не приводит к ошибке.

```bash
read -r consest; if [[ "$consest" == "I AM SURE" ]]; then sudo docker rm -f $(sudo docker ps -aq) 2> /dev/null || echo "No container to delete"; else echo "CANCELED"; fi
```


**Чек-лист части 2:**

- [x] Показаны состояния created, running и exited
- [x] Ограничения web3 видны в docker inspect
- [x] Объяснено отличие docker create от docker run
- [x] Процесс контейнера найден на хосте, показаны два PID
- [x] Однострочник удаляет контейнеры только после подтверждения и корректно обрабатывает пустой список

---

### Часть 3. Образ и контейнер: commit и Dockerfile

#### 3.1. Изменения в контейнере

В фоне запущен контейнер `base` из образа `ubuntu`, внутри него установлен редактор nano.

```bash
sudo docker run -dit --name base ubuntu
sudo docker exec -it base bash
sudo apt update && sudo apt install nano
```

#### 3.2. Сравнение контейнера с образом

```bash
sudo docker diff base | head -n 20
sudo docker diff base | grep /usr/bin/nano
```

Вывод (первые 20 строк):

```
C /root  
A /root/.bash_history  
C /usr  
C /usr/share  
C /usr/share/doc  
A /usr/share/doc/nano  
A /usr/share/doc/nano/copyright  
A /usr/share/doc/nano/examples  
A /usr/share/doc/nano/changelog.Debian.gz  
A /usr/share/nano  
A /usr/share/nano/man.nanorc  
A /usr/share/nano/nanorc.nanorc  
A /usr/share/nano/po.nanorc  
A /usr/share/nano/rust.nanorc  
A /usr/share/nano/tcl.nanorc  
A /usr/share/nano/yaml.nanorc  
A /usr/share/nano/debian  
A /usr/share/nano/debian/debian.nanorc  
A /usr/share/nano/makefile.nanorc  
A /usr/share/nano/extra
```

```
A /usr/bin/nano
```

Буквы в выводе означают: `A` - файл добавлен, `C` - изменён, `D` - удалён относительно образа.

#### 3.3. Проверка исходного образа

```bash
sudo docker run --rm ubuntu which nano
```

Результат:

```
Ошибка
```

В новом контейнере из образа `ubuntu` редактора nano нет. Установка изменила только изменяемый слой контейнера `base`, а слои образа доступны лишь для чтения.

#### 3.4. Создание образа через commit

Изменения зафиксированы в образ `my_ubuntu_nano`, в истории которого появился новый верхний слой. Контейнер из этого образа содержит nano.

```bash
sudo docker commit base my_ubuntu_nano
sudo docker images
sudo docker image history my_ubuntu_nano
sudo docker run --rm my_ubuntu_nano which nano
```

Вывод:

```
IMAGE                   ID             DISK USAGE   CONTENT SIZE 
hello-world:latest      8c1bdbe92e92       25.9kB         9.49kB
my_ubuntu_nano:latest   84a39853f27f        242MB         76.3MB    
nginx:latest            d7651a0bea49        244MB         66.9MB   
ubuntu:latest           a8417def3fc3        163MB         45.9MB
```

```
IMAGE          CREATED         CREATED BY     SIZE      COMMENT  
84a39853f27f   2 minutes ago   /bin/bash      48.8MB
```

```
/usr/bin/nano
```

#### 3.5. Удаление контейнера base

```bash
sudo docker rm -f base
sudo docker run --rm my_ubuntu_nano which nano
```

Вывод:

```
/usr/bin/nano
```

После удаления `base` nano остаётся в новых контейнерах, потому что изменения уже сохранены в слое образа `my_ubuntu_nano` и не зависят от исходного контейнера.

#### 3.6. Сборка образа из Dockerfile

В отдельном каталоге создан Dockerfile: базовый образ `ubuntu:24.04`, установка nano и iputils-ping одной инструкцией RUN, команда по умолчанию `/bin/bash`.

```dockerfile
FROM ubuntu:24.04  
  
RUN apt-get update && \  
apt-get install -y nano iputils-ping && \  
rm -rf /var/lib/apt/lists/  
  
CMD ["/bin/bash"]
```

Сборка и проверка:

```bash
sudo docker build -t my-ubuntu:1.0 .
sudo docker run --rm my-ubuntu:1.0 which nano  
; which ping
```

Вывод:

```
/usr/bin/nano  
/usr/bin/ping
```

#### 3.7. Сравнение образов

```bash
sudo docker images
sudo docker image history my_ubuntu_nano
sudo docker image history my-ubuntu:1.0
```

Вывод:

```
IMAGE                   ID             DISK USAGE   CONTENT SIZE 
my-ubuntu:1.0           b326d5cb2935        218MB         30.4MB           
my_ubuntu_nano:latest   84a39853f27f        242MB         76.3MB
```


| Признак                 | my_ubuntu_nano | my-ubuntu:1.0 |
| ----------------------- | -------------- | ------------- |
| Базовый образ           | ubuntu:latest  | ubuntu:24.04  |
| Размер                  | 30.4MB         | 76.3MB        |
| Верхний слой в истории  | 84a39853f27f   | b326d5cb2935  |
| Видны ли команды сборки | Нет            | Да            |

В истории образа из Dockerfile видны инструкции, которыми он собран. Для образа из commit по истории нельзя восстановить действия, выполненные внутри контейнера.

#### 3.8. Очистка

Удалены образ `my_ubuntu_nano` и контейнеры этой части. Образ `my-ubuntu:1.0` оставлен для части 4.

```bash
sudo docker rm -f $(sudo docker ps -aq)
sudo docker rmi my_ubuntu_nano
```

**Чек-лист части 3:**

- [x] Изменения контейнера не меняют образ ubuntu
- [x] Оба образа созданы, в обоих есть nano
- [x] Объяснено различие слоя образа и изменяемого слоя контейнера
- [x] Могу назвать недостатки образа, созданного через commit

---

### Часть 4. Данные и сеть

#### 4.1. Монтирование каталога (bind mount)

Каталог `/tmp/realdir` подключён в контейнер `d1`. Проверено, что файлы видны и из контейнера, и с хоста.

```bash
sudo mkdir -p /mtp/realdir
sudo nano /tmp/realdir/test-file
sudo docker run -d --name d1 -v /tmp/realdir:/app ubuntu sleep infinity
sudo docker exec d1 ls /app
ls /tmp/realdir
```

Вывод:

```
test-file
test-file
```

#### 4.2. Именованный том

Создан том `my_data`. В контейнере `d2` в него записан файл, контейнер удалён и запущен новый с тем же томом.

```bash
sudo docker volume create my_data
sudo docker run -d --name d2 --rm -v my_data:/data ubuntu touch /data/test-file
sudo docker run --name d3 --rm -v my_data:/data ubuntu ls /data
sudo docker volume ls
sudo docker volume inspect my_data
```

Вывод:

```
test-file
```

```
DRIVER    VOLUME NAME  
local     my_data
```

```
[  
   {  
       "CreatedAt": "2026-12-22T11:43:15+03:00",  
       "Driver": "local",  
       "Labels": null,  
       "Mountpoint": "/var/lib/docker/volumes/my_data/_data",  
       "Name": "my_data",  
       "Options": null,  
       "Scope": "local"  
   }  
]
```

Путь тома на хосте:

```
/var/lib/docker/volumes/my_data/
```

#### 4.3. Копирование файлов

```bash
sudo docker cp ./test_file2 d1:/tmp
sudo docker cp d1:/tmp/test_file2 ./test_file3
```

Вывод:

```
Successfully copied 0B (transferred 1.54kB) to d1:/tmp
Successfully copied 0B (transferred 1.54kB) to /home/svvvrm/temp/test_file3
```

#### 4.4. Публикация порта

Запущен nginx с публикацией порта 8080 хоста на порт 80 контейнера, проверены ответ сайта и прослушиваемый порт.

```bash
sudo docker run -d --name web -p 8080:80 nginx
```

Вывод:

```
State    Recv-Q   Send-Q    Local Address:Port   Peer Address:Port  Process   
LISTEN   0        4096          0.0.0.0:8080          0.0.0.0:*      users:(("docker-proxy",pid=75051,fd=8))
```

```
# Welcome to nginx!

If you see this page, nginx is successfully installed and working. Further configuration is required for the web server, reverse proxy, API gateway, load balancer, content cache, or other features.

For online documentation and support please refer to [nginx.org](https://nginx.org/).  
To engage with the community please visit [community.nginx.org](https://community.nginx.org/).  
For enterprise grade support, professional services, additional security features and capabilities please refer to [f5.com/nginx](https://f5.com/nginx).

_Thank you for using nginx._
```

#### 4.5. Пользовательская сеть

В сети `my_network` запущены контейнеры `u1` и `u2` из образа `my-ubuntu:1.0`, проверена связь по имени.

```bash
sudo docker network create my_network
sudo docker run -dit --name u1 --network my_network my-ubuntu:1.0
sudo docker run -dit --name u2 --network my_network my-ubuntu:1.0
sudo docker exec u1 ping -c 2 u2  # OK

sudo docker network ls
sudo docker network inspect my_network
```

Вывод:

```
PING u2 (172.18.0.3) 56(84) bytes of data.  
64 bytes from u2.my_network (172.18.0.3): icmp_seq=1 ttl=64 time=0.074 ms  
64 bytes from u2.my_network (172.18.0.3): icmp_seq=2 ttl=64 time=0.057 ms  
  
--- u2 ping statistics ---  
2 packets transmitted, 2 received, 0% packet loss, time 1032ms  
rtt min/avg/max/mdev = 0.057/0.065/0.074/0.008 ms
```

```
NETWORK ID     NAME         DRIVER    SCOPE  
21bcac070c48   bridge       bridge    local  
c07d206bc378   host         host      local  
49c8bbcc2fe5   my_network   bridge    local  
b439baa50c7a   none         null      local
```

```
[  
   {  
       "Name": "my_network",  
       "Id": "49c8bbcc2fe58440deba9d551c96acaab848dbff973924d69cc1c92cb314c230",  
       "Created": "2026-12-22T15:14:20.952219052+03:00",  
       "Scope": "local",  
       "Driver": "bridge",  
       "EnableIPv4": true,  
       "EnableIPv6": false,  
       "IPAM": {  
           "Driver": "default",  
           "Options": {},  
           "Config": [  
               {  
                   "Subnet": "172.18.0.0/16",  
                   "Gateway": "172.18.0.1"  
               }  
           ]  
       },  
       "Internal": false,  
       "Attachable": false,  
       "Ingress": false,  
       "ConfigFrom": {  
           "Network": ""  
       },  
       "ConfigOnly": false,  
       "Options": {},  
       "Labels": {},  
       "Containers": {  
           "4388fc6c536658e170fdcb8dc5a6ecedc7d1f5da6fe05900bdb2ca8c12b92ff0": {  
               "Name": "u2",  
               "EndpointID": "73413f8a81bc1aa9447d2c5b4b99cb26fb8d52c9b9695500dbc9ac379c4b  
8cdc",  
               "MacAddress": "7a:e7:8e:09:a1:cd",  
               "IPv4Address": "172.18.0.3/16",  
               "IPv6Address": ""  
           },  
           "fd85fc3096b1c0d9cfb5ab29243ebe1669a0810a631a50275706405435b1bc9e": {  
               "Name": "u1",  
               "EndpointID": "c91eafe6c22c3975227244231f05469f41eda9e8f852463ce81582b0af95  
7b52",  
               "MacAddress": "7a:c4:b7:08:8a:fa",  
               "IPv4Address": "172.18.0.2/16",  
               "IPv6Address": ""  
           }  
       },  
       "Status": {  
           "IPAM": {  
               "Subnets": {  
                   "172.18.0.0/16": {  
                       "IPsInUse": 5,  
                       "DynamicIPsAvailable": 65531  
                   }  
               }  
           }  
       }  
   }  
]
```

#### 4.6. Очистка

Созданные контейнеры, том и сеть удалены по именам.

```bash
sudo docker stop d1 && sudo docker rm d1  
sudo docker stop u1 && sudo docker rm u1  
sudo docker stop u2 && sudo docker rm u2
sudo docker stop web && sudo docker rm web

sudo docker volume rm my_data

sudo docker network rm my_network
```

Различие способов хранения: при bind mount путь на хосте выбирает пользователь, а именованным томом и его расположением управляет Docker.

**Чек-лист части 4:**

- [x] Данные сохраняются в томе и в смонтированном каталоге
- [x] nginx отвечает на порту 8080
- [x] Контейнеры связываются по имени
- [x] Объяснена разница между bind mount и томом

---

### Часть 5. WordPress и MySQL

#### 5.1. Блок А. Запуск с параметрами в командной строке

Скачаны образы `mysql:8.0` и `wordpress:6.8-php8.3-apache`, созданы сеть `wp_net` и каталоги `/wp/db_data`, `/wp/wp_data`.

```bash
sudo docker pull mysql:8.0
sudo docker pull wordpress:6.8-php8.3-apache

sudo docker network create wp_net

sudo mkdir -p /wp/db_data /wp/wp_data
```

Запуск базы данных `wp_db`:

```bash
sudo docker run -d --name wp_db --network wp_net -v /wp/db_data:/var/lib/mysql   -e MYSQL_ROOT_PASSWORD=1234 -e MYSQL_DATABASE=mydb -e MYSQL_USER=admin -e MYSQL_PASSWORD=admin mysql:8.0
```

Запуск сайта `wp_web`:

```bash
sudo docker run -d --name wp_web --network wp_net -p 8080:80 -v /wp/wp_data:/var/www/html/wp-content -e WORDPRESS_DB_HOST=wp_db -e WORDPRESS_DB_NAME=mydb -e WORDPRESS_DB_USER=admin -e WORDPRESS_DB_PASSWORD=admin wordpress:6.8-php8.3-apache
```

| Ключ        | Назначение                                        |
| ----------- | ------------------------------------------------- |
| `-d`        | запуск контейнера в фоне                          |
| `--name`    | имя контейнера, в сети служит его DNS-именем      |
| `--network` | подключение к пользовательской сети               |
| `-v`        | монтирование каталога хоста в контейнер           |
| `-e`        | передача переменной окружения                     |
| `-p`        | публикация порта (слева хост, справа контейнер)   |

Проверка контейнеров и сайта:

```bash
sudo docker ps -q
curl -I http://localhost:8080
```

Вывод:

```
26d6d18c23e1  
1205fc326dbf
```

```
HTTP/1.1 302 Found  
Date: Tue, 22 Dec 2026 13:27:15 GMT  
Server: Apache/2.4.65 (Debian)  
X-Powered-By: PHP/8.3.28  
Expires: Wed, 11 Jan 1984 05:00:00 GMT  
Cache-Control: no-cache, must-revalidate, max-age=0, no-store, private  
X-Redirect-By: WordPress  
Location: http://localhost:8080/wp-admin/install.php  
Content-Type: text/html; charset=UTF-8
```

Пройдена первоначальная настройка WordPress и создана запись.

Название записи - "Global warming".

#### 5.2. Блок Б. Пересоздание с ограничениями и env-файлами

Сделан снимок ВМ, контейнеры `wp_db` и `wp_web` удалены по именам. Каталоги `/wp` сохранены.

```bash
sudo docker stop wp_web && sudo docker rm wp_web
sudo docker stop wp_db && sudo docker rm wp_db
```

Файл `db.env` (учебные значения):

```
MYSQL_ROOT_PASSWORD=1234
MYSQL_DATABASE=mydb
MYSQL_USER=admin
MYSQL_PASSWORD=admin
```

Файл `wp.env` (учебные значения):

```
WORDPRESS_DB_HOST=wp_db
WORDPRESS_DB_NAME=mydb
WORDPRESS_DB_USER=admin
WORDPRESS_DB_PASSWORD=admin
```

Права на файлы:

```bash
chmod 600 db.env
chmod 600 wp.env
ls -l
>>> .rw-------  83 svvvrm 22 дек 16:42 db.env
>>> .rw-------  99 svvvrm 22 дек 16:43 wp.env
```

Повторный запуск контейнеров:

```bash
sudo docker run -d --name wp_db --network wp_net -v /wp/db_data:/var/lib/mysql   --env-file db.env --memory=512m --cpus=0.5 mysql:8.0

sudo docker run -d --name wp_web --network wp_net -p 8080:80 -v /wp/wp_data:/var/www/html/wp-content --env-file wp.env --memory=512m --cpus=0.5 wordpress:6.8-php8.3-apache
```

| Ключ         | Назначение                       |
| ------------ | -------------------------------- |
| `--env-file` | чтение переменных из файла       |
| `--memory`   | ограничение памяти (512 МБ)      |
| `--cpus`     | ограничение процессора (0.5 CPU) |

Остальные ключи имеют то же назначение, что и в блоке А.

Проверка сайта и ограничений:

```bash
sudo docker inspect -f '{{.HostConfig.Memory}}' wp_web
sudo docker inspect -f '{{.HostConfig.Memory}}' wp_db
sudo docker inspect -f '{{.HostConfig.NanoCpus}}' wp_web
sudo docker inspect -f '{{.HostConfig.NanoCpus}}' wp_db

sudo docker stats --no-stream
```

Вывод:

```
536870912   # 256 mb
536870912   # 256 mb
500000000   # 0.5 s
500000000   # 0.5 s
```

```
CONTAINER ID NAME   CPU %  MEM USAGE/LIMIT   MEM % NET I/O    BLOCK I/O    PIDS  
b4944667ed55 wp_web 0.00%  26.75MiB/512MiB 5.23% 3.25kB/126B  21.2MB/67.6MB 6  
379dac4b7bf8 wp_db  0.29%  355.5MiB/512MiB 69.43% 3.82kB/126B 283kB/15.1MB  37
```

Cайт открылся, а запись, созданная в Блоке А, сохранилась.

**Чек-лист части 5:**

- [x] Оба контейнера работают в сети wp_net, сайт открывается на порту 8080
- [x] Запись сохранилась после пересоздания контейнеров
- [x] Параметры переданы через env-файлы с правами 600, лимит памяти БД 512 МБ
- [x] Могу объяснить каждый ключ в командах запуска

---

### Часть 6. Раздел «Docker» в скрипте инвентаризации

Скрипт `script_passport_v4.sh` скопирован в `script_passport_v5.sh` и дополнен разделом «Docker». Раздел проверяет наличие Docker и состояние службы, а затем выводит версии клиента и сервера, образы и запущенные контейнеры. Версия формата отчёта в логе - v5.

Код скрипта:

```bash

```

Проверка трёх состояний:

| Состояние                     | Ожидаемое поведение                        | Фактический результат |
| ----------------------------- | ------------------------------------------ | --------------------- |
| Docker не установлен          | «Docker не установлен», код возврата 0     |                       |
| Docker работает с контейнерами | версии, образы, контейнеры                |                       |
| Служба остановлена            | «Docker установлен, служба не запущена»    |                       |

Отчёт: Docker не установлен

```text
=============== Docker ==============

Docker installed: no
```

Отчёт: Docker работает

```text
=============== Docker ==============

Docker installed: yes
Docker is Active: yes
Docker Server Version: 29.10.2
Docker Client Version: 29.10.2

Docker Images:
REPOSITORY    TAG                 IMAGE ID       SIZE
my-ubuntu     1.0                 fb7290ed55a1   121MB
nginx         latest              d7651a0bea49   244MB
mysql         8.0                 7dcddc01f13b   1.1GB
hello-world   latest              8c1bdbe92e92   25.9kB
wordpress     6.8-php8.3-apache   30bff39330d1   1.06GB
ubuntu        latest              a8417def3fc3   163MB


Docker Containers:
CONTAINER ID   NAMES     IMAGE                         STATUS       PORTS
b4944667ed55   wp_web    wordpress:6.8-php8.3-apache   Up 6 hours   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
379dac4b7bf8   wp_db     mysql:8.0                     Up 6 hours   3306/tcp, 33060/tcp
```

Отчёт: служба остановлена

```text
=============== Docker ==============

Docker installed: yes
Docker is Active: no
```

Содержимое лога:

```text
Пн 21 дек 2026 01:41:49 +03: script_passport_v4.sh started
Пн 21 дек 2026 01:49:25 +03: script_passport_v4.sh started
Пн 21 дек 2026 01:51:18 +03: script_passport_v4.sh started
Пн 21 дек 2026 01:55:25 +03: script_passport_v4.sh started
Пн 21 дек 2026 01:59:30 +03: script_passport_v4.sh started
Вт 22 дек 2026 19:39:47 +03: script_passport_v5.sh started
Вт 22 дек 2026 19:58:19 +03: script_passport_v5.sh started
Вт 22 дек 2026 20:03:48 +03: script_passport_v5.sh started
Вт 22 дек 2026 22:58:16 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:02:07 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:03:06 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:05:51 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:12:03 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:13:12 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:13:46 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:15:15 +03: script_passport_v5.sh started
Вт 22 дек 2026 23:15:30 +03: script_passport_v5.sh started
```

**Чек-лист части 6:**

- [x] Без Docker скрипт не падает
- [x] С Docker отчёт содержит версии, образы и запущенные контейнеры
- [x] При остановленной службе скрипт не завершается ошибкой
- [x] Временные файлы удаляются при любом завершении, включая Ctrl+C
- [x] Лог содержит версию формата v5

---

## Ответы на вопросы и задания

### 1. Чем контейнер отличается от виртуальной машины? Какие механизмы ядра Linux обеспечивают изоляцию контейнера?

Виртуальная машина запускает собственное ядро на виртуальном оборудовании, а контейнер использует ядро хоста, поэтому он легче и быстрее, но изолирован слабее. Пространства имён ограничивают то, что видит процесс, а cgroups ограничивают потребляемые ресурсы.

### 2. Чем образ отличается от контейнера? Что происходит с данными при его удалении? Почему nano не появился в исходном образе ubuntu?

Образ - неизменяемый шаблон из слоёв только для чтения, а контейнер - его экземпляр с собственным изменяемым слоем. При удалении контейнера этот слой теряется, остаются только данные в томах и смонтированных каталогах. Nano был записан в слой контейнера, поэтому образ не изменился.

### 3. Что делает docker commit и что показывает docker diff? Какой слой попадает в новый образ, а что не попадает?

`docker commit` создаёт новый образ, добавляя изменяемый слой контейнера поверх слоёв исходного образа. `docker diff` показывает добавленные, изменённые и удалённые файлы. Содержимое томов и смонтированных каталогов в образ не попадает.

### 4. Чем образ из commit хуже образа из Dockerfile? Когда commit уместен?

Такой образ трудно воспроизвести, по нему не видно, как он получен, и в него могут попасть кеши, история команд и пароли, из-за чего растёт размер и риск утечки. Commit уместен для эксперимента или отладки, когда нужно быстро сохранить состояние контейнера.

### 5. Был ли контейнер MySQL доступен из внешней сети? Почему?

Нет. Его порт не публиковался ключом `-p`. WordPress обращался к базе по внутренней сети `wp_net`.

### 6. Почему сайт после пересоздания контейнеров остался доступным с теми же данными?

База данных и содержимое `wp-content` хранились в каталогах `/wp` на хосте. Удаление контейнеров их не затронуло, а новые контейнеры подключили те же каталоги с теми же сетью и портом.

### 7. Как автоматически запускать контейнеры при старте системы без docker compose?

Нужно задать политику перезапуска, например `--restart unless-stopped`, и включить автозапуск службы Docker. Контейнер, остановленный вручную, при такой политике сам не запустится.

### 8. Как поставить конкретную версию образа и почему тег latest нежелателен?

Версию задают тегом после имени образа, например `mysql:8.0`, а для точной фиксации используют digest. Тег `latest` со временем начинает указывать на другой образ, поэтому поведение системы может измениться без изменения конфигурации.

### 9. Как посмотреть строку запуска процесса, в том числе процесса контейнера?

Полную командную строку показывает `ps -ef`. Процесс контейнера ищется на хосте так же, по хостовому PID.

### 10. В чём преимущество --env-file по сравнению с -e?

Пароли не попадают в историю оболочки и в командную строку процесса `docker`, а доступ к файлу можно ограничить правами. При этом значения всё равно видны через `docker inspect` тем, у кого есть доступ к Docker.

### 11. Чем опасна массовая команда удаления контейнеров? Зачем нужно подтверждение и что происходит с bind mount?

Она принудительно удаляет все контейнеры, включая чужие и рабочие, а изменения в их слоях теряются безвозвратно. Подтверждение защищает от случайного запуска. Данные в bind mount остаются на хосте.

### 12. Как скрипт определяет, что Docker установлен и работает? Что он покажет при остановленной службе?

Наличие Docker проверяется поиском команды `docker` через `command -v`, а работа службы - через `systemctl is-active docker`. Если служба остановлена, скрипт выведет "Docker installed: yes" и  "Docker is Active: no", пропустит остальные пункты раздела и продолжит работу.

---
## Вывод

В ходе работы были изучены основы контейнеризации: установка Docker Engine, управление жизненным циклом контейнеров и их изоляция. Показано различие между образом и контейнером, образы получены через commit и Dockerfile. Изучены способы хранения данных и сетевое взаимодействие контейнеров, развёрнута связка WordPress + MySQL. Скрипт инвентаризации доработан до версии v5 с разделом о состоянии Docker.

---
