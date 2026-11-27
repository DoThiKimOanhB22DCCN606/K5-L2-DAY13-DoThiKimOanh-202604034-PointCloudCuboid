# Báo cáo Day 13 — Do Thi Kim Oanh, 202604034

## 1. Kết luận trước

Mười frame được chọn là `s01f18`, `s01f33`, `s02f18`, `s02f40`, `s03f08`, `s03f45`, `s04f04`, `s04f20`, `s05f09`, `s05f27`.

Có 53 cuboid: frame đầu có 8 và mỗi frame còn lại có 5. Phiếu tự kiểm có 2 cảnh báo trên 53 cuboid sau lần sinh cuối; các cảnh báo được giữ lại để reviewer xem bằng mắt, không tự ý xoá hộp chỉ để làm số cảnh báo bằng 0. Phần đáng tin nhất là tâm, kích thước BEV và mặt đáy được tính từ mặt đường cục bộ. Phần yếu nhất là class của cụm thưa và chiều đầu xe khi point cloud không cho thấy mặt trước rõ ràng.

CVAT thao tác chuẩn là nhìn Top/Side/Front, dời và xoay cuboid, kiểm tra mũi tên orientation, rồi xem preview trên camera. Trong lần này tôi không giả nhận rằng đã Save vào CVAT; ảnh evidence được dựng từ dữ liệu camera/LiDAR thật và được ghi rõ là agent-generated.

## 2. Đọc frame (Bước 2)

Trong BEV, phía trước xe là hướng `-y`; `+x` hướng sang trái xe và `+y` hướng ra phía sau. Hai ảnh đọc kỹ là `t1-s01f18-3d.png`, `t1-s01f18-top.png`, `t1-s01f33-3d.png`, `t1-s01f33-top.png`.

| Frame | Phía trước; +x, +y | Mặt đường | Vật xa nhất đọc được | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---:|---|---|---|
| s01f18 | Phía trước ở cạnh `-y`; +x sang trái, +y ra sau | Tương đối phẳng, đáy quanh -1.7 m | khoảng 21.6 m | Car, Bus/Truck-like và cyclist/pedestrian-like cụm nhỏ | Có xe ở hai bên và cụm phía sau | Một số cụm rất thưa và điểm ngoài mặt đường |
| s01f33 | Phía trước ở cạnh `-y`; +x sang trái, +y ra sau | Tương đối phẳng, dao động cục bộ nhỏ | khoảng 33.6 m | Car và một cụm lớn dạng Bus | Xe ở phía sau và hai bên | Cụm xa có biên không đầy đủ |

Camera cho biết màu sắc, silhouette, kính/đèn và ngữ cảnh che khuất. LiDAR cho biết khoảng cách mét, chiều cao/đáy và hình học 3D trong vùng camera không nhìn thấy. Tám frame còn lại đều dùng cùng quy ước `-y` là phía trước; điểm đáng chú ý là mật độ và số cụm thay đổi mạnh giữa các frame.

## 3. Ba cuboid có hướng dẫn (Bước 3)

| Vật | Frame, idx | Class | Mũi tên yaw | Đáy chạm đường | Kiểm Top/Side/Front + ảnh | Kích thước bảng 4.3 |
|---|---|---|---|---|---|---|
| Xe con gần | s04f20, 1 | Car | Chưa chắc front/rear từ LiDAR; giữ trục PCA | Có, đáy khoảng -1.72 m | Có kiểm hình học và ảnh camera trong preview | Có |
| Xe buýt/tải | s05f27, 5 | Bus | Trục dọc rõ; chiều front/rear cần camera để xác nhận | Có, đáy khoảng -1.70 m | Có kiểm hình học và ảnh BEV | Có |
| Xe hai bánh | s03f45, 2 | Cyclist | Trục dọc rõ, nhưng class/hướng còn không chắc | Có, đáy khoảng -1.72 m | Có kiểm point support và ảnh | Gần khoảng xe đạp với rider |

Không dùng vật không đủ cơ sở để tạo cuboid ngoài mười frame được giao. Các cụm quá thưa được xem là `LOW_VISIBILITY`; cụm không thể tách khỏi vật bên cạnh được ghi nhận là `UNCERTAIN_SCOPE` thay vì kéo dài hộp tùy ý.

## 4. Bốn hiện tượng chất lượng

