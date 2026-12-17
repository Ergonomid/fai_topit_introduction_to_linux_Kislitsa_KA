<div align="center">

**Министерство науки и высшего образования Российской Федерации**  
**ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ АВТОНОМНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ**  
**«НАЦИОНАЛЬНЫЙ ИССЛЕДОВАТЕЛЬСКИЙ УНИВЕРСИТЕТ ИТМО»**  
**(Университет ИТМО)**

---

Факультет прикладной информатики  
Образовательная программа 09.03.03  
Направление подготовки (специальность): ТОП ИТ ПРО  

<br><br><br>

## **ПРАКТИЧЕСКАЯ РАБОТА №4**

**По дисциплине:** «Введение в ОС Linux»  
**Тема:** «Подсистема хранения Linux: диски, файловые системы, LVM»

<br><br><br>

</div>

<div align="right">

**Выполнил:**  
Студент: Кислица Константин  

</div>

<br><br><br><br><br>

<div align="center">

**Санкт-Петербург, 2026 г.**

</div>

---

# 1. Артефакты выполнения

## 1.1 Часть 1: подключение диска и монтирование файловой системы

### Определение имени диска, размера сектора и количества секторов (`lsblk`, `blockdev`)

```text
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0    2G  0 disk
sdb      8:16   0   20G  0 disk
├─sdb1   8:17   0 18.9G  0 part /
├─sdb2   8:18   0    1K  0 part
└─sdb5   8:21   0  1.1G  0 part [SWAP]
sr0     11:0    1 1024M  1 rom

$ sudo blockdev --getss /dev/sda
512
$ sudo blockdev --getsz /dev/sda
4194304
```

Новый динамический диск объёмом 2 ГБ определился как `/dev/sda`, размер логического сектора составляет `512` байт, количество секторов — `4194304`.

### Разметка GPT в `fdisk` и проверка таблицы разделов (`lsblk`, `fdisk -l`)

```text
$ sudo fdisk /dev/sda

Welcome to fdisk (util-linux 2.41.5).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS (MBR) disklabel with disk identifier 0x40239fe6.

Command (m for help): g
Created a new GPT disklabel (GUID: 178D3146-402B-4E62-8BBA-8229A96E1860).

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-4194270, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4194270, default 4192255): +1G

Created a new partition 1 of type 'Linux filesystem' and of size 1 GiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

```text
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0    2G  0 disk
└─sda1   8:1    0    1G  0 part
sdb      8:16   0   20G  0 disk
├─sdb1   8:17   0 18.9G  0 part /
├─sdb2   8:18   0    1K  0 part
└─sdb5   8:21   0  1.1G  0 part [SWAP]
sr0     11:0    1 1024M  1 rom

$ sudo fdisk -l /dev/sda
Disk /dev/sda: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 178D3146-402B-4E62-8BBA-8229A96E1860

Device     Start     End Sectors Size Type
/dev/sda1   2048 2099199 2097152   1G Linux filesystem
```

### Создание ФС `ext4`, определение `UUID`, монтирование в `/mnt/disk1` и проверка `df -h`

```text
$ sudo mkfs.ext4 /dev/sda1
mke2fs 1.47.2 (1-Jan-2025)
Creating filesystem with 262144 4k blocks and 65536 inodes
Filesystem UUID: b49c82f0-187d-475c-8b0b-8643b89cb761
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376

Allocating group tables: done
Writing inode tables: done
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information: done

$ sudo blkid /dev/sda1
/dev/sda1: UUID="b49c82f0-187d-475c-8b0b-8643b89cb761" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="2e972a9d-7feb-4de8-b942-72da409e1e56"

$ sudo mkdir -p /mnt/disk1
$ sudo mount /dev/sda1 /mnt/disk1
$ echo "test file part 1" | sudo tee /mnt/disk1/test.txt
test file part 1
$ cat /mnt/disk1/test.txt
test file part 1

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            7.8G     0  7.8G   0% /dev
tmpfs           1.6G  1.3M  1.6G   1% /run
/dev/sdb1        19G   13G  5.5G  69% /
tmpfs           7.9G   12K  7.9G   1% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           7.9G  115M  7.7G   2% /tmp
tmpfs           1.6G   96K  1.6G   1% /run/user/1000
tmpfs           1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
/dev/sda1       974M  284K  906M   1% /mnt/disk1
```

---

## 1.2 Часть 2: получение информации и изменение параметров файловой системы

### Девять параметров корневой ФС (`tune2fs -l`) и вывод `df -i` / `df -h`

```text
$ ROOT_DEV=$(findmnt -no SOURCE /)
$ echo "Root device: $ROOT_DEV"
Root device: /dev/sdb1

$ sudo tune2fs -l "$ROOT_DEV" | grep -E 'Filesystem magic number|Filesystem state|Inode count|Block count|Reserved block count|Free blocks|Free inodes|Last write time|Mount count'
Filesystem magic number:  0xEF53
Filesystem state:         clean
Inode count:              1240320
Block count:              4960256
Reserved block count:     248012
Free blocks:              1690115
Free inodes:              1041207
Last write time:          Wed Dec 16 17:21:51 2026
Mount count:              25

$ df -i /
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/sdb1      1240320 199118 1041202   17% /

$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb1        19G   13G  5.5G  69% /
```

### Изменение доли резервируемых блоков на `/dev/sda1` (с 5 % до 1 %)

```text
=== ДО ===
$ sudo tune2fs -l /dev/sda1 | grep -E 'Block count|Reserved block count'
Block count:              262144
Reserved block count:     13107

$ sudo tune2fs -m 1 /dev/sda1
tune2fs 1.47.2 (1-Jan-2025)
Setting reserved blocks percentage to 1% (2621 blocks)

=== ПОСЛЕ ===
$ sudo tune2fs -l /dev/sda1 | grep -E 'Block count|Reserved block count'
Block count:              262144
Reserved block count:     2621
```

---

## 1.3 Часть 3: изменение размера раздела и файловой системы

### Состояние раздела до изменения и переразметка в `fdisk`

```text
$ sudo umount /mnt/disk1
$ sudo fdisk -l /dev/sda
Disk /dev/sda: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 178D3146-402B-4E62-8BBA-8229A96E1860

Device     Start     End Sectors Size Type
/dev/sda1   2048 2099199 2097152   1G Linux filesystem
```

```text
$ sudo fdisk /dev/sda

Welcome to fdisk (util-linux 2.41.5).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): d
Selected partition 1
Partition 1 has been deleted.

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-4194270, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-4194270, default 4192255):

Created a new partition 1 of type 'Linux filesystem' and of size 2 GiB.
Partition #1 contains a ext4 signature.

Do you want to remove the signature? [Y]es/[N]o: N

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

### Проверка `e2fsck`, расширение ФС `resize2fs` и проверка сохранности файла

```text
$ sudo e2fsck -f /dev/sda1
e2fsck 1.47.2 (1-Jan-2025)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/sda1: 13/65536 files (0.0% non-contiguous), 13020/262144 blocks

$ sudo resize2fs /dev/sda1
resize2fs 1.47.2 (1-Jan-2025)
Resizing the filesystem on /dev/sda1 to 523776 (4k) blocks.
The filesystem on /dev/sda1 is now 523776 (4k) blocks long.

$ sudo mount /dev/sda1 /mnt/disk1
$ sudo fdisk -l /dev/sda
Disk /dev/sda: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 178D3146-402B-4E62-8BBA-8229A96E1860

Device     Start     End Sectors Size Type
/dev/sda1   2048 4192255 4190208   2G Linux filesystem

$ df -h /mnt/disk1
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       2.0G  284K  1.9G   1% /mnt/disk1

$ cat /mnt/disk1/test.txt
test file part 1
```

---

## 1.4 Часть 4: логические тома LVM

### Разметка дисков `d1`–`d7` (`/dev/sdc`–`/dev/sdi`) и инициализация PV (`pvs`)

```text
$ sudo pvs
  PV         VG Fmt  Attr PSize  PFree
  /dev/sdc1     lvm2 ---  <2.00g <2.00g
  /dev/sdd1     lvm2 ---  <2.00g <2.00g
  /dev/sde1     lvm2 ---  <2.00g <2.00g
  /dev/sdf1     lvm2 ---  <2.00g <2.00g
  /dev/sdg1     lvm2 ---  <2.00g <2.00g
  /dev/sdh1     lvm2 ---  <2.00g <2.00g
  /dev/sdi1     lvm2 ---  <2.00g <2.00g
```

### Создание `gr01/lv_linear`, `gr02/lv_stripe`, `gr03/lv_mirror` и состояние ДО расширения

```text
$ sudo vgcreate gr01 /dev/sdc1 /dev/sdd1
$ sudo lvcreate -L 3G -n lv_linear gr01
$ sudo mkfs.ext4 /dev/gr01/lv_linear
$ sudo mkdir -p /mnt/vol1 && sudo mount /dev/gr01/lv_linear /mnt/vol1

$ sudo vgcreate gr02 /dev/sde1 /dev/sdf1
$ sudo lvcreate -l 100%FREE -i 2 -I 64 -n lv_stripe gr02
$ sudo mkfs.ext4 /dev/gr02/lv_stripe
$ sudo mkdir -p /mnt/vol2 && sudo mount /dev/gr02/lv_stripe /mnt/vol2

$ sudo vgcreate gr03 /dev/sdg1 /dev/sdh1
$ sudo lvcreate --type raid1 -m 1 -L 1G -n lv_mirror gr03
$ sudo mkfs.ext4 /dev/gr03/lv_mirror
$ sudo mkdir -p /mnt/vol3 && sudo mount /dev/gr03/lv_mirror /mnt/vol3
```

