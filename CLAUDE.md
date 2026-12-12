# Quy tắc làm việc

- Plan first: lập plan ngắn trước khi thực hiện; kiểm tra workspace và phạm vi.
- Demo first: ưu tiên demo nhỏ nhất có thể chạy và kiểm chứng trước khi mở rộng.
- CORE only: chỉ thực hiện phần CORE của yêu cầu hiện tại.
- Local emulator only: chỉ chạy local emulator; không truy cập AWS thật hoặc tạo tài nguyên AWS thật.
- Cô lập HRM/AI Agent: không dùng chung code, dependency, cấu hình, dữ liệu, dịch vụ hoặc credentials với HRM hay AI Agent.
- Bảo vệ secrets: không đọc, in, sao chép hoặc commit secrets; không hardcode credentials. Giữ dữ liệu nhạy cảm ngoài Git và dùng placeholder trong ví dụ.
- Pending non-CORE: ghi nhận việc ngoài CORE là pending; không tự triển khai hoặc mở rộng phạm vi.
- Tối ưu token: đọc đúng file cần thiết, giới hạn output, tránh lặp lại ngữ cảnh và báo cáo ngắn gọn.
- Chỉ kiểm chứng thay đổi vừa thực hiện; báo cáo PASS/FAIL và blocker rồi dừng theo yêu cầu.
- Không cài dependency, commit hoặc push nếu chưa được yêu cầu rõ ràng.
