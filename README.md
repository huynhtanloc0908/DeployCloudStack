📌 Giới thiệu

Dự án này ghi lại quá trình mình tự học và triển khai mô hình Apache CloudStack gồm 3 node trên máy ảo để tìm hiểu về ảo hóa, hạ tầng cloud và cách một private cloud hoạt động.
Mục tiêu của lab là hiểu rõ kiến trúc CloudStack, luồng hoạt động của hypervisor, hệ thống lưu trữ và cách tạo – quản lý máy ảo.

🏗️ Kiến trúc mô hình

Mô hình gồm 3 node chính:

Node	Vai trò
CloudStack Management Server	Quản lý toàn bộ cloud, API, UI, orchestration
KVM Hypervisor Node	Máy chủ tính toán, chạy máy ảo
NFS Storage Server	Lưu trữ Primary và Secondary Storage

Toàn bộ hệ thống được triển khai trên môi trường máy ảo (VirtualBox/VMware).

(Bạn thêm ảnh cấu trúc vào thư mục diagrams/architecture.png nếu muốn)

⚙️ Môi trường & Công nghệ sử dụng

Apache CloudStack 4.x

KVM / libvirt / qemu-kvm

NFS Server

Ubuntu / Rocky Linux

Bridge Networking

System VM & Template

🚀 Các bước triển khai
1. Cài đặt CloudStack Management Server

Cài đặt MySQL/MariaDB cho CloudStack.

Cài CloudStack Management, cấu hình database.

Khởi chạy dịch vụ CloudStack và truy cập UI.

2. Cấu hình NFS Storage

Tạo thư mục chia sẻ cho Primary và Secondary Storage.

Cấu hình file /etc/exports.

Mount NFS từ các node khác.

3. Chuẩn bị KVM Hypervisor

Cài đặt KVM, libvirt, qemu-kvm.

Cấu hình bridge network để CloudStack có thể quản lý VM.

Cài đặt CloudStack Agent để kết nối về Management Server.

4. Thiết lập Cloud trong giao diện CloudStack

Tạo Zone → Pod → Cluster → Host → Storage.

Tạo Secondary Storage (ISO + Templates).

Xác thực System VM hoạt động.

5. Tạo và quản lý máy ảo

Upload template.

Tạo VM từ template.

Kiểm tra console, IP, network, storage hoạt động.

Tạo snapshot, volume, stop/start VM.

📊 Kết quả đạt được

Hoàn thiện mô hình CloudStack 3 node hoạt động ổn định.

Hiểu rõ kiến trúc CloudStack (Zone, Cluster, Host, Storage).

Triển khai thành công KVM Hypervisor được quản lý bởi CloudStack.

Tạo và vận hành máy ảo qua giao diện CloudStack UI.

Nắm được cách hoạt động của hệ thống lưu trữ NFS trong cloud.

🎯 Kiến thức rút ra

Kiến trúc private cloud và quá trình provisioning VM.

Cách hoạt động của KVM, bridge networking và libvirt.

Cách CloudStack điều phối System VM, Template, Snapshot.

Tư duy hạ tầng của một DevOps/Cloud Engineer.

📁 Cấu trúc repo
cloudstack-lab/
│── README.md
│── diagrams/
│     └── architecture.png
│── notes/
│     ├── install-cloudstack.md
│     ├── install-kvm.md
│     └── setup-nfs.md
│── configs/
│     ├── nfs-exports.txt
│     ├── kvm-networking.md
│     └── cloudstack-global-settings.md
│── scripts/
      ├── setup-nfs.sh
      ├── prepare-kvm.sh
      └── cloudstack-install.sh

👤 Tác giả

Huỳnh Tấn Lộc
Sinh viên UIT – ĐHQG TP.HCM
Định hướng DevOps / Cloud Engineer
