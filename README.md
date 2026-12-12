# AWS Infra Lab

Lab hạ tầng AWS tối thiểu, chỉ chạy với local emulator.

## Phạm vi

- CORE only: xây dựng demo nhỏ nhất để kiểm chứng mục tiêu hiện tại.
- Chỉ dùng local emulator; không truy cập AWS thật.
- Cô lập hoàn toàn với HRM và AI Agent: không dùng chung code, cấu hình, dữ liệu hay credentials.
- Hạng mục non-CORE được ghi nhận là pending, không triển khai.

## Cấu trúc

- `docs/`: kế hoạch, phạm vi và hướng dẫn.
- `labs/`: các bài lab CORE.
- `scripts/`: script chạy và kiểm chứng local.
- `emulator/`: cấu hình local emulator.

## Trạng thái P0.2

Đã khởi tạo bộ khung. Chưa có demo hoặc emulator được cấu hình; chưa cài dependency.

## Bảo vệ secrets

Không đưa secrets vào repository. Giữ cấu hình riêng trong `.local/` hoặc `.env*`; không lưu credentials, khóa PEM hay Terraform state vào Git.
