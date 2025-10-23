# Отчёт по заданию: DO2 Linux Network

Оглавление:

- [Part 1. Инструмент ipcalc](#part-1-инструмент-ipcalc)
  - [1.1. Сети и маски](#11-сети-и-маски)
  - [1.2. localhost](#12-localhost)
  - [1.3. Диапазоны и сегменты сетей](#13-диапазоны-и-сегменты-сетей)
- [Part 2. Статическая маршрутизация между двумя машинами](#part-2-статическая-маршрутизация-между-двумя-машинами)
  - [2.1. Добавление статического маршрута вручную](#21-добавление-статического-маршрута-вручную)
  - [2.2. Добавление статического маршрута с сохранением](#22-добавление-статического-маршрута-с-сохранением)
- [Part 3. Утилита iperf3](#part-3-утилита-iperf3)
- [Part 4. Сетевой экран](#part-4-сетевой-экран)
  - [4.1. Утилита iptables](#41-утилита-iptables)
  - [4.2. Утилита nmap](#42-утилита-nmap)
- [Part 5. Статическая маршрутизация сети](#part-5-статическая-маршрутизация-сети)
  - [5.1. Настройка адресов машин](#51-настройка-адресов-машин)
  - [5.2. Включение переадресации-ip-адресов](#52-включение-переадресации-ip-адресов)

---

## Part 1. Инструмент ipcalc

### 1.1. Сети и маски

1) Адрес сети 192.167.38.54/13

- Команда:

```
ipcalc 192.167.38.54/13
```

- Ответ: 192.160.0.0.19
- Скриншот: ![ipcalc_1_1_1](images/part1_1_1_ipcalc.png)

2) Переводы масок

- 255.255.255.0 → префикс и двоичная

  - Ответ: /24
  - Двоичная: 11111111.11111111.11111111.00000000
- /15 → обычная и двоичная

  - Ответ: 255.254.0.0
  - Двоичная: 11111111.11111110.00000000.00000000
- 11111111.11111111.11111111.11110000 → обычная и префикс

  - Ответ: 255.255.255.240
  - Префикс: /28

3) Мин/макс хост в сети 12.167.38.4 при масках:

- /8

  - Мин: 12.0.0.0  Макс: 12.255.255.255
- 11111111.11111111.00000000.00000000 (255.255.0.0)

  - Мин: 12.167.0.0  Макс: 12.167.255.255
- 255.255.254.0

  - Мин: 12.166.0.0  Макс: 12.167.255.255
- /4

  - Мин: 0.0.0.0  Макс: 15.255.255.255

### 1.2. localhost

Можно ли обратиться к приложению на localhost с IP:


| IP            | Да/Нет | Комментарий           |
| ------------- | ----------- | -------------------------------- |
| 194.34.23.100 | нет      | внешний адрес        |
| 127.0.0.2     | да        | принадлежит 127.x.x.x |
| 127.1.0.1     | да        | принадлежит 127.x.x.x |
| 128.0.0.1     | нет      | внешний адрес        |

### 1.3. Диапазоны и сегменты сетей

1) Публичные/частные IP


| IP             | Тип (публичный/частный) | Комментарий     |
| -------------- | ------------------------------------------ | -------------------------- |
| 10.0.0.45      | частный                             | 10.x.x.x                   |
| 134.43.0.2     | публичный                         |                            |
| 192.168.4.2    | частный                             | 192.168.x.x                |
| 172.20.250.4   | частный                             | 172.16.0.0–172.31.255.255 |
| 172.0.2.1      | публичный                         |                            |
| 192.172.0.1    | публичный                         |                            |
| 172.68.0.2     | публичный                         |                            |
| 172.16.255.255 | частный                             | 172.16.0.0–172.31.255.255 |
| 10.10.10.10    | частный                             | 10.x.x.x                   |
| 192.169.168.1  | публичный                         |                            |

2) Возможные адреса шлюза для сети 10.10.0.0/18:

- Кандидаты: 10.0.0.1, 10.10.0.2, 10.10.10.10, 10.10.100.1, 10.10.1.255
- Ответ: 10.10.0.2, 10.10.10.10, 10.10.1.255

---

## Part 2. Статическая маршрутизация между двумя машинами

Начальные действия:

- Подними две ВМ: ws1 и ws2.
- Вывести сетевые интерфейсы:

```
ip a
```

Скриншот(ы):

- ws1: ![ip_a_ws1](images/part2_ip_a_ws1.png)
- ws2: ![ip_a_ws2](images/part2_ip_a_ws2.png)

Настрой сетевой интерфейс внутренней сети:

- ws1 — IP 192.168.100.10, маска /16
- ws2 — IP 172.24.116.8, маска /12
- ws1:
- ![ip_ws1](images/part2_ip_ws1.png)
- ws2: ![ip_ws2](images/part2_ip_ws2.png)

Перезапуск сети:

```
sudo netplan apply
```

### 2.1. Добавление статического маршрута вручную

Добавить маршрут в обе стороны (пример):

```
sudo ip r add <сеть_назначения>/<префикс> via <ip_соседнего_интерфейса>
```

- Использованные команды (ws1):

```
sudo ip route add 172.24.116.8 dev enp0s3
```

- Использованные команды (ws2):

```
sudo ip route add 192.168.100.10 dev enp0s3
```

Проверка соединения (ping):

```
ping -c 4 <ip_второй_машины>
```

Скриншот(ы):

- ws1 → ws2: ![ping_ws1_ws2](./images/part2_ping_ws1_to_ws2.png)
- ws2 → ws1: ![ping_ws2_ws1](./images/part2_ping_ws2_to_ws1.png)

### 2.2. Добавление статического маршрута с сохранением

- ws1:![netplan_ws1](images/part2_netplan_ws1.png)
- ws2:![netplan_ws1](images/part2_netplan_ws2.png)

---

## Part 3. Утилита iperf3

### 3.1. Скорость соединения (переводы)

- 8 Mbps = 1 MB/s
- 100 MB/s = 800 000 Kbps
- 1 Gbps = 1000 Mbps

### 3.2. Измерение скорости между ws1 и ws2

- На сервере (например, ws2):

```
iperf3 -s
```

Скрин:

![iperf_server](./images/part3_iperf_server.png)

- На клиенте (например, ws1):

```
iperf3 -c <ip_ws2> -t 10
```

Скрин:

![iperf_client](./images/part3_iperf_client.png)

- Итоговая скорость: <1.76GB/sec>

---

## Part 4. Сетевой экран

### 4.1. Утилита iptables

Создай файл /etc/firewall.sh на обеих машинах.

Содержимое (ws1):

iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT

```sh
#!/bin/bash

# Flush existing rules and reset chains
iptables -F
iptables -X

iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT
iptables -A INPUT -p icmp -j ACCEPT
iptables -A OUTPUT -p icmp --icmp-type echo-reply -j REJECT

echo "Firewall rules applied."
```

Содержимое (ws2):

```sh
#!/bin/bash

# Flush existing rules and reset chains
iptables -F
iptables -X

iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

iptables -A OUTPUT -p icmp --icmp-type echo-reply -j REJECT
iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT
iptables -A INPUT -p icmp -j ACCEPT

echo "Firewall rules applied."
```

Запуск на обеих машинах:

```
sudo chmod +x /etc/firewall.sh
sudo /etc/firewall.sh
```

Скриншоты запуска:

- ws1: ![fw_run_ws1](./images/part4_fw_run_ws1.png)
- ws2: ![fw_run_ws2](./images/part4_fw_run_ws2.png)

Разница стратегий:

- В iptables из двух противоречивых правил выбирается первое, поэтому первая машина пингуется, а вторая - нет. К первой машине приходят реквесты, но она не имеет права отвечать, поэтому пинг не проходит, а вторая свободно принимает и отвечает.

### 4.2. Утилита nmap

- Найди машину, которая не пингуется:

```
ping -c 4 <ip_машины>
```

Скрин: ![ping_blocked](./images/part4_ping_blocked.png)

- Проверь nmap, что хост запущен (Host is up):

```
nmap <ip_машины>
```

Скрин: ![nmap_host_is_up](./images/part4_nmap_host_is_up.png)

---

## Part 5. Статическая маршрутизация сети

Сеть: part5_network

### 5.1. Настройка адресов машин

Настрой /etc/netplan/00-installer-config.yaml согласно схеме.

- ws11

Скрин: ![ws11_netplan](./images/part5_ws11_netplan.png)

- ws21

Скрин: ![ws21_netplan](./images/part5_ws21_netplan.png)

- ws22

Скрин: ![ws22_netplan](./images/part5_ws22_netplan.png)

- r1

Скрин: ![r1_netplan](./images/part5_r1_netplan.png)

- r2

Скрин: ![r2_netplan](./images/part5_r2_netplan.png)

Перезапуск сети и проверка адреса:

```
sudo netplan apply
ip -4 a
```

Скрин(ы):

- ws11: ![ws11_ip4](./images/part5_ws11_ip4.png)
- ws21: ![ws21_ip4](./images/part5_ws21_ip4.png)
- ws22: ![ws22_ip4](./images/part5_ws22_ip4.png)
- r1:
- ![r1_ip4](./images/part5_r1_ip4.png)
- r2:
- ![r2_ip4](./images/part5_r2_ip4.png)

Пинги:

- ws21 → ws22: ![ws21_ws22_ping](./images/part5_ws21_ws22_ping.png)
- ws11 → r1: ![ws11_r1_ping](./images/part5_ws11_r1_ping.png)

### 5.2. Включение переадресации IP-адресов

Включить на роутерах (r1, r2):

```
sudo sysctl -w net.ipv4.ip_forward=1
```

Проверка:

```
sysctl net.ipv4.ip_forward
```

Скрин(ы):

- r1:
- ![r1_ip_forward](./images/part5_r1_ip_forward.png)

Постоянное включение:

- Открой файл /etc/sysctl.conf и добавь строку:

```
net.ipv4.ip_forward = 1
```

- Применение и проверка:

```
sudo sysctl -p
sysctl net.ipv4.ip_forward
```

Скрин(ы):

- r1 sysctl.conf: ![r1_sysctl_conf](./images/part5_r1_sysctl_conf.png)

### 5.3. Установка маршрута по умолчанию

Пример добавления шлюза по умолчанию и проверка:

```
sudo netplan apply
ip r
```

Скрин(ы): ![ipr_default_added](./images/part5_ipr_default_added.png)

Проверка пинга до r2 с ws11 и перехват на r2:

```
# ws11
ping -c 4 <ip_r2>
# r2
sudo tcpdump -tn -i eth0
```

Скрин(ы):

- ws11 → r2 ping: ![ws11_ping_r2](./images/part5_ws11_ping_r2.png)
- r2 tcpdump: ![r2_tcpdump_eth0](./images/part5_r2_tcpdump_eth0.png)

### 5.4. Добавление статических маршрутов

Добавь статические маршруты в r1 и r2 в /etc/netplan/00-installer-config.yaml.
Пример для r1 маршрута в сеть 10.20.0.0/26:

Скрин(ы):

- r1 netplan: ![r1_routes_netplan](./images/part5_r1_netplan.png)
- r2 netplan: ![r2_routes_netplan](./images/part5_r2_netplan.png)

Применение и просмотр таблиц маршрутизации:

```
sudo netplan apply
ip r
```

Скрин(ы):

- r1 ip r: ![r1_ipr_routes](./images/part5_r1_ipr_routes.png)
- r2 ip r: ![r2_ipr_routes](./images/part5_r2_ipr_routes.png)

Проверка на ws11 специфичных маршрутов:

Скрин:

![ws11_ipr_list](./images/part5_ws11_ipr_list.png)

Объяснение:

- Для этих двух подсетей был выбран разный маршрут, тк одна из них находится с подсетью с wm11 и поэтому обращается к ней напрямую, а не через маршрутизатор

### 5.5. Построение списка маршрутизаторов

Запусти на r1 дамп трафика:

```
sudo tcpdump -tnv -i eth0
```

Скрин: ![r1_tcpdump_tnv_eth0](./images/part5_r1_tcpdump_tnv_eth0.png)

Построй трассировку от ws11 до ws21:

```
traceroute 10.20.0.20
```

Скрин:

![ws11_traceroute_ws21](./images/part5_ws11_traceroute_ws21.png)

Пояснение принципа работы traceroute по дампу r1: сначала пакет идет к gateway тк адресс находится в другой подсети, потом роутеры находят друг друга с помощью пинга, после r2 также находит wm21. Обратно пакет идет опять до gateway, через связь роутеров(они уже знают адрес друг друга, поэтому он идет напрямую), и дальше, чтобы найти куда вернуть ответ, r1 пингует wm11.

### 5.6. Использование протокола ICMP при маршрутизации

Перехват ICMP на r1:

```
sudo tcpdump -n -i eth0 icmp
```

Скрин:

![r1_tcpdump_icmp](./images/part5_r1_tcpdump_icmp.png)

Отправь пинг на несуществующий IP с ws11:

```
ping -c 1 10.30.0.111
```

Скрин:

![ws11_ping_nonexistent](./images/part5_ws11_ping_nonexistent.png)

---

## Part 6. Динамическая настройка IP с помощью DHCP

### 6.1. Настройка DHCP на r2

Файл /etc/dhcp/dhcpd.conf:

Скрин:![r2_dhcpd_conf](./images/part6_r2_dhcpd_conf.png)

Файл /etc/resolv.conf:

```
nameserver 8.8.8.8
```

Скрин: ![resolv_conf](./images/part6_resolv_conf.png)

Перезапуск DHCP и проверка:

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server --no-pager -l
```

Скрин:

![r2_dhcp_service](./images/part6_r2_dhcp_service.png)

### 6.2. Получение адреса ws21 и проверка связи

Перезагрузи ws21 или обнови интерфейс и проверь адрес:

```
ip a
```

Скрин: ![ws21_ip_a_dhcp](./images/part6_ws21_ip_a_dhcp.png)

Проверка пинга ws22 с ws21:

```
ping -c 4 10.20.0.10
```

Скрин:

![ws21_ping_ws22](./images/part6_ws21_ping_ws22.png)

### 6.3. MAC-адрес и DHCP на ws11

Файл /etc/netplan/00-installer-config.yaml (ws11):

Скрин: ![ws11_netplan_mac_dhcp](./images/part6_ws11_netplan_mac_dhcp.png)

### 6.4. DHCP на r1 с привязкой к MAC (ws11)

Файл /etc/dhcp/dhcpd.conf (r1):

Скрин: ![r1_dhcpd_conf_static](./images/part6_r1_dhcpd_conf_static.png)

тесты ip a:
Скрин(ы): ![r1_dhcp_tests](./images/part6_r1_dhcp_tests.png)

### 6.5. Обновление IP на ws21

Запроси обновление IP-адреса и заскринь до/после:

```
ip a
sudo dhclient -r
sudo dhclient
ip a
```

Скрины:

- До:
- ![ws21_ip_before](./images/part6_ws21_ip_before.png)
- После:
- ![ws21_ip_after](./images/part6_ws21_ip_after.png)

---

## Part 7. NAT

### 7.1. Открытие Apache на ws22 и r1

Измени файл /etc/apache2/ports.conf (ws22 и r1):

```
Listen 0.0.0.0:80
```

Скрины файлов:

- ![r1_ports_conf](./images/part7_r1_ports_conf.png)

Запусти Apache:

```
sudo service apache2 start
```

### 7.2. Настройка фаервола на r2 (базовые правила для FORWARD)

Скрипт по аналогии с Частью 4, добавь начальные правила и проверь, что без разрешения ICMP пинг не проходит:

```
iptables -F
iptables -F -t nat
iptables -P FORWARD DROP
```

Запусти скрипт и проверь ping между ws22 и r1:

```
ping -c 4 <ip_r1_или_ws22>
```

Ожидание: при этих правилах ping не проходит.
Скрин(ы): ![ping_drop_fw](./images/part7_ping_drop_fw.png)

Разреши ICMP форвардинг и повтори тест:

```
iptables -A FORWARD -p icmp -j ACCEPT
```

Скрин(ы): ![ping_allow_icmp_fw](./images/part7_ping_allow_icmp_fw.png)

---

### 7.3. SNAT (MASQUERADE) для локальной сети за r2

Требование: при запуске файла с этими правилами ws22 не должна пинговаться с r1.

Скрин содержимого файла:

![r2_fw_snat](./images/part7_r2_fw_snat.png)

Проверка ICMP (ws22 ↔ r1):

```
# с ws22
ping -c 4 10.20.0.1
```

Скрин:![ws22_ping_r1_snat](./images/part7_ws22_ping_r1_snat.png)

---

### 7.4. DNAT на r2: внешний порт 8080 → ws22:80

Цель: обеспечить доступ извне к веб‑серверу Apache на ws22 через r2:8080. Учти, что создаётся новое TCP‑соединение к ws22:80, нужно разрешить форвардинг этого трафика.

Добавь в скрипт r2 следующие правила:

Скрин изменённого файла: ![r2_fw_dnat](./images/part7_r2_fw_dnat.png)

---

### 7.5. Тест TCP для SNAT

С ws22 подключись к Apache на r1:

Скрин с вызовом и выводом: ![telnet_snat_ws22_to_r1](./images/part7_telnet_snat_ws22_to_r1.png)

### 7.6. Тест TCP для DNAT

С r1 подключись к Apache на ws22 через r2:8080:

Скрин с вызовом и выводом: ![telnet_dnat_r1_to_ws22_via_r2](./images/part7_telnet_dnat_r1_to_ws22_via_r2.png)
