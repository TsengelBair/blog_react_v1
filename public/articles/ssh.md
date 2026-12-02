### SSH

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

Для наглядной демонстрации работы создадим локально виртуальную машину `VBox`, в настройках сети обязательно укажем сетевой мост, чтобы `VM` получила `ip адрес` в той же подсети, что и хост, и была видна как обычное устройство в сети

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
Впервые подключаясь к серверу, `ssh` не находит его в `~/.ssh/known_hosts` и показывает отпечаток ключа — это защита от подмены сервера. Отвечаем `yes`: отпечаток сохраняется в `known_hosts`, и при следующих подключениях `ssh` сверяет его сам

Вводим пароль и попадаем в консоль на виртуальной машине
```bash
installer@192.168.0.10's password:
```

### Вход по ssh ключу вместо пароля

Пароль - простой, но не самый надеждый способ авторизации: его нужно помнить, он передается (пусть и по зашифрованному каналу) и его можно подобрать. Альтернатива - аутентификация по `ssh` ключу

**SSH ключ** - это пара файлов:
- приватный ключ (`id_ed25519`) - хранится только у нас, никому не показываем
- публичный ключ (`id_ed25519.pub`) - можно показывать всем, его кладем на сервер

Публичный ключ добавляется на сервер в файл `~/.ssh/authorized_keys` пользователя, под которым хотим заходить. При подключении сервер присылает «задачу», клиент подписывает её `приватным` ключом, сервер проверяет подпись `публичным` — и пускает. Приватный ключ по сети `не передаётся`, пароль вводить не нужно

Поскольку на моей машине уже есть пара ключей `id_ed25519` и `id_ed25519.pub`, которые я использую для `Git`, сгенерируем пару ключей с другим названием

```bash
ssh-keygen -t ed25519 -C "vm-deploy" -f ~/.ssh/vm_deploy -N ""
```

Вывод 
```bash
Generating public/private ed25519 key pair.
Your identification has been saved in /home/installer/.ssh/vm_deploy
Your public key has been saved in /home/installer/.ssh/vm_deploy.pub
```

Сгенерированный публичный ключ кладем на виртуалку в `authorized_keys` пользователя, под которым будем заходить

```bash
ssh-copy-id -i ~/.ssh/vm_deploy.pub installer@192.168.0.10
```

`~` - это сокращение для домашней директории текущего пользователя, поэтому можно указать и абсолютный путь

```bash
ssh-copy-id -i /home/installer/.ssh/vm_deploy.pub installer@192.168.0.10
```

Вывод
```bash
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/installer/.ssh/vm_deploy.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
```

Пароль спрашивается последний раз — `ssh-copy-id` заходит по нему, чтобы дописать публичный ключ в `authorized_keys`. Дальше вход будет уже по ключу
```bash
installer@192.168.0.10's password: 
```

Вывод
```bash
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'installer@192.168.0.10'"
and check to make sure that only the key(s) you wanted were added.
```

Теперь можем подключаться без пароля, но так как название ключа не является стандартным `~/.ssh/id_ed25519` явно указываем нужный ключ

```bash
ssh -i ~/.ssh/vm_deploy installer@192.168.0.10
```

