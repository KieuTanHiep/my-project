# SURVIVE TOGETHER – Game Design Document (GDD)

- **Phiên bản:** 1.0 – bản chốt phạm vi MVP
- **Ngày:** 23/12/2026
- **Thể loại:** 2D top-down survival / co-op
- **Nền tảng:** Web desktop + Mobile Web/PWA
- **Quy mô đội ngũ:** 1 developer
- **Mục tiêu:** Hoàn thành MVP có thể chơi và deploy công khai trong 30 ngày

## 1. Tầm nhìn sản phẩm

**Slogan:** No one survives alone.

Người chơi bị mắc kẹt trên một hòn đảo hoang. Họ phải khám phá, thu thập tài nguyên, chế tạo vật dụng và phối hợp để sống sót qua 7 ngày trước khi kích hoạt tín hiệu cứu hộ.

Trải nghiệm cốt lõi cần tạo ra:
1. Dễ hiểu: vào game là biết phải tìm thức ăn, nước và vật liệu.
2. Có lựa chọn: dùng tài nguyên để sinh tồn trước mắt hay tích trữ để chế tạo tín hiệu cứu hộ.
3. Có áp lực: ban đêm nguy hiểm hơn ban ngày.
4. Có phối hợp: người chơi chia nhau thu thập, chế tạo và bảo vệ căn cứ.
5. Chơi nhanh: một lượt chơi mục tiêu khoảng 15–25 phút.

## 2. Đối tượng và nền tảng

- Người chơi mục tiêu: người thích game nhẹ, sinh tồn, chế tạo và chơi cùng bạn bè.
- Desktop: Chrome/Edge; điều khiển bằng bàn phím.
- Mobile: Android/iOS browser; hỗ trợ màn hình cảm ứng và cài PWA.
- MVP hỗ trợ 1–4 người trong một phòng. Kiểm thử multiplayer tối thiểu bằng 2 client độc lập.
- Không yêu cầu tải ứng dụng từ App Store/Google Play trong 30 ngày đầu.

## 3. Vòng lặp gameplay

1. Vào lobby, tạo phòng hoặc nhập mã phòng.
2. Người chơi xuất hiện tại khu bãi biển/căn cứ ban đầu.
3. Ban ngày: khám phá, thu thập gỗ/đá/thức ăn/nước, chế tạo và dựng căn cứ.
4. Ban đêm: tầm nhìn giảm và nguy hiểm tăng; người chơi ở gần lửa trại/căn cứ để an toàn hơn.
5. Sang ngày mới: chỉ số sinh tồn tiếp tục giảm, tài nguyên cần được quản lý tốt hơn.
6. Sống sót đến hết ngày thứ 7 và chế tạo/kích hoạt Beacon cứu hộ để thắng.

## 4. Luật chơi MVP

### 4.1 Trận đấu và thời gian

- Mỗi phòng có 1–4 người.
- Một người tạo phòng là host; host có quyền bắt đầu trận.
- Một ngày trong game gồm 120 giây ban ngày + 60 giây ban đêm.
- Tổng thời gian 7 ngày là 21 phút, chưa tính thời gian ở lobby và màn hình kết quả.
- Thời gian và kết quả trận đấu do server quyết định.

### 4.2 Chỉ số nhân vật

| Chỉ số | Khởi tạo | Quy tắc MVP |
|---|---:|---|
| Health | 100 | Về 0 thì nhân vật bị hạ; cả đội bị hạ thì thua |
| Hunger | 100 | Giảm 1 điểm mỗi 10 giây |
| Thirst | 100 | Giảm 1 điểm mỗi 7 giây |

- Khi Hunger hoặc Thirst bằng 0, nhân vật mất 2 Health mỗi 5 giây.
- Ăn Berry hồi 25 Hunger.
- Uống Water hồi 35 Thirst.
- Giá trị chỉ số không vượt quá 100 và không nhỏ hơn 0.
- Nhiệt độ, stamina, bệnh và hiệu ứng trạng thái nâng cao nằm ngoài MVP.

### 4.3 Điều kiện thắng/thua

