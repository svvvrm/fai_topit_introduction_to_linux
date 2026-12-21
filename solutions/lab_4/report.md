**МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ РОССИЙСКОЙ ФЕДЕРАЦИИ**  

_ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ АВТОНОМНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ_  

_НАЦИОНАЛЬНЫЙ ИССЛЕДОВАТЕЛЬСКИЙ УНИВЕРСИТЕТ ИТМО_
_Факультет прикладной информатики 

**ОТЧЕТ по практической работе №4

**по дисциплине «Введение в ОС Linux»**

**Тема: «Подсистема хранения Linux: диски, файловые системы, LVM»**

**Выполнил:**   
Кетов Александр Антонович
Поток TIP 1.1

**Проверил:**
Береснев  Артем Дмитриевич

**Санкт-Петербург - 2026**

---
## Цель работы

Освоить подсистему хранения Linux: блочные устройства, разделы, файловые системы, монтирование и автомонтирование, логические тома LVM (линейные, чередующиеся, зеркальные), снапшоты и восстановление после отказа диска. Развить навыки bash, доработав скрипт инвентаризации так, чтобы он описывал дисковую подсистему системы.

# Ход работы

## Часть 1. Подключение диска и монтирование файловой системы

### 1.1. Подготовка ВМ

Создан снимок состояния ВМ. ВМ выключена, к ней подключён новый диск объёмом 2 ГБ, после чего ВМ запущена.

### 1.2. Определение параметров диска

Определены имя нового диска, его объём, размер сектора и количество секторов.

**Команда:**

```bash
lsblk
```

**Вывод:**

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS  
sda      8:0    0   20G  0 disk    
├─sda1   8:1    0 18,9G  0 part /  
├─sda2   8:2    0    1K  0 part    
└─sda5   8:5    0  1,1G  0 part [SWAP]  
sdb      8:16   0  2,2G  0 disk    
sr0     11:0    1 1024M  1 rom
```

**Команда:**

```bash
sudo blockdev --getss /dev/sdb
```

**Вывод:**

```text
512
```

**Команда:**

```bash
sudo blockdev --getsz /dev/sdb
```

**Вывод:**

```text
4613734
```

### 1.3. Разметка диска
На диске создана таблица разделов GPT и один раздел объёмом 1 ГБ. Результат разметки проверен.

**Создание раздела:**

```bash
sudo fdisk /dev/sdb

>>> Command (m for help): n  
>>> Partition number (1-128, default 1):    
>>> First sector (2048-4613700, default 2048):    
>>> Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4613700, default 4612095): +1G  
  
>>> Created a new partition 1 of type 'Linux filesystem' and of size 1 GiB.

>>> Command (m for help): w  
>>> The partition table has been altered.  
>>> Calling ioctl() to re-read partition table.  
>>> Syncing disks.
```

**Проверка изменений:**

**Команда:**

```bash
lsblk
```

**Вывод:**

```bash
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS  
sda      8:0    0   20G  0 disk    
├─sda1   8:1    0 18,9G  0 part /  
├─sda2   8:2    0    1K  0 part    
└─sda5   8:5    0  1,1G  0 part [SWAP]  
sdb      8:16   0  2,2G  0 disk    
└─sdb1   8:17   0    1G  0 part    
sr0     11:0    1 1024M  1 rom
```

**Команда:**

```bash
sudo fdisk -l
```

**Вывод:**

```bash
Disk /dev/sdb: 2,2 GiB, 2362231808 bytes, 4613734 sectors  
Disk model: VBOX HARDDISK      
Units: sectors of 1 * 512 = 512 bytes  
Sector size (logical/physical): 512 bytes / 512 bytes  
I/O size (minimum/optimal): 512 bytes / 512 bytes  
Disklabel type: gpt  
Disk identifier: B4337C24-26DF-4CD9-A11E-DF65E6D8C303  
  
Device     Start     End Sectors Size Type  
/dev/sdb1   2048 2099199 2097152   1G Linux filesystem  
```

### 1.4. Создание файловой системы

На разделе создана файловая система ext4, определён её UUID.

**Команда:**

```bash
sudo mkfs.ext4 /dev/sdb1
```

**Вывод:**

```text
mke2fs 1.47.2 (1-Jan-2025)  
Creating filesystem with 262144 4k blocks and 65536 inodes  
Filesystem UUID: 18ebd6a3-f340-495d-8d2a-b04d0443398b  
Superblock backups stored on blocks:    
       32768, 98304, 163840, 229376  
  
Allocating group tables: done                               
Writing inode tables: done                               
Creating journal (8192 blocks): done  
Writing superblocks and filesystem accounting information: done
```

**Команда:**

```bash
sudo blkid /dev/sdb1
```

**Вывод:**

```text
/dev/sdb1: UUID="18ebd6a3-f340-495d-8d2a-b04d0443398b" BLOCK_SIZE="4096" TYPE="ext4" PARTUU  
ID="cb313ecc-6108-42cc-a030-314ee4e63d68"
```

Таким образом, UUID равен 18ebd6a3-f340-495d-8d2a-b04d0443398b.
### 1.5. Монтирование и проверка

Создана точка монтирования `/mnt/disk1`, в неё смонтирована новая ФС. На диск скопирован файл и проверена его доступность.

**Команды:**

```bash
sudo mkdir -p /mnt/disk1f
sudo mount /dev/sdb1 /mnt/disk1
lsblk
```

**Вывод:**

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS  
sda      8:0    0   20G  0 disk    
├─sda1   8:1    0 18,9G  0 part /  
├─sda2   8:2    0    1K  0 part    
└─sda5   8:5    0  1,1G  0 part [SWAP]  
sdb      8:16   0  2,2G  0 disk    
└─sdb1   8:17   0    1G  0 part /mnt/disk1  
sr0     11:0    1 1024M  1 rom
```

**Команда:**

```bash
sudo cp test_file /mnt/disk1
cat /mnt/disk1/test_file
```

**Вывод:**

```text
Hi! It's a test file
```

### 1.6. Свободное место

Получены сведения о свободном месте на всех смонтированных ФС.

**Команды:**

```bash
df -h
```

**Вывод:**

```bash
Файловая система Размер Использовано  Дост Использовано% Cмонтировано в  
udev               958M            0  958M            0% /dev  
tmpfs              198M         1,1M  197M            1% /run  
/dev/sda1           19G         7,0G   11G           40% /  
tmpfs              987M          12K  987M            1% /dev/shm  
tmpfs              5,0M         8,0K  5,0M            1% /run/lock  
tmpfs              1,0M            0  1,0M            0% /run/credentials/systemd-journald.  
service  
tmpfs              987M         8,0K  987M            1% /tmp  
tmpfs              198M          72K  198M            1% /run/user/110  
tmpfs              198M          60K  198M            1% /run/user/1000  
/dev/sdb1          974M         280K  906M            1% /mnt/disk1
```

---

## Часть 2. Информация и параметры файловой системы

### 2.1. Параметры корневой ФС

Определено устройство, на котором находится корневая ФС, и получены основные параметры этой ФС.

