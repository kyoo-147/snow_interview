# Rive Animation Player - The Sound of Coqui

## 📋 Tệp Có Sẵn

- **index.html** - Web player chạy animation .riv
- **22111-41439-the-sound-of-coqui.riv** - Animation file

## 🚀 Cách Sử Dụng

### Option 1: Mở Trực Tiếp (Đơn Giản Nhất)
```bash
# Windows
start /d/work/snow/page_interview/index.html

# hoặc dùng browser
file:///d:/work/snow/page_interview/index.html
```

### Option 2: Dùng Local Server (Khuyến Nghị)
```bash
# Dùng Python
cd /d/work/snow/page_interview
python -m http.server 8000

# Sau đó truy cập: http://localhost:8000
```

### Option 3: Dùng Node.js HTTP Server
```bash
cd /d/work/snow/page_interview
npx http-server
```

## 🎮 Tính Năng

✅ Play/Pause/Stop/Reset controls
✅ Real-time status indicator
✅ Responsive design (desktop + mobile)
✅ Smooth animations
✅ Error handling

## 📦 Yêu Cầu

- Trình duyệt hiện đại (Chrome, Firefox, Safari, Edge)
- Kết nối Internet (để tải Rive library từ CDN)
- File .riv animation

## 🔧 Tùy Chỉnh

Để thêm hoặc thay đổi animation:
1. Thêm file .riv mới vào folder
2. Sửa dòng này trong index.html:
   ```javascript
   const response = await fetch('./22111-41439-the-sound-of-coqui.riv');
   ```

## 📚 Tài Liệu Rive

- https://rive.app
- https://help.rive.app/runtimes/overview
- https://github.com/rive-app/rive-wasm
