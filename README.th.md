# WasteLog

[English](README.md)

WasteLog หรือชื่อไทยว่า ทิ้งน้อย คือต้นแบบ SaaS บทบาทเดียวสำหรับร้านอาหารและคาเฟ่เล็ก ๆ ที่ต้องการจดของเสียรายวันอย่างรวดเร็วว่าทิ้งอะไร ทิ้งเพราะอะไร และคิดเป็นมูลค่าเท่าไหร่

ตัวต้นแบบเป็น Design Component ที่ใช้งานได้จริง ข้อมูลบันทึกถูกเก็บไว้ใน `localStorage` การคำนวณอัปเดตจาก data model ในเบราว์เซอร์ และข้อมูลชุดเดียวกันถูกใช้ทั้งหน้ามือถือของเจ้าของร้านและแดชบอร์ดหลังบ้านบนเดสก์ท็อป

## Repository

https://github.com/papayiw-git/waste-log

## ไฟล์ที่มีในโปรเจกต์

| ไฟล์ | รายละเอียด |
| --- | --- |
| `WasteLog.dc.html` | แอปทำงานจริงแนวทาง A สีหลักแดงอิฐ นำทางมือถือด้านล่าง พร้อมแดชบอร์ดเดสก์ท็อป |
| `WasteLog B.dc.html` | แอปทำงานจริงแนวทาง B สีหลักเขียวสมุนไพร นำทางด้วยแท็บด้านบน และยก ranking ขึ้นก่อน |
| `WasteLog Screens.dc.html` | บอร์ดรวมทุก state โดย mount แอปจริงในแต่ละเฟรม |
| `support.js` | runtime ของ Design Component |
| `screenshots/` | รูปประกอบเอกสารใน repo |

## ข้อเท็จจริงของโปรดักต์

แอปรองรับภาษาไทยและอังกฤษทั้ง label, validation, sample record, empty state, error state และ toast สำเร็จ โฟลว์มือถือมีหน้าหลัก บันทึกของเสีย สรุปของเสีย สถานะว่าง และสถานะผิดพลาด ส่วนแดชบอร์ดเดสก์ท็อปมี KPI, trend bar, breakdown ตามเหตุผล, ของที่เสียบ่อย และตารางรายการล่าสุด

ฟอร์มบันทึกมีชื่อรายการ หมวด จำนวน หน่วย ราคาต่อหน่วย เหตุผล หมายเหตุ และช่องรูป ระบบคำนวณมูลค่าของเสียระหว่างกรอก ข้อมูลตัวอย่างเป็นเมนูร้านอาหารและคาเฟ่ไทยพร้อมมูลค่าที่สมจริง

## วิธีเปิดใช้งาน

เปิด `WasteLog.dc.html` หรือ `WasteLog B.dc.html` ในเบราว์เซอร์สมัยใหม่ได้ทันที ไม่ต้อง build ต้องใช้อินเทอร์เน็ตตอนโหลดครั้งแรกสำหรับ Google Fonts และรูปตัวอย่างจาก Unsplash

## ภาพหน้าจอ

![WasteLog design overview](screenshots/waste-log-design-overview-th.png)

| Direction A | Direction B |
| --- | --- |
| ![WasteLog Direction A mobile home](screenshots/waste-log-a-mobile-home-th.png) | ![WasteLog Direction B ranking](screenshots/waste-log-b-ranking-th.png) |
| ![WasteLog Direction A log form](screenshots/waste-log-a-log-form-th.png) | ![WasteLog Direction B log form](screenshots/waste-log-b-log-form-th.png) |
| ![WasteLog desktop table](screenshots/waste-log-a-desktop-table-th.png) | ![WasteLog desktop dashboard](screenshots/waste-log-desktop-dashboard-th.png) |

## ข้อจำกัด

โปรเจกต์นี้เป็น prototype ข้อมูลอยู่ในเบราว์เซอร์เท่านั้น ยังไม่มีระบบ login, team, backend sync หรือ LINE integration จริง ช่องแนบรูปเป็น UI slot แต่ไม่ได้เก็บไฟล์ภาพ ส่วน LINE และ LIFF เป็นแนวทาง deploy ในอนาคต ไม่ใช่ฟีเจอร์ที่ทำแล้ว