**Команда:**

```bash
findmnt -no SOURCE /

>>> /dev/sda1
```

Выполним команду `tune2fs -l /dev/sda1` и найдем нужные нам значения:

| Параметр                                     | Значение                 |
| -------------------------------------------- | ------------------------ |
| Магическое число ФС                          | 0xEF53                   |
| Состояние ФС                                 | clean                    |
| Число inode                                  | 1240320                  |
| Число блоков                                 | 4960256                  |
| Блоков зарезервировано для суперпользователя | 248012                   |
| Свободных блоков                             | 3027099                  |
| Свободных inode                              | 1071320                  |
| Время последней записи                       | Thu Dec 17 13:24:44 2026 |
| Монтирований с последней проверки            | 10                       |

### 2.2. Inode и свободное место

Получены сведения об inode и свободном месте корневого раздела.

**Команды:**

```bash
df -i /dev/sda1
```

**Вывод:**

```text
Файловая система Iнодов IИспользовано IСвободно IИспользовано% Cмонтировано в  
/dev/sda1          1,2M          166K      1,1M            14% /
```

### 2.3. Изменение резерва блоков

Определена текущая доля резервируемых блоков ФС `/mnt/disk1`, затем она изменена на 1 %. Значения до и после сравнены.

**Команды:**

```bash
sudo tune2fs -m 1 /dev/sdb1
sudo tune2fs -l /dev/sdb1
```

**Вывод до изменения:**

```text
...
Reserved block count:     13107
...
```

**Вывод после изменения:**

```text
...
Reserved block count:     2621
...
```

---

## Часть 3. Изменение размера раздела и файловой системы

### 3.1. Исходное состояние

ФС размонтирована, зафиксированы исходные размеры раздела и файловой системы.

**Команды:**

```bash
df -hT
sudo fdisk -l

sudo umount /mnt/disk1
```

**Вывод (до):**

```text
Файловая система Тип      Размер Использовано  Дост Использовано% Cмонтировано в
/dev/sdb1        ext4       974M         284K  947M            1% /mnt/disk1

Device     Start     End Sectors Size Type  
/dev/sdb1   2048 2099199 2097152   1G Linux filesystem


```

### 3.2. Расширение раздела

Раздел удалён и создан заново с тем же начальным сектором, до конца диска. Сигнатура ФС сохранена.

**Команды:**

```bash
lsblk

fdisk -l /dev/sdb

>>> Command (m for help): d  
>>> Selected partition 1  
>>> Partition 1 has been deleted.  
  
>>> Command (m for help): n  
>>> Partition number (1-128, default 1):    
>>> First sector (2048-4613700, default 2048):    
>>> Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4613700, default 4612095):    
  
>>> Created a new partition 1 of type 'Linux filesystem' and of size 2,2 GiB.  
>>> Partition #1 contains a ext4 signature.  
  
>>> Do you want to remove the signature? [Y]es/[N]o: N  
  
>>> Command (m for help): w  
  
>>> The partition table has been altered.  
>>> Calling ioctl() to re-read partition table.  
>>> Syncing disks.

lsblk
```

**Вывод (до):**

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdb      8:16   0  2,2G  0 disk    
└─sdb1   8:17   0    1G  0 part
```

**Вывод (после):**

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdb      8:16   0  2,2G  0 disk    
└─sdb1   8:17   0  2,2G  0 part
```

### 3.3. Проверка и расширение ФС

Выполнена проверка целостности ФС, после чего ФС увеличена до максимально доступного размера.

**Команды:**

```bash
sudo e2fsck -f /dev/sdb1   # OK
sudo resize2fs /dev/sdb1
```

**Вывод:**

```text
resize2fs 1.47.2 (1-Jan-2025)  
Resizing the filesystem on /dev/sdb1 to 576256 (4k) blocks.  
The filesystem on /dev/sdb1 is now 576256 (4k) blocks long.
```

### 3.4. Проверка результата

ФС смонтирована заново. Проверены увеличение её размера и сохранность файла из Части 1.

**Команды:**

```bash
sudo mount /dev/sdb1 /mnt/disk1
df -hT /dev/sdb1
cat /mnt/disk1/test_file
```

**Вывод:**

```text
Файловая система Тип  Размер Использовано  Дост Использовано% Cмонтировано в  
/dev/sdb1        ext4   2,2G         284K  2,1G            1% /mnt/disk1

Hi! It's a test file
```

---

## Часть 4. Логические тома LVM

### Схема дисков

| Диск в ВМ | Имя в системе | VG   | LV                   | Тип          | Точка монтирования |
| --------- | ------------- | ---- | -------------------- | ------------ | ------------------ |
| d1, d2    |               | gr01 | lv_linear (3 ГБ)     | линейный     | `/mnt/vol1`        |
| d3, d4    |               | gr02 | lv_stripe            | чередующийся | `/mnt/vol2`        |
| d5, d6    |               | gr03 | lv_mirror (1 ГБ)     | зеркальный   | `/mnt/vol3`        |
| d7        |               | gr01 | расширение lv_linear | —            | `/mnt/vol1`        |

### 4.1. Подготовка дисков и физических томов

Установлен пакет lvm2, к ВМ добавлены семь дисков по 2 ГБ. На каждом создан раздел типа Linux LVM, разделы инициализированы как физические тома.

| имя диска | файл     |
| --------- | -------- |
| d1        | /dev/sdc |
| d2        | /dev/sdd |
| d3        | /dev/sde |
| d4        | /dev/sdf |
| d5        | /dev/sdg |
| d6        | /dev/sdh |
| d7        | /dev/sdi |

**Команда:**

```bash
lsblk

sudo pvcreate /dev/sdc44
sudo pvcreate /dev/sdd44
sudo pvcreate /dev/sde44
sudo pvcreate /dev/sdf44
sudo pvcreate /dev/sdg44
sudo pvcreate /dev/sdh44
sudo pvcreate /dev/sdi44

sudo pvs
```

**Вывод:**

```text
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS  
sda       8:0    0   20G  0 disk    
├─sda1    8:1    0 18,9G  0 part /  
├─sda2    8:2    0    1K  0 part    
└─sda5    8:5    0  1,1G  0 part [SWAP]  
sdb       8:16   0  2,2G  0 disk    
└─sdb1    8:17   0  2,2G  0 part    
sdc       8:32   0    2G  0 disk    
└─sdc44 259:0    0    2G  0 part    
sdd       8:48   0    2G  0 disk    
└─sdd44 259:1    0    2G  0 part    
sde       8:64   0    2G  0 disk    
└─sde44 259:2    0    2G  0 part    
sdf       8:80   0    2G  0 disk    
└─sdf44 259:4    0    2G  0 part    
sdg       8:96   0    2G  0 disk    
└─sdg44 259:3    0    2G  0 part    
sdh       8:112  0    2G  0 disk    
└─sdh44 259:5    0    2G  0 part    
sdi       8:128  0    2G  0 disk    
└─sdi44 259:6    0    2G  0 part

 PV         VG Fmt  Attr PSize  PFree    
 /dev/sdc44    lvm2 ---  <2,00g <2,00g  
 /dev/sdd44    lvm2 ---  <2,00g <2,00g  
 /dev/sde44    lvm2 ---  <2,00g <2,00g  
 /dev/sdf44    lvm2 ---  <2,00g <2,00g  
 /dev/sdg44    lvm2 ---  <2,00g <2,00g  
 /dev/sdh44    lvm2 ---  <2,00g <2,00g  
 /dev/sdi44    lvm2 ---  <2,00g <2,00g
```

