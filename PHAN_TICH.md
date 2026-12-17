# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Ký hiệu:
- D = `Ba Đình`
- C = `Cầu Giấy`
- H = `Hai Bà Trưng`
- A = list dùng chung của D, C, H.
- B = list riêng được tạo cho khóa `Khác`.

| Chuyến vừa xử lý | groups sau chuyến |
|---|---|
| Ban đầu | D, C, H cùng trỏ tới A = `[]` |
| CX101 - Ba Đình | D, C, H cùng trỏ tới A = `['CX101']` |
| CX102 - Cầu Giấy | D, C, H cùng trỏ tới A = `['CX101', 'CX102']` |
| CX103 - Ba Đình | D, C, H cùng trỏ tới A = `['CX101', 'CX102', 'CX103']` |
| CX104 - Long Biên | D, C, H cùng trỏ tới A = `['CX101', 'CX102', 'CX103']`; Khác trỏ tới B = `['CX104']` |
| CX105 - Cầu Giấy | D, C, H cùng trỏ tới A = `['CX101', 'CX102', 'CX103', 'CX105']`; Khác = `['CX104']` |
| CX106 - Ba Đình | D, C, H cùng trỏ tới A = `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; Khác = `['CX104']` |
| CX107 - Gia Lâm | D, C, H cùng trỏ tới A = `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; Khác trỏ tới list mới = `['CX107']` |

Có 4 khóa nhưng chỉ có **2 đối tượng list khác nhau** trong `groups` cuối cùng:
- `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])`.
- `id(groups["Khác"])` khác ID của list dùng chung trên.

Có thể kiểm chứng bằng lệnh:

```python
print(id(groups["Ba Đình"]))
print(id(groups["Cầu Giấy"]))
print(id(groups["Hai Bà Trưng"]))
print(id(groups["Khác"]))
```

Ba ID đầu giống nhau; ID cuối khác. Số ID cụ thể có thể khác giữa các lần chạy.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` tạo các khóa nhưng gán cùng một đối tượng list vào tất cả khóa. Vì vậy, gọi `append` qua một khóa cũng làm list nhìn thấy từ các khóa còn lại thay đổi.

Khởi tạo đúng:

```python
groups = {district: [] for district in districts}
```

Mỗi lần lặp tạo một list rỗng mới cho một quận, nên các quận có list riêng.

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi là:

```python
groups["Khác"] = [code]
```

Mỗi chuyến ngoài danh sách lại gán một list mới vào khóa `"Khác"`, ghi đè list cũ. Vì vậy chỉ còn chuyến cuối CX107.

Sửa bằng `setdefault`:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc dùng `if`:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách có cùng độ phức tạp trung bình O(1) cho thao tác tìm/thêm khóa trong dict; cả hai đều không phải duyệt toàn bộ danh sách quận.

## 4. max(groups, key=len) so sánh gì

`max(groups, key=len)` duyệt các **khóa** của dict. Hàm `len` được áp dụng lên tên quận, nên nó so sánh độ dài chuỗi tên quận, không phải số chuyến trong list.

Trong kịch bản, `Hai Bà Trưng` có tên dài hơn `Ba Đình` và `Cầu Giấy`, nên mã cũ chọn `Hai Bà Trưng` dù list của quận này rỗng.

Cách sửa bằng một vòng lặp:

```python
def busiest(groups):
    if not groups:
        return None

    busiest_district = None
    max_trips = -1

    for district, codes in groups.items():
        if len(codes) > max_trips:
            busiest_district = district
            max_trips = len(codes)

    return busiest_district
```

Chỉ cập nhật khi số chuyến **lớn hơn** số lớn nhất hiện tại. Vì dict giữ thứ tự thêm khóa, nếu bằng nhau thì quận xuất hiện trước vẫn được giữ.

## 5. Quy tắc khi bằng nhau

Nếu đổi điều kiện từ `>` thành `>=`, mỗi quận có số chuyến bằng mức lớn nhất hiện tại sẽ thay thế quận đang được chọn. Vì vậy, khi hai quận bằng số chuyến, quận đứng sau sẽ được chọn.

Ví dụ:

```python
groups = {"Tây Hồ": ["CX1"], "Hoàn Kiếm": ["CX2"]}
```

- Dùng `>`: chọn `Tây Hồ`.
- Dùng `>=`: chọn `Hoàn Kiếm`.

Đặc tả cần nói rõ quy tắc hòa để kết quả ổn định, dự đoán được và tránh điều xe dự phòng tùy tiện giữa các quận đồng hạng.

## 6. Độ phức tạp

Gọi:
- n là số chuyến.
- k là số quận được theo dõi.

Khởi tạo dict có k quận tốn O(k). Mỗi chuyến được xử lý một lần; kiểm tra `district in groups` và truy cập khóa dict có độ phức tạp trung bình O(1). Do đó, `group_by_district` tốn **O(n + k) trung bình**.

`district in groups` là kiểm tra khóa trong dict, trung bình O(1). Không nên kiểm tra `district in districts` vì `districts` là list, phép `in` phải tìm tuần tự và tốn O(k) mỗi chuyến. Dùng dict vừa kiểm tra nhanh, vừa truy cập đúng list để thêm chuyến.

`busiest` duyệt mỗi quận một lần nên tốn O(k).

## 7. Thứ tự khóa

Các khóa trong dict giữ thứ tự được thêm vào:
1. Các quận trong `districts`, đúng thứ tự ban đầu.
2. Khóa `"Khác"` được thêm khi gặp chuyến ngoài danh sách đầu tiên, nên nằm sau các quận đã khởi tạo.

Vì vậy `"Khác"` luôn đứng cuối mà không cần sắp xếp. Nếu không có chuyến ngoài danh sách thì khóa này không được tạo.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi |
|---|---|
| Không có chuyến: `trips=[]`, `districts=["Ba Đình", "Cầu Giấy"]` | `{"Ba Đình": [], "Cầu Giấy": []}`; `busiest` trả `"Ba Đình"` vì hòa 0 chuyến và quận này đứng trước. |
| Mọi chuyến ngoài danh sách: `trips=[("CX1", "Long Biên"), ("CX2", "Gia Lâm")]`, `districts=["Ba Đình"]` | `{"Ba Đình": [], "Khác": ["CX1", "CX2"]}`; đông nhất là `"Khác"`. |
| Danh sách quận rỗng: `trips=[("CX1", "Long Biên"), ("CX2", "Gia Lâm")]`, `districts=[]` | `{"Khác": ["CX1", "CX2"]}`; đông nhất là `"Khác"`. Nếu cả trips và districts đều rỗng thì dict rỗng và `busiest` trả `None`. |
| Hai quận bằng số chuyến: `{"Tây Hồ": ["CX1"], "Hoàn Kiếm": ["CX2"]}` | `busiest` trả `"Tây Hồ"`, vì đây là khóa đứng trước. |
| Quận tên dài nhất nhưng ít chuyến nhất: `{"Ba Đình": ["CX1", "CX2"], "Bắc Từ Liêm": []}` | `busiest` trả `"Ba Đình"`; số chuyến quyết định kết quả, không phải độ dài tên. |
