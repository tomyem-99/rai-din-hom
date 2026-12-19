ไร่ดินหอม - Android APK project

โปรเจกต์นี้นำไฟล์ HTML เกมเดิมมาใส่ในแอป Android แบบ WebView
- ชื่อแอป: ไร่ดินหอม
- เปิดแนวนอนและเต็มหน้าจอ
- เปิด JavaScript และ DOM storage เพื่อรองรับระบบเกม/เซฟในเครื่อง

วิธีสร้าง APK โดยไม่ต้องมีคอม:
1. สร้าง GitHub repository ใหม่ แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้
2. ไปแท็บ Actions และเปิดใช้งาน Actions หากระบบถาม
3. เลือก workflow ชื่อ Build Android APK แล้วกด Run workflow
4. เมื่อทำงานสำเร็จ เปิดรายการ workflow run ล่าสุด
5. ดาวน์โหลด Artifact ชื่อ rai-dinhom-debug-apk แล้วแตก ZIP จะได้ app-debug.apk
6. ดาวน์โหลด APK ลง Android แล้วแตะติดตั้ง (อาจต้องอนุญาตติดตั้งจากแหล่งนี้)

หมายเหตุ: นี่เป็น debug APK สำหรับทดสอบ/ติดตั้งเอง ยังไม่ใช่ APK ที่ลง Play Store ได้ทันที ต้องทำ release signing และเตรียมข้อมูลแอปเพิ่มเติม
