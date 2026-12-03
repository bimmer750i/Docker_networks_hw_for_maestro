==================================================
Задание 1. Приложение не видит Redis
==================================================

Подними два контейнера: простой сервис (можно alpine или любой лёгкий образ) и Redis.

Сделай так, чтобы приложение могло обращаться к Redis по имени сервиса (не только по IP).

- Попробуем сделать это по шагам, чтобы (потенциально) обосраться и починить что-то - все по замыслу Маэстро

1.1 Создаем сеть (мелкие параметры не принципиальны, создадим все по умолчанию) 

semio@semio-HYM-WXX:~$ docker network create task_1_network
826190c0c6b6c353c1dcfceb56e75f3203eb5acf17f8cd226c86d4a7bf850822

1.2 Запускаем контейнеры по очереди

- Редиска

emio@semio-HYM-WXX:~$ docker run -d --name task_1_redis redis:8.8.4 
dc2b85a36965e12a2d89992b35512d00ea20f294356803e4519aa59cf295d91a
semio@semio-HYM-WXX:~$ docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS      NAMES
dc2b85a36965   redis:8.8.4   "docker-entrypoint.s…"   9 seconds ago   Up 9 seconds   6379/tcp   task_1_redis

- Инжинкс

semio@semio-HYM-WXX:~$ docker run -d --name task_1_nginx nginx:alpine 
134ab6f1c8fa20c5b4527a3d67225f2e9b81cc2344d7d797615aa3c63226ffcc
semio@semio-HYM-WXX:~$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS      NAMES
134ab6f1c8fa   nginx:alpine   "/docker-entrypoint.…"   4 seconds ago        Up 4 seconds        80/tcp     task_1_nginx
dc2b85a36965   redis:8.8.4    "docker-entrypoint.s…"   About a minute ago   Up About a minute   6379/tcp   task_1_redis

1.3 Наши маленькие мерзавцы запущены, давай посмотрим, как один из них стучит на другого (1937)

semio@semio-HYM-WXX:~$ docker exec -it task_1_nginx /bin/sh
/ # ping task_1_redis
ping: bad address 'task_1_redis'

1.4 О нет, никогда такого не было и вот опять! Имя, мать его, не резолвится

- Контейнеры всех стран, соединяйтесь!!

semio@semio-HYM-WXX:~$ docker network connect task_1_network task_1_redis
semio@semio-HYM-WXX:~$ docker network connect task_1_network task_1_nginx 

1.5 Повторим старый трюк

semio@semio-HYM-WXX:~$ docker exec -it task_1_nginx /bin/sh
/ # ping task_1_redis
PING task_1_redis (172.22.0.2): 56 data bytes
64 bytes from 172.22.0.2: seq=0 ttl=64 time=0.097 ms
64 bytes from 172.22.0.2: seq=1 ttl=64 time=0.136 ms
64 bytes from 172.22.0.2: seq=2 ttl=64 time=0.150 ms

- О да, детка! Теперь они могут стучать друг на друга

Что нужно проверить и показать в отчёте:
2) - В какой сети находятся оба контейнера

2.1 Стукач в сети

semio@semio-HYM-WXX:~$ docker inspect task_1_nginx | jq ".[].NetworkSettings.Networks"
{
  "bridge": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "2af0dcf456400671c517d725cc75242197507beb7f7a6aedb494c2c5503efd50",
    "EndpointID": "40cf6212e01ebb7f63ad759613a1fe4554fa6e9ca8d63186e5decb8a78ed5cfe",
    "Gateway": "172.17.0.1",
    "IPAddress": "172.17.0.3",
    "MacAddress": "ba:05:28:c8:91:31",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": null
  },
  "task_1_network": {
    "IPAMConfig": {},
    "Links": null,
    "Aliases": [],
    "DriverOpts": {},
    "GwPriority": 0,
    "NetworkID": "826190c0c6b6c353c1dcfceb56e75f3203eb5acf17f8cd226c86d4a7bf850822",
    "EndpointID": "0ba60590e5a7ebdc5523aa6ea43da66755afa6335179f3d9005e419cedde84a8",
    "Gateway": "172.22.0.1",
    "IPAddress": "172.22.0.3",
    "MacAddress": "1a:51:27:03:05:aa",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": [
      "task_1_nginx",
      "134ab6f1c8fa"
    ]
  }
}

