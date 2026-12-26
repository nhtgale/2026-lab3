# Лабораторная работа №3. VLAN, маршрутизация между VLAN

**Выполнили:** Боброва,Зернова,Сковпень.
**Группа:** 439

## Топология

![topologil3.jpg](srin3/topologil3.jpg)

## Вопрос 1

**Какие VLAN есть на SW2? Какие интерфейсы находятся в VLAN 10? Что показывает `show interfaces trunk` на SW1?**

На SW2 созданы VLAN 10 (STUDENTS), VLAN 20 (TEACHERS) и VLAN 99 (NATIVE). Также присутствует VLAN 1 по умолчанию. В VLAN 10 находится порт Fa0/1, подключённый к PC0.

Вывод `SW2#show vlan brief`:

```text
SW2#show vl bri ![alt text](скрины/brief.jpg)
```

Вывод `SW2#show vlan id 10`:

```text
SW2#show vlan id 10

![alt text](скрины/v10.jpg)
```

На SW1 настроены три магистральных интерфейса: Gi0/1, Fa0/23 и Fa0/24. Для них разрешены VLAN 10 и 20, Native VLAN — 99.

Вывод `SW1#show interfaces trunk`:

```text
SW1#show interfaces trunk
(скрины/trunk.jpg)


## Вопрос 2

**Чем отличаются заголовки Ethernet в Inbound и Outbound PDU Details? Чему равно значение TCI?**

В Inbound PDU Details кадр поступает на access-порт без тега 802.1Q. В Outbound PDU Details при передаче через trunk-коммутатор добавляет тег 802.1Q, содержащий номер VLAN.

PC0 находится в VLAN 10, поэтому VID равен 10. При нулевых значениях PCP и DEI поле TCI имеет значение `0x000A` в HEX, что равно **10** в DEC.

```text
TCI (HEX): 0x000A
TCI (DEC): 10
VID:       10
```

![poket.jpg](srin3/poket.jpg)

## Вопрос 3

**В каких VLAN находятся PC0 и PC1? Почему SW2 не отправил ARP Request в сторону PC1?**

PC0 находится в VLAN 10 (STUDENTS), а PC1 — в VLAN 20 (TEACHERS). ARP Request от PC0 является широковещательным кадром VLAN 10. Коммутатор распространяет его только внутри VLAN 10, поэтому кадр не отправляется через порт Fa0/2 к PC1, который принадлежит VLAN 20.

## Вопрос 4

**Результат ping между PC0 и PC1. Вывод `show ip interface brief` на R1. Вывод `show mac address-table` на SW1. Сколько записей с MAC-адресом R1 и почему?**

show ip interface brief на R1 — скриншот. В выводе увидишь Gi0/0 (up), Gi0/0.10 с адресом 192.168.10.1, Gi0/0.20 с 192.168.20.1, Gi0/1 с 10.0.0.1.
 show mac address-table на SW1 — скриншот. Найди MAC-адрес R1 (его можно посмотреть в Config → Interfaces на R1). Ответ:записей с MAC R1 будет две: одна в VLAN 10, другая в VLAN 20, обе на интерфейсе Gi0/1. Это потому, что R1 физически один порт, но логически через сабинтерфейсы живёт сразу в двух VLAN — коммутатор считает его членом обоих VLAN. Отличаются записи номером VLAN.

![pinging.jpg](srin3/pinging.jpg)

```



Вывод `R1#show ip interface brief`:

``![alt text](<скрины/show ip.jpg>)`
```

Пример вывода `SW1#show mac address-table`:

![msadres.jpg](srin3/msadres.jpg)


```

MAC-адрес R1 отображается в двух записях: одна относится к VLAN 10, другая — к VLAN 20. Коммутатор ведёт таблицу MAC-адресов отдельно для каждого VLAN. Один и тот же физический интерфейс маршрутизатора используется сабинтерфейсами обоих VLAN, поэтому MAC-адрес может совпадать, а записи отличаются номером VLAN.

## Вопрос 5

**Результаты ping. Выводы `show ip interface brief` и `show ip route` на MSW1.**

show ip interface brief на MSW1 — скриншот. Ожидаемо: Fa0/1 up (VLAN 30), Fa0/2 up (VLAN 40), Vlan30 — 192.168.30.1, Vlan40 — 192.168.40.1, Gi0/1 — 10.0.0.2, всё up/up.
 show ip route на MSW1 — скриншот. В выводе должны быть: три сети с пометкой C(connected: 10.0.0.0/30, 192.168.30.0/24, 192.168.40.0/24) и одна с пометкой S (static: 192.168.10.0/24 через 10.0.0.1).

Результат `ping 192.168.40.101` на ПК4:
```
![maximym.jpg](srin3/maximym.jpg)
```

После настройки статических маршрутов PC4 может обращаться к PC0 через R1 и MSW1.

Результата `ping 192.168.10.101` на ПК4:

```text
C:\>ping 192.168.10.101

Pinging 192.168.10.101 with 32 bytes of data:

Reply from 192.168.10.101: bytes=32 time=1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126
Reply from 192.168.10.101: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.10.101:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

Вывод `MSW1#show ip interface brief`:

![interfacr.jpg](srin3/interfacr.jpg)

Вывод `MSW1#show ip route`:

`![royt.jpg](скрины/royt.jpg)  
