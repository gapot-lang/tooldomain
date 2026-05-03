# Tool Lọc & Săn Domain

Web app Streamlit kiểm tra khả dụng domain qua Namecheap API và xác định lịch sử domain.

## Chạy local

1. Cài Python 3.11+ và pip.
2. Cài dependencies:
   ```bash
   py -3 -m pip install -r requirements.txt
   ```
3. Chạy app:
   ```bash
   py -3 -m streamlit run "c:\Users\USER\Desktop\app.py" --server.port 8502 --server.headless true
   ```
4. Mở trình duyệt tại:
   - `http://localhost:8502`
   - Nếu mạng cho phép, có thể truy cập từ máy khác bằng địa chỉ hiện tại của máy: `http://<địa-chỉ-ip-công-khai>:8502`

## Triển khai cho người khác dùng

- Tốt nhất là triển khai trên dịch vụ hosting như Streamlit Cloud, Render, hoặc một VPS có IP công khai.
- Nếu dùng Streamlit Cloud, chỉ cần đẩy source code lên GitHub và cấu hình tên app.
- Với VPS, mở cổng 8502 và chạy app trên máy chủ.

## Triển khai lên Streamlit Cloud

1. Tạo một repo GitHub chứa `app.py`, `requirements.txt`, `README.md`, `.gitignore`, và thư mục `.streamlit`.
2. Đăng nhập vào https://streamlit.io/cloud và kết nối GitHub.
3. Chọn repo, nhánh và file `app.py`.
4. Vào phần `Secrets` của Streamlit Cloud và thêm:
   - `namecheap.api_user`
   - `namecheap.user_name`
   - `namecheap.api_key`
   - `namecheap.client_ip`

## Lưu ý bảo mật

- App sẽ lấy cấu hình Namecheap từ `st.secrets` nếu có, nên không phải lưu khóa nhạy cảm trực tiếp trong code.
- File `.streamlit/secrets.toml` chỉ dùng cho môi trường local và đã được thêm vào `.gitignore`.
