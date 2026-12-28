# Лабораторная работа №3. VLAN, маршрутизация между VLAN

**Выполнили:** Зернова, Боброва,Сковпень  
**Группа:** 439

## Топология

![Топология](![alt text](топология.jpg))

## Вопрос 1

**Какие VLAN есть на SW2? Какие интерфейсы находятся в VLAN 10? Что показывает `show interfaces trunk` на SW1?**

На коммутаторе SW2 существуют VLAN 1 (default), VLAN 10 (STUDENTS), VLAN 20 (TEACHERS) и VLAN 99 (NATIVE). В VLAN 10 находится порт Fa0/1, подключённый к PC0. В VLAN 20 — Fa0/2, подключённый к PC1. VLAN 99 используется как native VLAN на транках.

На SW1 транковыми являются интерфейсы Fa0/23 и Fa0/24 (по скриншоту; в текстовом варианте также указан Gi0/1). Режим — 802.1Q, разрешены VLAN 10, 20, 99, native VLAN — 99.

** SW2# show vlan brief **

```text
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

 SW2# show vlan id 10

 VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   STUDENTS                         active    Fa0/1

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ 
10   enet  100010     1500   -     -      -     -    -     0      0

SW1# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      99
Fa0/24      on           802.1q         trunking      99

Port        Vlans allowed on trunk
Fa0/23      10,20,99
Fa0/24      10,20,99

Port        Vlans allowed and active in management domain
Fa0/23      10,20,99
Fa0/24      10,20,99

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/23      10,20,99
Fa0/24      none
```

## Вопрос 2

**Чем отличаются заголовки Ethernet в Inbound и Outbound PDU Details? Чему равно значение TCI?**

Во входящем кадре (Inbound) на access-порту тега 802.1Q нет. В исходящем кадре (Outbound) на транке появляется заголовок Ethernet 802.1Q с тегом VLAN. Для VLAN 10 поле TCI равно `0x000A` в HEX, то есть **10** в DEC. VID = 10.

```text
TCI (HEX): 0x000A
TCI (DEC): 10
VID:       10
```
![alt text](пакет.jpg)

## Вопрос 3

**В каких VLAN находятся PC0 и PC1? Почему SW2 не отправил ARP Request в сторону PC1?**

PC0 находится в VLAN 10 (STUDENTS), PC1 — в VLAN 20 (TEACHERS). ARP Request от PC0 является широковещательным кадром VLAN 10. Коммутатор распространяет такой кадр только внутри VLAN 10, поэтому он не отправляется через порт Fa0/2 к PC1, который принадлежит VLAN 20. В этом и заключается изоляция между VLAN.

## Вопрос 4

**Результат ping между PC0 и PC1. Вывод `show ip interface brief` на R1. Вывод `show mac address-table` на SW1. Сколько записей с MAC-адресом R1 и почему?**

PC0 (`192.168.10.101`) и PC1 (`192.168.20.101`) находятся в разных VLAN. После настройки сабинтерфейсов R1 связь между ними обеспечивается маршрутизацией Router-on-a-stick. Первый ping может потерять первые пакеты из-за ARP и сходимости, затем ответы приходят.

**Ping PC0 → PC1 **

```text
C:\>ping 192.168.20.101

Pinging 192.168.20.101 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 192.168.20.101:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)

C:\>ping 192.168.20.101

Pinging 192.168.20.101 with 32 bytes of data:

Reply from 192.168.20.101: bytes=32 time<1ms TTL=127
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127
Reply from 192.168.20.101: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.20.101:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    ```
    Вывод `R1#show ip interface brief`:

   ```
   Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned         YES  unset  up                    up
GigabitEthernet0/0.10  192.168.10.1       YES manual  up                    up
GigabitEthernet0/0.20  192.168.20.1       YES manual  up                    up
GigabitEthernet0/1     unassigned         YES unset  administratively  down   down
GigabitEthernet0/2     unassigned         YES unset  administratively  down   down
Vlan1                  unassigned         YES unset  administratively  down   down 

Пример вывода `SW1#show mac address-table`:

          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0003.e4e6.d718    DYNAMIC     Fa0/23
   1    00e0.b0b2.5d18    DYNAMIC     Fa0/24
  10    0005.5e56.b401    DYNAMIC     Gig0/1
  20    0005.5e56.b401    DYNAMIC     Gig0/1
  99    0005.5e56.b401    DYNAMIC     Gig0/1

## Вопрос 5

**Результаты ping. Выводы `show ip interface brief` и `show ip route` на MSW1.**

PC4 (`192.168.30.101`) и PC5 (`192.168.40.101`) находятся в разных VLAN. Маршрутизация между ними выполняется многоуровневым коммутатором MSW1 через SVI Vlan30 и Vlan40. После настройки статических маршрутов PC4 может обращаться к PC0 через MSW1 и R1.

**Ping PC4 → PC5 (`192.168.40.101`)**

```text
C:\>ping 192.168.40.101

Pinging 192.168.40.101 with 32 bytes of data:

Reply from 192.168.40.101: bytes=32 time<1ms TTL=127
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127
Reply from 192.168.40.101: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.40.101:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

    Ping PC4 → PC0 (192.168.10.101)

C:\>ping 192.168.10.101

Pinging 192.168.10.101 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 192.168.10.101:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
    После применения статических маршрутов в текстовом ответе ожидается успешный ping:

Reply from 192.168.10.101: bytes=32 time=1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126

Вывод `MSW1#show ip interface brief`:
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/1        unassigned      YES unset  up                    up
FastEthernet0/2        unassigned      YES unset  up                    up
FastEthernet0/3        unassigned      YES unset  administratively down down
FastEthernet0/4        unassigned      YES unset  administratively down down
FastEthernet0/5        unassigned      YES unset  administratively down down
FastEthernet0/6        unassigned      YES unset  administratively down down
FastEthernet0/7        unassigned      YES unset  administratively down down
FastEthernet0/8        unassigned      YES unset  administratively down down
FastEthernet0/9        unassigned      YES unset  administratively down down
FastEthernet0/10       unassigned      YES unset  administratively down down
FastEthernet0/11       unassigned      YES unset  administratively down down
FastEthernet0/12       unassigned      YES unset  administratively down down
FastEthernet0/13       unassigned      YES unset  administratively down down
FastEthernet0/14       unassigned      YES unset  administratively down down
FastEthernet0/15       unassigned      YES unset  administratively down down
FastEthernet0/16       unassigned      YES unset  administratively down down
FastEthernet0/17       unassigned      YES unset  administratively down down
FastEthernet0/18       unassigned      YES unset  administratively down down
FastEthernet0/19       unassigned      YES unset  administratively down down
FastEthernet0/20       unassigned      YES unset  administratively down down
FastEthernet0/21       unassigned      YES unset  administratively down down
FastEthernet0/22       unassigned      YES unset  administratively down down
FastEthernet0/23       unassigned      YES unset  administratively down down
FastEthernet0/24       unassigned      YES unset  administratively down down
GigabitEthernet0/1     10.0.0.2        YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  down                  down
Vlan1                  unassigned      YES unset  administratively down down
Vlan30                 192.168.30.1    YES manual up                    up
Vlan40                 192.168.40.1    YES manual up                    up


Вывод `MSW1#show ip route`:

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
C    192.168.30.0/24 is directly connected, Vlan30
C    192.168.40.0/24 is directly connected, Vlan40