```text
$ lsblk
NAME                        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                           8:0    0   20G  0 disk
├─sda1                        8:1    0 18.9G  0 part /
├─sda2                        8:2    0    1K  0 part
└─sda5                        8:5    0  1.1G  0 part [SWAP]
sdb                           8:16   0    2G  0 disk
└─sdb1                        8:17   0    2G  0 part
sdc                           8:32   0    2G  0 disk
└─sdc1                        8:33   0    2G  0 part
  └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1
sdd                           8:48   0    2G  0 disk
└─sdd1                        8:49   0    2G  0 part
  └─gr01-lv_linear          254:0    0    3G  0 lvm  /mnt/vol1
sde                           8:64   0    2G  0 disk
└─sde1                        8:65   0    2G  0 part
  └─gr02-lv_stripe          254:1    0    4G  0 lvm  /mnt/vol2
sdf                           8:80   0    2G  0 disk
└─sdf1                        8:81   0    2G  0 part
  └─gr02-lv_stripe          254:1    0    4G  0 lvm  /mnt/vol2
sdg                           8:96   0    2G  0 disk
└─sdg1                        8:97   0    2G  0 part
  ├─gr03-lv_mirror_rmeta_0  254:2    0    4M  0 lvm
  │ └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3
  └─gr03-lv_mirror_rimage_0 254:3    0    1G  0 lvm
    └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3
sdh                           8:112  0    2G  0 disk
└─sdh1                        8:113  0    2G  0 part
  ├─gr03-lv_mirror_rmeta_1  254:4    0    4M  0 lvm
  │ └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3
  └─gr03-lv_mirror_rimage_1 254:5    0    1G  0 lvm
    └─gr03-lv_mirror        254:6    0    1G  0 lvm  /mnt/vol3
sdi                           8:128  0    2G  0 disk
└─sdi1                        8:129  0    2G  0 part
sr0                          11:0    1 1024M  1 rom

$ sudo vgdisplay gr01 | grep -E 'VG Name|PE Size|Total PE|Free  PE'
  VG Name               gr01
  PE Size               4.00 MiB
  Total PE              1022
  Free  PE / Size       254 / 1016.00 MiB

$ sudo vgs
  VG   #PV #LV #SN Attr   VSize VFree
  gr01   2   1   0 wz--n- 3.99g 1016.00m
  gr02   2   1   0 wz--n- 3.99g       0
  gr03   2   1   0 wz--n- 3.99g    1.98g

$ sudo lvs -a -o name,vg_name,segtype,lv_size,copy_percent,devices
  LV                   VG   Type    LSize Cpy%Sync Devices           
  lv_linear            gr01 linear  3.00g          /dev/sdc1(0)      
  lv_linear            gr01 linear  3.00g          /dev/sdd1(0)      
  lv_stripe            gr02 striped 3.99g          /dev/sde1(0),/dev/sdf1(0)
  lv_mirror            gr03 raid1   1.00g 100.00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0] gr03 linear  1.00g          /dev/sdg1(1)      
  [lv_mirror_rimage_1] gr03 linear  1.00g          /dev/sdh1(1)      
  [lv_mirror_rmeta_0]  gr03 linear  4.00m          /dev/sdg1(0)      
  [lv_mirror_rmeta_1]  gr03 linear  4.00m          /dev/sdh1(0)      

$ df -hT /mnt/vol1 /mnt/vol2 /mnt/vol3
Filesystem                 Type  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear ext4  2.9G  792K  2.8G   1% /mnt/vol1
/dev/mapper/gr02-lv_stripe ext4  3.9G  1.1M  3.7G   1% /mnt/vol2
/dev/mapper/gr03-lv_mirror ext4  974M  280K  906M   1% /mnt/vol3
```

### Расширение `lv_linear` на 1 ГБ с помощью `d7` (`/dev/sdi1`) и состояние ПОСЛЕ

```text
$ sudo vgextend gr01 /dev/sdi1
  Volume group "gr01" successfully extended

$ sudo lvextend -r -L +1G /dev/gr01/lv_linear
  File system ext4 found on gr01/lv_linear mounted at /mnt/vol1.
  Size of logical volume gr01/lv_linear changed from 3.00 GiB (768 extents) to 4.00 GiB (1024 extents).
  Extending file system ext4 to 4.00 GiB (4294967296 bytes) on gr01/lv_linear...
resize2fs /dev/gr01/lv_linear
resize2fs 1.47.2 (1-Jan-2025)
Filesystem at /dev/gr01/lv_linear is mounted on /mnt/vol1; on-line resizing required
old_desc_blocks = 1, new_desc_blocks = 1
The filesystem on /dev/gr01/lv_linear is now 1048576 (4k) blocks long.

resize2fs done
  Extended file system ext4 on gr01/lv_linear.
  Logical volume gr01/lv_linear successfully resized.

$ sudo vgs
  VG   #PV #LV #SN Attr   VSize  VFree
  gr01   3   1   0 wz--n- <5.99g <1.99g
  gr02   2   1   0 wz--n-  3.99g     0
  gr03   2   1   0 wz--n-  3.99g  1.98g

$ sudo lvs -a -o name,vg_name,segtype,lv_size,copy_percent,devices
  LV                   VG   Type    LSize Cpy%Sync Devices           
  lv_linear            gr01 linear  4.00g          /dev/sdc1(0)      
  lv_linear            gr01 linear  4.00g          /dev/sdd1(0)      
  lv_linear            gr01 linear  4.00g          /dev/sdi1(0)      
  lv_stripe            gr02 striped 3.99g          /dev/sde1(0),/dev/sdf1(0)
  lv_mirror            gr03 raid1   1.00g 100.00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0] gr03 linear  1.00g          /dev/sdg1(1)      
  [lv_mirror_rimage_1] gr03 linear  1.00g          /dev/sdh1(1)      
  [lv_mirror_rmeta_0]  gr03 linear  4.00m          /dev/sdg1(0)      
  [lv_mirror_rmeta_1]  gr03 linear  4.00m          /dev/sdh1(0)      

$ df -hT /mnt/vol1
Filesystem                 Type  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear ext4  3.9G  792K  3.7G   1% /mnt/vol1
```

---

## 1.5 Часть 5: автоматическое монтирование

### Содержимое `/etc/fstab` и проверка до перезагрузки (`mount -a`, `findmnt --verify`)

```text
$ cat /etc/fstab
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# systemd generates mount units based on this file, see systemd.mount(5).
# Please run 'systemctl daemon-reload' after making changes here.
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda1 during installation
UUID=433e1e60-fda2-46ef-9c2c-0581023ca788 /               ext4    errors=remount-ro 0       1
# swap was on /dev/sda5 during installation
UUID=f2fb8dc1-8b8e-46bb-be98-96344a707a1a none            swap    sw              0       0
/dev/sr0        /media/cdrom0   udf,iso9660 user,noauto     0       0
/dev/mapper/gr01-lv_linear /mnt/vol1 ext4 defaults,nofail 0 2
/dev/mapper/gr02-lv_stripe /mnt/vol2 ext4 defaults,nofail 0 2
/dev/mapper/gr03-lv_mirror /mnt/vol3 ext4 defaults,nofail 0 2

$ sudo umount /mnt/vol1 /mnt/vol2 /mnt/vol3
$ sudo mount -a
$ sudo findmnt --verify
/media/cdrom0
   [W] cannot detect on-disk filesystem type (No medium found)
   [W] your fstab has been modified, but systemd still uses the old version;
       use 'systemctl daemon-reload' to reload

0 parse errors, 0 errors, 2 warnings
```

### Проверка автоматического монтирования после перезагрузки (`df -h` / `findmnt`)

```text
$ df -h /mnt/vol1 /mnt/vol2 /mnt/vol3
Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear  3.9G  796K  3.7G   1% /mnt/vol1
/dev/mapper/gr02-lv_stripe  3.9G  1.1M  3.7G   1% /mnt/vol2
/dev/mapper/gr03-lv_mirror  974M  280K  906M   1% /mnt/vol3
```

---

## 1.6 Часть 6: отказоустойчивость и снапшоты

### Сценарий А: диагностика аварии диска в зеркале (`d6` → `d8`) и восстановление

```text
$ sudo journalctl -b | grep -i gr03
Dec 16 18:24:25 root systemd[1]: Expecting device dev-mapper-gr03\x2dlv_mirror.device - /dev/mapper/gr03-lv_mirror...
Dec 16 18:24:26 root lvm[552]:   WARNING: VG gr03 is missing PV mcpbl5-KOLn-kP6c-ZqOj-Y8S6-V1nG-L8mOIQ (last written to /dev/sdg1).
Dec 16 18:24:28 root lvm[722]: PV /dev/sdh1 online, VG gr03 incomplete (need 1).

$ sudo pvs
  WARNING: Couldn't find device with uuid mcpbl5-KOLn-kP6c-ZqOj-Y8S6-V1nG-L8mOIQ.
  WARNING: VG gr03 is missing PV mcpbl5-KOLn-kP6c-ZqOj-Y8S6-V1nG-L8mOIQ (last written to /dev/sdg1).
  PV         VG   Fmt  Attr PSize  PFree
  /dev/sdc1  gr01 lvm2 a--  <2.00g       0
  /dev/sdd1  gr01 lvm2 a--  <2.00g       0
  /dev/sde1  gr02 lvm2 a--  <2.00g       0
  /dev/sdf1  gr02 lvm2 a--  <2.00g       0
  /dev/sdh1  gr03 lvm2 a--  <2.00g 1016.00m
  /dev/sdi1  gr01 lvm2 a--  <2.00g   <1.99g
  [unknown]  gr03 lvm2 a-m  <2.00g 1016.00m

$ sudo lvs -a -o+devices
  WARNING: Couldn't find device with uuid mcpbl5-KOLn-kP6c-ZqOj-Y8S6-V1nG-L8mOIQ.
  WARNING: VG gr03 is missing PV mcpbl5-KOLn-kP6c-ZqOj-Y8S6-V1nG-L8mOIQ (last written to /dev/sdg1).
  LV                   VG   Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert Devices                                  
  lv_linear            gr01 -wi-ao---- 4.00g                                                     /dev/sdc1(0)                             
  lv_linear            gr01 -wi-ao---- 4.00g                                                     /dev/sdd1(0)                             
  lv_linear            gr01 -wi-ao---- 4.00g                                                     /dev/sdi1(0)                             
  lv_stripe            gr02 -wi-ao---- 3.99g                                                     /dev/sde1(0),/dev/sdf1(0)                
  lv_mirror            gr03 rwi---r-p- 1.00g                                                     lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0] gr03 Iwi---r-p- 1.00g                                                     [unknown](1)                             
  [lv_mirror_rimage_1] gr03 Iwi---r--- 1.00g                                                     /dev/sdh1(1)                             
  [lv_mirror_rmeta_0]  gr03 ewi---r-p- 4.00m                                                     [unknown](0)                             
  [lv_mirror_rmeta_1]  gr03 ewi---r--- 4.00m                                                     /dev/sdh1(0)                             
```

