# Ứng Dụng Hệ Thống Giám Sát Grafana – Prometheus trong Giám Sát Mạng Máy Tính

---

## Giới Thiệu

Triển khai hệ thống giám sát mạng theo thời gian thực sử dụng **Prometheus** (thu thập & lưu trữ time-series) kết hợp **Grafana** (trực quan hóa dashboard), giám sát đồng thời Windows Server 2016 và Linux, tích hợp cảnh báo tự động qua Telegram.

---

## Môi Trường Triển Khai

| Thành phần | Phiên bản | Ghi chú |
|---|---|---|
| Prometheus | v3.0.0 | Chạy trên CentOS 10, port 9000 |
| Grafana | v11.6.0 | Port 3000 |
| Windows Exporter | v0.13.0 | Port 9182, cài trên Windows Server 2016 |
| Node Exporter | v1.9.1 | Port 9100, cài trên Kali Linux |

---

## Các Tính Năng Đã Triển Khai

**Cài đặt & cấu hình Prometheus** – Tắt SELinux, mở port firewall, tạo systemd service, cấu hình `prometheus.yml` để scrape target mỗi 5 giây.

**Kết nối Grafana với Prometheus** – Thêm Prometheus làm Data Source, import dashboard có sẵn từ Grafana Labs.

**Giám sát Windows Server 2016** – Cài `windows_exporter.msi` qua CMD với các collector: cpu, memory, logical_disk, net, tcp, process, service. Thêm job `winserver2016` vào Prometheus, import dashboard Windows trên Grafana.

**Giám sát Linux (Kali)** – Cài `node_exporter` dưới dạng systemd service, expose metrics tại `:9100`. Thêm job `linux` vào Prometheus, import dashboard Linux Node Exporter trên Grafana.

**Cảnh báo tự động qua Telegram** – Tạo Telegram Bot qua BotFather, lấy chat ID, cấu hình Alertmanager gửi thông báo khi hệ thống vượt ngưỡng (CPU, RAM, disk...).

---

## Kết Quả

- Dashboard hiển thị CPU, RAM, disk, băng thông mạng theo thời gian thực với độ trễ thấp.
- Cảnh báo tự động gửi về Telegram khi có sự cố.
- Hệ thống ổn định, tiêu tốn ít tài nguyên, dễ mở rộng thêm target mới.