### 4.2. Линейный том

Из d1 и d2 созана группа gr01, в ней создан линейный том lv_linear объёмом 3 ГБ. Размер физического экстента равен 4 MiB. На томе создана ФС ext4 и смонтирована в `/mnt/vol1`.

**Команды:**

```bash
sudo vgcreate gr01 /dev/sdc44 /dev/sdd44
sudo lvcreate -L 3G -n lv_linear gr01
sudo mkfs.ext4 /dev/gr01/lv_linear
sudo mkdir -p /mnt/vol1
sudo mount /dev/gr01/lv_linear /mnt/vol1

sudo vgdisplay gr01
sudo lvdisplay gr01
df -hT /dev/gr01/lv_linear
lsblk
```

**Вывод:**

```text
 --- Volume group ---  
 VG Name               gr01  
 System ID                
 Format                lvm2  
 Metadata Areas        2  
 Metadata Sequence No  2  
 VG Access             read/write  
 VG Status             resizable  
 MAX LV                0  
 Cur LV                1  
 Open LV               0  
 Max PV                0  
 Cur PV                2  
 Act PV                2  
 VG Size               3,99 GiB  
 PE Size               4,00 MiB  
 Total PE              1022  
 Alloc PE / Size       768 / 3,00 GiB  
 Free  PE / Size       254 / 1016,00 MiB  
 VG UUID               ocQ4ql-FSNR-VzVX-Z3el-xR9Z-LqB0-uSwsW3
```

```
  --- Logical volume ---
  LV Path                /dev/gr01/lv_linear
  LV Name                lv_linear
  VG Name                gr01
  LV UUID                Mi6Iu1-mRzH-2SUl-htDV-lMcM-b3Lg-Bt68pQ
  LV Write Access        read/write
  LV Creation host, time vbox, 2026-12-18 17:06:41 +0300
  LV Status              available
  # open                 1
  LV Size                3,00 GiB
  Current LE             768
  Segments               2
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           254:0
```

```
 Файловая система          Тип  Размер Использ  Дост Использовано% Cмонтировано в
/dev/mapper/gr01-lv_linear ext4   2,9G    792K  2,8G            1% /mnt/vol1
```

```
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdc                           8:32   0    2G  0 disk    
└─sdc44                     259:0    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1  
sdd                           8:48   0    2G  0 disk    
└─sdd44                     259:1    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1
```

### 4.3. Чередующийся том

Из d3 и d4 создана группа gr02, в ней на всё свободное место создан том lv_stripe с двумя полосами размером 64 КиБ. Создана ФС ext4 и смонтирована в `/mnt/vol2`.

**Команды:**

```bash
sudo vgcreate gr02 /dev/sde44 /dev/sdf44
sudo lvcreate -l 100%FREE -i 2 -I 64 -n lv_stripe gr02
sudo mkfs.ext4 /dev/gr02/lv_stripe
sudo mkdir -p /mnt/vol2
sudo mount /dev/gr02/lv_stripe /mnt/vol2

sudo vgdisplay gr02
sudo lvdisplay gr02
df -hT /dev/gr02/lv_stripe
lsblk
```

**Вывод:**

```text
 --- Volume group ---  
 VG Name               gr02  
 System ID                
 Format                lvm2  
 Metadata Areas        2  
 Metadata Sequence No  2  
 VG Access             read/write  
 VG Status             resizable  
 MAX LV                0  
 Cur LV                1  
 Open LV               1  
 Max PV                0  
 Cur PV                2  
 Act PV                2  
 VG Size               3,99 GiB  
 PE Size               4,00 MiB  
 Total PE              1022  
 Alloc PE / Size       1022 / 3,99 GiB  
 Free  PE / Size       0 / 0      
 VG UUID               V1iJIB-mIc8-YK3t-XkJR-XqiY-knND-pYx1zQ
```

```
  --- Logical volume ---  
 LV Path                /dev/gr02/lv_stripe  
 LV Name                lv_stripe  
 VG Name                gr02  
 LV UUID                RIQ5Uz-FnMs-xeO2-14vk-jKdo-8Osb-TalwAZ  
 LV Write Access        read/write  
 LV Creation host, time vbox, 2026-12-18 22:03:00 +0300  
 LV Status              available  
 # open                 1  
 LV Size                3,99 GiB  
 Current LE             1022  
 Segments               1  
 Allocation             inherit  
 Read ahead sectors     auto  
 - currently set to     512  
 Block device           254:1
```

```
 Файловая система           Тип  Размер Испол  Дост Использовано% Cмонтировано в 
/dev/mapper/gr02-lv_stripe ext4   3,9G   1,1M  3,7G            1%  /mnt/vol2
```

```
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sde                           8:64   0    2G  0 disk    
└─sde44                     259:2    0    2G  0 part    
 └─gr02-lv_stripe          254:1    0    4G  0 lvm  /mnt/vol2  
sdf                           8:80   0    2G  0 disk    
└─sdf44                     259:4    0    2G  0 part    
 └─gr02-lv_stripe          254:1    0    4G  0 lvm  /mnt/vol2
```

### 4.4. Зеркальный том

Из d5 и d6 создана группа gr03, в ней создан том lv_mirror типа raid1 объёмом 1 ГБ. После завершения синхронизации создана ФС ext4 и смонтирована в `/mnt/vol3`.

**Команды:**

```bash
sudo vgcreate gr03 /dev/sdg44 /dev/sdh44
sudo lvcreate -L 1G --type raid1 -m 1 -n lv_mirror gr03

lvs -a -o name,copy_percent,devices

sudo mkfs.ext4 /dev/gr03/lv_mirror
sudo mkdir -p /mnt/vol3
sudo mount /dev/gr03/lv_mirror /mnt/vol3

sudo vgdisplay gr03
sudo lvdisplay gr03
df -hT /dev/gr03/lv_mirror
lsblk
```

**Вывод (синхронизация):**

```text
  LV                   Cpy%Sync Devices                       
  lv_linear                     /dev/sdc44(0)                        
  lv_linear                     /dev/sdd44(0)                              
  lv_stripe                     /dev/sde44(0),/dev/sdf44(0)                
  lv_mirror            100,00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0]          /dev/sdg44(1)                              
  [lv_mirror_rimage_1]          /dev/sdh44(1)                              
  [lv_mirror_rmeta_0]           /dev/sdg44(0)                              
  [lv_mirror_rmeta_1]           /dev/sdh44(0)   
```

**Вывод:**

