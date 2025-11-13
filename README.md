# 🏗️ Triển khai Apache CloudStack 3 Node (Self-Study Lab)

## 📌 Giới thiệu
Dự án này ghi lại quá trình mình tự học và triển khai mô hình **Apache CloudStack** gồm 3 node trên máy ảo nhằm tìm hiểu ảo hóa, hạ tầng cloud và hoạt động của private cloud.  
Mô hình giúp mình hiểu kiến trúc CloudStack, cách hypervisor vận hành, storage NFS và quy trình tạo – quản lý VM.

---

## 🏛️ Kiến trúc hệ thống

Mô hình gồm 3 node chính:

| Node | Vai trò |
|------|---------|
| **CloudStack Management Server** | Giao diện, API, orchestration |
| **KVM Hypervisor Node** | Compute host chạy VM |
| **NFS Storage Server** | Lưu trữ Primary & Secondary |

Ảnh sơ đồ hệ thống nằm tại:  
`diagrams/architecture.png`

---

## ⚙️ Công nghệ sử dụng
- Apache CloudStack 4.x  
- KVM / libvirt / qemu-kvm  
- NFS Server  
- Ubuntu / Rocky Linux  
- Bridge Networking (br0)  
- System VM, Template, ISO  

---

## 🚀 Các bước triển khai chính

### 1️⃣ Cài đặt CloudStack Management Server  
Hướng dẫn chi tiết tại:  
`notes/install-cloudstack.md`

### 2️⃣ Cài đặt NFS Server  
Hướng dẫn chi tiết tại:  
`notes/setup-nfs.md`

### 3️⃣ Cài KVM Hypervisor + CloudStack Agent  
Hướng dẫn chi tiết tại:  
`notes/install-kvm.md`

### 4️⃣ Tạo cấu trúc cloud trong CloudStack UI
- Tạo Zone → Pod → Cluster  
- Thêm Host (KVM)  
- Cấu hình Primary / Secondary storage  
- Tạo System VM  
- Import Template  

### 5️⃣ Tạo VM thử nghiệm
- Tạo VM từ Template  
- Kiểm tra console, IP, network  
- Tạo snapshot, stop/start VM  

---

## 📁 Cấu trúc repo
```
cloudstack-lab/
│── README.md
│── diagrams/
│ └── architecture.png
│── notes/
│ ├── install-cloudstack.md
│ ├── install-kvm.md
│ └── setup-nfs.md
│── configs/
│ ├── nfs.exports.txt
│ ├── kvm-networking.md
│ └── cloudstack-global-setting.md
│── scripts/
├── setup-nfs.sh
├── prepare-kvm.sh
└── cloudstack-install.sh
```








---

## 📊 Kết quả đạt được
- Hoàn thành triển khai CloudStack 3 node hoạt động ổn định.  
- Hiểu kiến trúc Zone – Pod – Cluster – Host – Storage của CloudStack.  
- Tạo và quản lý VM qua CloudStack UI.  
- Hiểu cơ chế hoạt động của KVM, bridge network và NFS storage.  
- Tăng kiến thức nền tảng về cloud và virtualization – phù hợp cho hướng DevOps/Cloud Engineer.

---

## 🎯 Kiến thức rút ra
- Kiến trúc private cloud và quy trình orchestration VM  
- Hoạt động của hypervisor KVM  
- Cách CloudStack điều phối System VM, Template, Snapshot  
- Mô hình hóa hạ tầng thật trên môi trường tự học

---

## 👤 Tác giả
**Huỳnh Tấn Lộc**  
Sinh viên UIT – ĐHQG TP.HCM  
Định hướng DevOps / Cloud Engineer

---

## 📘 Tham khảo
- https://cloudstack.apache.org/  
- https://docs.cloudstack.apache.org/  
