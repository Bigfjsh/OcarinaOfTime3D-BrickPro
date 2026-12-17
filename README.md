# Ocarina of Time 3D · TrimUI Brick Pro

[**Download R27 NoROM**](https://github.com/Bigfjsh/OcarinaOfTime3D-BrickPro/releases/tag/R27) · Windows x64 installer · StockOS ARM64 · Vietnamese / English

This unofficial installer builds a game folder offline from your own matching USA dump. The download contains no ROM or player saves. It includes a recompiled title module, graphics cache, fonts, mod data and the Windows builder with its C# source. The GitHub source archives do not contain the installer.

## ❤️ Support the Project

If you enjoy playing the game, consider buying me a coffee

| 🇻🇳 Bank Transfer | 🌎 PayPal | ☕ Gank |
| :---: | :---: | :---: |
| <img src="assets/donate/bank.png" width="150"> | <img src="assets/donate/paypal.png" width="150"> | <img src="assets/donate/gank.png" width="150"> |


## Chuẩn bị

- PC Windows 64-bit có .NET Framework 4.x, trống ít nhất 1,5 GiB.
- TrimUI Brick Pro chạy StockOS với PowerVR GE8300. Các máy khác chưa được kiểm chứng.
- ROM gốc USA `CTR-P-AQEE` dạng .3ds đã giải mã, đúng 536.870.912 byte. Không dùng bản CIA, bản cắt gọn, bản đã mod hay bản Việt hóa riêng.

| SHA-256 | Giá trị |
|---|---|
| ROM gốc | `a12d30e6c2c2e81618ac595ead12d02abe59b0725e1ef788cf74cf02091554cb` |
| ZIP R27 NoROM | `423899fe168f59fbb8c0e41347adedb386b6f6d4b50b4b16e4b4c02aefb460be` |

## Cài đặt

1. Vào Releases và tải **OcarinaOfTime3D-BrickPro-R27-NoROM.zip**. Giải nén toàn bộ trên PC trong thư mục có quyền ghi.
2. Mở `BuildR27.exe` và chọn ROM gốc của bạn. Công cụ ghép mod và kiểm tra 432 tệp. ROM đầu vào được giữ nguyên.
3. Chép nguyên thư mục **Ocarina3D** vừa tạo, gồm cả thư mục ẩn, vào **Ports** trên thẻ nhớ. Sao lưu bản cũ trước và không chép đè thư mục đang chứa save.
4. Mở game trong Ports. Màn hình có thể đen vài giây khi khởi động. Mặc định là tiếng Việt. Giữ L1 lúc mở để chọn tiếng Anh hoặc đặt tệp trống `English.txt` cạnh `launch.sh`.

## Controls

| Input | Action |
|---|---|
| TRIMUI LOGO button | Open or close inventory |
| L / R | Switch between Gear, Map and Items |
| B in inventory | Save, Options and Mod Options |
| Start + Select | Exit after saving |

**English setup.** Extract the NoROM ZIP on your Windows x64 PC. Launch `BuildR27.exe`, select your own unmodified, decrypted USA .3ds matching the hash above, and wait for all 432 checks. Copy the complete generated `Ocarina3D` directory including hidden files into `Ports` on your SD card. Keep existing saves separate. Hold L1 while launching for English or create `English.txt` beside `launch.sh`.

## Scope and credits

R27 uses ARM64, GLES at 1× and an 80 MiB memory guard. It includes 406 cached shader binaries for the tested GE8300 setup. Brief stutters, especially at transitions or when encountering new effects, remain possible. A full playthrough has not been verified.

Based on Pocket Native 0.6.6, Zakuro and 3dsrecomp. [Single Screen Experience 3.2.2 by rlgcarrot](https://gamebanana.com/mods/695893) with HD fonts. Vietnamese translation 1.01. See `R27/MOD.txt` and the bundled credits, licenses and notices in `R27/pocket-native`. All third-party works remain the property of their respective owners. Do not upload your ROM or the generated game folder to this repository.
