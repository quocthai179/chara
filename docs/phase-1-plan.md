# chara: kế hoạch phase 1

Cập nhật: 31/12/2026. Dựa trên mã nguồn LangBot v4.12.4 (`37901ca`) và Codex (`cfbdbdc`), cùng tài liệu hook của Claude Code.
Chưa phần nào được chạy thử. Những điểm chưa chắc nằm trong mục [M0](#m0-thử-các-điểm-chưa-chắc).

**Quyết định:** không làm nhân vật. `chara` trả lời tự nhiên như trợ lý mặc định của LangBot: không tên riêng, không vai diễn, không avatar.

## 1. Mục tiêu

Một trợ lý AI cá nhân trên Telegram, chỉ phục vụ một người, làm được bốn việc:

1. Trò chuyện và trả lời câu hỏi một cách tự nhiên.
2. Nhớ những gì đã nghe từ tuần trước.
3. Nhắc việc đúng giờ.
4. Báo khi Claude Code hoặc Codex làm xong việc hoặc đang chờ duyệt.

Việc 1 đến 3 là cấu hình LangBot. Chỉ việc 4 cần viết code.

**Giả định** (sai điểm nào thì sửa kế hoạch ở điểm đó):

- Có một máy bật thường xuyên, và máy này cũng là nơi chạy Claude Code và Codex.
- Có gói ChatGPT bao gồm Codex, và gói Claude Pro hoặc Max. Không dùng API key.

**Không làm trong phase 1:** nhân vật, avatar, giọng nói, tin chào buổi sáng, nút approve/deny từ xa, nhóm chat, người dùng thứ hai, sửa lõi LangBot.

## 2. Codex và Claude làm gì?

| Vai trò | Dùng | Lý do |
|---|---|---|
| Trả lời chat | **Codex**, qua nhà cung cấp model "OpenAI Codex" | Dùng được với LocalAgent, nên giữ được trí nhớ và nhắc việc |
| Người làm việc được theo dõi | **Claude Code** và **Codex CLI** | Cả hai có hook `Stop`, gửi được báo cáo |
| Hỏi câu khó: `/claude <câu hỏi>` | **Claude**, qua plugin Claude Code Agent | Tùy chọn, làm sau cùng |
| Dự phòng khi Codex lỗi | **Claude**, đổi route của bot bằng tay | Mất trí nhớ tự động và nhắc việc trong lúc dùng dự phòng |

Claude không trả lời chat chính vì LangBot chỉ dùng gói Claude được qua CLI. Cách đó thay luôn LocalAgent.

**Giới hạn chính sách:** cả hai gói chỉ dùng cho chính chủ tài khoản. Có người dùng thứ hai thì chuyển sang API key.

## 3. Kiến trúc

```text
 Telegram (chỉ tài khoản của bạn)
     ▲ │ long polling, không cần mở cổng vào
     │ ▼
 ┌──────────────── LangBot (127.0.0.1:5300) ────────────────┐
 │ Bot ─► Chat ─► LocalAgent ─► OpenAI Codex                │
 │                   ├─ LongTermMemory (Chroma) ─► Ollama    │
 │                   └─ công cụ nhắc việc         (bge-m3)   │
 │ Push Link ─► gửi thẳng vào chat, không qua AI            │
 └──────▲────────────────────────────────────────────────────┘
        │ POST JSON
  chara_report.py ◄── hook của Claude Code và Codex CLI
```

Báo cáo đi thẳng qua **Push Link**, không nhờ AI viết lại. Cách này nhanh, không tốn hạn mức, và nội dung lạ trong báo cáo không thể điều khiển trợ lý.

Đổi lại, trợ lý có thể không biết nội dung báo cáo vừa gửi. Phase 1 chấp nhận điều này.

### Cấu trúc repo dự kiến

```text
reporter/chara_report.py       script dùng chung cho hai hook, chỉ dùng thư viện chuẩn
reporter/test_chara_report.py
reporter/README.md             cách gắn hook
ops/setup.md                   cài đặt, cấu hình, prompt đang dùng
ops/backup.sh                  sao lưu và khôi phục
docs/memory-check.md           10 câu kiểm tra trí nhớ
```

Không commit token Telegram, Push Link, hay thư mục `data/` của LangBot.

## 4. Các mốc

Cỡ việc: S nhỏ, M vừa, L lớn. Làm lần lượt; mốc sau chỉ bắt đầu khi mốc trước đạt tiêu chí. Riêng M4 không phụ thuộc M2 và M3, nên script có thể viết sớm.

### M0: Thử các điểm chưa chắc

| # | Câu hỏi | Cách thử | Nếu không được |
|---|---|---|---|
| S1 | Đăng nhập ChatGPT trong LangBot có chạy, tiếng Việt ổn, gọi được tool? | Thêm nhà cung cấp OpenAI Codex, nhắn 10 câu, yêu cầu đặt một lời nhắc | Dùng Claude Code Agent, chấp nhận mất phần gắn với LocalAgent |
| S2 | Embedding có tìm đúng tiếng Việt? | Lưu 10 điều, hỏi lại bằng cách nói khác, tính số câu tìm đúng | Đổi model embedding |
| S3 | Push Link có gửi được vào Telegram? | Tạo link, gửi một tin bằng `curl` | Workflow có webhook |
| S4 | Hook `Stop` của hai công cụ có gửi đủ trường? | Ghi dữ liệu hook ra file tạm trong một phiên thử | Codex có `notify` cũ làm phương án thay thế |

**Về S2:** embedding có sẵn của LangBot là `all-MiniLM-L6-v2`, chủ yếu dành cho tiếng Anh. Kế hoạch chọn `bge-m3` chạy bằng Ollama. Phải chốt trước M2, vì đổi model sau này là phải nạp lại trí nhớ.

**Đạt khi:** S1 và S2 đạt. S3 và S4 đạt hoặc đã chọn phương án thay thế.

### M1: Chat riêng, an toàn (cỡ S)

- [ ] Cài LangBot kiểu **native**, không dùng Docker, để plugin gọi được lệnh `claude` trên máy.
- [ ] Đặt cấu hình ở mục 5 trước khi nối Telegram.
- [ ] Tạo bot bằng BotFather, chọn adapter Telegram mới, không dùng bản legacy.
- [ ] Gửi `/whoami` để lấy ID, rồi đưa `person_<id>` vào allowlist và danh sách admin.
- [ ] Đặt múi giờ workspace là `Asia/Ho_Chi_Minh`.
- [ ] Giữ prompt mặc định `You are a helpful assistant.` Chỉ thêm câu khi gặp vấn đề thật, ví dụ trả lời quá dài.
- [ ] Viết `ops/backup.sh`: dừng LangBot, sao chép `data/`, chạy lại. Thử khôi phục một lần.

**Đạt khi:**
- Tài khoản của bạn nhận được trả lời.
- Một tài khoản Telegram khác nhắn thì không gọi tới model.
- Khởi động lại máy, bot tự chạy lại.
- Khôi phục được từ bản sao lưu.

### M2: Trí nhớ (cỡ M)

- [ ] Cài plugin LongTermMemory, tạo kho nhớ với `bge-m3`, `isolation: bot`, giữ Chroma mặc định.
- [ ] Cho LocalAgent dùng `remember`, `recall_memory`, `update_profile`, `forget`.
- [ ] Gắn kho nhớ vào Chat và chạy lệnh kiểm tra `memory health`.
- [ ] Thêm vào prompt đúng một đoạn ngắn: lưu điều bền vững, không lưu mật khẩu, khóa API hay chuyện riêng của người khác, và nói "không nhớ" thay vì đoán.
- [ ] Để tắt tự trích xuất ký ức. Chỉ bật, ở chế độ chờ duyệt, nếu trợ lý hay quên lưu.

**Đạt khi**, sau `/new` và khởi động lại LangBot:
- Nhớ đúng ít nhất 8/10 điều đã kể hôm trước, và không bịa điều nào.
- Sửa một thông tin thì lần sau dùng bản mới.
- Yêu cầu quên thì không nhắc lại nữa.

### M3: Nhắc việc (cỡ S)

Có sẵn trong LangBot, chỉ cần kiểm tra.

- [ ] Thử lời nhắc một lần, lời nhắc lặp lại, và hủy bằng `/remind`.
- [ ] Thử sau khi khởi động lại LangBot.

Lời nhắc lặp theo khoảng cách tự im từ 23:00 đến 7:00. Lời nhắc theo giờ cố định thì không.

**Đạt khi:** 10/10 lời nhắc thử đến trong vòng 1 phút.

### M4: Báo cáo từ Claude Code và Codex (cỡ M)

Đây là phần khác biệt của `chara`, và là phần code duy nhất.

**Vấn đề cần xử lý:** `Stop` chạy sau **mỗi lượt trả lời**, không phải khi xong cả việc. Gửi hết sẽ thành spam.

| Sự kiện | Claude Code | Codex | Script làm gì |
|---|---|---|---|
| Bắt đầu lượt | `UserPromptSubmit` | `UserPromptSubmit` | Ghi thời điểm theo `session_id` |
| Xong lượt | `Stop` | `Stop` | Gửi nếu lượt chạy từ **3 phút** trở lên |
| Chờ duyệt | `Notification`, matcher `permission_prompt` | `PermissionRequest` | Gửi ngay, tối đa 1 tin mỗi 5 phút cho một phiên |
| Lỗi API, hết hạn mức | `StopFailure` | không có sự kiện tương đương | Gửi ngay |

Cả hai công cụ gửi JSON vào stdin với `session_id`, `cwd`, `hook_event_name`, và `last_assistant_message` ở sự kiện `Stop`.

**Tin nhắn mẫu:**

```text
✅ Claude Code xong · chara · 6 phút 52 giây
Đã thêm bộ lọc khóa bí mật và 12 test, tất cả đều qua.
```

Phần nội dung là đoạn đầu của câu trả lời cuối, tối đa 500 ký tự.

**Yêu cầu của `chara_report.py`:**
- [ ] Chỉ gửi cho dự án nằm trong **danh sách cho phép**. Mặc định không gửi gì.
- [ ] Chỉ gửi tên thư mục, không gửi đường dẫn đầy đủ. Bỏ các khối mã khỏi nội dung.
- [ ] Lọc các chuỗi giống khóa API, token, mật khẩu trước khi gửi.
- [ ] Đọc Push Link từ `~/.config/chara/env` (quyền `600`).
- [ ] Kiểm tra trường `code` trong phản hồi: Push Link trả HTTP 200 cả khi gửi thất bại, chỉ `code: 0` mới là thành công.
- [ ] Hook khai báo `async: true` để không làm chậm công cụ.
- [ ] Tự đặt timeout 10 giây trong script, vì Claude Code không áp timeout cho hook async. Lỗi thì ghi log cục bộ và thoát mã 0.
- [ ] Với `PermissionRequest`, không in gì ra stdout để khỏi vô tình quyết định thay bạn.
- [ ] Có test cho ngưỡng thời gian, danh sách cho phép, bộ lọc, phản hồi lỗi và trường hợp mất mạng.

**Đạt khi**, với mỗi công cụ:
- 10/10 lượt dài hơn 3 phút có báo cáo trong vòng 15 giây.
- 0 báo cáo cho lượt ngắn và cho dự án ngoài danh sách.
- Tắt LangBot, Claude Code và Codex vẫn chạy bình thường.
- Khóa giả đặt trong tin nhắn không lọt ra Telegram.

### M5: Hỏi Claude bằng `/claude` (cỡ S, tùy chọn)

- [ ] Cài plugin Claude Code Agent, tạo Chat riêng với `dangerously-skip-permissions: false`.
- [ ] `workspace` là thư mục trống riêng.
- [ ] Workflow lệnh `/claude`, chỉ admin, gọi Chat này rồi trả lời.

**Đạt khi:** trả lời được câu hỏi, và yêu cầu chạy lệnh hoặc sửa file bị từ chối.
Chat này cũng là phương án dự phòng khi Codex lỗi.

### M6: Dùng thật 2 tuần

Không thêm tính năng, chỉ sửa lỗi. Mỗi ngày ghi một dòng: có dùng không, có gì sai hoặc phiền.

| Chỉ số | Đạt | Dừng lại xem xét |
|---|---|---|
| Số ngày tự mở chat mỗi tuần | ≥ 5 | ≤ 2 |
| Nhớ đúng khi kiểm tra cuối tuần | ≥ 8/10 | ≤ 5/10 |
| Báo cáo bị coi là phiền | ≤ 1 mỗi ngày | ≥ 3 mỗi ngày |
| Số lần phải tự khởi động lại | ≤ 1 | ≥ 4 |
| Hết hạn mức gói vì `chara` | 0 | ≥ 2 |

**Đạt đủ:** sang phase 2, bắt đầu với nút approve/deny từ xa.
**Chỉ dùng báo cáo, không mở chat:** giữ lại phần báo cáo, bỏ phần còn lại. Khi đó có thể gửi thẳng qua Telegram Bot API mà không cần LangBot.

## 5. Cấu hình an toàn bắt buộc

| Cài đặt | Giá trị | Lý do |
|---|---|---|
| `api.host` | `127.0.0.1` | Mặc định là `0.0.0.0`, ai cùng mạng cũng mở được trang quản trị |
| Tường lửa | Chặn kết nối vào cổng 5300 và 5401 | Plugin runtime mặc định lắng nghe trên mọi địa chỉ |
| `box.enabled` | `false` | Phase 1 không cần chạy code. MCP dạng lệnh cũng bị tắt theo |
| `box-enabled` của LocalAgent | `false` | Khớp với dòng trên |
| `space.disable_telemetry` | `true` | Mặc định đang bật |
| Xác thực 2 lớp | Bật | Trang quản trị giữ token Telegram và phiên ChatGPT |
| Ổ đĩa và bản sao lưu | Mã hóa | Token bot và phiên đăng nhập ChatGPT lưu không mã hóa trong database |
| Phiên bản LangBot | Ghim, chỉ nâng khi có bản vá cần thiết | Dự án phát hành rất dày |

**Dữ liệu đi đâu:** nội dung chat đi qua Telegram và OpenAI; báo cáo chỉ đi qua Telegram; câu hỏi `/claude` đi qua Telegram và Anthropic. Đừng đưa dự án của công ty vào danh sách báo cáo nếu chưa được phép.

## 6. Rủi ro

| Rủi ro | Dấu hiệu | Xử lý |
|---|---|---|
| OpenAI đổi địa chỉ nội bộ mà LangBot dùng | Chat lỗi hàng loạt | Đổi route sang Claude, chờ LangBot cập nhật |
| Chính sách dùng gói đăng ký thay đổi | Thông báo hoặc bị từ chối truy cập | Chuyển sang API key; trí nhớ giữ nguyên |
| Chat ngốn hạn mức dành cho code | Gặp lỗi giới hạn | Chọn model nhỏ hơn cho chat, giảm độ dài lịch sử |
| Plugin mất kết nối, bot im lặng | Không trả lời nhưng web vẫn mở được | Giữ ít plugin; khởi động lại; ghi lại log |
| Trí nhớ sai hoặc lẫn | Nhắc lại chuyện không có | Xem và xóa trong Memory Console |

## 7. Cách dùng Claude và Codex để làm dự án

1. **Claude Code viết** script báo cáo và test trên một nhánh riêng.
2. **Codex review** nhánh đó dựa trên phần "Đạt khi" của M4.
3. **Bạn tự kiểm tra** trí nhớ và mức độ phiền của báo cáo.

Gắn hook vào chính repo `chara` trước tiên, để dự án tự báo cáo tiến độ của nó.

## 8. Việc cần bạn quyết định

| Quyết định | Mặc định nếu chưa chọn | Cần trước |
|---|---|---|
| Máy nào chạy 24/7, hệ điều hành gì | Máy đang dùng để code | M0 |
| Máy có chạy nổi Ollama với `bge-m3` không | Có | M0 |
| Dự án nào được phép báo cáo | Chỉ `chara` | M4 |
| Có làm `/claude` không | Có, sau M4 | M5 |

## 9. Nguồn đã đối chiếu

- LangBot: `docs/en/usage/platforms/push-links.mdx`, `docs/en/usage/platforms/telegram.mdx`, `docs/en/usage/workflows.mdx`, `docs/en/deploy/system-commands.mdx`, `plugins/KnowledgeEngine/LongTermMemory/README.md`, `plugins/Runner/claude-code-agent/README.md`, `src/langbot/templates/config.yaml`, `src/langbot/pkg/provider/modelmgr/requesters/codex.py`, `src/langbot/pkg/api/http/controller/groups/session_push.py`
- Codex: `codex-rs/hooks/schema/generated/`, `codex-rs/hooks/src/legacy_notify.rs`
- Claude Code: <https://code.claude.com/docs/en/hooks>, <https://code.claude.com/docs/en/legal-and-compliance>
