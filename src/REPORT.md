# DO2_LinuxNetwork by nickshar
****

## Часть 1. Инструмент ipcalc
#### Установка ipcalc
- Ввод команды `sudo apt install ipcalcl`

![install_ipcalc](screenshots/install_ipcalc.png)
### 1.1 Сети и маски
- Определение сети `192.167.38.54/13`

![check_ipcalc_1](screenshots/iploclacl_check.png)
- Перевод маски `255.255.255.0` префиксную и двичную запись

![convert_mask_1](screenshots/ipcalc_convert_mask_to_pref+.png)

- Перевод `/15` в обычную и двоичную запись

![convert_mask_2](screenshots/ipcalck_convert_,ask_to_base+.png)
- Перевод `11111111.11111111.11111111.11110000` перевод в обычную запись

![convert_mask_3](screenshots/ipcalc_convert_from_binery_to_base.png)
- Максимальный и минимальный хост в сети `12.167.38.4`

![min_max_host_1](screenshots/ipcalc_min_max_host.png)
### 1.2 localhost
- Проверка обращения к ip адресам `/8`, `11111111.11111111.00000000.00000000`, `255.255.254.0` и `/8`

![localhost_check_ip](screenshots/localhost_check_ip.png)
### 1.3 Диапазоны и сегменты сетей
 **Распрделение на приватные и публичные ip адреса**:
- Приватные:
    - `10.0.0.45`
    - `192.168.4.2`
    - `172.16.255.255`
    - `10.10.10.10`
    - `172.20.250.4`
- Публичные:
    - `172.0.2.1`
    - `192.172.0.1`
    - `134.43.0.2`
    - `172.68.0.2`
    - `192.169.168.1`

**Распредление на возможные и не возможные шлюзы у сети `10.10.0.0/18`**:  
- Возможны
    - `10.10.0.2`
    - `10.10.10.10`
    - `10.10.1.255`
- Невозможны
    - `10.0.0.1`
    - `10.10.100.1`
****

## Часть 2. Статическая маршрутизация между двумя машинами
**Создание двух машин**

- Ввод команды на обеих машинах `ip a`
- ws1

![ws1_ip_a](screenshots/ws1_ip_a.png)
- ws2 

![ws2_ip_a](screenshots/ws2_ip_a.png)

- Смена адреса **ws1** - `192.168.100.10/16`

![ws1_swap_ip](screenshots/ws1_swap_ip.png)
- Смена адреса **ws2** - `172.24.116.8/12`

![ws2_swap_ip](screenshots/ws2_swap_ip.png)

- Сохранение сетевых конфигураций на машинах
- ws1

![ws1_save_net_config](screenshots/ws1_save_net_config.png)
- ws2

![ws2_save_net_config](screenshots/ws2_save_net_config.png)
- `reboot`

### 2.1 Добавление статического маршрута вручную
- Установить адавпетеры на каждую машину с названитем `enp0s8`
- Добавление статических маршрутов между машинами с помощью команды `ip r add`

Формат записи - `sudo ip r add <address> dev enp0s3`

- ws1

![ws1_static_connect_connect_to_ws2](screenshots/ws1_static_connect_to_ws2.png)
- ws2

![ws2_static_connect_connect_to_ws1](screenshots/ws2_static_connect_to_ws1.png)

### 2.2 Добавление статического маршрута с сохранением
- `reboot`
- Редактирование файла `/etc/netplan/00-installer-config.yaml`
- ws1

![ws1_static_connect_with_save](screenshots/ws1_static_connect_with_save.png)
![ws1_save_config_and_reboot](screenshots/ws1_save_config_and_reboot.png)
- ws2

![ws2_static_connect_with_save](screenshots/ws2_static_connect_with_save.png)
![ws2_save_config_and_reboot](screenshots/ws2_save_config_and_reboot.png)

- Пропинговка соединения между машинами

- ws1

![ws1_pinging_static_connect_with_save](screenshots/ws1_pinging_static_connect_with_save.png)
- ws2

![ws2_pinging_static_connect_with_save](screenshots/ws2_pinging_static_connect_with_save.png)
****

## Часть 3. Утилита iperf3
### 3.1 Скорость соединения
- 8 Mbps = 1 MB/s
- 100 MB/s = 100000 Kbps
- 100 Gbps = 100000 Mbps

**Установка iperf3** `sudo apt-get install iperf3`

### 3.2 Утилита iperf3
- Создание сервера на **ws1**

![ws1_create_server_for_check_net_speed](screenshots/ws1_create_server_for_check_net_speed.png)
- Проверка скорости передачи пакетов на **ws2**

![ws2_check_net_speed](screenshots/ws2_check_net_speed.png)
****

## Часть 4. Сетевой экран
## 4.1 Утилита iptables
**Создание файла `/etc/firewall.sh`, для имитации фаерволла**
- ws1