Активация в аварийном режиме, проверка сохранности файла, разметка нового диска `d8` (`/dev/sdg`) и восстановление зеркала:

```text
$ sudo vgchange -ay --activationmode degraded gr03
  1 logical volume(s) in volume group "gr03" now active
$ sudo mount /dev/gr03/lv_mirror /mnt/vol3
$ cat /mnt/vol3/mirror_test.txt
mirror critical data

$ echo "label: gpt" | sudo sfdisk /dev/sdg
$ echo "type=E6D6D379-F507-44C2-A23C-238F2A3DF928" | sudo sfdisk /dev/sdg
$ sudo pvcreate /dev/sdg1
  Physical volume "/dev/sdg1" successfully created.

$ sudo vgextend gr03 /dev/sdg1
  Volume group "gr03" successfully extended
$ sudo lvconvert -y --repair gr03/lv_mirror
  Faulty devices in gr03/lv_mirror successfully replaced.
$ sudo vgreduce --removemissing gr03
  Wrote out consistent volume group gr03.

$ sudo lvs -a -o name,copy_percent,devices
  LV                   Cpy%Sync Devices                              
  lv_linear                     /dev/sdc1(0)                         
  lv_linear                     /dev/sdd1(0)                         
  lv_linear                     /dev/sdi1(0)                         
  lv_stripe                     /dev/sde1(0),/dev/sdf1(0)            
  lv_mirror            100.00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0]          /dev/sdg1(1)                         
  [lv_mirror_rimage_1]          /dev/sdh1(1)                         
  [lv_mirror_rmeta_0]           /dev/sdg1(0)                         
  [lv_mirror_rmeta_1]           /dev/sdh1(0)                         
```

### Сценарий Б: снапшот активно изменяемых данных (`live.txt`) и сравнение файлов

Во второй консоли запущен цикл непрерывной записи: `while true; do date >> /mnt/vol1/live.txt; sleep 3; done`.

```text
$ sudo lvcreate -s -n snap1 -L 1G /dev/gr01/lv_linear
  Logical volume "snap1" created.
$ sudo mount -o ro /dev/gr01/snap1 /mnt/snap

$ wc -l /mnt/snap/live.txt /mnt/vol1/live.txt
 10 /mnt/snap/live.txt
 16 /mnt/vol1/live.txt
 26 total

$ diff -u /mnt/snap/live.txt /mnt/vol1/live.txt
--- /mnt/snap/live.txt  2026-12-16 18:29:52.328090219 +0300
+++ /mnt/vol1/live.txt  2026-12-16 18:30:15.433016538 +0300
@@ -8,3 +8,9 @@
 Wed Dec 16 06:29:44 PM MSK 2026
 Wed Dec 16 06:29:47 PM MSK 2026
 Wed Dec 16 06:29:52 PM MSK 2026
+Wed Dec 16 06:29:55 PM MSK 2026
+Wed Dec 16 06:30:00 PM MSK 2026
+Wed Dec 16 06:30:04 PM MSK 2026
+Wed Dec 16 06:30:08 PM MSK 2026
+Wed Dec 16 06:30:11 PM MSK 2026
+Wed Dec 16 06:30:15 PM MSK 2026

$ sudo umount /mnt/snap
$ sudo lvremove -y /dev/gr01/snap1
  Logical volume "snap1" successfully removed.
```

---

## 1.7 Часть 7: доработанный скрипт инвентаризации `script_passport_v4.sh`, отчёты и лог

### Скрипт `script_passport_v4.sh`

