# FOCUS.OS — Brain-Fog Minimalist Workspace

One task. One moment. No noise.

## Deploy lên Vercel (3 bước)

### Cách 1: Vercel CLI (nhanh nhất)
```bash
npm i -g vercel
vercel
```
Vercel sẽ tự detect Next.js và deploy.

### Cách 2: GitHub + Vercel Dashboard
1. Push folder này lên GitHub repo mới
2. Vào https://vercel.com/new
3. Import repo → Deploy

## Chạy local
```bash
npm install
npm run dev
```
Mở http://localhost:3000

## Cách dùng
- **Enter** — đánh dấu task hiện tại xong
- **Tab** — bỏ qua sang task kế tiếp
- **N** — ghi chú nhanh cho task hiện tại
- **A** — thêm task mới
- **Esc** — nghỉ 5 phút

## Tính năng
- Hiển thị đúng 1 task tại một thời điểm
- Micro-context: tự nhớ và hiển thị context hôm qua mỗi sáng
- Lưu local (localStorage) — không cần tài khoản
- Không màu sắc, không thông báo, không dashboard
