### Про SSH

SSH (Secure Shell, дословно: "безопасная оболочка") - протокол, позволяющий удаленно подключаться к устройствам и управлять ими через командную строку, ключевая особенность - шифрование всего трафика (пароли, команды и тд)

### Установка ssh

```bash
sudo apt update
sudo apt install openssh-server
```

При установке `openssh-server` в системе появляется демон `sshd` — фоновый процесс, который постоянно работает, слушает порт `22` и принимает входящие SSH-подключения. Именно поэтому `ssh` не нужно запускать вручную перед каждым подключением: `systemctl enable --now ssh` включает демон в автозапуск (стартует при каждой загрузке системы) и сразу запускает его

Демон работает в фоне, не привязан к терминалу и обслуживает все входящие сессии

```bash
sudo systemctl enable --now ssh 
sudo systemctl status ssh
```

Для наглядной демонстрации работы по `ssh` создадим локально виртуальную машину в `VBox`, в настройках сети обязательно укажем сетевой мост, чтобы `VM` получила `ip адрес` в той же подсети, что и хост, и была видна как обычное устройство в сети

![](../img/ssh/settings.png)

Если `openssh-server` не стоит по умолчанию, устанавливаем также как и на хост командами выше

Далее необходимо узнать `ip адрес` виртуальной машины

```bash
ip a
```
Получаем примерно такой вывод:
```bash
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 08:00:27:bc:0a:d6 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.10/23 brd 192.168.1.255 scope global dynamic noprefixroute eth0
       valid_lft 1209593sec preferred_lft 1209593sec
    inet6 fe80::a00:27ff:febc:ad6/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

Нас интересует строка `inet` у сетевого интерфейса (не `lo`) — в примере это `192.168.0.10`

Проверим, можем ли с хоста достучаться до виртуалки

```bash
ping 192.168.0.10
```
Из вывода видно, что устройство в сети и до него можно достучаться
```bash
PING 192.168.0.10 (192.168.0.10) 56(84) bytes of data.
64 bytes from 192.168.0.10: icmp_seq=1 ttl=64 time=0.072 ms
64 bytes from 192.168.0.10: icmp_seq=2 ttl=64 time=0.091 ms
64 bytes from 192.168.0.10: icmp_seq=3 ttl=64 time=0.076 ms
64 bytes from 192.168.0.10: icmp_seq=4 ttl=64 time=0.068 ms
64 bytes from 192.168.0.10: icmp_seq=5 ttl=64 time=0.105 ms
```

Установим `ssh` соединение

```bash
ssh имя_пользователя@ip_адрес
```

В примере пользователь - `installer`, ip - `192.168.0.10`
```bash
ssh installer@192.168.0.10
```
Вывод
```bash
The authenticity of host '192.168.0.10 (192.168.0.10)' can't be established.
ED25519 key fingerprint is SHA256:Ne70dZ2Ggl3fupMeg65+Fz48EOX8jaNyjVoyAsxgQ/c.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.10' (ED25519) to the list of known hosts.
```
Поскольку мы впервые подключаемся к указанному хосту, `ssh` сообщает, что подлинность хоста `192.168.0.10` не установлена: в `~/.ssh/known_hosts` нет записи об этом сервере, а сам клиент не может проверить, что это тот самый сервер, а не подставной. Вводим `yes` — и публичный ключ сервера (точнее, его отпечаток, по которому клиент сверяет ключ) сохраняется в `~/.ssh/known_hosts`. Дальнейшие подключения к этому серверу будут сверять отпечаток публичного ключа, который присылает сервер, с отпечатком, сохранённым в `~/.ssh/known_hosts`.

Вводим пароль и попадаем в консоль на виртуальной машине
```bash
installer@192.168.0.10's password:
```


