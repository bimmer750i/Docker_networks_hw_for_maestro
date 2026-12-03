==================================================
Задание 2. Сервис работает внутри, но снаружи не открывается
==================================================

Запусти любой веб-сервис в контейнере (nginx подойдёт отлично) и опубликуй порт.

Нужно разобраться с разницей:
- Когда порт слушает только 127.0.0.1
- Когда порт доступен на всех интерфейсах хоста

Проверь доступность:
- Из самого контейнера
- С Docker-хоста
- По возможности с другой машины (или хотя бы объясни, что бы ты проверил)

В отчёте покажи:
- Команду запуска
- docker port и кусок docker inspect
- ss -lntp (или netstat) на хосте
- Результаты curl
- Короткое объяснение, почему иногда сервис виден только локально

-----  Рассматриваем 2 варианта - слушаем все интерфейсы и localhost -----

1) Команда запуска

1.1 Все интерфейсы

root@homelab:~# docker run -d --name task_2_nginx_all -p 69:80 nginx:alpine
2b336a10824ddb9689a4dac29b6114437f87c134b23893c98d39cdc596284d63

1.2 localhost

root@homelab:~# docker run -d --name task_2_nginx_local -p 127.0.0.1:70:80 nginx:alpine
2ac02a2e263bd1615e08f7295ec24d89ae6a9cd135c81e6c0593d59dda81e856

2) docker port и кусок инспектора (ну это уже ACAB)

2.1 Все интерфейсы

root@homelab:~# docker port task_2_nginx_all
80/tcp -> 0.0.0.0:69
80/tcp -> [::]:69

root@homelab:~# docker inspect task_2_nginx_all | jq ".[].NetworkSettings.Networks"
{
  "bridge": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "88833bbfed71fcce0c79497d455d9b16f5d7ef82cc5fc51b7a0e9b3dc29d6839",
    "EndpointID": "5ce52188671913fe7ed592397269b9bd4764deb7759497165132db1853449f53",
    "Gateway": "172.17.0.1",
    "IPAddress": "172.17.0.2",
    "MacAddress": "8e:eb:84:f7:6b:af",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": null
  }
}

2.2 localhost

root@homelab:~# docker port task_2_nginx_local 
80/tcp -> 127.0.0.1:70

root@homelab:~# docker inspect task_2_nginx_local | jq ".[].NetworkSettings.Networks"
{
  "bridge": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "88833bbfed71fcce0c79497d455d9b16f5d7ef82cc5fc51b7a0e9b3dc29d6839",
    "EndpointID": "834785e248c4928bacabff34626d393ee3e14f4fc29c0734271b0b7b17ccebd0",
    "Gateway": "172.17.0.1",
    "IPAddress": "172.17.0.3",
    "MacAddress": "aa:c6:22:f6:90:10",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": null
  }
}

3) ss -lntp (или netstat) на хосте

3.1 Все интерфейсы

root@homelab:~# ss -tlpn | grep 69
LISTEN 0      4096         0.0.0.0:69        0.0.0.0:*    users:(("docker-proxy",pid=2648365,fd=8))
LISTEN 0      4096            [::]:69           [::]:*    users:(("docker-proxy",pid=2648372,fd=8))

3.2 localhost

root@homelab:~# ss -tlpn | grep 70
LISTEN 0      4096       127.0.0.1:70        0.0.0.0:*    users:(("docker-proxy",pid=2649501,fd=8))

4) ДОСТУПНОСТЬ (рассмотрим по максимуму)

4.1 Все интерфейсы

4.1.1 Внутри контейнера

root@homelab:~# docker exec -it task_2_nginx_all /bin/sh
/ # nc -zv localhost 80
localhost ([::1]:80) open

4.1.2 с самого хоста

root@homelab:~# curl -I localhost:69
HTTP/1.1 200 OK
Server: nginx/1.31.8
Date: Thu, 03 Dec 2026 16:49:41 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Wed, 21 Oct 2026 17:54:44 GMT
Connection: keep-alive
ETag: "6ad8fc64-380"
Accept-Ranges: bytes

4.1.3 С другого хоста

semio@semio-HYM-WXX:~$ curl -I 192.168.1.80:69
HTTP/1.1 200 OK
Server: nginx/1.31.8
Date: Thu, 03 Dec 2026 16:51:24 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Wed, 21 Oct 2026 17:54:44 GMT
Connection: keep-alive
ETag: "6ad8fc64-380"
Accept-Ranges: bytes

4.2 localhost

4.2.1 Внутри контейнера

root@homelab:~# docker exec -it task_2_nginx_local nc -zv localhost:80 
localhost:80 ([::1]:80) open

4.2.2 с самого хоста

root@homelab:~# curl -I localhost:70
HTTP/1.1 200 OK
Server: nginx/1.31.8
Date: Thu, 03 Dec 2026 16:53:54 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Wed, 21 Oct 2026 17:54:44 GMT
Connection: keep-alive
ETag: "6ad8fc64-380"
Accept-Ranges: bytes

4.2.3 с другого хоста (а не пойти бы тебе, Сёмочка, нахуй)

semio@semio-HYM-WXX:~$ curl -I 192.168.1.80:70
curl: (28) Failed to connect to 192.168.1.80 port 70 after 135008 ms: Could not connect to server

5) КОГДА СЕРВИСЫ НУЖНО ТОЛЬКО ЛОКАЛЬНО

- представим, что мы мегасуперсекретные ребята (NSA, CIA, FBI) или просто нам нужен непубличный сервис
- тогда, как вариант, чтобы сервисом мог пользоваться только тот, кто может зайти на машину, есть
- смысл сделать, чтобы сервис слушал только localhost

- ничего кроме суперсекретных агентов СРУ на этот вечер я не придумал..