- **Thắng:** đội sống sót đến ngày thứ 7 và có ít nhất một người kích hoạt Rescue Beacon đã chế tạo.
- **Thua:** tất cả người chơi trong phòng đều bị hạ.
- Kết thúc trận phải có màn hình kết quả, số ngày sống sót và thống kê cơ bản.

## 5. Thế giới và bản đồ

- Góc nhìn: top-down 2D.
- Kích thước bản đồ MVP: 32 × 32 tile.
- Kích thước tile thiết kế: 32 × 32 px (bản đồ logic 1024 × 1024 px).
- Một bản đồ đảo cố định, chưa làm sinh bản đồ ngẫu nhiên.
- Khu vực: bãi biển/căn cứ xuất phát, rừng, bãi đá, hồ nước và khoảng trống xây dựng.
- Tường, nước sâu và vật cản chặn di chuyển.
- Camera theo nhân vật; trong multiplayer, mỗi client có camera riêng theo nhân vật của mình.

## 6. Tài nguyên, vật phẩm và chế tạo

### 6.1 Tài nguyên

| Mã | Tên | Cách nhận | Công dụng |
|---|---|---|---|
| wood | Gỗ | Chặt cây/nhặt cành | Công cụ, lửa, lều, beacon |
| stone | Đá | Khai thác/nhặt đá | Công cụ, lửa, beacon |
| berry | Quả mọng | Thu thập bụi cây | Hồi Hunger |
| water | Nước | Lấy tại hồ/nguồn nước | Hồi Thirst |

### 6.2 Công thức chế tạo

| Vật phẩm | Công thức | Tác dụng |
|---|---|---|
| Axe | 3 wood + 2 stone | Tăng hiệu quả thu thập gỗ |
| Pickaxe | 2 wood + 3 stone | Tăng hiệu quả thu thập đá |
| Campfire | 5 wood + 3 stone | Tạo vùng an toàn cơ bản ban đêm |
| Tent | 10 wood + 5 stone | Công trình căn cứ; dùng làm điểm nghỉ |
| Rescue Beacon | 15 wood + 10 stone | Mục tiêu chế tạo để thắng |

- Công thức và lượng nguyên liệu phải được xác thực ở server.
- Không cho phép inventory có số lượng âm.
- Một hành động thu thập không thể được xử lý hai lần cho cùng một node tài nguyên.

## 7. Điều khiển

### Desktop

| Phím | Hành động |
|---|---|
| W / A / S / D | Di chuyển |
| E | Tương tác/thu thập |
| I | Mở/đóng inventory |
| C | Mở/đóng crafting |
| Esc | Đóng cửa sổ/mở menu tạm dừng |

### Mobile

- Joystick ảo bên trái để di chuyển.
- Nút Interact bên phải để tương tác.
- Nút Inventory và Crafting trong HUD.
- UI phải tránh vùng tai thỏ/notch và không yêu cầu hover.

## 8. Phạm vi tính năng

### P0 – Bắt buộc cho MVP

- Nickname guest (không cần email/mật khẩu trong bản đầu).
- Tạo phòng, tham gia phòng bằng mã, lobby và bắt đầu trận.
- Bản đồ cố định, nhân vật, di chuyển, va chạm và camera.
- Resource nodes, tương tác và thu thập.
- Inventory và crafting.
- Health, Hunger, Thirst.
- Day/night cycle.
- Campfire, Tent, Rescue Beacon.
- Điều kiện thắng/thua và màn hình kết quả.
- Giao diện responsive và điều khiển cảm ứng.
- Server xác thực hành động quan trọng.

### P1 – Chỉ làm khi P0 ổn định và còn thời gian

- Quái vật đơn giản xuất hiện ban đêm.
- Chat trong phòng.
- Lưu lịch sử trận và thống kê người chơi.
- Hiệu ứng, âm thanh và cosmetic cơ bản.

### Ngoài phạm vi 30 ngày

- Thế giới mở vô hạn/sinh map ngẫu nhiên.
- PvP, giao dịch, bang hội, voice chat.
- Pet, skin shop, battle pass, thanh toán.
- Native Android/iOS app phát hành Store.
- Nhiều đảo/biome và hệ thống boss phức tạp.

