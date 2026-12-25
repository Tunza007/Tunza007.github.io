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
