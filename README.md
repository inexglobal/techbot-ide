<p align="center">
  <img src="images/icon.png" width="110" alt="TechBOT IDE">
</p>

<h1 align="center">TechBOT IDE</h1>

<p align="center">โปรแกรมบังคับหุ่นยนต์สำรวจ ทำแผนที่ และเขียนโปรแกรม Python บน Windows</p>

<p align="center">
  <a href="https://github.com/inexglobal/techbot-ide/releases/latest"><b>⬇ ดาวน์โหลดรุ่นล่าสุด</b></a>
  &nbsp;•&nbsp; <a href="#การติดตั้ง">การติดตั้ง</a>
  &nbsp;•&nbsp; <a href="#เริ่มใช้งาน">เริ่มใช้งาน</a>
  &nbsp;•&nbsp; <a href="#การแก้ปัญหา">การแก้ปัญหา</a>
  &nbsp;•&nbsp; <a href="#english">English</a>
</p>

![หน้าต่างหลักของ TechBOT IDE](images/main.png)

## คุณสมบัติ

- ทำแผนที่ด้วย LiDAR และ SLAM โดยให้หุ่นยนต์สำรวจเองหรือขับเอง
- สั่งให้หุ่นยนต์วิ่งไปยังจุดหมาย และถ่ายรูปตามตำแหน่งที่กำหนด
- เขียนโปรแกรม Python ในโปรแกรมเดียวกัน พร้อมบทเรียนและตัวอย่าง
- ตรวจจับใบหน้า คน AprilTag และป้ายผู้ประสบภัยจากกล้อง
- บังคับหุ่นยนต์ผ่านสมาร์ตโฟนและแท็บเล็ต
- มีโหมดจำลอง (Simulator) สำหรับทดลองโดยไม่ต้องมีหุ่นยนต์
- ใช้ได้ทั้งภาษาไทยและภาษาอังกฤษ

## คอมพิวเตอร์ที่ใช้ได้

| รายการ | ที่ต้องใช้ |
|---|---|
| ระบบปฏิบัติการ | Windows 10 หรือ 11 แบบ 64 บิต |
| พื้นที่ว่าง | 2 GB |
| การเชื่อมต่อหุ่นยนต์ | WiFi วงเดียวกับหุ่นยนต์ หรือสาย USB |

ไม่ต้องติดตั้ง Python หรือโปรแกรมอื่นเพิ่ม