```
 --- Volume group ---  
 VG Name               gr03  
 System ID                
 Format                lvm2  
 Metadata Areas        2  
 Metadata Sequence No  3  
 VG Access             read/write  
 VG Status             resizable  
 MAX LV                0  
 Cur LV                1  
 Open LV               1  
 Max PV                0  
 Cur PV                2  
 Act PV                2  
 VG Size               3,99 GiB  
 PE Size               4,00 MiB  
 Total PE              1022  
 Alloc PE / Size       514 / <2,01 GiB  
 Free  PE / Size       508 / 1,98 GiB  
 VG UUID               nefMqK-sLeA-UwZ2-8lsb-l2Eh-3F9h-Q2JXNz
```

```
 --- Logical volume ---  
 LV Path                /dev/gr03/lv_mirror  
 LV Name                lv_mirror  
 VG Name                gr03  
 LV UUID                1DVJ4L-DdvU-zdw1-oFEA-cgDK-STBx-6YZfM3  
 LV Write Access        read/write  
 LV Creation host, time vbox, 2026-12-18 22:57:49 +0300  
 LV Status              available  
 # open                 1  
 LV Size                1,00 GiB  
 Current LE             256  
 Mirrored volumes       2  
 Segments               1  
 Allocation             inherit  
 Read ahead sectors     auto  
 - currently set to     256  
 Block device           254:6
```

```
 Файловая система         Тип  Размер Использовано  Дост Использ% Cмонтировано в 
/dev/mapper/gr03-lv_mirror ext4   974M        280K  906M       1% /mnt/vol3
```

```
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdg                           8:96   0    2G  0 disk    
└─sdg44                     259:3    0    2G  0 part    
 ├─gr03-lv_mirror_rmeta_0  254:2    0    4M  0 lvm     
 │ └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3 
 └─gr03-lv_mirror_rimage_0 254:3    0    1G  0 lvm     
   └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3 
sdh                           8:112  0    2G  0 disk    
└─sdh44                     259:5    0    2G  0 part    
 ├─gr03-lv_mirror_rmeta_1  254:4    0    4M  0 lvm     
 │ └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3 
 └─gr03-lv_mirror_rimage_1 254:5    0    1G  0 lvm     
   └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3
```

### 4.5. Расширение линейного тома

Физический том на d7 добавлен в группу gr01. Том lv_linear увеличен на 1 ГБ вместе с файловой системой одной командой, без размонтирования.

**Команды:**

```bash
lsblk
df -hT /dev/gr01/lv_linear
sudo lvs

sudo vgextend /dev/sdi gr01
sudo lvextend -r -L +1G /dev/gr01/lv_linear

lsblk
df -hT /dev/gr01/lv_linear
sudo lvs
sudo vgs
```

**Вывод до расширения:**

```text
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdc                           8:32   0    2G  0 disk    
└─sdc44                     259:0    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1  
sdd                           8:48   0    2G  0 disk    
└─sdd44                     259:1    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1
```

```
 Файловая система          Тип  Размер Использ  Дост Использовано% Cмонтировано в
/dev/mapper/gr01-lv_linear ext4   2,9G    792K  2,8G            1% /mnt/vol1
```

```
 LV        VG   Attr       LSize Pool Origin Data% Log Cpy%Sync Convert  
 lv_linear gr01 -wi-ao---- 3,00g                                           
 lv_stripe gr02 -wi-ao---- 3,99g                                                
 lv_mirror gr03 rwi-a-r--- 1,00g                                   100,00
```

```
 VG   #PV #LV #SN Attr   VSize VFree      
 gr01   2   1   0 wz--n- 3,99g 1016,00m  
 gr02   2   1   0 wz--n- 3,99g       0    
 gr03   2   1   0 wz--n- 3,99g    1,98g
```

**Вывод после расширения:**

```
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdc                           8:32   0    2G  0 disk    
└─sdc44                     259:0    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    4G  0 lvm  /mnt/vol1  
sdd                           8:48   0    2G  0 disk    
└─sdd44                     259:1    0    2G  0 part    
 └─gr01-lv_linear          254:0    0    4G  0 lvm  /mnt/vol1
```

```
Файловая система          Тип  Размер Использ  Дост Использовано% Cмонтировано в 
/dev/mapper/gr01-lv_linear ext4   3,9G   792K  3,7G            1% /mnt/vol1  
```

```text
 LV        VG   Attr       LSize Pool Origin Data%  Log Cpy%Sync Convert  
 lv_linear gr01 -wi-ao---- 4,00g                                                 
 lv_stripe gr02 -wi-ao---- 3,99g                                          
 lv_mirror gr03 rwi-aor--- 1,00g                                    100,00
```

```
  VG   #PV #LV #SN Attr   VSize  VFree 
  gr01   3   1   0 wz--n- <5,99g <1,99g
  gr02   2   1   0 wz--n-  3,99g     0 
  gr03   2   1   0 wz--n-  3,99g  1,98g
```

### 4.6. Подготовка тестовых данных

На `/mnt/vol1` создан файл с несколькими строками.

**Команды:**

```bash
sudo nano /mnt/vol1/test_file         
cat /mnt/vol1/test_file
```

**Вывод:**

```text
Hi!  
    
It is a test file.  
 
Goodbye!
```

---
## Часть 5. Автоматическое монтирование

### 5.1. Настройка fstab
В файл `/etc/fstab` добавлены записи для автоматического монтирования трёх логических томов с опцией `nofail`.

**Команды:**
```bash
sudo umount /mnt/vol1
sudo umount /mnt/vol2
sudo umount /mnt/vol3

sudo nano/etc/fstab
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -a
```

**Содержимое `/etc/fstab`:**

```text
# / was on /dev/sda1 during installation  
UUID=65da5c1d-f45c-457c-b223-6060f4347cfe / ext4 errors=remount-ro 0 1

# swap was on /dev/sda5 during installation  
UUID=cc7ee55b-52aa-46eb-8981-99fec0675b2a none swap sw 0 0 
 
/dev/sr0 /media/cdrom0 udf,iso9660 user,noauto 0 0
  
# linear logical volume  
UID=990737d4-c3f4-419d-a0ba-a02cde426076 /mnt/vol1 ext4 defaults,nofail 0 2

# strip logical volume  
UUID=857849fc-2c38-4bde-bb00-1045a121488d /mnt/vol2 ext4 defaults,nofail 0 2

# mirror logical volume  
UUID=326ee579-f2ba-4968-bc54-178941ede320 /mnt/vol3 ext4 defaults,nofail 0 2
```

### 5.2. Проверка без перезагрузки

Все три ФС размонтированы и успешно смонтированы заново по записям fstab. Выполнена проверка корректности файла.

**Команды:**

```bash
sudo umount /mnt/vol1
sudo umount /mnt/vol2
sudo umount /mnt/vol3

sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -a
```

**Вывод:**

```text
/media/cdrom0  
  [W] cannot detect on-disk filesystem type (Носитель не найден)  
  [W] your fstab has been modified, but systemd still uses the old version;  
      use 'systemctl daemon-reload' to reload  
  
0 parse errors, 0 errors, 2 warnings
```