```bash
#!/bin/bash

SCRIPT_NAME="$(basename "$0")"
REPORT_VERSION="v4"
BASE_DIR="PASSPORT"
LOG_DIR="${BASE_DIR}/log"
TMP_DIR="${BASE_DIR}/tmp"
PASSPORT_FILE="${BASE_DIR}/passport.txt"
INVENTORY_FILE="${BASE_DIR}/inventory.txt"
LOG_FILE="${LOG_DIR}/report.log"
SUDO_CMD=""
PRIV_MODE=""

die() {
    local code="${2:-1}"
    echo "Ошибка: $1" >&2
    exit "$code"
}

cleanup() {
    if [ -n "${TMP_DIR:-}" ] && [ -d "$TMP_DIR" ]; then
        find "$TMP_DIR" -maxdepth 1 -name "*.tmp" -type f -delete 2>/dev/null || true
    fi
}

trap cleanup EXIT INT TERM

usage() {
    cat <<EOF
Использование: ${SCRIPT_NAME} [ОПЦИИ] [ФАЙЛ_ОТЧЁТА]

Собирает диагностический и инвентаризационный отчёт системы (формат ${REPORT_VERSION}),
включая аудит безопасности и описание дисковой подсистемы (диски, разделы,
файловые системы, точки монтирования, LVM).

Опции:
  -o, --output ФАЙЛ   Путь к итоговому файлу отчёта (по умолчанию: PASSPORT/inventory.txt)
  -h, --help          Показать эту справку и выйти

Примеры:
  sudo ./${SCRIPT_NAME}
  ./${SCRIPT_NAME} -o /tmp/storage_audit.txt
  ./${SCRIPT_NAME} PASSPORT/custom_inventory.txt
EOF
}

check_privileges() {
    if [ "$EUID" -eq 0 ]; then
        SUDO_CMD=""
        PRIV_MODE="root (UID=0)"
        return 0
    fi

    if ! command -v sudo >/dev/null 2>&1; then
        die "скрипт требует прав root или установленной утилиты sudo (текущий пользователь: $(whoami), UID=${EUID})." 1
    fi

    if id -nG 2>/dev/null | grep -qw "sudo" || sudo -n true >/dev/null 2>&1; then
        if sudo -n true >/dev/null 2>&1 || sudo -v; then
            SUDO_CMD="sudo"
            PRIV_MODE="пользователь $(whoami) (UID=${EUID}) с повышением через sudo"
            return 0
        else
            die "не удалось подтвердить права sudo для пользователя $(whoami)." 1
        fi
    fi

    die "недостаточно прав: пользователь $(whoami) (UID=${EUID}) не является root и не имеет доступа к sudo." 1
}

check_tool() {
    local cmd="$1"
    local pkg="$2"
    local required="${3:-optional}"

    if command -v "$cmd" >/dev/null 2>&1 || [ -x "/usr/sbin/$cmd" ] || [ -x "/sbin/$cmd" ]; then
        return 0
    fi

    if [ "$required" = "required" ]; then
        die "обязательная утилита '${cmd}' не найдена. Установите пакет: sudo apt install ${pkg}" 2
    else
        echo "Предупреждение: утилита '${cmd}' не найдена (рекомендуемый пакет: ${pkg})." >&2
        return 1
    fi
}

write_section() {
    local title="$1"
    local target="$2"
    local source_file="${3:-}"

    {
        echo ""
        echo "=== ${title} ==="
        if [ -n "$source_file" ] && [ -f "$source_file" ]; then
            cat "$source_file"
        else
            cat
        fi
    } >> "$target"
}

log_run() {
    local report_path="$1"
    {
        echo "$(date '+%Y-%m-%d %H:%M:%S %Z') | format=${REPORT_VERSION} | user=$(whoami) | uid=$(id -u) | mode=${PRIV_MODE} | report=${report_path}"
    } >> "$LOG_FILE"
}

run_priv() {
    if [ -n "$SUDO_CMD" ]; then
        "$SUDO_CMD" "$@"
    else
        "$@"
    fi
}

while [ "$#" -gt 0 ]; do
    case "$1" in
        -h|--help)
            usage
            exit 0
            ;;
        -o|--output)
            [ "$#" -ge 2 ] || die "для опции $1 требуется указать путь к файлу." 1
            INVENTORY_FILE="$2"
            shift 2
            ;;
        -*)
            die "неизвестная опция: $1. Используйте -h для справки." 1
            ;;
        *)
            INVENTORY_FILE="$1"
            shift
            ;;
    esac
done

check_privileges

check_tool lscpu util-linux required
check_tool lsblk util-linux required
check_tool blockdev util-linux required
check_tool blkid util-linux required
check_tool findmnt util-linux required
check_tool lspci pciutils optional
check_tool dmidecode dmidecode optional
check_tool sshd openssh-server optional
check_tool lastlog2 lastlog2 optional
check_tool pvs lvm2 optional

mkdir -p "$LOG_DIR" "$TMP_DIR" "$(dirname "$INVENTORY_FILE")"

date > "${TMP_DIR}/host.tmp"
hostname >> "${TMP_DIR}/host.tmp"

whoami > "${TMP_DIR}/user.tmp"
who >> "${TMP_DIR}/user.tmp"

pwd > "${TMP_DIR}/dir.tmp"
ls >> "${TMP_DIR}/dir.tmp"

{
    uname -s
    uname -r
    uname -m
    uname -o 2>/dev/null || echo "unknown"
} > "${TMP_DIR}/kernel.tmp"

cat /etc/os-release > "${TMP_DIR}/os.tmp"
LC_ALL=C lscpu > "${TMP_DIR}/cpu_raw.tmp"
free -h > "${TMP_DIR}/mem.tmp"

if command -v dmidecode >/dev/null 2>&1 || [ -x /usr/sbin/dmidecode ]; then
    run_priv dmidecode -t baseboard > "${TMP_DIR}/board.tmp" 2>&1 || true
    run_priv dmidecode -t bios > "${TMP_DIR}/bios.tmp" 2>&1 || true
else
    echo "dmidecode не установлен" > "${TMP_DIR}/board.tmp"
    echo "dmidecode не установлен" > "${TMP_DIR}/bios.tmp"
fi

if command -v lspci >/dev/null 2>&1; then
    lspci > "${TMP_DIR}/pci.tmp"
else
    echo "lspci не установлен (пакет pciutils)" > "${TMP_DIR}/pci.tmp"
fi

{
    printf '%-12s %-6s %-24s %-28s %s\n' "USER" "UID" "GROUPS" "LAST_LOGIN" "PASSWORD_CHANGED"
    printf '%-12s %-6s %-24s %-28s %s\n' "----" "---" "------" "----------" "----------------"
    while IFS=: read -r uname _ uid _; do
        if [ "$uid" -eq 0 ] || { [ "$uid" -ge 1000 ] && [ "$uid" -lt 65534 ]; }; then
            groups_list="$(id -nG "$uname" 2>/dev/null | tr ' ' ',')"
            [ -z "$groups_list" ] && groups_list="нет данных"

            last_login=""
            if command -v lastlog2 >/dev/null 2>&1; then
                ll_line="$(LC_ALL=C lastlog2 -u "$uname" 2>/dev/null | tail -n +2 | head -n 1)"
                if [ -n "$ll_line" ]; then
                    if echo "$ll_line" | grep -q "Never logged in"; then
                        last_login="Never logged in"
                    else
                        last_login="$(echo "$ll_line" | sed -E 's/.*((Mon|Tue|Wed|Thu|Fri|Sat|Sun)[[:space:]]+.*)/\1/' | tr -s ' ')"
                    fi
                fi
            fi
            if [ -z "$last_login" ] && command -v lslogins >/dev/null 2>&1; then
                ll_alt="$(LC_ALL=C lslogins -u --noheadings -o LAST-LOGIN "$uname" 2>/dev/null | xargs)"
                [ -n "$ll_alt" ] && last_login="$ll_alt"
            fi
            [ -z "$last_login" ] && last_login="нет данных"

            pw_changed="$(LC_ALL=C run_priv chage -l "$uname" 2>/dev/null | grep -i '^Last password change' | sed -E 's/^[^:]+:[[:space:]]*//')"
            [ -z "$pw_changed" ] && pw_changed="нет данных"

            printf '%-12s %-6s %-24s %-28s %s\n' "$uname" "$uid" "$groups_list" "$last_login" "$pw_changed"
        fi
    done < <(getent passwd)
} > "${TMP_DIR}/sec_users.tmp"

{
    SSHD_BIN="$(command -v sshd 2>/dev/null || echo /usr/sbin/sshd)"
    if [ -x "$SSHD_BIN" ]; then
        run_priv "$SSHD_BIN" -T > "${TMP_DIR}/sshd_t.tmp" 2>&1 || true
        printf '%-26s %-24s %s\n' "PARAMETER" "EFFECTIVE_VALUE" "SOURCE"
        printf '%-26s %-24s %s\n' "---------" "---------------" "------"
        for param in permitrootlogin port logingracetime maxauthtries passwordauthentication pubkeyauthentication; do
            eff_val="$(grep -i "^${param} " "${TMP_DIR}/sshd_t.tmp" | head -n 1 | awk '{$1=""; sub(/^ /, ""); print}')"
            [ -z "$eff_val" ] && eff_val="нет данных"

            cfg_src=""
            for cfg_file in /etc/ssh/sshd_config.d/*.conf /etc/ssh/sshd_config; do
                [ -r "$cfg_file" ] || continue
                if grep -qiE "^[[:space:]]*${param}[[:space:]]+" "$cfg_file"; then
                    cfg_src="явно в ${cfg_file}"
                    break
                fi
            done
            [ -z "$cfg_src" ] && cfg_src="по умолчанию"

            printf '%-26s %-24s %s\n' "$param" "$eff_val" "$cfg_src"
        done
    else
        echo "Сервер sshd не установлен (пакет openssh-server)."
    fi
} > "${TMP_DIR}/sec_sshd.tmp"

ps -eo pid,ppid,user,%mem,cmd --sort=-%mem | head -n 6 > "${TMP_DIR}/sec_top5.tmp"

{
    empty_pw="$(run_priv awk -F: '$2 == "" {print $1}' /etc/shadow 2>/dev/null)"
    extra_uid0="$(getent passwd | awk -F: '$3 == 0 && $1 != "root" {print $1}')"

    echo "Пользователи с пустым паролем (/etc/shadow):"
    if [ -n "$empty_pw" ]; then
        echo "$empty_pw"
    else
        echo "  Не обнаружено"
    fi

    echo "Пользователи с UID 0, кроме root:"
    if [ -n "$extra_uid0" ]; then
        echo "$extra_uid0"
    else
        echo "  Не обнаружено"
    fi
} > "${TMP_DIR}/sec_suspicious.tmp"

{
    suid_list="$(find /usr/bin /usr/sbin -type f -perm -4000 2>/dev/null | sort)"
    if [ -n "$suid_list" ]; then
        while IFS= read -r fpath; do
            ls -l "$fpath"
        done <<< "$suid_list"
    else
        echo "Файлы с битом SUID в /usr/bin и /usr/sbin не обнаружены."
    fi
} > "${TMP_DIR}/sec_suid.tmp"

# 1. Диски
LC_ALL=C lsblk -dnP -e7 -o NAME,SIZE,MODEL > "${TMP_DIR}/lsblk_disks.tmp" 2>/dev/null || true
{
    printf '%-14s %-10s %-14s %-16s %s\n' "DEVICE" "SIZE" "SECTOR_BYTES" "SECTORS_COUNT" "MODEL"
    printf '%-14s %-10s %-14s %-16s %s\n' "------" "----" "------------" "-------------" "-----"
    if [ -s "${TMP_DIR}/lsblk_disks.tmp" ]; then
        while IFS= read -r line; do
            NAME=""; SIZE=""; MODEL=""
            eval "${line/PATH=/DEV_PATH=}"
            dev_path="/dev/${NAME}"
            sec_size="$(run_priv blockdev --getss "$dev_path" 2>/dev/null || echo "—")"
            sec_cnt="$(run_priv blockdev --getsz "$dev_path" 2>/dev/null || echo "—")"
            MODEL="$(echo "$MODEL" | xargs)"
            [ -z "$MODEL" ] && MODEL="—"
            [ -z "$SIZE" ] && SIZE="—"
            printf '%-14s %-10s %-14s %-16s %s\n' "$dev_path" "$SIZE" "$sec_size" "$sec_cnt" "$MODEL"
        done < "${TMP_DIR}/lsblk_disks.tmp"
    else
        echo "Физические диски не обнаружены."
    fi
} > "${TMP_DIR}/stor_disks.tmp"

# 2. Разделы
LC_ALL=C lsblk -nP -e7 -o NAME,PKNAME,TYPE,SIZE,PTTYPE,PARTUUID > "${TMP_DIR}/lsblk_parts.tmp" 2>/dev/null || true
{
    printf '%-14s %-14s %-10s %-10s %s\n' "PARTITION" "PARENT_DISK" "SIZE" "PTTYPE" "PARTUUID"
    printf '%-14s %-14s %-10s %-10s %s\n' "---------" "-----------" "----" "------" "--------"
    part_found=0
    if [ -s "${TMP_DIR}/lsblk_parts.tmp" ]; then
        while IFS= read -r line; do
            NAME=""; PKNAME=""; TYPE=""; SIZE=""; PTTYPE=""; PARTUUID=""
            eval "${line/PATH=/DEV_PATH=}"
            if [ "$TYPE" = "part" ]; then
                part_found=1
                part_dev="/dev/${NAME}"
                parent_dev="$([ -n "$PKNAME" ] && echo "/dev/${PKNAME}" || echo "—")"
                [ -z "$SIZE" ] && SIZE="—"
                if [ -z "$PTTYPE" ] && [ -n "$PKNAME" ]; then
                    PTTYPE="$(run_priv blkid -s PTTYPE -o value "/dev/${PKNAME}" 2>/dev/null || true)"
                fi
                [ -z "$PTTYPE" ] && PTTYPE="—"
                if [ -z "$PARTUUID" ]; then
                    PARTUUID="$(run_priv blkid -s PARTUUID -o value "$part_dev" 2>/dev/null || true)"
                fi
                [ -z "$PARTUUID" ] && PARTUUID="—"
                printf '%-14s %-14s %-10s %-10s %s\n' "$part_dev" "$parent_dev" "$SIZE" "$PTTYPE" "$PARTUUID"
            fi
        done < "${TMP_DIR}/lsblk_parts.tmp"
    fi
    if [ "$part_found" -eq 0 ]; then
        printf '%-14s %-14s %-10s %-10s %s\n' "—" "—" "—" "—" "—"
    fi
} > "${TMP_DIR}/stor_parts.tmp"

# 3. Файловые системы
LC_ALL=C lsblk -nP -e7 -o PATH,TYPE,FSTYPE,UUID,LABEL,SIZE > "${TMP_DIR}/lsblk_fs.tmp" 2>/dev/null || true
LC_ALL=C df -hT -P > "${TMP_DIR}/df_fs.tmp" 2>/dev/null || true
{
    printf '%-26s %-10s %-38s %-14s %-9s %-9s %s\n' "DEVICE" "FSTYPE" "UUID" "LABEL" "SIZE" "USED" "USE%"
    printf '%-26s %-10s %-38s %-14s %-9s %-9s %s\n' "------" "------" "----" "-----" "----" "----" "----"
    fs_found=0
    if [ -s "${TMP_DIR}/lsblk_fs.tmp" ]; then
        while IFS= read -r line; do
            DEV_PATH=""; TYPE=""; FSTYPE=""; UUID=""; LABEL=""; SIZE=""
            eval "${line/PATH=/DEV_PATH=}"
            if [ "$TYPE" = "disk" ] && [ -z "$FSTYPE" ]; then
                continue
            fi
            fs_found=1
            dev_p="$DEV_PATH"
            if [ -z "$FSTYPE" ]; then
                FSTYPE="$(run_priv blkid -s TYPE -o value "$dev_p" 2>/dev/null || true)"
            fi
            if [ -z "$UUID" ]; then
                UUID="$(run_priv blkid -s UUID -o value "$dev_p" 2>/dev/null || true)"
            fi
            if [ -z "$LABEL" ]; then
                LABEL="$(run_priv blkid -s LABEL -o value "$dev_p" 2>/dev/null || true)"
            fi

            real_p="$(readlink -f "$dev_p" 2>/dev/null || echo "$dev_p")"
            df_line="$(awk -v d1="$dev_p" -v d2="$real_p" 'NR>1 && ($1==d1 || $1==d2) {print $3, $4, $6; exit}' "${TMP_DIR}/df_fs.tmp")"
            if [ -n "$df_line" ]; then
                df_size="$(echo "$df_line" | awk '{print $1}')"
                df_used="$(echo "$df_line" | awk '{print $2}')"
                df_pct="$(echo "$df_line" | awk '{print $3}')"
                [ -n "$df_size" ] && SIZE="$df_size"
            else
                df_used="—"
                df_pct="—"
            fi

            [ -z "$FSTYPE" ] && FSTYPE="—"
            [ -z "$UUID" ] && UUID="—"
            [ -z "$LABEL" ] && LABEL="—"
            [ -z "$SIZE" ] && SIZE="—"

            printf '%-26s %-10s %-38s %-14s %-9s %-9s %s\n' "$dev_p" "$FSTYPE" "$UUID" "$LABEL" "$SIZE" "$df_used" "$df_pct"
        done < "${TMP_DIR}/lsblk_fs.tmp"
    fi
    if [ "$fs_found" -eq 0 ]; then
        printf '%-26s %-10s %-38s %-14s %-9s %-9s %s\n' "—" "—" "—" "—" "—" "—" "—"
    fi
} > "${TMP_DIR}/stor_fs.tmp"

# 4. Точки монтирования и сверка с /etc/fstab
LC_ALL=C findmnt -rn -P -o SOURCE,TARGET,FSTYPE,OPTIONS > "${TMP_DIR}/findmnt_raw.tmp" 2>/dev/null || true
{
    printf '%-26s %-22s %-10s %s\n' "SOURCE" "TARGET" "FSTYPE" "OPTIONS"
    printf '%-26s %-22s %-10s %s\n' "------" "------" "------" "-------"
    if [ -s "${TMP_DIR}/findmnt_raw.tmp" ]; then
        while IFS= read -r line; do
            SOURCE=""; TARGET=""; FSTYPE=""; OPTIONS=""
            eval "${line/PATH=/DEV_PATH=}"
            case "$SOURCE" in
                /dev/*)
                    printf '%-26s %-22s %-10s %s\n' "$SOURCE" "$TARGET" "$FSTYPE" "$OPTIONS"
                    ;;
            esac
        done < "${TMP_DIR}/findmnt_raw.tmp"
    fi

    echo ""
    echo "Несмонтированные записи из /etc/fstab:"
    unmounted_fstab=0
    if [ -r /etc/fstab ]; then
        while read -r fs_spec fs_file fs_vfstype fs_mntops _; do
            case "$fs_spec" in
                ""|\#*) continue ;;
            esac
            if [ "$fs_vfstype" = "swap" ] || [ "$fs_file" = "none" ] || [ "$fs_file" = "swap" ]; then
                continue
            fi
            if ! LC_ALL=C findmnt -rn "$fs_file" >/dev/null 2>&1; then
                echo "  [НЕ СМОНТИРОВАНО] Устройство: ${fs_spec} | Точка: ${fs_file} | ФС: ${fs_vfstype} | Опции: ${fs_mntops}"
                unmounted_fstab=1
            fi
        done < /etc/fstab
    fi
    if [ "$unmounted_fstab" -eq 0 ]; then
        echo "  Все записи /etc/fstab смонтированы."
    fi
} > "${TMP_DIR}/stor_mounts.tmp"

# 5. LVM
{
    PVS_BIN="$(command -v pvs 2>/dev/null || echo /usr/sbin/pvs)"
    VGS_BIN="$(command -v vgs 2>/dev/null || echo /usr/sbin/vgs)"
    LVS_BIN="$(command -v lvs 2>/dev/null || echo /usr/sbin/lvs)"

    if [ -x "$PVS_BIN" ] && [ -x "$VGS_BIN" ] && [ -x "$LVS_BIN" ]; then
        LC_ALL=C run_priv "$PVS_BIN" --noheadings --separator '|' -o pv_name,vg_name,pv_fmt,pv_attr,pv_size,pv_free > "${TMP_DIR}/lvm_pvs.tmp" 2>/dev/null || true
        LC_ALL=C run_priv "$VGS_BIN" --noheadings --separator '|' -o vg_name,pv_count,lv_count,vg_attr,vg_size,vg_free > "${TMP_DIR}/lvm_vgs.tmp" 2>/dev/null || true
        LC_ALL=C run_priv "$LVS_BIN" -a --noheadings --separator '|' -o vg_name,lv_name,segtype,lv_size,copy_percent,devices > "${TMP_DIR}/lvm_lvs.tmp" 2>/dev/null || true

        if [ -s "${TMP_DIR}/lvm_pvs.tmp" ] || [ -s "${TMP_DIR}/lvm_vgs.tmp" ] || [ -s "${TMP_DIR}/lvm_lvs.tmp" ]; then
            echo "--- Физические тома (PV) ---"
            printf '%-16s %-12s %-8s %-8s %-10s %s\n' "PV" "VG" "FMT" "ATTR" "PSIZE" "PFREE"
            if [ -s "${TMP_DIR}/lvm_pvs.tmp" ]; then
                while IFS='|' read -r pv vg fmt attr psize pfree; do
                    pv="$(echo "$pv" | xargs)"; vg="$(echo "$vg" | xargs)"
                    [ -z "$vg" ] && vg="—"
                    printf '%-16s %-12s %-8s %-8s %-10s %s\n' "$pv" "$vg" "$fmt" "$attr" "$psize" "$pfree"
                done < "${TMP_DIR}/lvm_pvs.tmp"
            else
                echo "  Нет данных"
            fi

            echo ""
            echo "--- Группы томов (VG) ---"
            printf '%-14s %-6s %-6s %-10s %-10s %s\n' "VG" "#PV" "#LV" "ATTR" "VSIZE" "VFREE"
            if [ -s "${TMP_DIR}/lvm_vgs.tmp" ]; then
                while IFS='|' read -r vg pvc lvc attr vsize vfree; do
                    vg="$(echo "$vg" | xargs)"
                    printf '%-14s %-6s %-6s %-10s %-10s %s\n' "$vg" "$pvc" "$lvc" "$attr" "$vsize" "$vfree"
                done < "${TMP_DIR}/lvm_vgs.tmp"
            else
                echo "  Нет данных"
            fi

            echo ""
            echo "--- Логические тома (LV) ---"
            printf '%-12s %-18s %-12s %-10s %-10s %s\n' "VG" "LV" "TYPE" "LSIZE" "COPY%" "DEVICES"
            if [ -s "${TMP_DIR}/lvm_lvs.tmp" ]; then
                while IFS='|' read -r vg lv seg lsize cpy devs; do
                    vg="$(echo "$vg" | xargs)"; lv="$(echo "$lv" | xargs)"
                    [ -z "$cpy" ] && cpy="—"
                    [ -z "$devs" ] && devs="—"
                    printf '%-12s %-18s %-12s %-10s %-10s %s\n' "$vg" "$lv" "$seg" "$lsize" "$cpy" "$devs"
                done < "${TMP_DIR}/lvm_lvs.tmp"
            else
                echo "  Нет данных"
            fi
        else
            echo "LVM не используется"
        fi
    else
        echo "LVM не используется"
    fi
} > "${TMP_DIR}/stor_lvm.tmp"

cpu_model="$(grep -i "^Model name" "${TMP_DIR}/cpu_raw.tmp" | sed -E 's/^Model name:\s*//')"
[ -z "$cpu_model" ] && cpu_model="unknown"

cpu_mhz="$(grep -i "^CPU MHz" "${TMP_DIR}/cpu_raw.tmp" | sed -E 's/^CPU MHz:\s*//')"
cpu_max_mhz="$(grep -i "^CPU max MHz" "${TMP_DIR}/cpu_raw.tmp" | sed -E 's/^CPU max MHz:\s*//')"
[ -z "$cpu_mhz" ] && cpu_mhz="unknown"
[ -z "$cpu_max_mhz" ] && cpu_max_mhz="unknown"

cpu_count="$(grep -i "^CPU(s):" "${TMP_DIR}/cpu_raw.tmp" | sed -E 's/^CPU\(s\):\s*//')"
[ -z "$cpu_count" ] && cpu_count="unknown"

cache_info="$(grep -iE "^L1d cache|^L1i cache|^L2 cache|^L3 cache" "${TMP_DIR}/cpu_raw.tmp")"
[ -z "$cache_info" ] && cache_info="Информация о кэше недоступна"

mem_total="$(grep -i "^Mem:" "${TMP_DIR}/mem.tmp" | awk '{print $2}')"
[ -z "$mem_total" ] && mem_total="unknown"

board_vendor="$(grep -i "Manufacturer" "${TMP_DIR}/board.tmp" | head -n1 | sed -E 's/^\s*Manufacturer:\s*//')"
board_product="$(grep -i "Product Name" "${TMP_DIR}/board.tmp" | head -n1 | sed -E 's/^\s*Product Name:\s*//')"
[ -z "$board_vendor" ] && board_vendor="N/A (нужны права root)"
[ -z "$board_product" ] && board_product="N/A (нужны права root)"

bios_vendor="$(grep -i "Vendor" "${TMP_DIR}/bios.tmp" | head -n1 | sed -E 's/^\s*Vendor:\s*//')"
bios_version="$(grep -i "Version" "${TMP_DIR}/bios.tmp" | head -n1 | sed -E 's/^\s*Version:\s*//')"
bios_date="$(grep -i "Release Date" "${TMP_DIR}/bios.tmp" | head -n1 | sed -E 's/^\s*Release Date:\s*//')"
[ -z "$bios_vendor" ] && bios_vendor="N/A (нужны права root)"
[ -z "$bios_version" ] && bios_version="N/A (нужны права root)"
[ -z "$bios_date" ] && bios_date="N/A (нужны права root)"

: > "$PASSPORT_FILE"
write_section "Информация о хосте" "$PASSPORT_FILE" "${TMP_DIR}/host.tmp"
write_section "Информация о пользователе" "$PASSPORT_FILE" "${TMP_DIR}/user.tmp"
write_section "Выбранный каталог и список файлов" "$PASSPORT_FILE" "${TMP_DIR}/dir.tmp"

{
    echo "Инвентаризационный отчёт, аудит безопасности и дисковой подсистемы (формат ${REPORT_VERSION})"
    echo "Дата формирования: $(date '+%Y-%m-%d %H:%M:%S %Z')"
    echo "Режим запуска: ${PRIV_MODE}"
    echo "Примечание: чтение /etc/shadow, chage -l, dmidecode, sshd -T, blockdev, blkid и LVM выполняется с правами root."
} > "$INVENTORY_FILE"

write_section "Ядро и разрядность системы" "$INVENTORY_FILE" <<EOF
ОС (kernel name):   $(sed -n '1p' "${TMP_DIR}/kernel.tmp")
Версия ядра:        $(sed -n '2p' "${TMP_DIR}/kernel.tmp")
Архитектура:        $(sed -n '3p' "${TMP_DIR}/kernel.tmp")
Операционная система (uname -o): $(sed -n '4p' "${TMP_DIR}/kernel.tmp")
EOF

write_section "Версия операционной системы (/etc/os-release)" "$INVENTORY_FILE" "${TMP_DIR}/os.tmp"

write_section "Процессор" "$INVENTORY_FILE" <<EOF
Модель:                 ${cpu_model}
Текущая частота (MHz):  ${cpu_mhz}
Максимальная частота:   ${cpu_max_mhz}
Количество логических ядер: ${cpu_count}

Кэш процессора:
${cache_info}
EOF

write_section "Память" "$INVENTORY_FILE" <<EOF
Объём физической памяти: ${mem_total}
EOF

write_section "Материнская плата" "$INVENTORY_FILE" <<EOF
Производитель: ${board_vendor}
Модель:        ${board_product}
EOF

write_section "BIOS" "$INVENTORY_FILE" <<EOF
Производитель:  ${bios_vendor}
Версия:         ${bios_version}
Дата выпуска:   ${bios_date}
EOF

write_section "Устройства на шине PCI" "$INVENTORY_FILE" "${TMP_DIR}/pci.tmp"

write_section "Пользователи" "$INVENTORY_FILE" "${TMP_DIR}/sec_users.tmp"
write_section "Параметры sshd" "$INVENTORY_FILE" "${TMP_DIR}/sec_sshd.tmp"
write_section "Топ-5 процессов (по памяти)" "$INVENTORY_FILE" "${TMP_DIR}/sec_top5.tmp"
write_section "Подозрительные учётные записи" "$INVENTORY_FILE" "${TMP_DIR}/sec_suspicious.tmp"
write_section "Файлы с suid (/usr/bin, /usr/sbin)" "$INVENTORY_FILE" "${TMP_DIR}/sec_suid.tmp"

write_section "Диски" "$INVENTORY_FILE" "${TMP_DIR}/stor_disks.tmp"
write_section "Разделы" "$INVENTORY_FILE" "${TMP_DIR}/stor_parts.tmp"
write_section "Файловые системы" "$INVENTORY_FILE" "${TMP_DIR}/stor_fs.tmp"
write_section "Точки монтирования" "$INVENTORY_FILE" "${TMP_DIR}/stor_mounts.tmp"
write_section "LVM" "$INVENTORY_FILE" "${TMP_DIR}/stor_lvm.tmp"

log_run "$INVENTORY_FILE"

echo "Отчёт диагностики сохранён в ${PASSPORT_FILE}"
echo "Инвентаризационный отчёт сохранён в ${INVENTORY_FILE}"
```

