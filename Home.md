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
			 Cấu trúc bảng cho bảng `nv5_product`
			
			CREATE TABLE `nv5_product` (
			  `id` int(11) NOT NULL,
			  `id_brand` int(11) NOT NULL,
			  `nameproduct` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `description` varchar(500) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `detaileddescription` varchar(2000) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `price` int(11) NOT NULL
			) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

			--
			 Chỉ mục cho các bảng đã đổ
			--

			--
			 Chỉ mục cho bảng `nv5_product`
			--
			ALTER TABLE `nv5_product`
			  ADD PRIMARY KEY (`id`);

			--
			-- AUTO_INCREMENT cho các bảng đã đổ
			--

			--
			-- AUTO_INCREMENT cho bảng `nv5_product`
			--
			ALTER TABLE `nv5_product`
			  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
			COMMIT;

	b. Đơn hàng: id, mã sản phẩm, tên khách hàng, ngày đặt hàng, ngày giao hàng, địa chỉ
			 Cấu trúc bảng cho bảng `nv5_accessories`
	
			CREATE TABLE `nv5_accessories` (
			  `id` int(11) NOT NULL,
			  `id_brand` int(11) NOT NULL,
			  `nameaccessories` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `description` varchar(500) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `detaileddescription` varchar(2000) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `price` int(11) NOT NULL
			) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

			--
			 Chỉ mục cho các bảng đã đổ
			--

			--
			 Chỉ mục cho bảng `nv5_accessories`
			--
			ALTER TABLE `nv5_accessories`
			  ADD PRIMARY KEY (`id`);

			--
			-- AUTO_INCREMENT cho các bảng đã đổ
			--

			--
			-- AUTO_INCREMENT cho bảng `nv5_accessories`
			--
			ALTER TABLE `nv5_accessories`
			  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
			COMMIT;

	c. Hãng: id, mã hãng, tên hãng
			Cấu trúc bảng cho bảng `nv5_brand`
			
			CREATE TABLE `nv5_brand` (
			  `id` int(11) NOT NULL,
			  `id_brand` int(11) NOT NULL,
			  `namebrand` varchar(30) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT ''
			) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

			--
			-- Chỉ mục cho các bảng đã đổ
			--

			--
			-- Chỉ mục cho bảng `nv5_brand`
			--
			ALTER TABLE `nv5_brand`
			  ADD PRIMARY KEY (`id`);

			--
			-- AUTO_INCREMENT cho các bảng đã đổ
			--

			--
			-- AUTO_INCREMENT cho bảng `nv5_brand`
			--
			ALTER TABLE `nv5_brand`
			  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
			COMMIT;
	
	d. Phụ kiện: id, mã hãng, mã phụ kiện, tên phụ kiện, mô tả, giá sản phẩm
			Cấu trúc bảng cho bảng `nv5_order`
			
			CREATE TABLE `nv5_order` (
			  `id` int(11) NOT NULL,
			  `id_product` int(11) NOT NULL,
			  `customername` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
			  `orderdate` date NOT NULL,
			  `deliverydate` date NOT NULL,
			  `price` int(11) NOT NULL,
			  `address` varchar(500) COLLATE utf8mb4_unicode_ci NOT NULL
			) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

			--
			-- Chỉ mục cho các bảng đã đổ
			--

			--
			-- Chỉ mục cho bảng `nv5_order`
			--
			ALTER TABLE `nv5_order`
			  ADD PRIMARY KEY (`id`);

			--
			-- AUTO_INCREMENT cho các bảng đã đổ
			--

			--
			-- AUTO_INCREMENT cho bảng `nv5_order`
			--
			ALTER TABLE `nv5_order`
			  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
			COMMIT;