[English](Version history) | [Español](Historia de las versiones) | **Tiếng Việt**

Chú thích về số phiên bản:
* Cho đến phiên bản 20061001, số phiên bản cho biết ngày phát hành của phần mở rộng.
* Bắt đầu với loạt 20080224._x_, phần đầu cho biết phần mở rộng dựa trên phiên bản nào của avim.js, và phần còn lại cho biết số phiên bản Subversion của phần mở rộng nói riêng.
* Bắt đầu với phiên bản 20080728.524, phần đằng sau không còn cho biết số phiên bản Subversion, vì AVIM đã được chuyển qua một kho mã nguồn Git.

### Phiên bản 20080728.525 (đang phát triển)

* Giảm nhẹ bộ nhớ khi mở nhiều cửa sổ.
* Sửa những lỗi hồi quy trong việc bỏ dấu.
* Hỗ trợ Silverlight trong Firefox 32 trở lên.
* AVIM hiện nhận ra các applet Silverlight sau khi bỏ màn [click-to-play](https://blog.mozilla.org/futurereleases/2013/09/24/plugin-activation-in-firefox/).
* Trong các hộp văn bản có định dạng, cũng như trong Komodo IDE và Komodo Edit, con nháy được giữ ở vị trí đúng sau khi hoàn tác và làm lại.
* AVIM lại nhận thấy rằng Mudim đang được bật lên trong lúc about:addons đang mở.

### Phiên bản beta <a href="http://avim.1ec5.org/downloads/avim-20080728.525b.xpi" type="application/x-xpinstall" rel="bookmark">20080728.525b</a> (thứ hai, ngày 18 tháng 8 năm 2014)

* Tương thích hơn với Firefox 34.
* Phục hồi sự hỗ trợ cho Google Docs và Google Slides. Khi nào AVIM được bật lên, nó tự động tắt các công cụ nhập liệu của Google để tránh xung đột giữa hai bộ gõ.
* Phục hồi sự hỗ trợ cho iCloud.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.524.xpi" type="application/x-xpinstall" rel="bookmark">20080728.524</a> (thứ tư, ngày 26 tháng 2 năm 2014)

* Thêm một trình đơn Gõ Tiếng Việt vào trình đơn Firefox (Windows và Linux).
* Thống nhất các nút trên thanh công cụ thành một nút tương tự với panel trên thanh trạng thái. Khi nâng cấp tới Firefox 29, nút này được tự động thêm vào thanh công cụ.
* Hiện có thể bật/tắt AVIM bằng cách bấm Ctrl hai lần liên tục (⌃⌃ trên Mac), y chang với AVIM cho Chrome. AVIM chơi tiếng nhỏ để báo bạn về sự thay đổi. Để điều chỉnh âm lượng, hãy kiếm mục AVIM trong about:addons và bấm nút Tùy chọn hay Tùy chỉnh.
* Firefox Sync hiện có thể đồng bộ hóa các tùy chỉnh AVIM qua Firefox và Firefox Di động trên các thiết bị.
* Sửa vấn đề chọn văn bản và bấm Backspace trong điều khiển văn bản có định dạng sẽ xóa quá nhiều chữ.
* Thêm bản dịch tiếng Bồ Đào Nha Brasil của Mauro José da Silva.
* Thêm bản dịch tiếng Trung Quốc giản thể của Wang.H.K.
* Hỗ trợ [iCloud](http://www.icloud.com/).
* Hỗ trợ Komodo Edit 8._x_.
* Hỗ trợ Silverlight 4 trở lên.
* Hỗ trợ [Ymacs](http://www.ymacs.org/), một trình soạn thảo mã nguồn kiểu emacs.
* Hỗ trợ nhiều lựa chọn cùng lúc trong Ace.
* Không còn hỗ trợ 280 Slides vì dịch vụ đã đóng cửa.
* Bộ giám sát kịch bản hiện có khả năng tắt chức năng Bàn phím ảo tại Google Tiếng Việt và Google Việt Nam.
* Sửa vấn đề dòng hiện tại trong trình soạn thảo Ace được thi hành như mã nguồn JavaScript không có đặc quyền.
* Sử dụng biểu tượng AVIM trong giao diện Silvermel làm hình tượng của phần mở rộng.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.450.xpi" type="application/x-xpinstall" rel="bookmark">20080728.450</a> (thứ bảy, ngày 5 tháng 3 năm 2011)

* Phục hồi sự hỗ trợ cho Firefox 2 sau hơn hai năm. (Chào mừng những nguời vẫn còn dùng Windows 98!) Các phiên bản cũ của những chương trình hệ Mozilla khác cũng được hỗ trợ.
* Hỗ trợ Firefox 4.
* Đổi tên kiểu gõ &ldquo;Tự động&rdquo; thành &ldquo;Tổng hợp&rdquo;.
* Xây lại hộp thoại tùy chỉnh. Hộp thoại mới đã được tổ hợp lại để cho dễ hiểu và ổn định hơn. Nó cũng bao gồm các tùy chọn của bộ giám sát script mà về trước chỉ điều khiển được trong about:config.
* Thêm bản dịch tiếng Hà Lan của <span lang="nl" xml:lang="nl">John Willemse</span>.
* Gỡ các bản dịch tiếng Pháp và Trung Quốc vì không còn được giữ gìn. Nếu bạn có quan tâm về việc cập nhật các bản dịch này, xin liên lạc với Minh.
* Tăng mức an toàn của bộ giám sát script và chức năng hỗ trợ Silverlight.
* Hỗ trợ các loại hộp tìm kiếm, địa chỉ <acronym class="initialism">URL</acronym> và địa chỉ thư điện tử của <acronym title="HyperText Markup Language " class="initialism">HTML</acronym>5.
* Hiện có thể xóa dấu dùng `Shift`+`Backspace` (<span title="Shift">&#x21e7;</span><span title="Delete">&#x232b;</span> trong Mac) giống như <a href="http://k-n.co.cc/gotv/" rel="bookmark" title="Trần Kỳ Nam&rsquo;s homepage: Chương trình Gõ Tiếng Việt">GoTiengVietFx</a>.
* Hỗ trợ con nháy lựa chọn đa dòng trong Komodo <acronym class="intialism">IDE</acronym> và Komodo Edit.
* Hỗ trợ <a href="http://ace.ajax.org/" rel="boomkark"><acronym title="Ajax.org Code Editor">Ace</acronym></a>, trình soạn kế tiếp Bespin.
* Hỗ trợ <a href="http://280slides.com/" rel="bookmark">280 Slides</a>.
* Chuyển lời cảnh báo về phần mở rộng <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> từ hộp thoại tùy chỉnh của <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> sang cửa sổ Tiện ích chính. (Lời cảnh báo này không có sẵn trong Firefox 4.)
* Thêm nút Trợ giúp vào hộp thoại tùy chỉnh để mở tài liệu <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> trong cửa sổ mới.
* Bộ giám sát script hiện có thể tắt <a href="http://www.google.com/webelements/virtualkeyboard/" hreflang="en" rel="bookmark" title="Google Web Elements: Virtual Keyboard Element">Bàn phím Ảo của Google</a> trong các trang Web.
* Thêm nút vào thanh công cụ bên phải của Fennec để bật/tắt <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.
* Sửa trình đơn kiểu gõ trong panel tùy chọn trong Fennec.
* Thêm tùy chọn nhận ra hộp mật khẩu trong Fennec.
* Sửa lỗi biểu tượng của các nút trên thanh công cụ trong SeaMonkey không hiện, trừ trong hộp thoại Tùy biến.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.366.xpi" type="application/x-xpinstall" rel="bookmark">20080728.366</a> (chủ nhật, ngày 5 tháng 7 năm 2009)

* Thử nghiệm hỗ trợ Microsoft Silverlight 2 trở lên. <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> hiện nhận ra các hộp văn bản chuẩn của Silverlight. Tuy nhiên, các applet viết bằng mã quản lý (<i lang="en-us" xml:lang="en-us">managed code</i>) không được hỗ trợ.
* Thêm bản dịch tiếng Đức của <span lang="de-de" xml:lang="de-de">Erwin D. Glockner</span>.
* Khi nhập `dd` (hoặc `d9` với <acronym>VNI</acronym>) ngay đằng sau con số, `dd` hiện trở thành ký hiệu đồng.
* Xác định biên giới từ một cách giỏi hơn. Ngay cả khi tùy chọn Đúng Chính Tả được bật lên, có thể nhập từ tiếng Việt ngay đằng sau dấu nào, cũng như bên cạnh các chữ Hoa và văn bản trong tiếng nào không sử dụng chữ khoảng cách. Đặc biệt là dấu chéo ngược hiện được coi là biên giới từ.
* Thêm panel tùy chỉnh dễ chỉ trỏ dành cho Fennec 1.0.
* Sửa vấn đề mở cửa sổ tùy chọn thì danh sách <acronym class="initialism">ID</acronym> để bỏ qua bị xóa sạch.
* Hỗ trợ kết hợp dấu ngã với chữ G trong &ldquo;Ng&#x0303;&rdquo;, để viết tắt &ldquo;Nguyễn&rdquo;.
* Có thể thoát các phím chết của <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> và <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* dùng dấu chéo ngược trong khi sử dụng kiểu gõ Tự động.
* Bộ giám sát script hiện có khả năng tự động tắt avim.js khi gõ trong hộp sửa đổi thử nghiệm &ldquo;<a href="http://usability.wikimedia.org/wiki/Releases/Babaco" hreflang="en" rel="bookmark" title="Wikipedia Usability Initiative: Releases/Babaco">Babaco</a>&rdquo; của Wikipedia, cũng như <a href="http://www.codeproject.com/KB/scripting/VietUni2.aspx" hreflang="en" rel="bookmark" title="CodeProject: Fastest &amp; Smallest Vietnamese JavaScript Input Editor">VietUni 1.7</a>.
* Hỗ trợ phiên bản alpha của Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> và Komodo Edit 6.0.
* Các giao diện <a href="http://www.silvermel.net/" hreflang="en" rel="bookmark" title="themes for firefox and thunderbird">Charamel và Silvermel</a> hiện sử dụng biểu trưng <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> óng ánh hơn trong sửa sổ Tiện ích và cửa sổ tùy chọn của <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.
* Biểu trưng của <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> được hiển thị trong cửa sổ Tiện ích ngay cả khi phần mở rộng này đang vô hiệu.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.334.xpi" type="application/x-xpinstall" rel="bookmark">20080728.334</a> (chủ nhật, ngày 5 tháng 7 năm 2009)

* Hỗ trợ <a href="https://bespin.mozilla.com/" hreflang="en-US" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> 0.2.1 (&ldquo;Cheeky Cirrus&rdquo;) trở lên, bao gồm các nơi cài đặt không trực thuộc Mozilla.
* Hỗ trợ Songbird 1.2.
* &ldquo;Đaư&rdquo; hiện được nhận ra là không chính xác.
* Sửa vấn đề ```gin` ``` không trở thành &ldquo;gìn&rdquo;.
* Sửa vấn đề trong Windows và Linux là các tùy chọn trong cửa sổ tùy chọn không được bật tắt đúng lúc.
* Sửa vấn đề nút Khôi phục Mặc định lúc nào được bật lên, ngay cả khi danh sách <acronym title="identifier">ID</acronym> để bỏ qua đã có giá trị mặc định.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.325.xpi" type="application/x-xpinstall" rel="bookmark">20080728.325</a> (thứ sáu, ngày 17 tháng 4 năm 2009)

* Thử hỗ trợ trình soạn thảo <a href="https://bespin.mozilla.com/" hreflang="en-US" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> của Mozilla Labs.
* Hỗ trợ Songbird 1.1.
* Sửa vấn đề trong Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> và Komodo Edit là <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> không nhận ra khung bọc SciMoz được, khung này hay được chọn thay vì SciMoz.
* Sửa vấn đề con nháy đôi khi bị kéo chệch khi làm lại.
* Chỉnh sửa văn bản trong bản Việt hóa để hợp với Firefox và Thunderbird.
* Những người phát triển trang Web hiện có thể tắt <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> trong một hộp văn bản nào đó bằng cách đặt thuộc tính <acronym title="Cascading Style Sheets" class="initialism">CSS</acronym> <a href="https://developer.mozilla.org/En/CSS/Ime-mode" rel="bookmark" title="Mozilla Developer Center: ime-mode"><code>ime-mode</code></a> với giá trị <code>disabled</code>.
* Sửa vấn đề trong SeaMonkey là các nút bấm của <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> trên thanh công cụ không có hình tượng.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.306.xpi" type="application/x-xpinstall" rel="bookmark">20080728.306</a> (thứ bảy, ngày 14 tháng 2 năm 2009)

* Loại bỏ sự chậm chạp khi thêm dấu. Các hộp văn bản chứa nhiều văn bản không còn chậm chạp.
* Hỗ trợ phần bổ trợ SciMoz (<a href="http://www.scintilla.org/" hreflang="en" rel="bookmark" title="Scintilla and SciTE">Scintilla</a>) trong Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> và Komodo Edit.
* Sửa vấn đề tất cả nội dung của hộp văn bản được chọn sau khi hoàn tác; bây giờ con nháy đứng yên.
* Sửa tính năng chuyển dấu về cuối từ (chẳng hạn &ldquo;tóan&rdquo; trở thành &ldquo;toán&rdquo;).
* Sửa vấn đề các hộp văn bản ở trong trang Web không cập nhật danh sách gợi ý sau khi thêm dấu.
* Sửa vấn đề trong các hộp soạn thảo có định dạng là các dấu bị mất sau khi hoàn tác rồi làm lại.
* Script Mudim được tắt theo mặc định, tại vì Mudim phổ biến và việc tắt nó không có ảnh hưởng đến tốc độ.
* Hiện có thể bỏ qua những hộp văn bản có <acronym title="identifier" class="initialism">ID</acronym> chứa ký tự Unicode.
* Bấm `Enter` ở trong hộp văn bản <acronym title="identifier" class="initialism">ID</acronym> hiện thêm <acronym title="identifier" class="initialism">ID</acronym> vào danh sách.
* Bấm `Backspace` hoặc `Delete` ở trong danh sách &ldquo;Hộp để Bỏ qua&rdquo; hiện dời các <acronym title="identifier" class="initialism">ID</acronym> được chọn khỏi danh sách.
* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> hiện kiểm tra tên (<code>name</code>) của hộp văn bản, cũng như <acronym title="identifier" class="initialism">ID</acronym> của nó, để biết cần bỏ qua hộp hay không.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.290.xpi" type="application/x-xpinstall" rel="bookmark">20080728.290</a> (thứ bảy, ngày 7 tháng 2 năm 2009)

* <strong>Sửa vấn đề an ninh cho phép các trang Web độc ác thực thi mã JavaScript nào đó với đặc quyền.</strong>
* Hiện có thể gõ nhanh hơn trong hộp văn bản đa dòng chứa đựng nhiều văn bản.
* Hỗ trợ phần mở rộng <a href="https://addons.mozilla.org/vi/firefox/addon/4687" rel="bookmark" title="Tiện ích Firefox: IME and DiMENSiON"><acronym title="Input Method Editor">IME</acronym> và DiMENSiON</a> một cách thí nghiệm.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.280.xpi" type="application/x-xpinstall" rel="bookmark">20080728.280</a> (thứ bảy, ngày 17 tháng 1 năm 2009)

* Thêm tùy chọn để cho phép bỏ dấu vào hộp mật khẩu. Hãy cẩn thận khi nào đăng nhập vào một website dùng mật khẩu có dấu; có thể website đó không thể xử lý các mật khẩu Unicode đúng kiểu.
* Sửa nhãn của tùy chọn sử dụng Telex khi Tự động được chọn.
* Giải quyết vấn đề các hộp văn bản đặc biệt không cập nhật sau khi chỉnh sửa một từ bắt đầu với chữ có dấu. Các hộp được ảnh hưởng bao gồm Thanh Tìm kiếm (trong trang) và Thanh Địa chỉ trong Firefox, cũng như Thanh Chủ đề trong Thunderbird.
* Giải quyết vấn đề thuộc tính đánh dấu không được lưu khi được chỉnh sửa trong Thư viện.
* Chỉnh lại một số quy tắc chính tả để cấm những kết hợp âm thanh không hợp lệ.
* Cập nhật phần hỗ trợ các nightly gần đây của BlueGriffon.
* Sửa việc chỉnh sửa trong hộp soạn thảo của BlueGriffon khi <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> được bật lên.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.265.xpi" type="application/x-xpinstall" rel="bookmark">20080728.265</a> (thứ hai, ngày 8 tháng 12 năm 2008)

* Hỗ trợ các nightly của Firefox 3.2.
* Sửa vấn đề trong các cửa sổ tùy chỉnh làm <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> chặn trang đầu tiên không hiện được, do <a href="https://bugzilla.mozilla.org/show_bug.cgi?id=330458" rel="bookmark" title="Bugzilla@Mozilla: Cannot dynamically load an overlay using document.loadOverlay until a previous overlay is completely loaded">Lỗi 330.458</a>.
* Sửa vấn đề các nút bấm trên thanh công cụ không hiển thị.
* Các nút bấm trên thanh công cụ hiện không còn nhìn giống như đang có hiệu lực trong khi <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> bị tắt.
* Phiên bản <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> tại <a href="http://xalo.vn/" hreflang="vi" rel="bookmark" lang="vi" xml:lang="vi">XaLộ</a> hiện được nhận ra và bị tắt.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.250.xpi" type="application/x-xpinstall" rel="bookmark">20080728.250</a> (chủ nhật, ngày 2 tháng 11 năm 2008)

* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> hiện hoạt động ở trong bất cứ mọi cửa sổ và hộp thoại trong các chương trình được hỗ trợ, hoặc do chương trình mở hoặc do phần mở rộng mở.
* Hỗ trợ các phiên bản<a href="http://www.mozilla.org/projects/calendar/sunbird/" hreflang="en" rel="bookmark" title="mozilla.org: Mozilla Sunbird&reg;">Sunbird</a> 1.0 và <a href="http://www.spicebird.com/" hreflang="en" rel="bookmark" title="Spicebird">Spicebird</a> 0.7 sắp tới.
* Thêm trình đơn Chỉnh sửa&nbsp;&#x25b8; Gõ Tiếng Việt vào phần nhiều cửa sổ SeaMonkey.
* Giảm kích thước của gói cài đặt bằng cách nén các tập tin JavaScript. Các script gốc chưa được nén có sẵn trong <a href="http://version.1ec5.org/viewvc.cgi/avim/trunk/" rel="bookmark" title="1ec5.org ViewVC: avim trunk">kho Subversion</a> của <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.237.xpi" type="application/x-xpinstall" rel="bookmark">20080728.237</a> (thứ năm, ngày 23 tháng 10 năm 2008)

* Hỗ trợ những tính năng cơ bản trong SeaMonkey 2.0; các trình đơn có thể không hiển thị trong một số loại cửa sổ.
* Hỗ trợ Firefox 3.1 beta 1, Fennec, BlueGriffon, Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> 5 alpha 3, và phiên bản Songbird 1.0 sắp tới.
* Giảm kích thước của gói cài đặt tới mức tháng 8 năm 2008.
* Sửa các lỗi trong gói địa hóa tiếng Pháp.
* Sửa lỗi nhập `dcd` thì trở thành &ldquo;đt&rdquo; còn `dtd` thì trở thành &ldquo;đc&rdquo;.
* Sửa lỗi trong hộp thoại Tìm kiếm Nâng cao của Zotero.
* Hỗ trợ các tiện ích trong Thanh công cụ Google 5.
* Hỗ trợ các phần mở rộng ErrorZilla Plus, WebChunks, và pyshell.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.217.xpi" type="application/x-xpinstall" rel="bookmark">20080728.217</a> (chủ nhật, ngày 21 tháng 9 năm 2008)

* Sửa lỗi không thể bỏ qua một số hộp văn bản.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.210.xpi" type="application/x-xpinstall" rel="bookmark">20080728.210</a> (thứ ba, ngày 26 tháng 8 năm 2008)

* Hỗ trợ sơ sơ các phiên bản alpha của <a href="http://www.activestate.com/Products/komodo_ide/" hreflang="en" rel="bookmark" title="ActiveState: Komodo IDE Overview">Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym></a> 5.0 và <a href="http://www.openkomodo.com/" hreflang="en" rel="bookmark" title="Open Komodo">Komodo Edit</a> 5.0.
* Hỗ trợ các phần mở rộng <a href="http://deepestsender.mozdev.org/" hreflang="en" rel="bookmark" title="mozdev.org: Deepest Sender">Deepest Sender</a>, <a href="https://addons.mozilla.org/vi/firefox/addon/3863" rel="bookmark" title="Tiện ích Firefox: iMacros for Firefox">iMacros</a>, <a href="https://addons.mozilla.org/vi/firefox/addon/1191" rel="bookmark" title="Tiện ích Firefox: ReminderFox">ReminderFox</a>, và <a href="http://www.zotero.org/" hreflang="en" rel="bookmark" title="Zotero">Zotero</a>.
* Sửa tính năng dời dấu bằng cách lặp lại, lần này cho <acronym class="initialism">VNI</acronym> và <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>.
* Giải quyết vấn đề trong <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> và <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* mà cho vào <tt>o```</tt> thì dấu lại bị gắn vào nguyên âm.
* Có thể bỏ qua các hộp soạn thảo có định dạng theo <acronym class="initialism">ID</acronym> của khung chung quanh.
* Hỗ trợ thanh tìm kiếm trong Trình Quản lý các Tiện ích.
* Hỗ trợ Firebug và ScribeFire trong cửa sổ riêng.
* Hỗ trợ các hộp thoại tìm kiếm trong Thunderbird.
* Hỗ trợ các loại hộp văn bản ít gặp, như là thẻ <code>&lt;isindex></code> của <acronym title="HyperText Markup Language" class="initialism">HTML</acronym>.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.195.xpi" type="application/x-xpinstall" rel="bookmark">20080728.195</a> (thứ bảy, ngày 16 tháng 8 năm 2008)

* Thêm các bản dịch chữ Hoa giản thể và phồn thể do <a href="http://stanford.edu/~kmisra/journal/" hreflang="en-us" rel="bookmark" title="Journal();">Karan Misra</a> dịch.
* Sửa tính năng dời dấu bằng cách lặp lại (thí dụ đánh `o^^` thì phải cho ra <samp>o^</samp>).
* Giảm nhẹ những quy tắc chính tả tiếp, cho phép `p` ở đầu từ. Theo lời yêu cầu, `y` cũng được chấp nhận ở những chỗ thường có `i`.
* Giải quyết vấn đề &ldquo;uu&rdquo; (&ldquo;ưu&rdquo;, &ldquo;uư&rdquo;, <abbr title="vân vân">v.v.</abbr>) ở giữa từ được chấp nhận.
* Sửa các lỗi chính tả trong bản dịch tiếng Tây Ban Nha.
* Các phiên bản gói lại của phần mở rộng này không còn bao gồm nhật trình thay đổi, để giảm xuống cỡ tập tin tải xuống. Có thể xem lịch sử các thay đổi trong <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> tại trang này.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.185.xpi" type="application/x-xpinstall" rel="bookmark">20080728.185</a> (thứ ba, ngày 12 tháng 8 năm 2008)

* Giải quyết vấn đề nhập dấu thanh đằng sau từ thì cả từ bị đổi thành chữ thường.
* Giảm nhẹ những quy tắc chính tả, vì tính năng chính tả có mục đích chỉ hủy bỏ các từ không thể phát âm trong tiếng Việt. Hành thử không còn hủy bỏ `ka`, `ko`, và `ku`. Ngoài ra, &ldquo;gìn&rdquo; lại được chấp nhận.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.181.xpi" type="application/x-xpinstall" rel="bookmark">20080728.181</a> (chủ nhật, ngày 10 tháng 8 năm 2008)

* Hỗ trợ Pencil trong hình thức một chương trình chạy riêng.
* Sửa nút &ldquo;Bỏ qua&rdquo;; nó không kích hoạt sau khi điền vào hộp văn bản bên cạnh.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080728.177.xpi" type="application/x-xpinstall" rel="bookmark">20080728.177</a> (chủ nhật, ngày 10 tháng 8 năm 2008)

* Hỗ trợ <a href="http://getsongbird.com/" hreflang="en" rel="bookmark" title="Songbird Media Player">Songbird</a> và <a href="http://www.instantbird.com/" hreflang="en" rel="bookmark" title="Instantbird">Instantbird</a>.
* Hỗ trợ các phiên bản alpha của Firefox 3.1.
* Hỗ trợ các phần mở rộng <a href="https://addons.mozilla.org/vi/firefox/addon/33" rel="bookmark" title="Tiện ích Firefox: googlebar">googlebar</a>, <a href="https://addons.mozilla.org/vi/firefox/addon/138" rel="bookmark" title="Tiện ích Firefox: StumbleUpon">StumbleUpon</a>, và <a href="https://addons.mozilla.org/vi/firefox/addon/216" rel="bookmark" title="Tiện ích Firefox: JavaScript Debugger">Venkman</a>.
* Viết lại các hàm chính để chạy nhanh hơn.
* Khi nhập văn bản vào hộp soạn thảo có định dạng, không còn cho từ đầu tiên ra ngược.
* Giải quyết vấn đề các từ bắt đầu với `z` được chấp nhận.
* Các từ bắt đầu với `q` mà không bắt đầu với `qu` hiện được coi là lỗi chính tả. Ngoài ra, các từ bắt đầu với `ka`, `ko`, hoặc `ku` cũng bị hủy bỏ.
* Giải quyết vấn đề không thể bỏ qua các hộp văn bản đặc biệt trong Firefox, như là các hộp tìm kiếm.
* Giải quyết vấn đề không thể tắt một số script nhúng vào trang. Có thể bạn cần phải mặc định lại các tùy chọn ẩn dùng <samp>about:config</samp> để chắc chắn tắt các script này.
* Thêm nút &ldquo;Mặc định lại giá trị&rdquo; vào tab Ô Bỏ qua trong cửa sổ tùy chỉnh.
* Giải quyết các vấn đề cửa sổ tùy chỉnh hoạt động bất thường trong Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>. Thanh trình đơn không còn bị ẩn, các phím tắt chuẩn hoạt động tốt, và <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> nhận ra được hộp &ldquo;<acronym class="initialism">ID</acronym> của hộp văn bản&rdquo;.
* Hiện có thể tự động tắt <a href="http://github.com/tiendung/vinova/tree/master" hreflang="en" rel="bookmark" title="GitHub: tiendung&rsquo;s vinova at master">Vinova</a> trong các trang Web dùng một tùy chọn ẩn.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.139.xpi" type="application/x-xpinstall" rel="bookmark">20080224.139</a> (thứ ba, ngày 29 tháng 7 năm 2008)

* Thêm bản dịch tiếng Pháp.
* Hỗ trợ các phiên bản beta của <a href="http://www.flock.com/" hreflang="en" rel="bookmark" title="Flock Browser">Flock</a> 2.
* Hỗ trợ các chương trình xây trên <a href="http://labs.mozilla.com/projects/prism/" hreflang="en" rel="bookmark" title="Mozilla Labs: Prism">Mozilla Prism</a> (WebRunner).
* Hỗ trợ các phiên bản alpha của <a href="http://www.mozillamessaging.com/en-US/thunderbird/" hreflang="en-us" rel="bookmark" title="Mozilla Messaging: Thunderbird">Mozilla Thunderbird</a> 3.
* Các hộp văn bản một dòng không còn nhảy lại đầu mỗi lần khi bỏ dấu.
* Giải quyết vấn đề bộ giám sát script cứ tắt phần mở rộng mỗi khi gõ vào thanh lọc của thanh lề Đánh dấu.
* Nhận ra các danh sách trình đơn soạn thảo (hộp tổ hợp), dùng trong <a href="http://toolbar.google.com/" rel="bookmark" title="Google Toolbar for Firefox">Google Toolbar</a> và tính năng Tiêu đề Động của Firefox.
* Hỗ trợ các cây soạn thảo.
* Giảm số khoản hoàn tác/làm lại được tạo ra khi bỏ dấu, để có thể gõ nhanh hơn trong các hộp rất đầy văn bản.
* Cửa sổ tùy chỉnh mới hiển thị đúng kiểu trên Mac dù là đã nghịch với tùy chọn <samp>general.useragent.locale</samp>.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.118.xpi" type="application/x-xpinstall" rel="bookmark">20080224.118</a> (thứ ba, ngày 15 thán 7 năm 2008)

* Thêm tùy chọn để chấp nhận các từ bắt đầu với `dz` hoặc `f`, ngay cả khi bắt buộc quy tắc chính tả.
* Hỗ trợ thêm hộp soạn thảo có định dạng, bao gồm <a href="http://dojotoolkit.org/book/dojo-book-0-9/part-2-dijit/advanced-editing-and-display/editor-rich-text" hreflang="en" rel="bookmark" title="The Dojo Toolkit: The Book of Dojo: Editor">Dijit.Editor</a> của Dojo.
* Hỗ trợ việc tắt một số phiên bản của <a href="http://www.dactai.com/download.html" rel="bookmark" title="Đắc Tài: Download MViet">MViet</a>.
* Hỗ trợ việc tắt các script <a href="http://xvnkb.sourceforge.net/chim/" hreflang="en" rel="bookmark" title="CHIM"><acronym title="CHuoi&rsquo;s Input Method">CHIM</acronym></a> và <a href="http://code.google.com/p/mudim/" rel="bookmark" title="Google Code: mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> khi nhập vào trang Web. Theo mặc định, hai script này không tự động bị tắt.
* Thêm khoản mục trình đơn để chuyển qua kiểu gõ trước và sau. Trước đây, các nhãn phím tắt về kiểu gõ đi đi lại lại khi thay đổi kiểu gõ, nhưng cách hiển thị này gây khó khăn trong Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>.
* Không còn thay đổi được các tùy chọn như là kiểu gõ lúc khi <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> bị tắt. Trước đây, các khoản mục trình đơn về những tùy chọn này vô hiệu, nhưng các phím tắt vẫn hoạt động.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.110.xpi" type="application/x-xpinstall" rel="bookmark">20080224.110</a> (chủ nhật, ngày 13 tháng 7 năm 2008)

* Thêm <dfn>bộ giám sát script</dfn> để giải quyết vấn đề tương thích với các script <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>/<acronym title="HAO Input Method">HIM</acronym>, VietTyping, và VietUni, bằng cách tự động tắt các script này lúc khi gõ vào trang Web.
* Thêm tùy chọn để tắt bộ giám sát script, nếu trường hợp nó gây vấn đề tốc độ gõ.
* Các <acronym title="identifier">ID</acronym> của hộp văn bản bỏ qua được đổi thành chữ thường.
* Hộp &ldquo;<acronym title="identifier">ID</acronym> của hộp văn bản&rdquo; được tẩy trống sau khi nút &ldquo;Bỏ qua&rdquo; được nhấn.
* Giải quyết vấn đề bộ mã để cho tải bản dịch tiếng Việt được. (Cám ơn Trần Xuân Huy.)

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.96.xpi" type="application/x-xpinstall" rel="bookmark">20080224.96</a> (thứ bảy, ngày 5 tháng 7 năm 2008)

* Giải quyết vấn đề <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> không bị tắt sau khi nút Tắt <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> được nhấn.
* Hỗ trợ phần mở rộng <a href="https://addons.mozilla.org/vi/firefox/addon/8487" rel="bookmark" title="Tiện ích Firefox: Pencil">Pencil</a>.
* Giải quyết vấn đề thanh trạng thái không hoạt động trong <a href="https://addons.mozilla.org/vi/firefox/addon/16" rel="bookmark" title="Tiện ích Firefox: ChatZilla">ChatZilla</a>.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.93.xpi" type="application/x-xpinstall" rel="bookmark">20080224.93</a> (thứ sáu, ngày 4 tháng 7 năm 2008)

* Đổi trang chủ thành 1ec5.org.
* Không còn phân biệt chữ hoa/thường đối với các <acronym class="initialism">ID</acronym> của hộp văn bản.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.91.xpi" type="application/x-xpinstall" rel="bookmark">20080224.91</a> (thứ năm, ngày 3 tháng 7 năm 2008)

* Hiển thị lời cảnh báo khi <a href="https://addons.mozilla.org/vi/firefox/addon/mudim/" rel="bookmark" title="Tiện ích Firefox: Mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> được kích hoạt và bật lên, cũng như một nút để tắt <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> (nhưng không vô hiệu hóa phần mở rộng này). <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> hay xung đột với <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>, vì hai phần mở rộng có cùng mục đích.
* Tối ưu hóa các hình tượng của nút trên thanh công cụ.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.87.xpi" type="application/x-xpinstall" rel="bookmark">20080224.87</a> (thứ tư, ngày 2 tháng 7 năm 2008)

* Thêm cửa sổ để chỉnh các tùy chọn có sẵn trong <samp>about:config</samp>.
* Thêm các nút trên thanh công cụ để bật/tắt <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> và chọn kiểu gõ. Có thể thêm các nút bấm vào thanh công cụ dùng hộp thoại Tùy biến Thanh Công cụ.
* Hỗ trợ các chương trình <acronym title="Asynchronous JavaScript And XML">AJAX</acronym>, như là <a href="https://mail.google.com/?hl=vi" rel="bookmark" title="Gmail từ Google">Gmail</a>, và các hộp soạn thảo có định dạng, như là <a href="http://www.fckeditor.net/" hreflang="en" rel="bookmark" title="FCKeditor">FCKeditor</a>. Tuy nhiên, vẫn cần thử thêm.
* Giải quyết vấn đề các từ nằm sau một số dấu, như là dấu lược cong và ba chấm, được coi là lỗi chính tả.
* Đổi phím tắt để bật/tắt <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> thành `Ctrl`+`Alt`+`V` (<span title="Option">⌥</span><span title="Command">⌘</span>V trên Mac) để tránh sự xung đột với Adblock Plus.
* Thêm các phím tắt `Ctrl`+`:` (<span title="Command">⌘</span>:) và `Ctrl`+`;` (<span title="Command">⌘</span>;) để chuyển qua lại danh sách kiểu gõ.
* Thêm phím tắt `Ctrl`+`Alt`+`S` (<span title="Option">⌥</span><span title="Command">⌘</span>S) để bật/tắt tùy chỉnh &ldquo;Đúng Chính tả&rdquo;.
* Thêm phím tắt `Ctrl`+`Alt`+`;` (<span title="Option">⌥</span><span title="Command">⌘</span>;) để bật/tắt tùy chỉnh &ldquo;Bỏ dấu Kiểu cũ&rdquo;.
* Dời khoản mục trình đơn để hiện hay ẩn panel trên thanh trạng thái còn dư, tại mới có cửa sổ tùy chỉnh.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.66.xpi" type="application/x-xpinstall" rel="bookmark">20080224.66</a> (thứ năm, ngày 19 tháng 6 năm 2008)

* Sửa các khoản mục trình đơn có thể đánh dấu; những nó bị gẫy hẳn.
* Thêm tùy chọn để hiện hay ẩn panel trên thanh trạng thái.

### Phiên bản <a href="http://avim.1ec5.org/downloads/avim-20080224.59.xpi" type="application/x-xpinstall" rel="bookmark">20080224.59</a> (thứ hai, ngày 16 tháng 6 năm 2008)

* Lần đầu tiên Nguyễn Xuân Minh phát hành phần mở rộng, dựa trên mã nguồn do Đặng Trần Hiếu xếp lại.
* Hỗ trợ Firefox 3 và không còn hỗ trợ Firefox 2.
* Thay các nút bấm bằng một trình đơn popup gọn gàng trên thanh trạng thái.
* Thêm một trình đơn giống y chang dưới trình đơn Chỉnh sửa, cho những người muốn giấu thanh trạng thái.
* Hỗ trợ các cửa sổ ngoài cửa sổ duyệt chính, bao gồm hộp thoại Thuộc tính Đánh dấu, cửa sổ Thư viện, các hộp thoại <code>prompt()</code> của JavaScript, và cửa sổ <acronym title="XML User Interface Language">XUL</acronym> nào được ảnh hưởng bởi một overlay có trong <samp>chrome.manifest</samp>. Không hỗ trợ thanh lọc của <samp>about:config</samp> và thanh mã nguồn trong Bảng kiểm soát Lỗi.
* Dời các phím tắt bị đụng với các phím tắt chính thức của Firefox hoặc các phím tắt của phần mở rộng khác.
* Thay &ldquo;kiểu gõ&rdquo; Tắt bằng tùy chọn Bật riêng.
* Thêm phím tắt `Ctrl`+`Shift`+`V` (<span title="Shift">⇧</span><span title="Command">⌘</span>V trên Mac) để bật/tắt <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>; phím tắt này không xung đột với phím tắt chính thức nào, nhưng có xung đột với <a href="https://addons.mozilla.org/vi/firefox/addon/1865" rel="bookmark" title="Tiện ích Firefox: Adblock Plus">Adblock Plus</a>.
* Thay tập tin tùy chọn <samp>avim_prefs</samp> bằng các khoản mục trong dịch vụ tùy chọn chính thức của Firefox. Những người đã từng sử dụng một phiên bản trước cần phải đặt lại các tùy chọn.
* Có thể thiết lập các tùy chọn nâng cao dùng <samp>about:config</samp>. Các tùy chọn có sẵn bao gồm: <acronym class="initialism">ID</acronym> của các hộp văn bản cần <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> bỏ qua, và các kiểu gõ thật mà kết hợp thành chế độ Tự động.
* Các thay đổi tùy chỉnh được phản ánh trong mỗi cửa sổ đang mở, cũng như các cửa sổ tương lai.
* Dịch ra tiếng Tây Ban Nha, vì Minh khá về tiếng đó.
* Dịch ra tiếng Việt, nếu trường hợp mai mốt Firefox có bản dịch tiếng Việt chính thức. Chỉ việc mong mỏi thôi&hellip;

### Phiên bản <a href="https://addons.mozilla.org/vi/firefox/downloads/file/10359/avim-20061001-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Tiện ích Firefox: AVIM 20061001">20061001</a> (chủ nhật, ngày 1 tháng 10 năm 2006)

* Hợp nhất với phiên bản mới nhất của script <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.

### Phiên bản <a href="https://addons.mozilla.org/vi/firefox/downloads/file/10357/avim-20060714-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Tiện ích Firefox: AVIM 20060714">20060714</a> (thứ sáu, ngày 14 tháng 7 năm 2006)

* Lần đầu tiên phát hành, do Hiếu Đặng.