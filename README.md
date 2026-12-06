# Mega Man X4 PS1 — Việt hóa

**Việt hóa: Mega Man FC VN (MMFCVN)**  
**Port PS1 và đóng gói: Quán Game Xóm**

Hai gói vá tích lũy cho Mega Man X4 (USA): bản thường và bản Ultimate / Black Zero. Có lời thoại Việt, phụ đề phim, phim/tiếng Nhật, font Việt, mô tả boss, màn **DUNG NẠP**, credit và logo loading.

## Tải patch

Vào [Releases](https://github.com/quangamexom/mega-man-x4-ps1-viet-hoa-patch/releases) để tải **một** trong hai gói:

| Gói | Dành cho ai | Dung lượng |
| --- | --- | --- |
| [Tải bản thường — ZIP](https://github.com/quangamexom/mega-man-x4-ps1-viet-hoa-patch/releases/download/2026.12.06/MegaManX4_VietHoa_PS1.zip) | Trải nghiệm bản thường | 324 MB |
| [Tải bản Ultimate — ZIP](https://github.com/quangamexom/mega-man-x4-ps1-viet-hoa-patch/releases/download/2026.12.06/MegaManX4_VietHoa_Ultimate.zip) | Tự bật chế độ bí mật X tím / Black Zero | 324 MB |

Mỗi ZIP có công cụ Windows `BAM_DE_VIET_HOA.exe`, patch BPS và hướng dẫn. Không cần tải mục “Source code” để chơi. Gói không chứa ROM hoàn chỉnh.

## Cách dùng

1. Giải nén toàn bộ ZIP của bản muốn chơi.
2. Mở `BAM_DE_VIET_HOA.exe`, chọn BIN/CUE của **Mega Man X4 (USA) gốc**. Có thể để BIN cạnh công cụ để tự nhận.
3. Đợi vá và kiểm tra thành công. Mở file **CUE** trong thư mục `GAME_DA_VIET_HOA` bằng giả lập PS1 hoặc thiết bị hỗ trợ BIN/CUE.

Giữ BIN/CUE cạnh nhau. Công cụ giữ nguyên ROM nguồn, tạo file mới, kiểm tra hash và từ chối ROM sai hoặc ghi đè file khác. Không cần Python, mạng hay quyền quản trị. Khi đổi bản, boot mới từ CUE thay vì nạp save state của bản cũ.

## Bản Ultimate khác gì?

- **Chọn X:** bắt đầu với X tím, **chưa có full giáp**; đến capsule của Dr. Light để nhận Ultimate Armor bằng cơ chế gốc.
- **Chọn Zero:** bắt đầu với Black Zero, không cần nhập tổ hợp mã bí mật.
- Không tự cấp máu, vũ khí hay các nâng cấp khác. Giữ hành vi chế độ bí mật của X4.
- Nên bắt đầu bằng **GAME START**; save cũ giữ trạng thái đã lưu của bản trước.

Bản thường đã được chủ dự án chơi hết game và xác nhận ổn. Nhánh Ultimate đã kiểm intro hai nhân vật, HUD/charge/đạn và routine capsule/save-load; chưa kiểm toàn chiến dịch của nhánh này.

## Showcase

Ảnh thành quả do Quán Game Xóm cung cấp.

| Title và credit | Loading |
| --- | --- |
| ![Title Mega Man X4 Việt hóa](showcase/07-title.png) | ![Loading Việt hóa](showcase/15-loading.png) |

| Lời thoại X | Lời thoại Zero |
| --- | --- |
| ![Hội thoại X tiếng Việt](showcase/03-dialogue-x.png) | ![Hội thoại Zero tiếng Việt](showcase/22-dialogue-zero.png) |

| Phụ đề phim | Opening |
| --- | --- |
| ![Cutscene General có phụ đề Việt](showcase/02-cutscene-general.png) | ![Opening có phụ đề Việt](showcase/20-opening-x-zero.png) |

| Nhận vũ khí | Capsule Ultimate |
| --- | --- |
| ![DUNG NẠP Lightning Web](showcase/01-dung-nap-lightning-web.png) | ![Capsule Ultimate Armor](showcase/23-ultimate-capsule.png) |

[Xem toàn bộ 24 ảnh showcase](showcase/README.md).

## ROM nguồn được hỗ trợ

Mega Man X4 (USA), **SLUS-00561**, một track, BIN raw MODE2/2352. Cả hai patch đều vá trực tiếp từ USA gốc, không cần cài Undub hay các bản Việt hóa trước.

| Thông số | Giá trị |
| --- | --- |
| Kích thước BIN | 592.217.136 byte |
| CRC32 | `84774766` |
| SHA-1 | `26ffe24a79384b24af7571674251ee575e889b38` |
| SHA-256 | `3ceab06ac99add4035f912188bcbf5b16c02056f46a33d38ff0c8dbce6cb613b` |

Các bản Nhật/Châu Âu, Undub hoặc ROM đã chỉnh sửa không phải nguồn của gói này. Người chơi tự chuẩn bị ROM phù hợp. SHA-256 hai ZIP nằm trong [SHA256SUMS.txt](SHA256SUMS.txt) và đính kèm Releases.

## Ghi công

- Bản Việt hóa PC gốc: **Mega Man FC VN**, HorrorTroll, Keita Ichirou, Acellutor, PTP, Hakiyomi, reXVolver và những người hỗ trợ.
- Port PS1, hoàn thiện và đóng gói: **Quán Game Xóm**.
- Công cụ/tham chiếu: [mmx4-decomp](https://github.com/sozud/mmx4), [MegaManX4Recomp](https://github.com/mstan/MegaManX4Recomp), [TeheManX4 Editor](https://github.com/Kuumba123/TeheManX4_Editor), [psxavenc](https://github.com/WonderfulToolchain/psxavenc), [PCSX-Redux](https://github.com/pcsx-redux/pcsx-redux).
- Mega Man X4 và các nhân vật thuộc **CAPCOM**. Font Anton trong công cụ theo SIL Open Font License; giấy phép có trong ZIP.
