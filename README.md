# @macobot/maco-cli

CLI giúp đóng gói game web để gửi lên [Maco](https://macogame.com), kèm SDK để báo hoàn thành màn chơi.

## 1. Chuẩn bị project

Cần Node.js **20.12.0 trở lên** và một project game có `package.json`. Script `build` phải tạo game web trong `dist/`, với `dist/index.html` ở gốc và các đường dẫn asset tương đối.

Tại thư mục gốc project, cài package và thiết lập script:

```bash
pnpm add -D @macobot/maco-cli
pnpm exec maco setup
```

Nếu dùng npm: `npm install -D @macobot/maco-cli` rồi `npx maco setup`.

Lệnh setup thêm các script `maco:validate`, `maco:zip` và `maco:publish`. Kiểm tra `package.json` có version và game key phù hợp:

```json
{
  "name": "space-runner",
  "version": "1.0.0",
  "maco": { "key": "space-runner" }
}
```

Setup tự tạo key từ `name` nếu chưa có. Chọn key trước lần upload đầu tiên và giữ nguyên cho các bản cập nhật. Xem [quy tắc key và version](docs/UPLOADING.md#game-key).

## 2. Báo hoàn thành màn chơi

Tích hợp SDK vào entry point của game để kết nối với Maco. `mountGame` tạo game trong `container` và trả về hàm `destroy` để dọn game khi cần:

```ts
import { mountMacoIframeGame, startRun, completeStage } from '@macobot/maco-cli/sdk'

mountMacoIframeGame((container, { lang } = {}) => {
  // Khởi tạo game trong container; dùng lang nếu game hỗ trợ nhiều ngôn ngữ.
  return { destroy() { /* Dọn game, timer và listener. */ } }
})

function onRunStart() {
  startRun() // Gọi một lần khi bắt đầu mỗi lượt chơi mới.
}

function onStageComplete(stage: number) {
  void completeStage(stage).catch(() => {
    // Không để lỗi kết nối làm gián đoạn game.
  })
}
```

Gọi `onStageComplete(1)`, `onStageComplete(2)`... khi người chơi hoàn thành từng màn; số màn phải là số nguyên dương. Gọi `startRun()` sau khi game đã kết nối với Maco và trước khi báo màn đầu tiên. `completeStage` trả về kết quả gồm `recorded`, `xpAwarded` và `mode`; Maco quyết định phần thưởng. Host Maco cần hỗ trợ API hoàn thành màn thì mới có thể ghi nhận và cộng XP.

Để thử game độc lập trên máy, có thể truyền `{ allowStandalone: true, mockStages: true }` làm tham số thứ hai của `mountMacoIframeGame`. Kết quả mock không cộng XP; bỏ các tùy chọn này khi phát hành.

## 3. Đóng gói và gửi game

```bash
pnpm maco:publish
```

Với npm, chạy `npm run maco:publish`. Lệnh chạy `typecheck` và `test` nếu có, rồi build, kiểm tra, tạo file `maco-upload/<key>-<version>.zip` và mở form gửi game với key, version và nội dung `README.md` của project đã điền sẵn. README chỉ nên chứa thông tin công khai.

Chọn file ZIP vừa tạo trên [form gửi game](https://macogame.com/nha-phat-trien/gui-game) và gửi để Maco xét duyệt. Lệnh không tự upload hoặc phát hành game.

Mỗi version chỉ được upload một lần. Nếu ZIP của version hiện tại đã tồn tại trong `maco-upload/`, lệnh publish tự tăng version trong `package.json`; hãy commit thay đổi này. Có thể tự đặt version mới trước khi chạy lệnh.

Để kiểm tra hoặc đóng gói riêng, dùng `pnpm maco:validate` hoặc `pnpm maco:zip` (cần build trước). Xem [giới hạn và lưu ý khi upload](docs/UPLOADING.md) và [hướng dẫn đưa game lên Maco](https://macogame.com/huong-dan/dua-game-len-maco). Không đưa token, khóa API hoặc thông tin nhạy cảm vào bản build vì các file game được phát hành công khai.
