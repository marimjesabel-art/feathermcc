# Feather Cá Nhân

Bản cá nhân dựa trên Feather v2.10.1. Tên hiển thị là **Feather Cá Nhân**, màu mặc định là xanh ngọc #008F7D. Icon và ghi công của Feather được giữ nguyên. Bundle ID mặc định là com.marimjesabel.feather.personal. Có thể sửa Bundle ID trong Feather.xcconfig để khớp provisioning profile.

Trên Mac có Xcode 26.3, chạy **git submodule update --init --recursive** rồi **make iphoneos**. IPA đầu ra nằm tại packages/Feather.ipa. Nếu dùng GitHub Actions, chạy workflow **Feather Cá Nhân IPA** và tải artifact **Feather-Ca-Nhan-IPA**.

Hãy ký IPA đầu ra bằng chứng chỉ Apple và provisioning profile phù hợp trước khi cài. Sau khi cài Feather, nhập chứng chỉ trong mục Chứng chỉ để ký các IPA khác trên iPhone.

Mã nguồn gốc và giấy phép GPL-3.0 được giữ lại. [Feather v2.10.1](https://github.com/khcrysalis/Feather/tree/v2.10.1).