### 5.3. Проверка после перезагрузки

ВМ перезагружена, проверено автоматическое монтирование всех трёх томов.

**Команды:**
```bash
findmnt
df -h
```
**Вывод:**
```text
TARGET               SOURCE     FSTYPE   OPTIONS
/                    /dev/sda1  ext4     rw,relatime,errors=remount-ro
...........
├─/mnt/vol3          /dev/mapper/gr03-lv_mirror  
│                               ext4     rw,relatime  
├─/mnt/vol1          /dev/mapper/gr01-lv_linear  
│                               ext4     rw,relatime  
└─/mnt/vol2          /dev/mapper/gr02-lv_stripe  
                               ext4     rw,relatime,stripe=32
```

```
Файловая система           Размер Использовано  Дост Использовано% Cмонтировано в
/dev/mapper/gr03-lv_mirror   974M         280K  906M            1% /mnt/vol3  
/dev/mapper/gr01-lv_linear   3,9G         796K  3,7G            1% /mnt/vol1  
/dev/mapper/gr02-lv_stripe   3,9G         1,1M  3,7G            1% /mnt/vol2
```

---

## Часть 6. Отказоустойчивость и снапшоты

### Сценарий А. Авария диска в зеркале

#### 6.1. Моделирование отказа

На зеркальном томе создан файл, сделан снимок ВМ. После выключения ВМ диск d6 удалён и добавлен новый диск d8 того же размера. ВМ запущена, проверено, что система загрузилась, а lv_mirror не смонтирован.

**Команды:**

```bash
findmnt
```

**Вывод:**

```text
TARGET                SOURCE   FSTYPE   OPTIONS  
/                     /dev/sda1  
│                              ext4     rw,relatime,errors=remount-ro
├─/mnt/vol1           /dev/mapper/gr01-lv_linear  
│                              ext4     rw,relatime  
└─/mnt/vol2           /dev/mapper/gr02-lv_stripe  
                              ext4     rw,relatime,stripe=32
```
#### 6.2. Диагностика

Изучены системные журналы и состояние LVM, найден отсутствующий физический том. PV UUID потерянного тома равен YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO.

**Команды:**

```bash
sudo journalctl -b | grep gr03
sudo pvs
sudo vgs
sudo lvs -a -o+devices
```

**Вывод:**

```text
дек 20 14:53:08 vbox lvm[326]:   WARNING: VG gr03 is missing PV YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO (last written to /dev/sdg44).  
дек 20 14:53:08 vbox lvm[453]: PV /dev/sdf44 online, VG gr03 incomplete (need 1).
```

```
 WARNING: Couldn't find device with uuid YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO.  
 WARNING: VG gr03 is missing PV YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO (last written to /d  
ev/sdg44).  
 PV         VG   Fmt  Attr PSize  PFree      
 /dev/sdb44 gr01 lvm2 a--  <2,00g       0    
 /dev/sdc44 gr01 lvm2 a--  <2,00g       0    
 /dev/sdd44 gr02 lvm2 a--  <2,00g       0    
 /dev/sde44 gr02 lvm2 a--  <2,00g       0    
 /dev/sdf44 gr03 lvm2 a--  <2,00g 1016,00m  
 /dev/sdh44 gr01 lvm2 a--  <2,00g   <1,99g  
 [unknown]  gr03 lvm2 a-m  <2,00g 1016,00m
```

```
 WARNING: Couldn't find device with uuid YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO.  
 WARNING: VG gr03 is missing PV YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO (last written to /d  
ev/sdg44).  
 VG   #PV #LV #SN Attr   VSize  VFree    
 gr01   3   1   0 wz--n- <5,99g <1,99g  
 gr02   2   1   0 wz--n-  3,99g     0    
 gr03   2   1   0 wz-pn-  3,99g  1,98g
```

```
 WARNING: Couldn't find device with uuid YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO.  
 WARNING: VG gr03 is missing PV YZ8aWz-ImQP-UF6U-o6jR-z86c-4XXw-oZt8qO (last written to /d  
ev/sdg44).  
 LV                   VG   Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Co  
nvert Devices                                       
 lv_linear            gr01 -wi-ao---- 4,00g                                                 
     /dev/sdb44(0)                                 
 lv_linear            gr01 -wi-ao---- 4,00g                                                 
     /dev/sdc44(0)                                 
 lv_linear            gr01 -wi-ao---- 4,00g                                                 
     /dev/sdh44(0)                                 
 lv_stripe            gr02 -wi-ao---- 3,99g                                                 
     /dev/sdd44(0),/dev/sde44(0)                   
 lv_mirror            gr03 rwi---r-p- 1,00g                                                 
     lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)  
 [lv_mirror_rimage_0] gr03 Iwi---r-p- 1,00g                                                 
     [unknown](1)                                  
 [lv_mirror_rimage_1] gr03 Iwi---r--- 1,00g                                                 
     /dev/sdf44(1)                                 
 [lv_mirror_rmeta_0]  gr03 ewi---r-p- 4,00m                                                 
     [unknown](0)                                  
 [lv_mirror_rmeta_1]  gr03 ewi---r--- 4,00m                                                 
     /dev/sdf44(0)
```

#### 6.3. Аварийная активация

Группа gr03 активирована в режиме degraded, том смонтирован, проверена сохранность данных.

**Команды:**

```bash
sudo vgchange -ay --activationmode degraded gr03
sudo mount /dev/gr03/lv_mirror /mnt/vol3
cat /mnt/vol3/test_file   # OK
```

**Вывод:**

```text
Test file
for testing mirror LV
```

#### 6.4. Восстановление зеркала

На d8 созданы раздел и физический том, который добавлен в gr03. Зеркало восстановлено, потерянный физический том удалён из группы. Проверена полная синхронизация копий.

**Команды:**

```bash
sudo fdisk /dev/sdg
sudo pvcreate /dev/sdg44
sudo vgextend gr03 /dev/sdg44
sudo lvconvert --repair gr03/lv_mirror
sudo vgreduce --removemissing gr03

sudo lvs -a -o name,copy_percent,devices
```

**Вывод:**

```text
Created a new partition 44 of type 'Linux filesystem' and of size 2 GiB.

Physical volume "/dev/sdg44" successfully created.

Volume group "gr03" successfully extended

Faulty devices in gr03/lv_mirror successfully replaced.

Wrote out consistent volume group gr03.
```

```
 LV                   Cpy%Sync Devices                                       
 lv_linear                     /dev/sdb44(0)                                 
 lv_linear                     /dev/sdc44(0)                                 
 lv_linear                     /dev/sdh44(0)                                 
 lv_stripe                     /dev/sdd44(0),/dev/sde44(0)                   
 lv_mirror            100,00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
```

### Сценарий Б. Резервная копия активно изменяемых данных

#### 6.5. Запуск непрерывной записи
Во второй консоли запущена запись текущего времени в файл на lv_linear с интервалом 3 секунды. Проверено, что файл пополняется.

**Команды:**

