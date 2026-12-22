# BÀI TẬP
1. Sử dụng dữ liệu bán hàng 'sale_data_vn.csv':
    - Vẽ biểu đồ cột, pie về tần số, tần suất đơn hàng theo:
        - City (Hà Nội, TP HCM, Đà Nẵng).
        - Gender.
    - Vẽ biểu đồ histogram về phân bố Total, Rating:
        - Phân bố chung.
        - Theo City, theo Gender.
    - Vẽ biểu đồ scatter về mối liên hệ giữa Total và Rating.
    - Vẽ biểu đồ tree-map cho các Product line.
2. Rút ra nhận xét cho các biểu đồ ở trên.
3. Yêu cầu:
    - Bố cục trình bày: cần tổ chức các subplots phù hợp cho từng yêu cầu trên.

# BÀI LÀM
Toàn bộ biểu đồ và nhận xét nằm trong [DA08_BaiTap123_An.ipynb](DA08_BaiTap123_An.ipynb).

## Dữ liệu
`sale_data_vn.csv` có 1.000 đơn hàng từ 01/01/2019 đến 30/03/2019. Cột `Date` ghi theo thứ tự tháng/ngày/năm. Dữ liệu không ghi đơn vị tiền của cột `Total`.

## Cách chạy
Cần Python 3.10 trở lên.

```bash
pip install -r requirements.txt
jupyter notebook DA08_BaiTap123_An.ipynb
```

Để chạy lại toàn bộ notebook từ dòng lệnh:

```bash
jupyter nbconvert --to notebook --execute --inplace DA08_BaiTap123_An.ipynb
```
