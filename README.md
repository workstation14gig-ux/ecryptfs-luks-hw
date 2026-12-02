# eCryptfs и LUKS

ДЗ по шифрованию: eCryptfs для домашнего каталога и LUKS на loop-устройстве.
Стенд: Ubuntu 22.04 в VMware. На Rocky в WSL пакета ecryptfs-utils нет, поэтому отдельная ВМ.

## Задание 1. eCryptfs

Пакеты и пользователь:

```bash
apt update
apt install -y ecryptfs-utils rsync
adduser cryptouser
```

В `/home/cryptouser` создал `secret.txt` для проверки.

![до шифрования](screenshots/dz1-before.png)

Миграция домашнего каталога:

```bash
ecryptfs-migrate-home -u cryptouser
```

После входа под `cryptouser` файл читается обычным текстом.

![после монтирования](screenshots/dz1-after-mount.png)

В `/home/.ecryptfs/cryptouser/.Private` лежат уже зашифрованные имена и содержимое.

![зашифрованный вид](screenshots/dz1-encrypted.png)

## Задание 2. LUKS

Поставил `cryptsetup`. Файл 100 МБ и привязка к loop:

```bash
dd if=/dev/zero of=/root/luks-lab.img bs=1M count=100
losetup -fP /root/luks-lab.img
losetup -a
```

![создание loop](screenshots/dz2-create.png)

Формат LUKS. Подтверждение только `YES` большими буквами:

```bash
cryptsetup luksFormat /dev/loop3
cryptsetup luksDump /dev/loop3
```

![luksFormat](screenshots/dz2-luksformat.png)

Открытие, фс, монтирование. На этой версии Ubuntu команда `open`, не `luksOpen`:

```bash
cryptsetup open /dev/loop3 luks-lab
mkfs.ext4 /dev/mapper/luks-lab
mkdir -p /mnt/luks-lab
mount /dev/mapper/luks-lab /mnt/luks-lab
echo "luks ok" > /mnt/luks-lab/test.txt
cat /mnt/luks-lab/test.txt
df -h /mnt/luks-lab
```

![mount](screenshots/dz2-mount.png)

## Итог

eCryptfs шифрует файлы поверх ФС (домашний каталог).
LUKS шифрует блок целиком (раздел или файл через loop).