### Сгенерированные разделы дисковой подсистемы `PASSPORT/inventory.txt` (стенд с LVM)

```text
=== Диски ===
DEVICE         SIZE       SECTOR_BYTES   SECTORS_COUNT    MODEL
------         ----       ------------   -------------    -----
/dev/sda       20G        512            41943040         VBOX HARDDISK
/dev/sdb       2G         512            4194304          VBOX HARDDISK
/dev/sdc       2G         512            4194304          VBOX HARDDISK
/dev/sdd       2G         512            4194304          VBOX HARDDISK
/dev/sde       2G         512            4194304          VBOX HARDDISK
/dev/sdf       2G         512            4194304          VBOX HARDDISK
/dev/sdg       2G         512            4194304          VBOX HARDDISK
/dev/sdh       2G         512            4194304          VBOX HARDDISK
/dev/sdi       2G         512            4194304          VBOX HARDDISK
/dev/sr0       1024M      —            —              VBOX CD-ROM

=== Разделы ===
PARTITION      PARENT_DISK    SIZE       PTTYPE     PARTUUID
---------      -----------    ----       ------     --------
/dev/sda1      /dev/sda       18.9G      dos        3a0c7e7d-01
/dev/sda2      /dev/sda       1K         dos        3a0c7e7d-02
/dev/sda5      /dev/sda       1.1G       dos        3a0c7e7d-05
/dev/sdb1      /dev/sdb       2G         gpt        5abc213d-2411-4fa9-ab30-99cd30ac67d0
/dev/sdc1      /dev/sdc       2G         gpt        d0125a43-4e11-452d-b0d5-748647be91db
/dev/sdd1      /dev/sdd       2G         gpt        49c4dbe3-a73c-4631-beab-2d95a096db3f
/dev/sde1      /dev/sde       2G         gpt        5b903d6e-9ad7-474e-aa8e-73ad2fd61003
/dev/sdf1      /dev/sdf       2G         gpt        3e78421b-edf6-4924-8648-1f8478ef50fd
/dev/sdg1      /dev/sdg       2G         gpt        200fcd6b-7118-4eb2-835b-03f05761c4a5
/dev/sdh1      /dev/sdh       2G         gpt        7fb927b2-cfef-464b-be04-e41404a79443
/dev/sdi1      /dev/sdi       2G         gpt        0b575347-ec8d-46d9-9225-f59f9a73b5ab

=== Файловые системы ===
DEVICE                     FSTYPE     UUID                                   LABEL          SIZE      USED      USE%
------                     ------     ----                                   -----          ----      ----      ----
/dev/sda1                  ext4       433e1e60-fda2-46ef-9c2c-0581023ca788   —            19G       13G       70%
/dev/sda2                  —        —                                    —            1K        —       —
/dev/sda5                  swap       f2fb8dc1-8b8e-46bb-be98-96344a707a1a   —            1.1G      —       —
/dev/sdb1                  ext4       b49c82f0-187d-475c-8b0b-8643b89cb761   —            2G        —       —
/dev/sdc1                  LVM2_member Bk5lDv-rT2U-sxyj-ySJ9-OiHo-xUJ6-l2Zevo —            2G        —       —
/dev/mapper/gr01-lv_linear ext4       36669930-07cc-411e-8c66-fce14c9b3b93   —            3.9G      800K      1%
/dev/sdd1                  LVM2_member bt24mM-2QZV-fvWc-hKmp-mOQt-2zEI-S6HPOv —            2G        —       —
/dev/sde1                  LVM2_member HfeT3v-8xig-IHwS-pQdS-8l1E-vbGL-LX0hXx —            2G        —       —
/dev/mapper/gr02-lv_stripe ext4       8105a094-59d0-48bc-b551-11716acaa205   —            3.9G      1.1M      1%
/dev/sdf1                  LVM2_member wJ20Sh-Eflw-XgI4-Xnx0-Ow9S-RlJK-7cyDQe —            2G        —       —
/dev/sdg1                  LVM2_member o0aBBY-Ki4W-ezFp-6Svf-AlvR-98CR-8cjs8S —            2G        —       —
/dev/mapper/gr03-lv_mirror_rmeta_0 —        —                                    —            4M        —       —
/dev/mapper/gr03-lv_mirror ext4       753c3993-a546-452a-8532-592870a156aa   —            974M      284K      1%
/dev/mapper/gr03-lv_mirror_rimage_0 ext4       753c3993-a546-452a-8532-592870a156aa   —            1G        —       —
/dev/sdh1                  LVM2_member Q1IUQc-x1Gm-alSr-D3Lp-TWRN-HyWh-P9LW1X —            2G        —       —
/dev/mapper/gr03-lv_mirror_rmeta_1 —        —                                    —            4M        —       —
/dev/mapper/gr03-lv_mirror_rimage_1 ext4       753c3993-a546-452a-8532-592870a156aa   —            1G        —       —
/dev/sdi1                  LVM2_member T60QGl-PgPI-RF5f-ygYl-OVve-jucR-Y6xsoy —            2G        —       —
/dev/sr0                   —        —                                    —            1024M     —       —

=== Точки монтирования ===
SOURCE                     TARGET                 FSTYPE     OPTIONS
------                     ------                 ------     -------

Несмонтированные записи из /etc/fstab:
  [НЕ СМОНТИРОВАНО] Устройство: /dev/sr0 | Точка: /media/cdrom0 | ФС: udf,iso9660 | Опции: user,noauto

=== LVM ===
--- Физические тома (PV) ---
PV               VG           FMT      ATTR     PSIZE      PFREE
/dev/sdc1        gr01         lvm2     a--      <2.00g     0
/dev/sdd1        gr01         lvm2     a--      <2.00g     0
/dev/sde1        gr02         lvm2     a--      <2.00g     0
/dev/sdf1        gr02         lvm2     a--      <2.00g     0
/dev/sdg1        gr03         lvm2     a--      <2.00g     1016.00m
/dev/sdh1        gr03         lvm2     a--      <2.00g     1016.00m
/dev/sdi1        gr01         lvm2     a--      <2.00g     <1.99g

--- Группы томов (VG) ---
VG             #PV    #LV    ATTR       VSIZE      VFREE
gr01           3      1      wz--n-     <5.99g     <1.99g
gr02           2      1      wz--n-     3.99g      0
gr03           2      1      wz--n-     3.99g      1.98g

--- Логические тома (LV) ---
VG           LV                 TYPE         LSIZE      COPY%      DEVICES
gr01         lv_linear          linear       4.00g      —        /dev/sdc1(0)
gr01         lv_linear          linear       4.00g      —        /dev/sdd1(0)
gr01         lv_linear          linear       4.00g      —        /dev/sdi1(0)
gr02         lv_stripe          striped      3.99g      —        /dev/sde1(0),/dev/sdf1(0)
gr03         lv_mirror          raid1        1.00g      100.00     lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
gr03         [lv_mirror_rimage_0] linear       1.00g      —        /dev/sdg1(1)
gr03         [lv_mirror_rimage_1] linear       1.00g      —        /dev/sdh1(1)
gr03         [lv_mirror_rmeta_0] linear       4.00m      —        /dev/sdg1(0)
gr03         [lv_mirror_rmeta_1] linear       4.00m      —        /dev/sdh1(0)
```