ไฟล์ดาวน์โหลดลงท้ายด้วยชื่อระบบปฏิบัติการเสมอ เช่น `-Windows` ส่วน Linux ยังไม่มีไฟล์แยก แต่เปิดจากไฟล์เดียวกันได้ด้วย [`start.sh`](#เปิดผ่านเว็บเบราว์เซอร์)

## การติดตั้ง

1. เปิดหน้า [**Releases**](https://github.com/inexglobal/techbot-ide/releases/latest) แล้วดาวน์โหลดไฟล์ **`TechBOT-IDE-1.0.2-Windows.zip`** ที่หัวข้อ **Assets**
2. คลิกขวาที่ไฟล์ zip เลือก **Extract All…** (แยกข้อมูลทั้งหมด) แล้วเลือกที่เก็บ เช่น `C:\`
3. เปิดโฟลเดอร์ **TechBOT-IDE** แล้วดับเบิลคลิก **`TechBOT-IDE.exe`**

> [!IMPORTANT]
> ต้องแตกไฟล์ zip ทั้งหมดก่อนเปิดโปรแกรม และปุ่ม **Code > Download ZIP** ของหน้านี้ไม่มีตัวโปรแกรม ให้ดาวน์โหลดจากหน้า **Releases** เท่านั้น

> [!NOTE]
> ครั้งแรก Windows อาจแสดง **Windows protected your PC** เนื่องจากโปรแกรมรุ่นนี้ยังไม่ได้ลงลายเซ็นดิจิทัล หากดาวน์โหลดจากหน้านี้ ให้คลิก **More info** แล้วคลิก **Run anyway**
>
> หากมีหน้าต่างของไฟร์วอลล์ ให้เลือกเครือข่ายส่วนตัว (Private networks) แล้วคลิก **Allow access** เพื่อให้โปรแกรมรับข้อมูลจากหุ่นยนต์ได้

<details>
<summary>ตรวจสอบว่าไฟล์ที่ดาวน์โหลดถูกต้อง (ไม่บังคับ)</summary>

เปิด PowerShell ในโฟลเดอร์ที่ดาวน์โหลด พิมพ์คำสั่งต่อไปนี้ แล้วเทียบผลกับไฟล์ `SHA256.txt` ในหน้า Releases

```powershell
Get-FileHash .\TechBOT-IDE-1.0.2-Windows.zip -Algorithm SHA256
```

</details>

### เปิดผ่านเว็บเบราว์เซอร์

ใช้เมื่อเปิดไฟล์ `.exe` ไม่ได้ หรือใช้ Linux โปรแกรมจะเปิดใน Chrome หรือ Edge และใช้งานได้เหมือนกัน

| ระบบ | วิธีเปิด |
|---|---|
| Windows | ดับเบิลคลิก **`start.bat`** ในโฟลเดอร์ **TechBOT-IDE** |
| Linux | เปิด Terminal ในโฟลเดอร์ **TechBOT-IDE** แล้วพิมพ์ `bash start.sh` |

- ต้องไม่ปิดหน้าต่างสีดำหรือ Terminal ระหว่างใช้งาน
- `start.sh` ต้องต่ออินเทอร์เน็ตในครั้งแรก เพื่อดาวน์โหลด Python และ package ทดสอบกับ Ubuntu 22.04 และ 24.04 แล้ว ส่วน macOS ยังไม่ได้ทดสอบ
- การใช้สาย USB บน Ubuntu ให้พิมพ์ `sudo usermod -aG dialout,video $USER` แล้วออกจากระบบและเข้าใหม่

## เริ่มใช้งาน

### ยังไม่มีหุ่นยนต์

1. คลิกที่เมนู **ไฟล์ > โปรเจกต์ใหม่**
2. ตั้งชื่อ แล้วเลือก **จำลอง (simulator) ไม่ต้องมีหุ่นยนต์**
3. เลือกสนาม แล้วคลิก **สร้างโปรเจกต์**

![สนามจำลองในมุมมอง 3 มิติ](images/3d.png)

### มีหุ่นยนต์แล้ว

1. เปิดสวิตช์หุ่นยนต์ และต่อคอมพิวเตอร์กับ WiFi เดียวกัน
2. คลิก **ตั้งค่าและทดสอบ** แล้วทำตามหัวข้อการเชื่อมต่อ
3. ตรวจว่าหน้าจอแสดงแรงดันแบตเตอรี่และจุดจาก LiDAR

คู่มือฉบับเต็มอยู่ในโปรแกรมที่เมนู **คู่มือการใช้งาน**

> [!WARNING]
> ก่อนให้หุ่นยนต์วิ่งเอง ต้องปิดกั้นบันไดและเก็บสิ่งของที่เตี้ยกว่า LiDAR และคลิกปุ่ม **หยุดหุ่นยนต์** ทันทีเมื่อพบสิ่งผิดปกติ

## การเปลี่ยนรุ่นและที่เก็บงาน

แผนที่ รูปถ่าย และโค้ดเก็บใน `C:\Users\ชื่อผู้ใช้\TechBOT-IDE` ซึ่งแยกจากโปรแกรม

1. ปิดโปรแกรม แล้วลบโฟลเดอร์โปรแกรมที่แตกไฟล์ไว้ **ห้ามลบโฟลเดอร์ที่เก็บงานข้างต้น**
2. แตกไฟล์ zip รุ่นใหม่ไว้ที่เดิม งานเดิมจะยังอยู่ครบ

## การแก้ปัญหา

| อาการ | วิธีแก้ |
|---|---|
| เปิดแล้วแจ้งว่าไม่พบไฟล์ | แตกไฟล์ zip ให้ครบก่อน แล้วเปิดจากโฟลเดอร์ที่แตกไว้ |
| แตกไฟล์แล้วแจ้งว่าชื่อยาวเกินไป | แตกไฟล์ไว้ที่ `C:\` |
| เปิดไฟล์ `.exe` ไม่ได้ | เปิดด้วย `start.bat` |
| เปิดได้แต่ไม่พบหุ่นยนต์ | ตรวจว่าอยู่ใน WiFi เดียวกัน อนุญาตในไฟร์วอลล์ และ Domain ID ตรงกัน |
| ไม่พบพอร์ต USB | เปลี่ยนเป็นสาย USB แบบที่ส่งข้อมูลได้ |

หากยังแก้ไม่ได้ ให้แจ้งที่หน้า [Issues](https://github.com/inexglobal/techbot-ide/issues) พร้อมระบุรุ่นของโปรแกรม ขั้นตอนที่ทำ และภาพหน้าจอ **โดยไม่ใส่รหัส WiFi**

## โปรแกรมของผู้อื่นที่ใช้

การติดตั้งเฟิร์มแวร์ผ่านสาย USB ใช้ [esptool](https://github.com/espressif/esptool) ของ Espressif (GPL-2.0-or-later) ซึ่งทำงานแยกเป็นอีกโปรแกรมหนึ่ง source code และสัญญาอนุญาตอยู่ในไฟล์ zip รายละเอียดอยู่ใน `THIRD-PARTY.txt`

## English

TechBOT IDE drives a LiDAR robot, builds maps, and runs Python programs, on 64-bit Windows 10 or 11. It also has a simulator, so no robot is needed to try it.

1. Download `TechBOT-IDE-1.0.2-Windows.zip` from [Releases](https://github.com/inexglobal/techbot-ide/releases/latest).
2. Extract the whole zip, for example to `C:\`.
3. Open `TechBOT-IDE.exe` in the folder **TechBOT-IDE**, then choose **English** at the top right.

To use it in the web browser instead, open `start.bat` on Windows, or run `bash start.sh` on Linux (tested on Ubuntu 22.04 and 24.04; it needs the internet the first time). macOS is not tested.

This version is not code-signed, so Windows may show *Windows protected your PC*. If you downloaded it from this page, choose **More info > Run anyway**.
