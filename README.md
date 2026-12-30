# BienTapBanDoNen
# 🗺️ Xây dựng Cơ sở Dữ liệu Nền Địa lý & Thành lập Bản đồ Địa hình Tỉnh Quảng Trị (QGIS)

![QGIS](https://shields.io)
![GeoPackage](https://shields.io)
![CRS](https://shields.io)
![Standard](https://shields.io)

Dự án thực hành **Nhập môn Hệ thống Cơ sở Dữ liệu Địa không gian** — Thu thập, chuẩn hóa, biên tập cơ sở dữ liệu nền địa lý khu vực **tỉnh Quảng Trị** theo quy chuẩn kỹ thuật quốc gia **QCVN 73:2023/BTNMT**, thực hiện các bài toán truy vấn/phân tích không gian và thành lập bản đồ địa hình tỷ lệ lớn **1:5.000** trên phần mềm QGIS.

---

## 📌 Mục lục
1. [Thông tin chung](#-thông-tin-chung)
2. [Cơ sở kỹ thuật & Dữ liệu đầu vào](#-cơ-sở-kỹ-thuật--dữ-liệu-đầu-vào)
3. [Cấu trúc Cơ sở Dữ liệu (`tinhQuangTri.gpkg`)](#-cấu-trúc-cơ-sở-dữ-liệu-tinhquangtrigpkg)
4. [Quy trình biên tập dữ liệu](#-quy-trình-biên-tập-dữ-liệu)
5. [Truy vấn & Phân tích không gian](#-truy-vấn--phân-tích-không-gian)
6. [Thành lập bản đồ địa hình tỷ lệ 1:5.000](#-thành-lập-bản-đồ-địa-hình-tỷ-lệ-15000)
7. [Cấu trúc thư mục & Hướng dẫn sử dụng](#-cấu-trúc-thư-mục--hướng-dẫn-sử-dụng)

---

## 👨‍🎓 Thông tin chung
* **Đơn vị:** Khoa Công nghệ Thông tin — Trường Đại học Mỏ - Địa chất (HUMG)
* **Học phần:** Nhập môn Hệ thống Cơ sở Dữ liệu Địa không gian
* **Sinh viên thực hiện:** Thiều Minh Thành (`2321050015`)
* **Giảng viên hướng dẫn:** ThS. Trần Mai Hương

---

## ⚙️ Cơ sở kỹ thuật & Dữ liệu đầu vào

* **Quy chuẩn áp dụng:** Tuân thủ **QCVN 73:2023/BTNMT** (Quy chuẩn kỹ thuật quốc gia về cơ sở dữ liệu nền địa lý quốc gia tỷ lệ 1:2.000, 1:5.000, 1:10.000), **QCVN 42:2020/BTNMT** và **QCVN 37:2011/BTNMT**.
* **Định dạng lưu trữ:** **GeoPackage (`tinhQuangTri.gpkg`)** chuẩn OGC trên nền SQLite, hỗ trợ bảng mã tiếng Việt UTF-8, chỉ mục không gian R-Tree và lưu trữ tập trung toàn bộ lớp dữ liệu.
* **Hệ quy chiếu chuẩn:** **VN-2000 / UTM Zone 48N (`EPSG:3405`)**, kinh tuyến trục 105° Đông, hệ số tỷ lệ k₀ = 0.9996, dịch chuyển tọa độ Đông 500.000 m, đơn vị đo tính bằng **mét (m)**.
* **Nguồn dữ liệu thu thập:**
  * **Ranh giới hành chính:** Dữ liệu địa giới các cấp tỉnh Quảng Trị (kết hợp số hóa thủ công bổ sung **huyện đảo Cồn Cỏ**).
  * **OpenStreetMap (OSM):** Khai thác qua plugin `QuickOSM` và dữ liệu vector Geofabrik (`roads`, `landuse`, `natural`, `water_a`, `waterways`).
  * **Mô hình số độ cao (DEM SRTM):** Khai thác dữ liệu độ phân giải 1 arc-second (~30 m) qua plugin `SRTM-Downloader` để trích xuất đường bình độ.

---

## 🗂️ Cấu trúc Cơ sở Dữ liệu (`tinhQuangTri.gpkg`)

Cơ sở dữ liệu được khởi tạo tự động bằng mã nguồn Python và tổ chức thành **7 gói dữ liệu thành phần (Group Layers)** trong QGIS, kế thừa các trường siêu dữ liệu dùng chung (`maNhanDang`, `phienBan`, `ngayPhienBan`, `giaTriDoChinhXacMatPhang`, `nguyenNhanThayDoi`):

| STT | Nhóm dữ liệu (`Group Layer`) | Số lớp | Các lớp trọng điểm & Nội dung biên tập chính |
| :-: | :--- | :-: | :--- |
| 1 | **`BienGioiDiaGioi`** | 11 | `DiaPhanHanhChinhTrenDatLien` (phân cấp huyện `AD01`, xã `AD03` + huyện đảo Cồn Cỏ) |
| 2 | **`CoSoDoDac`** | 3 | Điểm gốc, điểm mạng lưới tọa độ - độ cao quốc gia, trạm định vị vệ tinh |
| 3 | **`DanCu`** | 14 | `Nha` (`BA01`), `KhuDanCu` (`BA02` phân loại đô thị/nông thôn), `CongTrinhYTe` (`BA06`), `CongTrinhGiaoDuc` (`BA07`) |
| 4 | **`DiaHinh`** | 14 | `DuongBinhDo` (`DB02` khoảng cao đều 100 m, phân loại bình độ cái 500 m & bình độ cơ bản) |
| 5 | **`GiaoThong`** | 23 | `DuongBo` (`GA01` phân cấp Quốc lộ, Đường tỉnh, Đường huyện), `DuongSat` (`GA12` tuyến Bắc - Nam) |
| 6 | **`PhuBeMat`** | 12 | `Rung` (`FA02`), `DatTrong` (`FA06`) |
| 7 | **`ThuyVan`** | 25 | `MatNuocSongSuoi` (`CA05` sông Thạch Hãn, Bến Hải), `MatNuocTinh` (`CA07` các hồ chứa), `MangDongChay` (`CA04`) |

---

## 🛠️ Quy trình biên tập dữ liệu

1. **Khởi tạo lược đồ CSDL:** Chạy script Python khởi tạo tệp `tinhQuangTri.gpkg` với đầy đủ 7 nhóm lớp và bảng thuộc tính chuẩn.
2. **Đồng bộ hệ tọa độ:** Sử dụng `Reproject layer` (vector) và `Warp (Reproject)` (raster DEM) để chiếu dữ liệu từ `EPSG:4326` sang `EPSG:3405`.
3. **Cắt gọt & Làm sạch:** Dùng `Clip` giới hạn theo phạm vi tỉnh Quảng Trị; chạy `Fix geometries` sửa lỗi hình học và `Delete duplicates by attribute` (theo `osm_id`) để loại bỏ đối tượng trùng lặp.
4. **Chuẩn hóa thuộc tính & Mã hóa tự động:** Sử dụng `Refactor fields` và `Field Calculator` với các biểu thức `CASE WHEN`, `overlay_intersects` để gán mã đối tượng (`AD01`, `AD03`, `BA06`, `BA07`, `GA01`, `FA02`, `CA05`...) và phân loại đối tượng tự động.
5. **Trình bày ký hiệu (Symbology):** Thiết lập `Categorized` / `Rule-based Symbology` phân biệt trực quan cấp hành chính, cấp đường bộ, bình độ cái/con và ký hiệu đường sắt `Marker line`.

---

## 🔍 Truy vấn & Phân tích không gian

Dự án thực hiện **5 bài toán truy vấn và phân tích chồng xếp đa tiêu chí** trên QGIS:

| Bài toán | Nội dung thực hiện | Công cụ & Toán tử QGIS |
| :---: | :--- | :--- |
| **Truy vấn 1** | Tìm các đơn vị hành chính cấp phường thuộc **TP. Đông Hà** | `Extract by expression` kết hợp `within(point_on_surface($geometry), ...)` |
| **Truy vấn 2** | Tìm các xã/phường có tuyến **Quốc lộ** (`loaiDuongBo = 1`) đi qua | `Extract by location` với điều kiện `intersect` |
| **Truy vấn 3** | Thống kê các **cơ sở giáo dục** (`BA07`) trên địa bàn TP. Đông Hà | `Extract by location` với điều kiện `within` và `intersect` |
| **Truy vấn 4** | Tìm các tuyến đường bộ giao cắt hoặc tiếp giáp **sông Thạch Hãn** | `Extract by location` với điều kiện `intersect` và `touches` |
| **Truy vấn 5** | Khoanh vùng diện tích **rừng (`FA02`) có nguy cơ cao** nằm gần đường bộ (≤ 300 m) và khu dân cư (≤ 500 m) phục vụ PCCC rừng | Chuỗi công cụ `Buffer` (Dissolve) → `Union` → `Clip` |

---

## 🗺️ Thành lập bản đồ địa hình tỷ lệ 1:5.000

* **Khu vực thành lập:** Trung tâm Thành phố Đông Hà, tỉnh Quảng Trị.
* **Thiết kế trang in (`Print Layout`):**
  * Khổ giấy **A3 ngang** (420 × 297 mm), khóa tỷ lệ chính xác **1:5.000**.
  * **Lưới tọa độ:** Khung viền kiểu ngựa vằn (**Zebra**), lưới kilômét vuông khoảng cách 500 m × 500 m (10 cm trên giấy) hiển thị tọa độ phẳng X, Y bằng mét.
  * **Thành phần bản đồ học:** Tiêu đề bản đồ, bảng chú giải (`Legend`) phân theo 7 nhóm lớp chuẩn QCVN 73:2023/BTNMT, thước tỷ lệ thẳng (`Scale Bar`) đơn vị mét và mũi tên chỉ hướng Bắc (`North Arrow`).
  * **Xuất bản:** Định dạng ảnh độ phân giải cao **300 dpi** phục vụ in ấn.

---

## 📁 Cấu trúc thư mục & Hướng dẫn sử dụng

```text
├── quangtri.qgz                 # Tệp dự án QGIS chính (đã cấu hình Group Layers, Symbology & Print Layout)
├── tinhQuangTri.gpkg            # Cơ sở dữ liệu GeoPackage nền địa lý tỉnh Quảng Trị (EPSG:3405)
├── BanDo_1_5000.png             # Sản phẩm bản đồ địa hình trung tâm TP. Đông Hà tỷ lệ 1:5.000 (300 dpi)
├── BaoCao_CSDL_DiaKhongGian.docx # Báo cáo tổng hợp chi tiết quy trình thực hiện
└── README.md                    # Tài liệu mô tả dự án
```

### Hướng dẫn mở dự án:
1. Cài đặt phần mềm **QGIS** (khuyến nghị phiên bản **QGIS 3.28 LTR** hoặc **3.34+**).
2. Tải toàn bộ thư mục dự án về máy tính (giữ nguyên vị trí tương đối giữa file `quangtri.qgz` và `tinhQuangTri.gpkg`).
3. Mở trực tiếp file **`quangtri.qgz`** bằng QGIS; vào menu **Project $\rightarrow$ Layouts $\rightarrow$ `BanDo_1_5000`** để xem hoặc xuất trang in bản đồ địa hình tỷ lệ 1:5.000.