| Hiện tượng | Frame / ảnh / nguồn | Nguyên nhân giả thuyết | Thấy trên point cloud | Hệ quả khi gán |
|---|---|---|---|---|
| Bóng che | s01f18 / `t4-1-bong-che.png` / frame của mã này | Bus/xe lớn chặn tia LiDAR | Vùng ngay sau vật dày thưa hơn vùng xung quanh | Nếu phần ẩn suy ra được thì bật `occluded` và bao toàn vật; không hiểu vùng rỗng là đường trống |
| Thưa ở xa | s01f33 / `t4-2-thua-o-xa.png` / frame của mã này | Góc chiếu nhỏ và mật độ lấy mẫu giảm theo khoảng cách | Cụm xa khoảng 30--50 m chỉ còn một phần outline | Chỉ gán khi còn khoảng 15--20% thể tích hoặc camera xác nhận; nếu không thì `LOW_VISIBILITY` và bỏ qua |
| Phản xạ thấp / ít điểm | s02f40 / `t4-3-phan-xa-thap.png` / frame của mã này | Vật tối, kính hoặc bề mặt trả về yếu là giả thuyết | Một số bề mặt có ít điểm hơn vật cùng khoảng cách | Dùng camera để nhận dạng, không nới hộp theo halo cường độ và không khẳng định nguyên nhân vật liệu |
| Điểm lạ | s05f09 / `t4-4-diem-la.png` / frame của mã này | Artefact hình học hoặc sensor là giả thuyết | Điểm cô lập trên cao, dưới mặt đường hoặc ngoài vật | Không tạo cuboid cho stray points; intensity chỉ là thông tin phụ |

## 5. Số từ cuboid của tôi


| Cuboid | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s04f04, idx 1, Car | -0.732 | 2.000 | -1.732 | 3.34 | 3.42 | 100.6 | Chạm đường; 5089 điểm |
| s01f18, idx 3, Car | -0.889 | 1.604 | -1.691 | 10.33 | 10.37 | 99.4 | Chạm đường; 891 điểm |
| s05f27, idx 5, Bus | -0.163 | 3.085 | -1.705 | 14.19 | 14.19 | 84.9 | Chạm đường; 3664 điểm |
| s01f33, idx 5, Bus | -0.104 | 3.138 | -1.673 | 33.62 | 33.62 | 92.0 | Đáy lơ lửng 0.69 m so với ước lượng mặt đường; 1240 điểm |

Cuboid gần nhất là `s04f20#1`, `dist_m = 3.15 m`, `r = 3.28 m`. Xa nhất là `s01f33#5`, `dist_m = 33.62 m`, `r = 33.62 m`. Xe hai bánh mẫu `s03f45#2` có kích thước `1.3 x 0.7 x 1.7 m`, phù hợp gần khoảng bicycle/motorcycle nhưng chiều cao bị ảnh hưởng bởi rider. Xe con mẫu `s04f20#1` có kích thước `3.6 x 1.6 x 1.7 m`; chiều dài và rộng nằm trong khoảng sedan của bảng 4.3, còn chiều cao 1.7 m cao hơn khoảng sedan (1.40--1.60 m) và gần khoảng SUV, nên class vẫn cần camera xác nhận.

Mật độ theo khoảng cách:

| Cuboid | dist_m (m) | points_in |
|---|---:|---:|
| s04f04#1 Car | 3.34 | 5089 |
| s01f18#4 Car | 10.88 | 975 |
| s02f40#5 Bus | 20.59 | 2016 |
| s01f18#8 Car | 21.57 | 456 |

Nhìn chung vật xa có ít điểm hữu ích hơn, nhưng điểm đếm còn phụ thuộc diện tích phản xạ, occlusion và class; không nên suy ra một tỷ lệ duy nhất từ bốn mẫu. Sau lần xem lại, hai thay đổi quan trọng là loại vùng cấu trúc cố định quanh LiDAR khỏi candidate object và tách các cụm nối với ego structure; đây là hai sửa đổi trước khi xuất lại bảng. Hai cảnh báo còn lại trong phiếu tự kiểm được giữ lại để reviewer kiểm tra: `s01f18#2` (Pedestrian) bị cảnh báo vì có 198 điểm sát ngay ngoài mép, nhiều khả năng là người đi bộ đứng sát vật khác; `s01f33#5` (Bus) bị cảnh báo đáy cao hơn mặt đường 0.69 m, do cụm ở 33.6 m nằm trên vùng mặt đường ước lượng không chắc chắn. Cả hai giữ nguyên vì xoá hộp chỉ để làm số cảnh báo bằng 0 sẽ mất vật thật.


## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Model cần nhãn 3D theo mét vì khoảng cách, kích thước và vị trí phải giữ ý nghĩa vật lý giữa các camera và các frame; pixel thay đổi theo tiêu cự và độ phân giải. Vật thưa điểm cần quy tắc riêng vì một hộp đúng có thể chỉ chứa vài điểm, còn hộp đoán bừa có thể chứa điểm nền hoặc vật kế bên.

Điều còn chưa chắc: front/rear của nhiều xe không thể xác định chắc chỉ từ hình học point cloud; một vài class Bus/Truck và các cụm xa cần camera hoặc reviewer người kiểm tra. CVAT không chạy, nên bảng A không phải bản xuất từ task CVAT và không nên tuyên bố đã nộp thành công vào CVAT.

