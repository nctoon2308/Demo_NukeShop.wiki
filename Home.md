### Xây dựng website bán laptop và phụ kiện laptop.

### 1. Fontend:
	a. Thông tin quảng cáo sản phẩm mới
	b. Danh sách sản phẩm:
		+ Tên sản phẩm: laptop, phụ kiện
		+ Hãng sản xuất
		+ Giá bán
		+ Ảnh
		+ Mô tả sản phẩm
                + Phân trang
	        + Sắp xếp giá bán tăng dần, giảm dần
	c. Tìm kiếm:
		+ Theo hãng sản xuất
		+ Theo giá bán
	f. Giỏ hàng:
		+ Danh sách các sản phẩm mà khách hàng đã thêm vào giỏ hàng:
			* Tên sản phẩm
			* Số lượng ( cho phép người dùng thêm, bớt sản phẩm )
			* Thành tiền ( cập nhật khi giỏ hàng có sự thay đổi )
		+ Form nhập thông tin người nhận
			* Tên người nhận
			* Số điện thoại
			* Email
			* Địa chỉ:
				Chọn tỉnh,thành phố/quận, huyện/xã,phường
				Nhập địa chỉ chi tiết 
		
### 2. Backend:

	a. Admin:
		+ Quản lý sản phẩm: laptop, phụ kiện
		+ Quản lý khách hàng
	b. Quản lý đơn hàng
	c. Quản lý hãng sản xuất
	
### 3. CSDL

	a. Sản phẩm: id, mã hãng, mã sản phẩm, tên sản phẩm, mô tả, giá sản phẩm
	b. Đơn hàng: id, mã sản phẩm, tên khách hàng, ngày đặt hàng, ngày giao hàng, địa chỉ
	c. Hãng: id, mã hãng, tên hãng
	d. Phụ kiện: id, mã phụ kiện, tên phụ kiện, mô tả, giá sản phẩm