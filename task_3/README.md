==================================================
Задание 3. Изоляция сетей (frontend — api — database)
==================================================

Собери простую схему из трёх контейнеров:
- frontend
- api
- database

Сделай две сети (например frontend_net и backend_net).

Правила:
- frontend должен видеть только api
- api должен видеть database
- frontend НЕ должен иметь прямого доступа к database

Проверь:
- frontend → api (должно работать)
- api → database (должно работать)
- frontend → database (не должно работать)

В отчёте покажи:
- Какие сети создал и кого куда подключил

semio@semio-HYM-WXX:~/Desktop/docker_network_homework$ docker network ls | grep xrenovation
b2a3243e1ded   xrenovation_backend_back_net    bridge    local
06b005b77e32   xrenovation_backend_front_net   bridge    local


0.1  Все в compose

- docker network inspect обеих сетей

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker network inspect xrenovation_backend_front_net 
[
    {
        "Name": "xrenovation_backend_front_net",
        "Id": "06b005b77e3268d65dcfe465264e482914c18853fd80fa91f43741609d217313",
        "Created": "2026-12-03T20:46:22.446255946+03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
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
        "Labels": {
            "com.docker.compose.config-hash": "1b4b3735f5509a213879902deefd1365f49509bdcc1c4656091133df20d60a1a",
            "com.docker.compose.network": "front_net",
            "com.docker.compose.project": "xrenovation_backend",
            "com.docker.compose.version": "5.8.1"
        },
        "Containers": {
            "1dfdb230a85cb00600c98c90327446ff23e499c3cc2d7e1a484e66282db37bef": {
                "Name": "xrenovation_backend",
                "EndpointID": "29881f59740f5baa4bf311ae46023c0d8df9373d1bcba9caf6f0f7678d82395f",
                "MacAddress": "32:e9:1f:83:43:e6",
                "IPv4Address": "172.18.0.2/16",
                "IPv6Address": ""
            },
            "2422eb30407d46b8e36b273421798a637712ad778c6f53e6956e0e3fb9fe3f2d": {
                "Name": "xrenovation_nginx",
                "EndpointID": "73cc657d090b823aa989ba28763d0d1d4afd4c4d8a9503220043c364ef7d3ed6",
                "MacAddress": "aa:a8:bd:69:27:85",
                "IPv4Address": "172.18.0.3/16",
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

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker network inspect xrenovation_backend_back_net 
[
    {
        "Name": "xrenovation_backend_back_net",
        "Id": "b2a3243e1ded33978b5057e93bb895ca3c16d9be6ef9df639c936820ba0aff8d",
        "Created": "2026-12-03T20:46:22.446349042+03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.23.0.0/16",
                    "Gateway": "172.23.0.1"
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
        "Labels": {
            "com.docker.compose.config-hash": "ab472196e791306aaf80fb4cb8001d185e58c294397486c90329cc0fc0ae9edd",
            "com.docker.compose.network": "back_net",
            "com.docker.compose.project": "xrenovation_backend",
            "com.docker.compose.version": "5.8.1"
        },
        "Containers": {
            "1dfdb230a85cb00600c98c90327446ff23e499c3cc2d7e1a484e66282db37bef": {
                "Name": "xrenovation_backend",
                "EndpointID": "c429a46b975684befb455d74c5670046f3cba0b4aec744c416e5af6f92087f75",
                "MacAddress": "32:9c:4a:42:02:8e",
                "IPv4Address": "172.23.0.3/16",
                "IPv6Address": ""
            },
            "6a7a1d90f874fd2559b1c1ccee23df793dbdfdcf2b72ce4beb34fbd9f833281e": {
                "Name": "xrenovation_db",
                "EndpointID": "b03a90b178a92b1d9dd727ff6ec0c9bb20e6801f6e100abf24d3ccd91ec69517",
                "MacAddress": "5e:6f:7e:7f:c2:dc",
                "IPv4Address": "172.23.0.2/16",
                "IPv6Address": ""
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.23.0.0/16": {
                        "IPsInUse": 5,
                        "DynamicIPsAvailable": 65531
                    }
                }
            }
        }
    }
]

0.2 
- Результаты проверок доступности (ping/nc/curl — что удобнее)
- Как убедился, что изоляция реально работает

Можно использовать alpine + sleep / nginx / redis / postgres — что угодно, главное чтобы можно было проверить сеть.

1) Если Сэр Данил не возражает, то воспользуюсь своим сетапом со своим сраненьким бэкендом и модифицирую его
- Сделаю немного не по шаблону, но покажу суть


1.1 FRONTEND -> BACKEND 

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker exec -it xrenovation_nginx ping backend
PING backend (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.057 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.075 ms
^C
--- backend ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.057/0.066/0.075 ms

1.2 FRONTEND -> DB

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker exec -it xrenovation_nginx ping db
ping: bad address 'db'

1.3 FRONTEND -> BACKEND

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker exec -it xrenovation_backend ping web_server
PING web_server (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=42 time=0.052 ms
64 bytes from 172.18.0.3: seq=1 ttl=42 time=0.126 ms
^C
--- web_server ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.052/0.089/0.126 ms

1.4 BACKEND -> DB

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker exec -it xrenovation_backend ping db
PING db (172.23.0.2): 56 data bytes
64 bytes from 172.23.0.2: seq=0 ttl=42 time=0.081 ms
64 bytes from 172.23.0.2: seq=1 ttl=42 time=0.148 ms
^C
--- db ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.081/0.114/0.148 ms


1.5 Попробуем достучаться по IP из фронтенда (ну да, пошел я нахер)

(.venv) semio@semio-HYM-WXX:~/PycharmProjects/xrenovation_backend$ docker exec -it xrenovation_nginx /bin/sh
/ # nc -zv -w 10 172.23.0.2 5432
nc: 172.23.0.2 (172.23.0.2:5432): Operation timed out
/ # nc -zv -w 10 db 5432
nc: bad address 'db'