2.2 Тот, на кого настучали

{
  "bridge": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "2af0dcf456400671c517d725cc75242197507beb7f7a6aedb494c2c5503efd50",
    "EndpointID": "b0542d2adeff06f4c09f4e34b222f6fb2e5e126b9973f1599044f298ccf285c4",
    "Gateway": "172.17.0.1",
    "IPAddress": "172.17.0.2",
    "MacAddress": "96:96:10:db:4b:d3",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": null
  },
  "task_1_network": {
    "IPAMConfig": {},
    "Links": null,
    "Aliases": [],
    "DriverOpts": {},
    "GwPriority": 0,
    "NetworkID": "826190c0c6b6c353c1dcfceb56e75f3203eb5acf17f8cd226c86d4a7bf850822",
    "EndpointID": "7bcbdd6500b9c98f64ae2efd50c484c5179706a83732750c4bd2a316cbf26198",
    "Gateway": "172.22.0.1",
    "IPAddress": "172.22.0.2",
    "MacAddress": "56:de:01:c3:f7:67",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": [
      "task_1_redis",
      "dc2b85a36965"
    ]
  }
}


3) - docker network ls и docker network inspect

3.1 Наша сеточка

semio@semio-HYM-WXX:~$ docker network ls | grep task_1_network
826190c0c6b6   task_1_network                bridge    local

3.2 Инспекция сеточки

semio@semio-HYM-WXX:~$ docker network inspect task_1_network
[
    {
        "Name": "task_1_network",
        "Id": "826190c0c6b6c353c1dcfceb56e75f3203eb5acf17f8cd226c86d4a7bf850822",
        "Created": "2026-12-03T18:11:04.340365959+03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.22.0.0/16",
                    "Gateway": "172.22.0.1"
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
            "134ab6f1c8fa20c5b4527a3d67225f2e9b81cc2344d7d797615aa3c63226ffcc": {
                "Name": "task_1_nginx",
                "EndpointID": "0ba60590e5a7ebdc5523aa6ea43da66755afa6335179f3d9005e419cedde84a8",
                "MacAddress": "1a:51:27:03:05:aa",
                "IPv4Address": "172.22.0.3/16",
                "IPv6Address": ""
            },
            "dc2b85a36965e12a2d89992b35512d00ea20f294356803e4519aa59cf295d91a": {
                "Name": "task_1_redis",
                "EndpointID": "7bcbdd6500b9c98f64ae2efd50c484c5179706a83732750c4bd2a316cbf26198",
                "MacAddress": "56:de:01:c3:f7:67",
                "IPv4Address": "172.22.0.2/16",
                "IPv6Address": ""
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.22.0.0/16": {
                        "IPsInUse": 5,
                        "DynamicIPsAvailable": 65531
                    }
                }
            }
        }
    }
]


- docker inspect обоих контейнеров (особенно раздел Networks)

4.1 Проделано выше

- Как ты проверял доступность: ping / nc / getent hosts / redis-cli и т.д.

5.1 Пинганул (ping)

- Получается ли достучаться именно по имени контейнера/сервиса

6.1 Получается, так как они в одной USER-DEFINED сети, можем проверить подключение ЯВНО (вывод странный, так как внутри у нас busybox)

emio@semio-HYM-WXX:~$ docker exec -it task_1_nginx /bin/sh
/ # nc -zv task_1_redis 6379
task_1_redis (172.22.0.2:6379) open
/ # 


Если связь не работает, ОБЯЗАТЕЛЬНО напиши это в ответе, и потом разберись почему и почини, и это тоже приложи к ответу.

7.1 Связь не работала тогда, когда я явно это допустил
  
Мне интересно не только как ты делаешь все идеально, но и как ошибаешься в том числе.

- мне на этом задании сложно понять, где сложно ошибиться, если делать все внимательно..

В отчёте коротко напиши, в чём была проблема и что изменил (или кому).

8.1 Изменил самому себе, совершив череду ошибок в жизни. Изменения в конфигурации сети ТОЖЕ приведены выше.