```bash
cat /mnt/vol1/live.txt
cat /mnt/vol1/live.txt
```

**Вывод:**

```text
  1   │ Вс 20 дек 2026 16:26:16 +03  
  2   │ Вс 20 дек 2026 16:26:19 +03  
  3   │ Вс 20 дек 2026 16:26:22 +03  
  4   │ Вс 20 дек 2026 16:26:25 +03  
  5   │ Вс 20 дек 2026 16:26:28 +03
```

```
  1   │ Вс 20 дек 2026 16:26:16 +03  
  2   │ Вс 20 дек 2026 16:26:19 +03  
  3   │ Вс 20 дек 2026 16:26:22 +03  
  4   │ Вс 20 дек 2026 16:26:25 +03  
  5   │ Вс 20 дек 2026 16:26:28 +03  
  6   │ Вс 20 дек 2026 16:26:31 +03
```

#### 6.6. Создание и монтирование снапшота

Проверено свободное место в gr01, создан снапшот snap1 размером 1 ГБ и смонтирован в `/mnt/snap` только для чтения.

**Команды:**

```bash
sudo vgdisplay gr01 | grep Free

sudo lvcreate -s -n snap1 -L 1G gr01/lv_linear
sudo mkdir -p /mnt/snap
sudo mount -r /dev/gr01/snap1 /mnt/snap

findmnt
```

**Вывод:**

```text
Free  PE / Size       509 / <1,99 GiB
```

```
TARGET               SOURCE      FSTYPE   OPTIONS  
/                    /dev/sda1   ext4     rw,relatime,errors=remount-ro
├─/mnt/vol1          /dev/mapper/gr01-lv_linear  
│                                ext4     rw,relatime  
├─/mnt/vol2          /dev/mapper/gr02-lv_stripe  
│                                ext4     rw,relatime,stripe=32  
├─/mnt/vol3          /dev/mapper/gr03-lv_mirror  
│                                ext4     rw,relatime  
└─/mnt/snap          /dev/mapper/gr01-snap1  
                                ext4     ro,relatime
```

#### 6.7. Сравнение файлов

Запись остановлена. Файл из снапшота сравнён с файлом на исходном томе по числу строк и по содержимому.

**Команды:**

```bash
wc -l /mnt/vol1/live.txt /mnt/snap/live.txt
diff -u /mnt/snap/live.txt /mnt/vol1/live.txt
```

**Результат сравнения:**

```text
 609 /mnt/vol1/live.txt  
 470 /mnt/snap/live.txt  
1079 итого
```

```
@@ -468,3 +468,142 @@  
Вс 20 дек 2026 16:49:39 +03  
Вс 20 дек 2026 16:49:42 +03  
Вс 20 дек 2026 16:49:45 +03  
+Вс 20 дек 2026 16:49:48 +03  
+Вс 20 дек 2026 16:49:51 +03  
+Вс 20 дек 2026 16:49:54 +03  
+Вс 20 дек 2026 16:49:57 +03
.......
+Вс 20 дек 2026 16:56:39 +03  
+Вс 20 дек 2026 16:56:42 +03
```

#### 6.8. Удаление снапшота

Снапшот размонтирован и удалён.

**Команды:**

```bash
sudo umount /mnt/snap
sudo lvremove gr01/snap1
```

**Вывод:**

```text
Do you really want to remove active logical volume gr01/snap1? [y/n]: y  
 Logical volume "snap1" successfully removed.
```

---
## Часть 7. Доработка скрипта инвентаризации

### 7.1. Внесённые изменения

На основе `script_passport_v3.sh` создан `script_passport_v4.sh` с сохранением прежней архитектуры и функций. В отчёт скрипта добавлены разделы:

1. Диски
2. Разделы
3. Файловые системы
4. Точки монтирования
5. LVM

Версия формата отчёта в логе изменена на v4.
### 7.2. Запуск на ВМ с LVM

Скрипт запущен с правами root на ВМ после выполнения Части 6.

**Сгенерированный отчёт:**

