# Offai Studio (Windows x64)

**Offline Edge AI Training & Inference Workstation** — เทรนโมเดล AI บนเครื่องส่วนตัวแบบออฟไลน์ 100% ไม่ต้องพึ่งคลาวด์

[![Download Latest Release](https://img.shields.io/badge/Download-Offai_Studio_v1.1.0_(Windows_x64)-6C47FF?style=for-the-badge&logo=windows)](https://github.com/film12345698700-code/Offai-Studio/releases/latest)

## ความสามารถหลัก
- **Image Classification:** คัดแยกหมวดหมู่ภาพด้วย Pretrained YOLO11m Backbone
- **Object Detection:** ตรวจจับตำแหน่งวัตถุพร้อมเครื่องมือตีกรอบในตัว
- **Tabular CSV Regression:** วิเคราะห์และพยากรณ์ข้อมูลตาราง CSV อัตโนมัติ
- **One-Click Export:** ส่งออกโมเดลเป็น Standalone `.onnx`, Rust/Python Starter, โค้ด ESP32 และ Local REST API (`POST /predict`)

## ความต้องการของระบบ (System Requirements)
- **OS:** Windows 10 / 11 (64-bit)
- **GPU:** รองรับ DirectX 12 / Vulkan (WGPU) หรือทำงานบน CPU ได้อัตโนมัติ
- **RAM:** แนะนำ 8 GB ขึ้นไป (16 GB สำหรับการเทรน Object Detection ความละเอียดสูง)

## หมายเหตุการติดตั้ง (Windows SmartScreen)
เนื่องจากโปรแกรมนี้เป็นซอฟต์แวร์แจกฟรีที่ยังไม่ได้เซ็นใบรับรองเชิงพาณิชย์ เมื่อเปิดไฟล์ติดตั้งครั้งแรกอาจขึ้นหน้าต่างแจ้งเตือน *Windows protected your PC* ให้คลิก **More info** แล้วเลือก **Run anyway** เพื่อเริ่มติดตั้งตามปกติ