### Проверка без LVM, без прав `root` (`u4`), очистка `PASSPORT/tmp` и лог `report.log`

```text
# 1. Проверка очистки временных файлов после завершения скрипта:
$ ls -la PASSPORT/tmp
total 8
drwxr-xr-x 2 kka-1 kka-1 4096 Dec 16 18:33 .
drwxr-xr-x 4 kka-1 kka-1 4096 Dec 16 18:31 ..

# 2. Вывод раздела LVM при отсутствии утилит/данных LVM:
$ sed -n '/=== LVM ===/,$p' PASSPORT/inventory_no_lvm.txt
=== LVM ===
LVM не используется

# 3. Запуск под обычным пользователем без прав (u4):
$ sudo -u u4 ./script_passport_v4.sh ; echo "rc=$?"
Ошибка: недостаточно прав: пользователь u4 (UID=1005) не является root и не имеет доступа к sudo.
rc=1

# 4. Содержимое лога PASSPORT/log/report.log (после двух успешных запусков):
$ cat PASSPORT/log/report.log
2026-12-16 18:33:48 MSK | format=v4 | user=kka-1 | uid=1001 | mode=пользователь kka-1 (UID=1001) с повышением через sudo | report=PASSPORT/inventory.txt
2026-12-16 18:33:50 MSK | format=v4 | user=root | uid=0 | mode=root (UID=0) | report=PASSPORT/inventory_no_lvm.txt
```