```text
============== Disks ===============  
  
Devices:  
 - Name: sda; Model: VBOX HARDDISK; Size:   20G; Sector: 512; Sectors on device: 41943040  
 - Name: sdb; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdc; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdd; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sde; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdf; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdg; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdh; Model: VBOX HARDDISK; Size:    2G; Sector: 512; Sectors on device: 4194304  
 - Name: sdi; Model: VBOX HARDDISK; Size:  2,2G; Sector: 512; Sectors on device: 4613734  
 - Name: sr0; Model: VBOX CD-ROM; Size: 1024M; Sector: unknown; Sectors on device: unknown  
  
============ Partitions ============  
  
Partitions:  
 - Name: sda1; Parent disk: sda; Size: 18,9G; Partition table: dos; PARTUUID: e445b36d-01  
 - Name: sda2; Parent disk: sda; Size:    1K; Partition table: dos; PARTUUID: e445b36d-02  
 - Name: sda5; Parent disk: sda; Size:  1,1G; Partition table: dos; PARTUUID: e445b36d-05  
 - Name: sdi1; Parent disk: sdi; Size:  2,2G; Partition table: gpt; PARTUUID: 94c3d28b-506d-41c0-b46c-0e19407f1b2d  
 - Name: sde44; Parent disk: sde; Size:    2G; Partition table: gpt; PARTUUID: 5a99247a-5a27-49e4-a70f-005d64a5c434  
 - Name: sdh44; Parent disk: sdh; Size:    2G; Partition table: gpt; PARTUUID: d6b524b9-c754-415b-9aad-c2e1b6807620  
 - Name: sdc44; Parent disk: sdc; Size:    2G; Partition table: gpt; PARTUUID: 6e5f9593-25da-40df-9d05-d61fa53b620c  
 - Name: sdb44; Parent disk: sdb; Size:    2G; Partition table: gpt; PARTUUID: 04beb275-08d5-4945-a6ea-e31b0330fc99  
 - Name: sdf44; Parent disk: sdf; Size:    2G; Partition table: gpt; PARTUUID: 29a13b28-9121-4879-98fb-dfe24994342b  
 - Name: sdd44; Parent disk: sdd; Size:    2G; Partition table: gpt; PARTUUID: f830095d-0c04-4b5e-8de9-36a221b0932c  
 - Name: sdg44; Parent disk: sdg; Size:    2G; Partition table: gpt; PARTUUID: 38c08c84-b21a-4494-bcf5-65637b5f01d9  
  
=========== Filesystems ===========  
  
Filesystems:  
 - Device: /dev/sda1; Type: ext4; UUID: 65da5c1d-f45c-457c-b223-6060f4347cfe; Label: none; Size: 18,5G; Used:  6,9G; Used %: 38%  
 - Device: /dev/sda5; Type: swap; UUID: cc7ee55b-52aa-46eb-8981-99fec0675b2a; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdi1; Type: ext4; UUID: 18ebd6a3-f340-495d-8d2a-b04d0443398b; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/mapper/gr01-lv_linear; Type: ext4; UUID: 990737d4-c3f4-419d-a0ba-a02cde426076; Label: none; Size:  3,9G; Used:  816K; Used %:  0%  
 - Device: /dev/mapper/gr02-lv_stripe; Type: ext4; UUID: 857849fc-2c38-4bde-bb00-1045a121488d; Label: none; Size:  3,9G; Used:    1M; Used %:  0%  
 - Device: /dev/mapper/gr03-lv_mirror; Type: ext4; UUID: 326ee579-f2ba-4968-bc54-178941ede320; Label: none; Size: 973,4M; Used:  284K; Used %:  0%  
 - Device: /dev/sde44; Type: LVM2_member; UUID: 8ZGEJL-yb8f-jDcD-0zQE-eB49-3h8q-EdrNou; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdh44; Type: LVM2_member; UUID: LT6jjb-I3HV-TEw1-PnhT-1wC9-CAPF-KuvJrn; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdc44; Type: LVM2_member; UUID: vPQdrt-Fr0d-YeAp-u1kM-0Ad9-zCfr-I504x1; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdb44; Type: LVM2_member; UUID: HsvBsj-KUgO-tJ0q-ujI5-bSyq-AyI7-wPgT05; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdf44; Type: LVM2_member; UUID: 5Z7v8X-31LK-BDvz-mTOd-7SmY-0UEW-IadW4n; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdd44; Type: LVM2_member; UUID: 1CIhKu-u7bC-GwBC-uKUM-VcrE-qkbY-mlMTLn; Label: none; Size: unknown; Used: unknown; Used %: unknown  
 - Device: /dev/sdg44; Type: LVM2_member; UUID: gfDv2v-RL31-7nNl-lv0V-4cu5-L0gb-odmLyK; Label: none; Size: unknown; Used: unknown; Used %: unknown  
  
=========== Mountpoints ===========  
  
Mountpoints:  
 - Source: /dev/sda1; Mountpoint: /; FS Type: ext4; Mount Options: rw,relatime,errors=remount-ro  
 - Source: /dev/mapper/gr01-lv_linear; Mountpoint: /mnt/vol1; FS Type: ext4; Mount Options: rw,relatime  
 - Source: /dev/mapper/gr02-lv_stripe; Mountpoint: /mnt/vol2; FS Type: ext4; Mount Options: rw,relatime,stripe=32  
 - Source: /dev/mapper/gr03-lv_mirror; Mountpoint: /mnt/vol3; FS Type: ext4; Mount Options: rw,relatime  
Missing Mountpoints:  
 - Source: /dev/sr0; Mountpoint: /media/cdrom0; FS Type: udf,iso9660; Mount Options: user,noauto  
  
================ LVM ===============  
  
LVM installed: yes  
Physical Volumes:  
 PV         PV UUID                                VG   PSize  PFree      
 /dev/sdb44 HsvBsj-KUgO-tJ0q-ujI5-bSyq-AyI7-wPgT05 gr01 <2,00g       0    
 /dev/sdc44 vPQdrt-Fr0d-YeAp-u1kM-0Ad9-zCfr-I504x1 gr01 <2,00g       0    
 /dev/sdd44 1CIhKu-u7bC-GwBC-uKUM-VcrE-qkbY-mlMTLn gr02 <2,00g       0    
 /dev/sde44 8ZGEJL-yb8f-jDcD-0zQE-eB49-3h8q-EdrNou gr02 <2,00g       0    
 /dev/sdf44 5Z7v8X-31LK-BDvz-mTOd-7SmY-0UEW-IadW4n gr03 <2,00g 1016,00m  
 /dev/sdg44 gfDv2v-RL31-7nNl-lv0V-4cu5-L0gb-odmLyK gr03 <2,00g 1016,00m  
 /dev/sdh44 LT6jjb-I3HV-TEw1-PnhT-1wC9-CAPF-KuvJrn gr01 <2,00g   <1,99g  
Volume Groups:  
 VG   VG UUID                                VSize  VFree  #PV #LV  
 gr01 ocQ4ql-FSNR-VzVX-Z3el-xR9Z-LqB0-uSwsW3 <5,99g <1,99g   3   1  
 gr02 V1iJIB-mIc8-YK3t-XkJR-XqiY-knND-pYx1zQ  3,99g     0    2   1  
 gr03 nefMqK-sLeA-UwZ2-8lsb-l2Eh-3F9h-Q2JXNz  3,99g  1,98g   2   1  
Logical Volumes:  
 LV                   VG   LSize Type    Devices                                       
 lv_linear            gr01 4,00g linear  /dev/sdb44(0)                                 
 lv_linear            gr01 4,00g linear  /dev/sdc44(0)                                 
 lv_linear            gr01 4,00g linear  /dev/sdh44(0)                                 
 lv_stripe            gr02 3,99g striped /dev/sdd44(0),/dev/sde44(0)                   
 lv_mirror            gr03 1,00g raid1   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)  
 [lv_mirror_rimage_0] gr03 1,00g linear  /dev/sdg44(1)                                 
 [lv_mirror_rimage_1] gr03 1,00g linear  /dev/sdf44(1)                                 
 [lv_mirror_rmeta_0]  gr03 4,00m linear  /dev/sdg44(0)                                 
 [lv_mirror_rmeta_1]  gr03 4,00m linear  /dev/sdf44(0)
```

### 7.3. Запуск на ВМ без LVM

Скрипт запущен в окружении без LVM для проверки обработки этого случая.

**Сгенерированный отчёт:**

```text
...................
================ LVM ===============  
  
LVM installed: no
```

### 7.4. Запуск без прав root

Скрипт запущен от непривилегированного пользователя для проверки контроля прав.

**Команда:**

```bash
./script_passport_v4.sh
```

**Вывод:**

```text
script_passport_v4.sh: root or sudo required: permission denied
```

### 7.5. Содержимое лога

Проверено, что каждый запуск добавляет строку с версией формата v4.

**Cодержимое `report.log`:**

```text
Вс 20 дек 2026 21:13:00 +03: script_passport_v4.sh started  
Вс 20 дек 2026 21:57:21 +03: script_passport_v4.sh started  
Вс 20 дек 2026 21:58:25 +03: script_passport_v4.sh started  
Вс 20 дек 2026 22:01:18 +03: script_passport_v4.sh started  
Вс 20 дек 2026 22:35:40 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:40:52 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:41:49 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:49:25 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:51:18 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:55:25 +03: script_passport_v4.sh started  
Пн 21 дек 2026 01:59:30 +03: script_passport_v4.sh started
```

---

# Ответы на вопросы и задания

### 1. Что такое inode? Какие поля он содержит в ext4?

Inode (index node) - это структура данных файловой системы, которая хранит метаданные файла или каталога. Каждый объект файловой системы имеет свой inode с уникальным номером в пределах файловой системы. В ext4 inode содержит тип файла и права доступа, UID и GID владельца, размер файла, количество жёстких ссылок, временные метки создания, последнего изменения содержимого, изменения метаданных и последнего доступа, указатели на блоки данных или экстенты, флаги, а также дополнительные атрибуты и контрольную сумму inode.
### 2. В Части 2 вы определили число блоков. Что такое блок в этом случае и чем он отличается от сектора диска?

