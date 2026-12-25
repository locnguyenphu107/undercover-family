<p align="center"><img src="icon-512.png" width="112" alt="Undercover"></p>
<h1 align="center">Undercover</h1>
<p align="center">Trò chơi đoán vai cho nhóm bạn: một điện thoại, chuyền tay nhau, chơi được cả khi mất mạng.</p>
<p align="center"><a href="https://locnguyenphu107.github.io/undercover-family/"><b>Chơi ngay</b></a> · <a href="https://locnguyenphu107.github.io/undercover-family/#luat">Luật chơi</a> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="docs/1-setup.png" width="19%" alt="Setup">
  <img src="docs/2-deal.png" width="19%" alt="Deal">
  <img src="docs/3-play.png" width="19%" alt="Play">
  <img src="docs/4-reveal.png" width="19%" alt="Reveal">
  <img src="docs/5-result.png" width="19%" alt="Result">
</p>

## Trò chơi

Mỗi người nhận một từ bí mật. **Dân** có chung một từ, **Imposter** có từ gần giống, **Mũ trắng** không có từ nào. Lần lượt tả từ của mình, rồi cả bàn vote loại người đáng nghi.

| Phe | Thắng khi |
|---|---|
| Dân | Loại hết Imposter |
| Imposter | Số Imposter còn lại bằng số Dân còn lại |
| Mũ trắng | Bị loại nhưng đoán đúng từ của Dân |

## Tính năng

- 3 đến 30 người, có sẵn số vai gợi ý cho từng cỡ nhóm.
- 510 cặp từ trong 18 chủ đề, tiếng Việt và tiếng Anh.
- Chế độ giấu vai: Dân và Imposter không biết mình thuộc phe nào.
- Tự thêm từ, hoặc copy câu lệnh để nhờ AI viết rồi dán vào.
- Hoàn tác khi vote nhầm, tải lại trang vẫn còn ván đang chơi.
- Không tài khoản, không quảng cáo, không theo dõi. Tên người chơi và từ tự thêm chỉ nằm trên máy bạn.

## Cài lên điện thoại

1. Mở [link game](https://locnguyenphu107.github.io/undercover-family/) khi có mạng.
2. Chọn **Chia sẻ → Thêm vào MH chính** (iPhone) hoặc **Thêm vào màn hình chính** (Android).
3. Mở từ icon một lần khi còn mạng. Sau đó chơi được offline.

Nếu icon thêm từ Chrome trên iPhone không mở được khi mất mạng, hãy thêm lại bằng Safari.

## Kỹ thuật

HTML, CSS và JavaScript thuần, không framework, không thư viện ngoài, không máy chủ.

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ game: giao diện, luật, từ và hình vẽ SVG |
| `sw.js` | Lưu game vào máy để chạy offline |
| `manifest.webmanifest`, `icon-*.png` | Thông tin và icon khi cài lên màn hình chính |

Repo này chứa bản đã dựng. Chạy thử trên máy:

```bash
git clone https://github.com/locnguyenphu107/undercover-family.git
cd undercover-family
python3 -m http.server 8000   # mở http://localhost:8000
```

## Dự án vibe code

Game được làm bằng cách trò chuyện với [Claude Code](https://claude.com/claude-code). Người đưa ý tưởng, chọn luật, duyệt hình và danh sách từ; AI viết code, vẽ hình và chạy test.

- Số vai gợi ý lấy từ mô phỏng, với giả định về cách mọi người vote.
- Luật có 92 test tự động. Hơn 300 ván ngẫu nhiên đã được máy chơi qua giao diện thật để dò lỗi thắng thua và lộ từ.
- Đã test trên Chrome máy tính với kích thước điện thoại. Nếu gặp lỗi trên máy thật, hãy mở [issue](https://github.com/locnguyenphu107/undercover-family/issues).

Luật dựa trên trò chơi Undercover (còn gọi là Mr. White). Đây là dự án cá nhân, không liên quan tới các ứng dụng cùng tên.
