# Отчет по лабораторной работе №3

**Выполнили:**
 Мотков М. Ю.
 Айдинян Г. Э.
 Макаров Е. А.

**Группа:** гр. 439

---

## Топология

![Конечная топология сети](figures/image-1.png)

---

## Ответы на вопросы

### Вопрос 1. Проверка конфигурации VLAN и транковых каналов

1. **Список VLAN на коммутаторе `SW2` (`show vlan brief`):**

```text
SW2# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Gig0/1, Gig0/2
10   STUDENTS                         active    Fa0/1
20   TEACHERS                         active    Fa0/2
99   NATIVE                           active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active    
```

2. **Детальная информация по VLAN 10 на `SW2` (`show vlan id 10`):**

```text
SW2#show vlan id 10

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   STUDENTS                         active    Fa0/1

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
10   enet  100010     1500  -      -      -        -    -        0      0     
```

3. **Состояние транковых портов на коммутаторе `SW1` (`show interfaces trunk`):**

```text
SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      99
Fa0/24      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Fa0/23      10,20
Fa0/24      10,20

Port        Vlans allowed and active in management domain
Fa0/23      10,20
Fa0/24      10,20

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/23      10,20
Fa0/24      10,20
```
---

### Вопрос 2. Анализ тегирования кадров 802.1Q в транковом канале

![Заголовок Ethernet 802.1Q на SW2](figures/image-2.png)

При прохождении кадра из VLAN 10 (`PC0`, порт `Fa0/1`) через транковый порт `Fa0/24` коммутатор `SW2` добавляет 4-байтовый тег **IEEE 802.1Q**:
* **TPID:** `0x8100` (маркер тега 802.1Q).
* **TCI:** `0x000A` (VLAN ID = `10` в десятичной системе для `STUDENTS`).

---

### Вопрос 3. Межсетевое взаимодействие между разными VLAN до настройки маршрутизации

При попытке отправить эхо-запрос (`ping 192.168.20.101`) с `PC0` (VLAN 10) на `PC1` (VLAN 20) до настройки маршрутизатора `R1` все пакеты теряются (`100% loss`, `Request timed out`). Это происходит потому, что каждая VLAN представляет собой отдельный широковещательный домен и изолированную IP-подсеть, а коммутатор второго уровня (`SW2`) не выполняет маршрутизацию между разными подсетями.

---

### Вопрос 4. Проверка маршрутизации между VLAN по схеме Router-on-a-Stick (`R1`)

1. **Проверка связности между VLAN 10 и VLAN 20 с `PC0` (`ping 192.168.20.101`):**

```text
C:\>ping 192.168.20.101

Pinging 192.168.20.101 with 32 bytes of data:

Request timed out.
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.20.101:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

2. **Статус подинтерфейсов на маршрутизаторе `R1` (`show ip interface brief`):**

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES unset  up                    up 
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up 
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up 
GigabitEthernet0/1     10.0.0.1        YES manual up                    up 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down 
```

3. **Таблица MAC-адресов на коммутаторе `SW1` (`show mac address-table`):**

```text
SW1#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0002.4a19.2118    DYNAMIC     Fa0/23
   1    0006.2a8a.6418    DYNAMIC     Fa0/24
  10    0002.161e.1501    DYNAMIC     Gig0/1
  10    0006.2a75.95b3    DYNAMIC     Fa0/23
  10    0006.2a8a.6418    DYNAMIC     Fa0/24
  20    0002.161e.1501    DYNAMIC     Gig0/1
  20    0006.2a8a.6418    DYNAMIC     Fa0/24
  20    00e0.f7e3.3cdb    DYNAMIC     Fa0/23 
```
---

### Вопрос 5. Проверка маршрутизации на коммутаторе третьего уровня (`MSW1`) и сквозной связности

1. **Проверка связности между VLAN 30 и VLAN 40, а также сквозной связности с VLAN 10 с `PC4` (`ping 192.168.40.101` и `ping 192.168.10.101`):**

```text
C:\>ping 192.168.40.101

Pinging 192.168.40.101 with 32 bytes of data:

Request timed out.
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.40.101:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.10.101

Pinging 192.168.10.101 with 32 bytes of data:

Request timed out.
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.10.101:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
2. **Статус интерфейсов и SVI на коммутаторе `MSW1` (`show ip interface brief`):**

```text
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES unset  up                    up 
FastEthernet0/2        unassigned      YES unset  up                    up 
GigabitEthernet0/1     10.0.0.2        YES manual up                    up 
Vlan30                 192.168.30.1    YES manual up                    up 
Vlan40                 192.168.40.1    YES manual up                    up
```

3. **Таблица маршрутизации на коммутаторе `MSW1` (`show ip route`):**

```text
MSW1>show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 1 subnets
C       10.0.0.0 is directly connected, GigabitEthernet0/1
S    192.168.10.0/24 [1/0] via 10.0.0.1
S    192.168.20.0/24 [1/0] via 10.0.0.1
C    192.168.30.0/24 is directly connected, Vlan30
C    192.168.40.0/24 is directly connected, Vlan40
```
