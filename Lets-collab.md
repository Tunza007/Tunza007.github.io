# [ Let's Collab ] งานกลุ่ม

กลุ่มของเราทดลองสร้าง user แยกให้สมาชิกแต่ละคนบน Linux Server จากนั้น SSH เข้าใช้งานพร้อมกันด้วยโปรแกรมที่ต่างกัน แล้วตรวจสอบว่ามีใครออนไลน์อยู่บ้าง

## ข้อมูลเครื่องที่ใช้ทดสอบ

- **Server:** CentOS 7 (รันบน UTM ตั้ง Network เป็น Bridged ต่อ Hotspot วงเดียวกัน)
- **Server IP:** `172.20.10.4` (Port `22`)

| User        | แอป / ระบบที่ใช้       | Terminal | IP ใน `who` |
| ----------- | ---------------------- | -------- | ----------- |
| `waranya`   | PuTTY (macOS)          | pts/0    | 172.20.10.3 |
| `thanakrit` | Termius (Windows)      | pts/1    | 172.20.10.2 |
| `phoodis`   | Git Bash (Windows)     | pts/2    | 172.20.10.2 |
| `phanuphog` | PowerShell (Windows)   | pts/3    | 172.20.10.6 |

> `thanakrit` และ `phoodis` เชื่อมต่อจากเครื่องเดียวกัน จึงแสดง IP เดียวกัน
>
> ## ขั้นตอนการทำ

1. ใช้ `root` สร้าง user ให้สมาชิกแต่ละคนและกำหนดรหัสผ่าน

   ```
   useradd waranya
   passwd waranya

   useradd thanakrit
   passwd thanakrit

   useradd phanuphog
   passwd phanuphog

   useradd phoodis
   passwd phoodis
   ```

2. ตั้งค่า `UseDNS no` ในไฟล์ `/etc/ssh/sshd_config` แล้วรีสตาร์ท `sshd` เพื่อให้ `who` แสดงเป็นเลข IP แทนชื่อเครื่อง

   ```
   vi /etc/ssh/sshd_config
   # แก้เป็น UseDNS no
   systemctl restart sshd
   ```

3. สมาชิกทุกคน SSH เข้ามาที่ `172.20.10.4` พร้อมกัน แล้วใช้คำสั่ง `whoami` และ `who` ตรวจสอบผู้ใช้ที่ออนไลน์อยู่

   ```
   ssh ชื่อuser@172.20.10.4
   whoami
   who
   ```

   ## รูปผลการทดลอง

### การสร้าง User บนเครื่อง Server

![การสร้าง user](img/ssh-collab-useradd.png)

### เช็ก IP เครื่องและรัน `who` บน Server

![ผลคำสั่ง who บน Server](img/ssh-collab-who.png)

### หน้าจอฝั่งผู้ใช้งานแต่ละคน

**1. waranya - PuTTY (macOS)**

![waranya](img/ssh-collab-waranya.png)

**2. thanakrit - Termius (Windows)**

![thanakrit](img/ssh-collab-thanakrit.png)

**3. phoodis - Git Bash (Windows)**

![phoodis](img/ssh-collab-phoodis.png)

**4. phanuphog - PowerShell (Windows)**

![phanuphog](img/ssh-collab-phanuphog.png)


## สมาชิกกลุ่ม Business

## Let's Collab

- [Waranya Panphadung 6630250427 (`waranya`)](https://waranya-pan.github.io/Lets-collab)
- [Thanakrit Sirisrisakdet 6630250141 (`thanakrit`)](https://tunza007.github.io/Lets-collab)
- [Phoodis Phokhamart 6630250371 (`phoodis`)](https://phoodis.github.io/Lets-collab)
- [Phanuphong Srisuyong 6630250362 (`phanuphog`)](https://OreoPN.github.io/Lets-collab)