Блок файловой системы - это минимальная единица пространства, которой файловая система оперирует при хранении данных. Например, в ext4 стандартный размер блока часто составляет 4096 байт. Файлы занимают целое количество блоков, даже если их фактический размер меньше размера блока. Сектор диска - это минимальная адресуемая единица физического устройства хранения. Главное отличие сектора заключается в том, что он относится к устройству хранения, а блок - к файловой системе.
### 3. Как вы увеличили раздел в Части 3? Какие команды использовали? В чём состояла суть выполненных действий и почему порядок действий важен?

Раздел и файловая система имели разные размеры, поэтому увеличение выполнялось в два этапа: сначала раздел, потом ФС. Я размонтировал ФС командой `umount` и записал исходные размеры (`fdisk -l`, `df`). Затем в `fdisk` удалил раздел и создал его заново с тем же начальным сектором и концом на границе диска. На вопрос об удалении сигнатуры ФС ответил "N", поэтому данные не пострадали, менялась только запись в таблице разделов. После этого проверил ФС командой `e2fsck -f`, увеличил её до размера раздела (`resize2fs`), смонтировал заново и убедился, что файл цел, а размер вырос с 1 до 2 ГБ.

Порядок важен по нескольким причинам. ФС нельзя расширить раньше раздела, потому что за его границами ей некуда расти. Менять разметку при смонтированной ФС опасно из-за возможной порчи данных. `resize2fs` требует предварительной проверки `e2fsck`. Если начальный сектор не совпадёт с исходным, ФС начнёт читаться со смещением и данные будут потеряны.
### 4. Почему лучше указывать в fstab UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна опция nofail?

Имена `/dev/sdX` присваиваются ядром в порядке обнаружения дисков и могут измениться, и тогда ФС смонтируется не туда или не смонтируется вовсе. UUID хранится в самой файловой системе, а имя LVM-тома задаётся администратором, поэтому они не зависят от порядка подключения дисков. Опция `nofail` разрешает системе продолжить загрузку, если устройство отсутствует. В Части 6 именно благодаря ей ВМ загрузилась без диска d6, а зеркальный том просто не смонтировался.
### 5. Чем различаются линейный, чередующийся и зеркальный тома? Для каждого укажите, что произойдёт при отказе одного диска.

В линейном томе экстенты идут подряд: сначала заполняется первый диск, затем второй, а объём дисков складывается. При отказе диска пропадают данные, лежавшие на нём, а ФС повреждается. В чередующемся томе данные поочерёдно записываются на несколько дисков полосами, за счёт чего скорость выше. При отказе любого диска том разрушается целиком. В зеркальном томе каждый блок хранится на двух дисках, поэтому при отказе одного диска том продолжает работать с оставшейся копией, а после замены диска зеркало восстанавливается.
### 6. Предположим, вы хотите расширить том lv_stripe из Части 4 ещё одним диском с единственным разделом. Получится ли это? Почему нет и что для этого нужно?

Не получится. Том lv_stripe создан с двумя полосами (`-i 2`), поэтому для расширения нужно добавить число PV, равное числу полос, то есть два диска, а не один. Кроме того, в VG gr02 свободного места нет, так что сначала нужно добавить новые PV в группу (`vgextend`). После этого том можно расширить командой `lvextend`.
### 7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось (для безопасной работы)?

При расширении LVM-тома существующие данные не затрагиваются: новые экстенты добавляются в конец тома, а ext4 умеет расти на лету при смонтированной ФС. В Части 3 пришлось менять таблицу разделов. Раздел удалялся и создавался заново, а ФС проверялась и расширялась через `e2fsck`. Эти операции нельзя безопасно выполнять, пока в ФС идёт запись. Кроме того, ядро может не перечитать таблицу разделов, пока устройство занято.
### 8. Вы создали снапшот в 1 ГБ для тома большего объёма, и его хватило. Почему? Что произойдёт, если снапшот заполнится?

Снапшот работает по принципу copy-on-write и хранит не копию всего тома, а только те блоки, которые изменились в оригинале после его создания. В данном случае за время работы изменилось лишь около 140 строк файла `live.txt`, поэтому 1 ГБ хватило с большим запасом. Если область изменений заполнится, снапшот станет непригодным и будет отключён. Оригинальный том при этом останется целым, но резервную копию из такого снапшота получить уже нельзя.
### 9. Отличались ли файлы в снапшоте и в оригинале в Части 6? Почему?

Да, отличались. В оригинале 609 строк, в снапшоте 470, а `diff` показал в оригинале лишние строки. Снапшот зафиксировал состояние тома на момент создания, а запись в оригинальный том продолжалась, пока цикл не был остановлен.
### 10. Почему зеркало (raid1) не заменяет резервное копирование?

Зеркало защищает только от отказа диска и дублирует каждую запись на оба диска. Если файл удалили или испортили, то это изменение мгновенно попадёт на обе копии. Кроме того, зеркало не хранит предыдущие версии данных и не защищает от потери всего хоста. Резервная копия должна быть отдельной и по возможности храниться на другом носителе.
### 11. Как ваш скрипт определяет, что в системе нет LVM? Как он поведёт себя без прав root?

Проверяется наличие установленного пакета `lvm2` при помощи команды `dpkg -l lvm2`, которая завершается с ненулевым кодом возврата в случае, если нужный пакет не установлен. При запуске без прав root скрипт завершится с кодом `1` и выведет `script_passport_v4.sh: root or sudo required: permission denied` в `stderr`.

### 12. Для желающих: Чем LVM отличается от программного RAID mdadm? В каких случаях вы выберете каждый из них?

LVM управляет логическими томами внутри пула места: даёт гибкое изменение размеров, снапшоты и разные способы отображения на диски, в том числе RAID. `mdadm` предназначен именно для построения программных RAID-массивов из дисков или разделов и не даёт гибкого разделения места. LVM я выберу, когда нужны гибкая нарезка места, расширение на лету и снапшоты. `mdadm` выберу, когда нужен классический RAID на уровне дисков, например для системного раздела.

---

# Вывод

В ходе работы освоена подсистема хранения Linux. Подключён новый диск, выполнена разметка таблицей GPT, создана и смонтирована файловая система ext4. Изучены параметры ФС, с помощью `tune2fs` изменён резерв блоков для root, а раздел вместе с файловой системой увеличен с соблюдением порядка: раздел, проверка, ФС. На LVM созданы линейный, чередующийся и зеркальный тома, линейный том расширен без размонтирования, настроено автомонтирование через `/etc/fstab` с опцией `nofail`.

Отработан сценарий отказа диска в зеркале: том активирован в режиме degraded, сохранность данных подтверждена, зеркало восстановлено на новом диске. С помощью снапшота LVM снята согласованная копия активно изменяемого файла. Скрипт инвентаризации доработан до версии v4: он описывает диски, разделы, файловые системы, точки монтирования и LVM, а при отсутствии LVM или прав root ведёт себя корректно.