![ws1_firewall](screenshots/ws1_firewall.png)
- ws2

![ws2_firewall](screenshots/ws2_firewall.png)

Разница между стратегиями, применяемыми в файлах ws1 и ws2, заключается в порядке применения разрешающих и запрещающих правил. В ws1 сначала устанавливается запрещающее правило, а затем разрешающее. Это означает, что все входящие пакеты будут отбрасываться, кроме тех, которые соответствуют разрешающим правилам (SSH, HTTP, ICMP). В ws2 все происходит наоборот - сначала задается разрешающее правило, а только потом идут запрещающие правила. Это означает, что все входящие пакеты будут приняты, кроме тех, которые соответствуют запрещающим правилам (SSH, HTTP, ICMP).\
\
Таким образом, машина ws1 пингуется, потому что на ней установлена стратегия, разрешающая ICMP-трафик (iptables -t filter -A INPUT -p icmp -j ACCEPT), а машина ws2 не пингуется, потому что на ней установлена стратегия, запрещающая ICMP-трафик (iptables -t filter -A INPUT -p icmp -j REJECT).

### 4.2 Утилита nmap
**Пингование и проверка соединения через nmap**
- ws1

![ws1_firewall_ping_check](screenshots/ws1_firewall_ping_check.png)

- ws2

![ws2_firewall_ping_check](screenshots/ws2_firewall_ping_check.png)
****

## Часть 5. Статическая маршрутизация сети
- Созадны машины с включеными сетевыми адаптерами под именами `enp0s8` и для машин в качестве роутеров был включен сетевой адаптер под именем `enp0s9`.Для дальнейшнего соединения между двумя роутерами.

### 5.1 Настройка адресов машин
- ws11

![ws11_netplan_config](screenshots/ws11_netplan_config.png)
- ws21

![ws21_netplan_config](screenshots/ws21_netplan_config.png)
- ws22

![ws22_netplan_config](screenshots/ws22_netplan_config.png)
- r1

![r1_netplan_config](screenshots/r1_netplan_config.png)
- r2

![r2_netplan_config](screenshots/r2_netplan_config.png)
- После какждого изменения в конфигурация на каждой из машин применяется сохранение с помощью команды `sudo netplan apply`

Ипользоваение команды `ip -4 a` и ping
- Пингование между ws21 и ws22

![ws21_ping_to_ws22](screenshots/ws21_ping_to_ws22.png)
- Пингование между ws11 и r1

![ws11_ping_to_r1](screenshots/ws11_ping_to_r1.png)
### 5.2 Включение переадресации IP-адресов
Перенаправление через команду `sudo sysctl net.ipv4.ip_forward=1`
- r1

![r1_sysctl_command](screenshots/r1_sysctl_command.png)
- r2

![r2_sysctl_command](screenshots/r2_sysctl_command.png)

Перенаправление через изменение конфигурационного файла `sudo vim /etc/sysctl.conf`
- r1

![r1_sysctl_config](screenshots/r1_sysctl_config.png)
- r2

![r2_sysctl_config](screenshots/r2_sysctl_config.png)
### 5.3 Установка маршрута по-умолчанию
- ws11

![ws11_ip_r](screenshots/ws11_ip_r.png)
![ws11_netplan_config](screenshots/ws11_netplan_route.png)
- ws21

![ws21_ip_r](screenshots/ws21_ip_r.png)
![ws21_netplan_config](screenshots/ws21_netplan_route.png)
- ws22

![ws22_ip_r](screenshots/ws22_ip_r.png)
![ws22_netplan_config](screenshots/ws22_netplan_route.png)

- Пингование с помощью команды `sudo tcpdump -tn enp0s8`

![ws11_ping_with_tcpdump](screenshots/ws11_ping_with_tcpdump.png)
### 5.4 Добавление статических маршрутов
Добавление статичсеских соединений на машинах в качестве роутеров
- r1

![r1_connect_to_r2](screenshots/r1_connect_to_r2.png)
![r1_check_connect_to_r2](screenshots/r1_check_connect_to_r2.png)
- r2

![r2_connect_to_r1](screenshots/r2_connect_to_r1.png)
![r2_check_connect_to_r1](screenshots/r2_check_connect_to_r1.png)
- ws11

![ws11_check_ip_connects](screenshots/ws11_check_ip_connects.png)

Для адреса 10.10.0.0/18 был выбран особый маршрут, отличный от маршрута по умолчанию (0.0.0.0/0). Это связано с тем, что машина ws11 подключена к сети 10.10.0.0/18 и имеет IP-адрес 10.10.0.2. Для всех остальных адресов используется маршрут по умолчанию, указанный в файле как 10.10.0.1.
### 5.5 Построение списка маршрутизаторов
- Ввод команды `tcpdump -tnv -i enp0s9` на r1 машине

