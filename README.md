# Практичне заняття 1.16. Впровадження IPS в мережу

## 1. Топологія

| Вузол | Призначення | Підключення |
|---|---|---|
| NAT2 | вихід в Інтернет | Core e0/0 |
| PC1 | клієнт, 10.0.137.249/24 | Core e0/1 |
| Suricata e0 | керування та оновлення, 10.0.137.43 | Core e0/2 |
| Suricata e1 (eth1) | прийом копії трафіку | Core e0/3 |

![Топологія](01-topology.jpg)

Рис. 1. Топологія мережі

## 2. Розгортання Suricata

Додано сервер Ubuntu 20.04 з двома мережевими картами, змінено стандартний пароль командою `passwd`, далі виконано:

```
apt update && apt upgrade -y
add-apt-repository ppa:oisf/suricata-stable
apt update
apt install -y suricata
```

Перша спроба додати репозиторій завершилася помилкою отримання ключа, друга пройшла успішно.

![Встановлення](02-install.jpg)

Рис. 2. Встановлено Suricata 8.0.9

## 3. Інтеграція в мережу (режим IDS)

На комутаторі Core налаштовано дзеркалювання порту клієнта на порт сервера:

```
monitor session 1 source interface Ethernet0/1 rx
monitor session 1 destination interface Ethernet0/3
```

![Дзеркалювання](05-mirror.jpg)

Рис. 3. Перевірка `show monitor session 1`

Спочатку дзеркалювалися два порти в обох напрямках (`both`), але на eth1 не приходило жодного IP-пакета. Після зміни на `Et0/1 rx` копія трафіку почала надходити. Імовірна причина — особливість віртуального з'єднання між комутатором і сервером. Тому Suricata бачить лише напрямок від клієнта, відповіді з Інтернету не копіюються.

У `/etc/suricata/suricata.yaml` в секції `af-packet` вказано інтерфейс `eth1`. Інтерфейс увімкнено:

```
ip link set eth1 up promisc on
```

Ця команда діє до перезавантаження сервера.

Створено власні правила `/etc/suricata/local.rules`:

```
alert icmp any any -> any any (msg:"LOCAL ICMP ping detected"; itype:8; sid:1000001; rev:1;)
alert tcp any any -> any 80 (msg:"LOCAL HTTP connection attempt"; flags:S; sid:1000002; rev:1;)
```

Правила оновлено та службу перезапущено:

```
suricata-update --local /etc/suricata/local.rules
systemctl restart suricata
```

Suricata працює як служба в режимі `--af-packet`, тому окремий запуск `suricata -c ... -i eth1` не виконувався.

![Оновлення правил](03-rules-update.jpg)

Рис. 4. Оновлення та перевірка правил

![Налаштування](04-config.jpg)

Рис. 5. Версія, інтерфейс, власні правила та стан служби

## 4. Перевірка виявлення

На клієнті виконано `ping 8.8.8.8` та `tcp connect 1.1.1.1 80`.

![Клієнт](06-client.jpg)

Рис. 6. Адреса клієнта та пінг

![tcpdump](07-tcpdump.jpg)

Рис. 7. Копія трафіку клієнта на eth1

![Сповіщення](08-alerts.jpg)

Рис. 8. Спрацювання обох правил у `/var/log/suricata/fast.log`

## 5. Блокування (режим IPS)

У режимі IDS сервер отримує лише копію трафіку, тому зупинити пакет не може. Блокування перевірено окремо на власному трафіку сервера: пакети передавалися в Suricata через чергу NFQUEUE. Трафік клієнта в цьому тесті не блокувався.

```
drop icmp any any -> 8.8.8.8 any (msg:"LOCAL IPS drop ping"; itype:8; sid:1000003; rev:1;)

suricata -c /etc/suricata/suricata.yaml -S /root/ips/drop.rules -q 0 -l /root/ips --pidfile /root/ips/pid -D
iptables -I OUTPUT -p icmp -d 8.8.8.8 -j NFQUEUE --queue-num 0
ping -c 3 -W 2 8.8.8.8
```

![Блокування](09-ips-ping.jpg)

Рис. 9. Пінг заблоковано: 100% втрат

![Журнал блокування](10-ips-log.jpg)

Рис. 10. Записи `[Drop]` у журналі та правило iptables

Після перевірки правило iptables видалено, тестовий процес Suricata зупинено.

![Після перевірки](11-cleanup.jpg)

Рис. 11. Пінг знову проходить

## Висновок

Suricata 8.0.9 встановлено та підключено до комутатора через дзеркалювання порту. У режимі IDS вона виявила пінг і спробу HTTP-з'єднання клієнта. У режимі IPS на самому сервері правило `drop` заблокувало пінг.