## 9. Kiến trúc kỹ thuật dự kiến

- Monorepo TypeScript.
- `client`: React + Vite + Phaser 3.
- `server`: Node.js + Colyseus; server-authoritative room/game state.
- `shared`: kiểu dữ liệu, constants và schema dùng chung.
- Database: PostgreSQL; Prisma làm ORM/migration.
- Deploy: Docker Compose + VPS + Nginx + HTTPS.
- PWA: manifest, icon và service worker; không cam kết offline multiplayer.

### Nguyên tắc server-authoritative

Client gửi ý định hành động (move/interact/craft), không gửi kết quả đã tính sẵn. Server kiểm tra vị trí, khoảng cách, trạng thái trận, số lượng nguyên liệu và cooldown trước khi thay đổi world state/inventory.

## 10. Dữ liệu dự kiến

Các thực thể dữ liệu chính:

- Player: định danh guest, nickname, createdAt.
- GameRoom: roomCode, host, status, dayNumber, phase.
- GameSession: player, room, joinedAt, leftAt, result.
- PlayerState: health, hunger, thirst, position.
- InventoryItem: player/session, itemCode, quantity.
- WorldSave: room, world state snapshot.
- GameEvent: room, event type, payload, timestamp.

Trạng thái realtime đang diễn ra được quản lý trong room server; chỉ snapshot/kết quả cần thiết mới ghi PostgreSQL. Không ghi tọa độ vào DB mỗi frame.

## 11. Giao diện cần thiết

1. Main Menu: Play, How to Play, Settings.
2. Lobby: room code, danh sách người chơi, nút Start cho host.
3. Gameplay: bản đồ, nhân vật, HUD, ngày/đêm, inventory, crafting.
4. Pause/Settings: âm lượng, hướng dẫn điều khiển, thoát phòng.
5. Result: Victory/Defeat, số ngày sống sót, chơi lại/về menu.

## 12. Tiêu chí nghiệm thu MVP

- Client chạy trên Chrome/Edge desktop và trình duyệt Android/iOS hiện đại.
- Có thể tạo phòng và tham gia bằng mã từ hai thiết bị/client riêng biệt.
- Hai người nhìn thấy nhau di chuyển trong cùng một thế giới.
- Một resource node không thể bị hai người thu thập vượt quá số lượng còn lại.
- Crafting bị từ chối khi thiếu nguyên liệu; inventory không âm.
- Server kiểm soát chỉ số sinh tồn, thời gian và điều kiện thắng/thua.
- Người chơi có thể hoàn tất một trận từ lobby đến kết quả.
- Có hướng dẫn chạy local, cấu hình môi trường và deploy trong README.

## 13. Kế hoạch Giai đoạn 1 – Foundation (Ngày 1–5)

| Ngày | Đầu việc | Bằng chứng hoàn thành |
|---|---|---|
| 1 | Chốt GDD, luật chơi, phạm vi MVP | File GDD được commit vào repo |
| 2 | Wireframe menu, lobby, gameplay, mobile controls | Bộ wireframe/screenshot |
| 3 | Khởi tạo monorepo React + Phaser + TypeScript | Client chạy local |
| 4 | Khởi tạo Colyseus + PostgreSQL + Prisma | Server chạy, DB kết nối, migration đầu tiên |
| 5 | Kết nối client-server, Docker Compose, smoke test | Client vào được server; docker compose hoạt động |

## 14. Rủi ro và cách giảm thiểu

- **Scope quá lớn:** ưu tiên P0; cắt quái vật/chat nếu chậm tiến độ.
- **Multiplayer phức tạp:** làm single-player loop trước, sau đó chuyển state sang server room.
- **Asset mất thời gian:** dùng placeholder shapes/sprites trước, thay art sau.
- **Mobile khó điều khiển:** làm joystick ảo sớm, test trên điện thoại từ giai đoạn đầu.
- **Mất dữ liệu:** dùng migration, backup DB và snapshot world có kiểm soát.

---

**Nguyên tắc dự án:** Mỗi tính năng chỉ được xem là hoàn thành khi chạy được và có bước kiểm chứng cụ thể; không đánh dấu Done chỉ vì code không báo lỗi.