---

# 2. Ответы на вопросы и задания

## 1. Что такое inode? Какие поля он содержит в ext4?

**inode (индексный дескриптор)** — это структура данных в файловых системах семейства UNIX/Linux (включая `ext4`), которая хранит все метаданные файла или каталога, за исключением его имени и непосредственного содержимого (имя хранится в записи каталога и ссылается на номер inode).

В `ext4` структура inode содержит следующие основные поля:
- **Режим доступа и тип объекта (`i_mode`)**: тип файла (обычный, каталог, символическая ссылка, сокет, FIFO, устройство) и биты прав доступа (`rwx`, `SUID`, `SGID`, `sticky bit`);
- **Идентификаторы владельца (`i_uid`, `i_gid`)**: числовые UID пользователя и GID группы;
- **Размер файла (`i_size`)**: логический размер данных в байтах;
- **Временные метки (`atime`, `mtime`, `ctime`, `crtime`)**: время последнего доступа, модификации содержимого, изменения метаданных (inode) и создания файла;
- **Счётчик жёстких ссылок (`i_links_count`)**: количество имён в каталогах, ссылающихся на данный inode (данные освобождаются только при обнулении счётчика и закрытии всех дескрипторов);
- **Счётчик выделенных блоков (`i_blocks`)**: объём физически занятого дискового пространства (в 512-байтовых единицах);
- **Указатели на данные / дерево экстентов (`i_block`)**: в `ext4` используется дерево экстентов (extent tree), описывающее непрерывные диапазоны физических блоков, где размещены данные файла;
- **Флаги файла (`i_flags`)** и указатель на блок расширенных атрибутов (`xattr` / ACL).

## 2. В Части 2 вы определили число блоков. Что такое блок в этом случае и чем он отличается от сектора диска?

- **Сектор диска** — минимальная физическая (или логическая на уровне контроллера накопителя) адресуемая единица хранения данных на уровне блочного устройства. В выполненной работе размер логического сектора равен **512 байт** (на современных дисках встречается также 4096 байт — Advanced Format).
- **Блок файловой системы (`ext4`)** — минимальная логическая единица выделения дискового пространства на уровне файловой системы, объединяющая несколько смежных секторов. В `ext4` размер блока составляет **4096 байт (4 КиБ)**, то есть **1 блок ФС = 8 секторов по 512 байт**.

Использование блоков большего размера (4 КиБ вместо 512 Б) снижает накладные расходы на хранение битовых карт занятых блоков и адресацию крупных файлов, уменьшая фрагментацию.

## 3. Как вы увеличили раздел в Части 3? Какие команды использовали? В чём состояла суть выполненных действий и почему порядок действий важен?

**Использованные команды:**
1. `sudo umount /mnt/disk1` — размонтирование файловой системы;
2. `sudo fdisk /dev/sda` — пересоздание записи о разделе в таблице GPT:
   - `d` — удаление записи о разделе 1 из таблицы разделов (сами блоки данных на диске при этом не затираются);
   - `n` — создание нового раздела с **тем же самым начальным сектором** (`2048`) и конечным сектором до конца диска (`4192255`);
   - `N` — отказ от удаления существующей сигнатуры `ext4` при запросе `fdisk`;
   - `w` — запись обновлённой таблицы разделов на диск;
3. `sudo e2fsck -f /dev/sda1` — принудительная проверка целостности файловой системы;
4. `sudo resize2fs /dev/sda1` — расширение структур файловой системы `ext4` на весь новый объём раздела;
5. `sudo mount /dev/sda1 /mnt/disk1` — повторное монтирование.

**Суть действий:** раздел задаёт только границы (начальный и конечный секторы) в таблице GPT, а файловая система является разметкой внутри этих границ. Удалив запись о разделе и создав её заново с тем же стартовым сектором (`2048`) и большим конечным сектором, мы расширили контейнер без повреждения суперблока `ext4` в начале раздела.

**Почему порядок действий важен:** сначала обязательно увеличивается **раздел**, и только затем **файловая система** внутри него, так как `resize2fs` не может расширить ФС за пределы границ блочного устройства раздела. При сжатии порядок обратный (сначала уменьшается ФС, затем обрезается раздел).

## 4. Почему лучше указывать в fstab UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна опция nofail?

