# DNS RIÊNG TƯ DỰA TRÊN NỀN TẢNG CLOUDFLARE ZERO TRUST#
##### Lợi ích khi dùng DNS hoặc VPN:
* Mã hoá bảo mật giúp bạn an toàn hơn trên không gian mạng internet.
* Chặn quảng cáo, theo dõi, mã độc, lừa đảo, cờ bạc...
* Duyệt web nhanh hơn, tiết kiệm dữ liệu hơn
#### 1. HƯỚNG DẪN CÀI ĐẶT NHANH
* **Android:** Cài đặt → Kết nối → DNS Riêng tư → DNS tuỳ chỉnh → dán link DNS over TLS (DOT)
* **Iphone:** dùng Safari tải cấu hình cho IOS → vào cài đặt → đã tải về hồ sơ → cài đặt DNS → nhập mật khẩu điện thoại...
* **Trình duyệt:** Cài đặt → Quyền riêng tư và bảo mật → Bảo mật → Sử dụng nhà cung cấp DNS → DNS tuỳ chỉnh → dán link DNS over HTTPS (DOH)
* **Dùng VPN 1.1.1.1 Warp+ kèm chặn quảng cáo, theo dõi, trang web độc hại, cờ bạc:** Vào Appstore hoặc CHplay cài và mở ứng dụng: Cloudflare One Agent → Next → Accept→ nhập: tdt93 → Next → Tiếp tục → nhập địa chỉ Email của bạn → Send me a Code → nhập code từ email gửi đến → Sign in → tiến hành cài đặt VPN như VPN 1.1.1.1
***
##### 2. DNS - BỘ LỌC AN TOÀN
Chặn quảng cáo, theo dõi, trang web độc hại, cờ bạc...

##### _a. DNS over HTTPS (DoH):_
```
https://ckzui5o99j.cloudflare-gateway.com/dns-query
```
* Link tải cấu hình cho IOS: [Link](https://app.box.com/s/ecz35292kaimiuw1njtn9y34mieqnc7z)
##### _b. DNS over TLS (DoT):_
```
ckzui5o99j.cloudflare-gateway.com
```
* Linh tải cấu hình cho IOS: [Link](https://app.box.com/s/dnqyazkux2av1cc1tr0zsxq9w7er5o0l)
***
##### 3. DNS - BỘ LỌC CHO TRẺ EM
DNS - BỘ LỌC AN TOÀN + chế độ hạn chế Youtube + Tìm kiếm an toàn + Chặn trang web có nội dung không phù hợp với trẻ em
##### _a. DNS over HTTPS (DoH):_
```
https://0ng9sksd6v.cloudflare-gateway.com/dns-query
```
* Link tải cấu hình cho IOS: [Link](https://app.box.com/s/v4bzil3wvzagkdolh4swmcifnxe137u2)
##### _b. DNS over TLS (DoT):_
```
0ng9sksd6v.cloudflare-gateway.com
```
* Linh tải cấu hình cho IOS: [Link](https://app.box.com/s/pffloolmgvkcezx9yopyn8ockomu9ddz)
***
#### 4. TÍNH NĂNG BỘ LỌC DNS:
##### _a. DNS tích hợp chức năng lọc dựa trên dữ liệu [Cloudflare](https://www.cloudflare.com/), cập nhật thời gian thực:_
* Rủi ro an ninh: phần mềm độc hại, lừa đảo, thư rác, phần mềm gián điệp, khai thác tiền điện tử.
* Nội dung độc hại: Cờ bạc, Lạm dụng trẻ em, Bạo lực, Quảng cáo lừa đảo, Ma tuý, Hacking, Thù hận & chủ nghĩa cực đoan, Thô tục, Gian lận học đường, Tên miền Parked & Để bán, Thông tin không đáng tin cậy.

##### _b. Tích hợp bộ lọc chặn quảng cáo, theo dõi bên thứ 3 (cập nhật 3h00 sáng hàng ngày):_
* [HostsVN](https://github.com/bigdargon/hostsVN): Bộ lọc chặn quảng cáo, mã độc, lừa đảo, cờ bạc tại Việt Nam.
* [AdGuard DNS filter](https://github.com/AdguardTeam/AdGuardSDNSFilter): Một bộ lọc bao gồm một số bộ lọc khác (bộ lọc AdGuard Base, bộ lọc phương tiện truyền thông xã hội, bộ lọc Bảo vệ theo dõi, bộ lọc Quảng cáo trên thiết bị di động, EasyList và EasyPrivacy) và được đơn giản hóa cụ thể để tương thích tốt hơn với tính năng chặn quảng cáo cấp DNS.
* [Danh sách chặn của tôi](https://raw.githubusercontent.com/o0oS2/DNS-Filter/main/Denylist): Danh sách chặn bổ sung thêm (chặn quảng cáo, cờ bạc, lừa đảo).

##### _c. Danh sách những tên miền được cho phép (sửa lỗi bộ lọc bên thứ 3 chặn nhầm):_
* [NextDNS](https://raw.githubusercontent.com/nextdns/click-tracking-domains/main/domains): Cho phép bấm vào link tiếp thị và theo dõi.
* [Danh sách cho phép của tôi](https://raw.githubusercontent.com/o0oS2/DNS-Filter/main/Allowlist): Bổ sung thêm cho NextDNS.
***
#### 5. Tự tạo DNS dựa trên nền tảng Cloudflare Zero Trust
* [Hướng dẫn tạo DNS từ VOZ](https://voz.vn/t/huong-dan-dung-cloudflare-zero-trust.822971/)
* [Tạo Cấu hình cho IOS](https://dns.notjakob.com/tool.html)
* [Kiểm tra DNS](https://www.dnscheck.tools/)
***
Trong quá trình sử dụng nếu gặp bất kỳ lỗi nào, vui lòng liên hệ qua Zalo: [Đức Trung](http://zalo.me/trungpl)