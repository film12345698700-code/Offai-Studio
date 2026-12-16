<div align="center">

<img width="912" height="299" alt="{DBE11ABC-3BC2-491B-AE5D-78D0E82DC7ED}" src="https://github.com/user-attachments/assets/666a7c0b-3e71-4ccb-9976-1a4b42faaf58"/>


# OFFAI STUDIO
**100% Offline Edge-AI Vision Studio — Train, Annotate & Infer Locally on Your Hardware**

[![Version](https://img.shields.io/badge/Release-v1.0.0-FF6B00?style=for-the-badge&logo=github)](https://github.com/film12345698700-code/offai_studio/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows)](https://github.com/film12345698700-code/offai_studio/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-Rust%20%2B%20Burn%20WGPU-DEA584?style=for-the-badge&logo=rust)](https://burn.dev/)
[![UI](https://img.shields.io/badge/UI-Flutter%20Desktop-02569B?style=for-the-badge&logo=flutter)](https://flutter.dev/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Air--Gapped%20Offline-10B981?style=for-the-badge)](#)

<p align="center">
  <a href="#-download--installation">ดาวน์โหลด & ติดตั้ง</a> •
  <a href="#-key-features">ฟีเจอร์หลัก</a> •
  <a href="#-system-architecture">สถาปัตยกรรมระบบ</a> •
  <a href="#-build-from-source">Build จากซอร์สโค้ด</a>
</p>

</div>

---

## ⚡ ภาพรวมโปรเจกต์ (Overview)

**Offai Studio** คือซอฟต์แวร์เดสก์ท็อปสำหรับสร้างและเทรนโมเดล **Computer Vision (Image Classification & Object Detection)** แบบ **ออฟไลน์ 100%** ขับเคลื่อนแกนประมวลผลด้วยภาษา **Rust (Burn + CubeCL WGPU)** ผสานกับส่วนติดต่อผู้ใช้ที่ลื่นไหลจาก **Flutter**

ออกแบบมาเพื่อให้ทำงานได้เต็มประสิทธิภาพบนการ์ดจอทั่วไป (NVIDIA, AMD, Intel iGPU) โดยไม่ต้องส่งรูปภาพขึ้น Cloud ไม่ต้องพึ่งพา Python Environment ที่ซับซ้อน และไม่เสียค่าเช่า GPU รายเดือน

---

## ✨ ฟีเจอร์หลัก (Key Features)

| หมวดหมู่ | รายละเอียดความสามารถ |
| :--- | :--- |
| 🔒 **100% Air-Gapped Offline** | ข้อมูล Dataset, น้ำหนักโมเดล (`.bpk`) และไฟล์โปรเจกต์ (`.offai`) อยู่บนเครื่องของคุณทั้งหมด ไม่มีการอัปโหลดออกนอกเครื่อง |
| 🚀 **Native Rust & WGPU Backend** | ประมวลผล Tensor ผ่าน Vulkan / DirectX 12 ด้วย Rust Burn โดยตรง ไม่ต้องติดตั้ง CUDA Toolkit หรือ Python |
| 🛡️ **6-Gear Adaptive VRAM Guard** | ระบบจัดการหน่วยความจำการ์ดจออัจฉริยะ ปรับขนาด Batch อัตโนมัติ พร้อมระบบสลับไปใช้ CPU Fallback เมื่อ VRAM เต็ม |
| 🎯 **End-to-End Vision Workflow** | รองรับทั้งการจัดเตรียมข้อมูล (Dataset Annotation), เทรนโมเดล (YOLOv11m / Classification), ดูกราฟ Loss/Accuracy แบบเรียลไทม์ และทดสอบผ่านกล้องสด |
| 📦 **Portable `.offai` Workspace** | บันทึกและเปิดโปรเจกต์ได้ทันทีด้วยการดับเบิลคลิกไฟล์ `.offai` ใน Windows Explorer |

---

## 📥 Download & Installation

### 1. ดาวน์โหลดตัวติดตั้ง (Windows 10 / 11 x64)
เข้าไปที่หน้า **[GitHub Releases](https://github.com/film12345698700-code/offai_studio/releases/latest)** และดาวน์โหลดไฟล์:
* `OffaiStudio_Setup_v1.0.0.exe`
* `SHA256SUMS.txt` *(สำหรับตรวจสอบความถูกต้องของไฟล์)*

### 2. วิธีผ่านหน้าต่าง Windows SmartScreen
> **หมายเหตุ:** เนื่องจากรุ่น `v1.0.0` เป็นรุ่นเริ่มต้นที่ยังไม่ได้เซ็นใบรับรองดิจิทัลเชิงพาณิชย์ (Code Signing) เมื่อเปิดไฟล์ติดตั้งครั้งแรก Windows อาจแสดงหน้าต่างสีฟ้า **"Windows protected your PC"**
> 1. คลิกที่ข้อความ **`More info` (ข้อมูลเพิ่มเติม)**
> 2. กดปุ่ม **`Run anyway` (เรียกใช้ต่อไป)** เพื่อเริ่มติดตั้งตามปกติ

### 3. ตรวจสอบความสมบูรณ์ของไฟล์ (Optional)
เปิด Command Prompt (`cmd`) ในโฟลเดอร์ที่ดาวน์โหลดไฟล์ แล้วรันคำสั่งเพื่อเทียบค่า Hash กับไฟล์ `SHA256SUMS.txt`:
```cmd
certutil -hashfile OffaiStudio_Setup_v1.0.0.exe SHA256