- **Почему UUID или `/dev/mapper/...` лучше `/dev/sdX`:** имена устройств вида `/dev/sda`, `/dev/sdb`, `/dev/sdc` назначаются ядром динамически в порядке обнаружения дисков при загрузке. При подключении или удалении диска (как произошло при добавлении нового диска в Части 1 и при удалении `d6` в Части 6) буквы устройств сдвигаются. Запись `/dev/sdX` в `/etc/fstab` приведёт к ошибке монтирования или подключению не того раздела. **UUID** записан в суперблоке самой ФС, а имя **LVM-тома** (`/dev/mapper/gr01-lv_linear`) привязано к метаданным группы томов — оба идентификатора неизменны независимо от порядка портов.
- **Для чего нужна опция `nofail`:** если устройство из `/etc/fstab` отсутствует или не может быть активировано при старте ОС (как том `gr03/lv_mirror` после удаления диска `d6` в Части 6), `systemd` без этой опции прервёт загрузку и переведёт систему в аварийный режим (`emergency mode`). Опция **`nofail`** позволяет системе пропустить недоступное устройство и продолжить штатную загрузку.

## 5. Чем различаются линейный, чередующийся и зеркальный тома? Для каждого укажите, что произойдёт при отказе одного диска.

| Тип тома | Принцип размещения экстентов | Полезный объём | Отказ одного диска |
|---|---|---|---|
| **Линейный (`linear`)** | Экстенты записываются последовательно: сначала заполняется первый PV, затем следующий. | Равен сумме объёмов выделенных PV ($V_1 + V_2 + \dots$). | Том переходит в неполное состояние (`partial`), монтирование и работа ФС нарушаются; данные на отказавшем диске потеряны, на уцелевших — частично восстановимы. |
| **Чередующийся (`striped`, аналог RAID 0)** | Данные делятся на полосы (`stripe size`, например 64 КиБ) и поочерёдно записываются на все PV параллельно. | Равен сумме объёмов полос ($N \times \min(V_i)$). | **Полная и необратимая потеря всех данных** тома, так как каждый файл разбит на чередующиеся фрагменты по всем дискам. |
| **Зеркальный (`raid1`, аналог RAID 1)** | Каждый экстент синхронно дублируется на два (или более) разных PV. | Равен объёму одного диска из зеркала (избыточность 100 % при `-m 1`). | **Данные полностью сохраняются**, том активируется в деградированном режиме (`degraded`) с уцелевшего диска и восстанавливается после замены сбойного PV (`lvconvert --repair`). |

## 6. Предположим, вы хотите расширить том lv_stripe из Части 4 ещё одним диском с единственным разделом. Получится ли это? Почему нет и что для этого нужно?

**Нет, расширить том `lv_stripe` с двумя полосами (`-i 2`) добавлением только одного диска не получится.**

**Причина:** чередующийся том с параметром `-i 2` распределяет каждый логический экстент одновременно по **двум** физическим томам (по одной полосе на каждый диск в паре). Чтобы сохранить ширину чередования (`stripes = 2`), LVM при выделении новых экстентов должен размещать их парами на двух независимых PV со свободным местом. У одного добавленного диска нет пары для чередования.

**Что для этого нужно:**
1. Добавить в группу томов `gr02` сразу **два новых физических тома** (число добавляемых PV должно быть кратно количеству полос `-i 2`), после чего выполнить `lvextend`;
2. Либо (если доступен только один новый диск) добавить к тому нечередующийся линейный сегмент (явно указав `--stripes 1` в `lvextend`), после чего добавленная область тома будет работать в линейном режиме.

## 7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось (для безопасной работы)?

- **В Части 4 (`lvextend -r`)** физическое увеличение объёма блочного устройства LVM выполняется через подсистему **Device Mapper** ядра Linux «на лету» без изменения начального смещения и без пересоздания таблицы разделов, а файловая система **`ext4` поддерживает онлайн-расширение (online resizing)** при смонтированной ФС.
- **В Части 3 (`fdisk`)** требовалось **удалить запись о разделе из таблицы GPT и создать её заново**. Ядро Linux не может безопасно перечитать изменённую таблицу разделов (`BLKRRPART`), пока раздел этого диска смонтирован и используется системой, а запуск проверки целостности `e2fsck` на смонтированной для записи ФС запрещён из-за риска повреждения метаданных.

## 8. Вы создали снапшот в 1 ГБ для тома большего объёма, и его хватило. Почему? Что произойдёт, если снапшот заполнится?

- **Почему хватило 1 ГБ:** снапшот LVM использует механизм **Copy-on-Write (CoW — «копирование при записи»)**. В момент создания он почти не занимает места и хранит только ссылки на оригинальные блоки исходного тома. Физическое пространство снапшота расходуется **только при изменении или удалении блоков на исходном томе** — перед перезаписью старый блок копируется в область снапшота. Поскольку за время резервного копирования изменяется лишь малая часть данных (несколько строк в `live.txt`), 1 ГБ с запасом хватает для хранения всех изменённых блоков.
- **Что произойдёт, если снапшот заполнится (100 % `Data%`):** если объём изменений на исходном томе превысит размер снапшота, LVM **автоматически переведёт снапшот в невалидное состояние (`invalid`) и отключит его**, чтобы не блокировать запись на основной том. Смонтировать или использовать такой снапшот уже невозможно — его остаётся только удалить (`lvremove`).

## 9. Отличались ли файлы в снапшоте и в оригинале в Части 6? Почему?

**Да, файлы отличались:** в файле на снапшоте (`/mnt/snap/live.txt`) было **10 строк**, а в файле на основном томе (`/mnt/vol1/live.txt`) — **16 строк**; команда `diff -u` показала 6 дополнительных строк с более поздними метками времени в оригинале.

**Почему:** снапшот зафиксировал **согласованное состояние файловой системы ровно в момент выполнения команды `lvcreate -s`**. Пока во второй консоли продолжал работать цикл записи в `/mnt/vol1/live.txt`, новые данные попадали в исходный том, а механизм Copy-on-Write сохранял для снапшота старые версии изменённых блоков. Поэтому снапшот сохранил «замороженный» срез данных на момент своего создания.

## 10. Почему зеркало (raid1) не заменяет резервное копирование?

Зеркало (`raid1`) защищает **только от аппаратного отказа одного физического диска**, но синхронно реплицирует на оба диска **все логические операции**:
1. **Случайное или ошибочное удаление/перезапись файлов** (`rm`, `truncate`) мгновенно выполняется на всех дисках зеркала;
2. **Логическое повреждение данных** (ошибки в работе программ, повреждение таблиц баз данных);
3. **Шифрование или удаление данных злоумышленником / вредоносным ПО**;
4. **Отсутствие истории версий (точек во времени)** — зеркало хранит только текущее состояние и не позволяет откатить файл к состоянию на вчерашний день.

Поэтому для полноценной защиты данных необходимы изолированные резервные копии (в том числе снимаемые со снапшотов LVM).

## 11. Как ваш скрипт определяет, что в системе нет LVM? Как он поведёт себя без прав root?

1. **Определение отсутствия LVM:** скрипт проверяет наличие исполняемых утилит `pvs`, `vgs`, `lvs` и запускает их с флагом `--noheadings`, сохраняя вывод во временные файлы (`lvm_pvs.tmp`, `lvm_vgs.tmp`, `lvm_lvs.tmp`). Если утилиты отсутствуют (как при проверке без `pvs`) или в системе не инициализировано ни одного PV/VG/LV (все три файла пусты), скрипт без ошибки выводит в раздел `=== LVM ===` строку **`LVM не используется`**.
2. **Поведение без прав `root`:** функция `check_privileges` проверяет `EUID` и наличие прав `sudo`. При запуске от обычного пользователя без прав (`u4`, `UID=1005`) скрипт выводит в `stderr` сообщение `Ошибка: недостаточно прав: пользователь u4 (UID=1005) не является root и не имеет доступа к sudo.` и завершается с кодом возврата **`1`**, не создавая отчёт и не записывая строку в `report.log`.

## 12. Для желающих: чем LVM отличается от программного RAID mdadm? В каких случаях вы выберете каждый из них?

| Критерий | LVM (Logical Volume Manager) | Программный RAID (`mdadm`) |
|---|---|---|
| **Основная задача** | Гибкое управление томами: объединение дисков в пулы (VG), изменение размеров LV «на лету», снапшоты. | Обеспечение аппаратной отказоустойчивости (RAID 1/5/6/10) и повышение производительности ввода-вывода (RAID 0/10). |
| **Снапшоты и изменение размеров** | Есть мгновенные снапшоты (CoW), простое расширение и миграция томов (`pvmove`). | Снапшотов нет; изменение геометрии массива выполняется медленно и сложнее. |
| **Уровни избыточности и мониторинг** | Поддерживает базовые типы (`linear`, `striped`, `raid1`, `raid5/6` поверх `dm-raid`), но средства восстановления проще. | Специализированный драйвер `md` с развитым мониторингом (`mdadm --monitor`), bitmap-синхронизацией и широким набором уровней RAID. |
| **Загрузка системы (`/boot`)** | Требует поддержки LVM в загрузчике GRUB и initramfs. | Метаданные версии `1.0` (в конце диска) позволяют монтировать и загружать `/boot` напрямую. |

**Когда что выбрать:**
- **`mdadm`** выбирают для создания отказоустойчивого массива нижнего уровня (например, системного `RAID 1` или хранилища `RAID 10` / `RAID 6` с фоновым контролем целостности).
- **`LVM`** выбирают для гибкого распределения дискового пространства между разделами/сервисами, онлайн-расширения томов и снятия снапшотов перед резервным копированием.
- В промышленной эксплуатации часто используют **связку `mdadm + LVM`**: снизу собирают надёжный массив через `mdadm` (например, `/dev/md0`), а поверх него создают PV, VG и логические тома LVM.