![r1_tcpdump_to_enp0s9](screenshots/r1_tcpdump_to_enp0s9.png)
- Ввод команды `traceroute 10.20.0.10` от машины ws11 до ws21

![ws11_traceroute_to_ws21](screenshots/ws11_traceroute_to_ws21.png)
### 5.6 Использование протокола ICMP при маршрутизации
- Пингование адреса `10.30.0.111` на ws11

![ws11_ping_uncorrect_ip](screenshots/ws11_ping_uncorrect_ip.png)
- Запуск перехвата трафика на r1

![r1_tcpdump_to_enp0s8](screenshots/r1_tcpdump_to_enp0s8.png)
****

## Часить 6. Динамическая настройка IP с помощью DHCP
- Устновка DHCP Server на r2 `sudo apt install isc-dhcp-server`
- Редактирование `/etc/dhcp/dhcpd.conf` на r2

![r2_edit_dhcpd_config](screenshots/r2_edit_dhcpd_config.png)
- Редактирование `/etc/resolv.conf` на r2

![r2_edit_resolv_config](screenshots/resolv_config.png)
- Перезапуск DHCP сервиса

![r2_reboot_dhcp_services](screenshots/r2_reboot_dhcp_services.png)

- Изменение сетевых конфигурация на ws21 и ws22 для работы DHCP

![ws21_dhcp_connect](screenshots/ws21_dhcp_connect.png)
![ws22_dhcp_connect](screenshots/ws22_dhcp_connect.png)
- Перезагрузка машин ws21 и ws 22 `sudo systemctl reboot`
- Проверка изенения адресов через `ip a` и тесетирование через `ping -c 3 10.10.0.3` на машине ws22

![ws22_check_ping_to_ws21](screenshots/ws22_check_ping_to_ws21.png)
- Устновка DHCP Server на r1 `sudo apt install isc-dhcp-server`
- Редактирование `/etc/dhcp/dhcpd.conf` на r1

![r1_edit_dhcpd_config](screenshots/r1_edit_dhcpd_config.png)
- Редактирование `/etc/resolv.conf` на r1

![r2_edit_resolv_config](screenshots/resolv_config.png)
- Такой же перезапуск DHCP сервиса как и на r1
- Изменение сетевых конфигурация на ws11 и присоединение к mac-адресу

![ws11_dhcp_connect](screenshots/ws11_macaddress.png)
- Проверка изенения адресов через `ip a` и тесетирование через `ping -c 3 10.10.0.3` на машине ws11

![ws22_check_ping_to_ws21](screenshots/ws11_check_ping_to_ws21.png)
- Смена ip адреса у ws22
 

Старый ip

![ws22_old_ip](screenshots/ws22_old_ip.png) 
    
Новый ip

![ws22_new_ip](screenshots/ws22_new_ip.png)

- Было устновлен статический адрес по mac-адресу, как и с ws11
****

## Часть 7. NAT
- Устнаовка apache2 с помощью команды `sudo apt install apache2`
- Редактирование конфигурационного файла `/etc/apache2/ports.conf` на машинах r1 и ws22

![open_apache2](screenshots/open_apache2.png)
- Запуск apache2 сервиса на r1

![r1_apache2_start](screenshots/r1_apache2_start.png)
- Запуск apache2 серсвиса на ws22

![ws22_apache2_start](screenshots/ws22_apache2_start.png)
- Проверка работы apache2 сервиса на r1 и ws22

![r1_check_apache2_working](screenshots/r1_check_apache2_working.png)
![ws22_check_apache2_working](screenshots/ws22_check_apache2_working.png)

- Настрока фаервола


    - Удаление правил в таблице filter - iptables -F
    - Удаление правил в таблице "NAT" - iptables -F -t nat
    - Отбрасывать все маршрутизируемые пакеты - iptables --policy FORWARD DROP

![r2_firewall_1](screenshots/r2_firewall_1.png)
- Применение параметров фаервола

![r2_firewall_apply](screenshots/r2_firewall_apply.png)
- Проверка пингованием между ws22 и r1

![ws22_ping_to_r1](screenshots/ws22_ping_to_r1.png)
- Добавление в фаервол разрешение на icmp пакеты для пингования

![r2_firewall_2](screenshots/r2_firewall_2.png)
- Применение параметров фаервола

![r2_firewall_apply](screenshots/r2_firewall_apply_2.png)
- Проверка пингованием между ws22 и r1

![ws22_ping_to_r1](screenshots/ws22_ping_to_r1_2.png)
- Добавление правил SNAT и DNAT

![r2_firewall_3](screenshots/r2_firewall_3.png)
- Применение параметров фаервола

![r2_firewall_apply_3](screenshots/r2_firewall_apply_3.png)
- Просулшивание enp0s8

![r1_dumping](screenshots/r1_dumping.png)

- Проверка соединения с r1 с помощью telnet

![ws22_telnet_check](screenshots/ws22_telnet_check.png)
****
