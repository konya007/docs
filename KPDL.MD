
## **Cell 0: Import warnings**
```python
import warnings
warnings.filterwarnings("ignore", category=DeprecationWarning)
```
**Ý nghĩa**: Tắt cảnh báo DeprecationWarning để output sạch sẽ.
**Tại sao**: DeprecationWarning xuất hiện khi dùng hàm/thuộc tính cũ sẽ bị loại bỏ trong tương lai. Tắt để tập trung vào kết quả chính.

## **Cell 1: Tổng quan dữ liệu**
```python
shape = vnweather_df.shape
print(f"Bộ dữ liệu có {shape[0]} dòng và {shape[1]} cột.")
vnweather_df.info(show_counts=True)
start_date = vnweather_df['time'].head(1).values[0]
end_date = vnweather_df['time'].tail(1).values[0]
print(f"Số phạm vi địa lý/tỉnh thành: {vnweather_df['province'].nunique()}/63")
```

**Phân tích chi tiết**:
- **`vnweather_df.shape`**: Trả về tuple (rows, columns) → (1,505,667, 20)
- **`vnweather_df.info(show_counts=True)`**: 
  - `show_counts=True`: Hiển thị số lượng non-null cho mỗi cột
  - Memory usage: 229.7 MB cho 1.5M dòng
  - Dtypes: 12 float64, 2 int64, 6 object
- **`head(1).values[0]`**: Lấy giá trị đầu tiên của cột time
- **`tail(1).values[0]`**: Lấy giá trị cuối cùng của cột time
- **`nunique()`**: Đếm số giá trị duy nhất trong cột province

**Kết quả đầu ra**:
- 1,505,667 dòng × 20 cột
- Thời gian: 2025-06-29 23:29:22 → 2025-08-10 02:36:00 (khoảng 1.5 tháng)
- 78 tỉnh/thành phố (nhiều hơn 63 vì có tách theo thành phố trong tỉnh)
- Chỉ có `visibility` thiếu 4,917 giá trị

## **Cell 2: Thống kê mô tả và giá trị thiếu**
```python
print(vnweather_df.describe().round(0))
sum_missing = vnweather_df.isnull().sum().sort_values(ascending=False)
```

**Phân tích chi tiết**:
- **`describe()`**: Tính toán thống kê mô tả (count, mean, std, min, 25%, 50%, 75%, max)
- **`round(0)`**: Làm tròn đến số nguyên để dễ đọc
- **`isnull().sum()`**: Đếm số giá trị null trong mỗi cột
- **`sort_values(ascending=False)`**: Sắp xếp giảm dần theo số lượng thiếu

**Kết quả đầu ra và phân tích**:
- **Temperature**: Mean 28°C, std 3°C → phân phối chuẩn, biên độ hợp lý
- **Humidity**: Mean 78%, std 14% → độ ẩm cao đặc trưng khí hậu nhiệt đới
- **Precipitation**: Mean 0.0, std 1.0, max 82mm → phân phối cực lệch (zero-inflated)
- **Visibility**: Mean 9789m, std 1076m → tầm nhìn tốt, có thể có giá trị cố định ở 10000m
- **Cloudcover**: Mean 79%, median 97% → trời nhiều mây
- **Wind_speed**: Mean 3 m/s → gió nhẹ
- **Pressure**: Mean 1004 hPa → áp suất bình thường

## **Cell 3: Kiểm tra giá trị thiếu visibility**
```python
vnweather_df[vnweather_df['visibility'].isna()].head(100)
```
**Ý nghĩa**: Xem 100 dòng đầu tiên có giá trị thiếu trong cột visibility để hiểu pattern thiếu dữ liệu.

## **Cell 4: Xử lý giá trị thiếu bằng interpolation**
```python
vnweather_df['visibility'] = vnweather_df['visibility'].interpolate(method='linear')
```

**Phân tích chi tiết**:
- **`interpolate(method='linear')`**: Nội suy tuyến tính giữa các giá trị có sẵn
- **Tại sao chọn linear**: 
  - Visibility thay đổi liên tục theo thời gian
  - Linear interpolation giữ được xu hướng tự nhiên
  - Không tạo ra giá trị cực đoan như forward/backward fill
- **So với các phương pháp khác**:
  - `ffill`: Copy giá trị trước → có thể tạo bias
  - `bfill`: Copy giá trị sau → có thể tạo bias
  - `linear`: Tính trung bình có trọng số → tự nhiên hơn

## **Cell 5: Xử lý giá trị trùng lặp**
```python
duplicated_count = vnweather_df.duplicated().sum()
percent_duplicated = (duplicated_count / sum_value) * 100
vnweather_df.drop_duplicates(inplace=True)
```

**Phân tích chi tiết**:
- **`duplicated()`**: Trả về boolean mask, True nếu dòng trùng lặp
- **`sum()`**: Đếm số True (dòng trùng)
- **`drop_duplicates(inplace=True)`**: Xóa trùng lặp và cập nhật DataFrame

**Kết quả**: 7,889 dòng trùng (0.52%) → tỷ lệ thấp, hợp lý để xóa

## **Cell 6: Chuẩn hóa định dạng thời gian**
```python
def parse_datetime_optimized(df, column, formats):
    temp_series = pd.Series(pd.NaT, index=df.index)
    for fmat in formats:
        mask = temp_series.isna()
        temp_series[mask] = pd.to_datetime(df.loc[mask, column], format=fmat, errors='coerce')
    return temp_series

datetime_formats = ['%m/%d/%Y %H:%M', '%d/%m/%Y %H:%M:%S', '%Y-%m-%d %H:%M:%S']
vnweather_df['time_iso'] = parse_datetime_optimized(vnweather_df, 'time', datetime_formats)
```

**Phân tích chi tiết**:
- **Hàm `parse_datetime_optimized`**:
  - Tạo Series với `pd.NaT` (Not a Time) làm giá trị mặc định
  - Duyệt qua từng format trong danh sách
  - `mask = temp_series.isna()`: Chỉ parse những giá trị chưa được convert
  - `errors='coerce'`: Chuyển lỗi thành NaT thay vì crash
- **Các format**:
  - `'%m/%d/%Y %H:%M'`: MM/DD/YYYY HH:MM (Mỹ)
  - `'%d/%m/%Y %H:%M:%S'`: DD/MM/YYYY HH:MM:SS (Việt Nam)
  - `'%Y-%m-%d %H:%M:%S'`: YYYY-MM-DD HH:MM:SS (ISO)
- **Tại sao cần**: Dữ liệu từ nhiều nguồn có format khác nhau

## **Cell 7: Hàm lấy tên tỉnh**
```python
def get_ten_tinh(tinh):
  return tinh.rsplit('-', 1)[0] if '-' in tinh else tinh
```

**Phân tích chi tiết**:
- **`rsplit('-', 1)`**: Tách từ phải sang trái, tối đa 1 lần
- **`[0]`**: Lấy phần đầu tiên (tên tỉnh)
- **Ví dụ**: "An Giang-Chau Doc" → "An Giang"
- **Tại sao dùng rsplit**: Đảm bảo chỉ tách ở dấu '-' cuối cùng

Tiếp tục với các cell tiếp theo...


[1 tool called]

Tiếp tục phân tích các cell tiếp theo:

## **Cell 8: Chuẩn hóa tên tỉnh**
```python
vnweather_df["Ten_Tinh"] = vnweather_df["province"].apply(get_ten_tinh)
```

**Phân tích chi tiết**:
- **Trước**: 78 giá trị province (có tách theo thành phố)
- **Sau**: 58 giá trị Ten_Tinh (gộp thành tỉnh)
- **Ví dụ**: "An Giang-Chau Doc" → "An Giang", "Bac Ninh-Bac Ninh" → "Bac Ninh"
- **Tại sao**: Để phân tích theo tỉnh thay vì thành phố cụ thể

**Kết quả đầu ra**:
- Giảm từ 78 → 58 tỉnh/thành phố
- Một số tỉnh có nhiều thành phố được gộp lại

## **Cell 9: Tạo đặc trưng thời gian**
```python
vnweather_df['date'] = vnweather_df['time_iso'].dt.date
vnweather_df['time'] = vnweather_df['time_iso'].dt.time
vnweather_df['hour'] = vnweather_df['time_iso'].dt.hour
vnweather_df['day'] = vnweather_df['time_iso'].dt.day
vnweather_df['month'] = vnweather_df['time_iso'].dt.month
vnweather_df['year'] = vnweather_df['time_iso'].dt.year
```

**Phân tích chi tiết**:
- **`.dt.date`**: Trích xuất ngày (không có giờ)
- **`.dt.time`**: Trích xuất giờ (không có ngày)
- **`.dt.hour`**: Trích xuất giờ (0-23)
- **`.dt.day`**: Trích xuất ngày trong tháng (1-31)
- **`.dt.month`**: Trích xuất tháng (1-12)
- **`.dt.year`**: Trích xuất năm

**Tại sao cần**: 
- Phân tích theo chu kỳ thời gian (ngày, tháng, năm)
- Tạo đặc trưng cho machine learning
- Phân tích xu hướng theo thời gian

## **Cell 10: Mapping tên tỉnh sang tiếng Việt**
```python
collections = {
    "An Giang": "An Giang",
    "Ba Ria-Vung Tau": "Bà Rịa - Vũng Tàu",
    "Bac Giang": "Bắc Giang",
    # ... nhiều mapping khác
}
vnweather_df['Ten_Tinh'] = vnweather_df['Ten_Tinh'].map(collections)
```

**Phân tích chi tiết**:
- **Dictionary mapping**: Chuyển từ tên không dấu sang có dấu
- **`.map()`**: Áp dụng mapping cho toàn bộ cột
- **Tại sao**: Để hiển thị đúng tiếng Việt trong báo cáo và visualization

## **Cell 11: Phân loại theo miền địa lý**
```python
def get_mien(tentinh):
  if tentinh in mien_bac:
    return 'Bac'
  elif tentinh in mien_trung:
    return 'Trung'
  elif tentinh in mien_nam:
    return 'Nam'

mien_bac = ['Bắc Giang', 'Bắc Kạn', ...]
mien_trung = ['Đà Nẵng', 'Hà Tĩnh', ...]
mien_nam = ['An Giang', 'Bà Rịa - Vũng Tàu', ...]

vnweather_df['Mien'] = vnweather_df['Ten_Tinh'].apply(get_mien)
```

**Phân tích chi tiết**:
- **Hàm `get_mien`**: Kiểm tra tỉnh thuộc miền nào
- **Danh sách miền**: Phân chia theo địa lý Việt Nam
  - **Miền Bắc**: 25 tỉnh (từ Bắc Giang đến Quảng Ninh)
  - **Miền Trung**: 16 tỉnh (từ Đà Nẵng đến Kon Tum)
  - **Miền Nam**: 18 tỉnh (từ An Giang đến Vĩnh Long)
- **Tại sao**: Phân tích khí hậu theo vùng địa lý

## **Cell 12: Phân loại buổi trong ngày**
```python
def get_session_of_day(time):
    seconds = time.hour * 3600 + time.minute * 60 + time.second
    if 21600 <= seconds < 43200:      # 06:00:00 - 12:00:00
        return "day"
    elif 43200 <= seconds < 64800:    # 12:00:00 - 18:00:00
        return "noon"
    elif 64800 <= seconds < 86400:    # 18:00:00 - 24:00:00
        return "evening"
    else:                             # 00:00:00 - 06:00:00
        return "night"
```

**Phân tích chi tiết**:
- **Chuyển đổi thời gian**: `hour * 3600 + minute * 60 + second` → tổng giây
- **Các khoảng thời gian**:
  - **Day**: 06:00-12:00 (21600-43200 giây)
  - **Noon**: 12:00-18:00 (43200-64800 giây)
  - **Evening**: 18:00-24:00 (64800-86400 giây)
  - **Night**: 00:00-06:00 (0-21600 giây)
- **Tại sao**: Phân tích chu kỳ ngày-đêm của thời tiết

## **Cell 13: Kiểm tra giá trị null**
```python
vnweather_df.isna().sum()
```
**Ý nghĩa**: Kiểm tra lại sau khi xử lý để đảm bảo không còn giá trị thiếu.

Tiếp tục với các cell phân tích khám phá...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 14: Xuất thống kê mô tả ra LaTeX**
```python
desc_vnweather = vnweather_df.describe()
desc_vnweather.to_latex('desc_vnweather.tex')
```
**Ý nghĩa**: Xuất bảng thống kê mô tả ra file LaTeX để sử dụng trong báo cáo học thuật.

## **Cell 15: Thống kê thời gian**
```python
desc_time = vnweather_df['time_iso'].describe()
print(desc_time)
```

**Phân tích chi tiết**:
- **Count**: 1,497,778 bản ghi (sau khi xóa trùng lặp)
- **Mean**: 2025-07-17 07:10:06 → thời điểm trung bình trong dataset
- **Min**: 2025-06-29 23:29:17 → thời điểm bắt đầu
- **Max**: 2025-08-10 02:36:00 → thời điểm kết thúc
- **25%, 50%, 75%**: Các phân vị thời gian

**Kết quả đầu ra**: Dataset kéo dài khoảng 1.5 tháng, từ cuối tháng 6 đến đầu tháng 8/2025.

## **Cell 16: Tính độ lệch chuẩn thời gian**
```python
time_series = vnweather_df['time_iso']
time_int = time_series.astype('int64')
std_int = time_int.std()
std_timedelta = pd.to_timedelta(std_int)
print("std:", std_timedelta)
```

**Phân tích chi tiết**:
- **`.astype('int64')`**: Chuyển datetime thành timestamp (nanoseconds)
- **`.std()`**: Tính độ lệch chuẩn của timestamp
- **`pd.to_timedelta(std_int)`**: Chuyển đổi lại thành timedelta để đọc được

**Kết quả**: std = 11 days 12:03:50 → độ phân tán thời gian khoảng 11.5 ngày

## **Cell 17: Đếm số lượng theo miền**
```python
mien_counts = vnweather_df['Mien'].value_counts().reset_index()
mien_counts.columns = ['Mien', 'So_luong']
print(mien_counts)
```

**Phân tích chi tiết**:
- **`.value_counts()`**: Đếm số lượng giá trị duy nhất
- **`.reset_index()`**: Chuyển Series thành DataFrame
- **`.columns = [...]`**: Đặt tên cột

**Kết quả đầu ra**:
- **Miền Bắc**: 640,793 bản ghi (42.8%)
- **Miền Nam**: 475,932 bản ghi (31.8%)
- **Miền Trung**: 381,053 bản ghi (25.4%)

**Tại sao như vậy**: Miền Bắc có nhiều tỉnh hơn và có thể có tần suất thu thập dữ liệu cao hơn.

## **Cell 18: Biểu đồ số lượng bản ghi theo ngày**
```python
records_per_day = vnweather_df.groupby('date').size()
plt.figure(figsize=(12, 5))
plt.plot(records_per_day.index, records_per_day.values, marker='o', color='teal')
```

**Phân tích chi tiết**:
- **`groupby('date').size()`**: Nhóm theo ngày và đếm số bản ghi
- **`plt.plot()`**: Vẽ đường với marker hình tròn
- **`marker='o'`**: Đánh dấu từng điểm dữ liệu
- **`color='teal'`**: Màu xanh lá

**Ý nghĩa**: Kiểm tra tính nhất quán của việc thu thập dữ liệu theo thời gian.

## **Cell 19: Biểu đồ số lượng theo buổi trong ngày**
```python
session_counts = vnweather_df['session_of_day'].value_counts().reindex(['day', 'noon', 'evening', 'night'])
sns.barplot(x=session_counts.index, y=session_counts.values, palette='crest')
```

**Phân tích chi tiết**:
- **`.reindex(['day', 'noon', 'evening', 'night'])`**: Sắp xếp theo thứ tự logic
- **`sns.barplot()`**: Vẽ biểu đồ cột với seaborn
- **`palette='crest'`**: Sử dụng bảng màu crest

**Warning**: FutureWarning về việc dùng `palette` không có `hue` → nên dùng `hue=session_counts.index, legend=False`

## **Cell 20: Kiểm tra lại thông tin DataFrame**
```python
vnweather_df.info(show_counts=True)
```

**Kết quả**: 29 cột (tăng từ 20 cột ban đầu), không còn giá trị null.

## **Cell 22: Đọc dữ liệu bản đồ**
```python
import geopandas as gpd
vn_map = gpd.read_file('/content/drive/MyDrive/Colab Notebooks/Data/diaphantinh.geojson')
```

**Phân tích chi tiết**:
- **`geopandas`**: Thư viện để xử lý dữ liệu địa lý
- **`.read_file()`**: Đọc file GeoJSON chứa thông tin hình học của các tỉnh
- **GeoJSON**: Format chuẩn để lưu trữ dữ liệu địa lý

## **Cell 23: Phân tích phân phối các đặc trưng**
```python
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle('Phân phối của các đặc trưng thời tiết chính', fontsize=18, y=0.95)

# Nhiệt độ
sns.histplot(data=vnweather_df, x='temperature', kde=True,
             bins=30, stat='density', ax=axes[0, 0], color='red')
```

**Phân tích chi tiết**:
- **`plt.subplots(2, 2)`**: Tạo 4 subplot (2×2)
- **`fig.suptitle()`**: Tiêu đề chung cho cả figure
- **`sns.histplot()`**: Vẽ histogram với đường KDE
- **`kde=True`**: Thêm đường Kernel Density Estimation
- **`bins=30`**: Chia thành 30 bin
- **`stat='density'`**: Hiển thị mật độ thay vì số lượng
- **`ax=axes[0, 0]`**: Vẽ vào subplot đầu tiên

**Đặc biệt cho mưa**:
```python
rainy_days = vnweather_df[vnweather_df['precipitation'] > 0]
sns.histplot(data=rainy_days, x='precipitation', kde=True, ...)
```
- **Lọc chỉ những ngày có mưa**: Vì phân phối mưa rất lệch (nhiều giá trị 0)
- **Tại sao**: Để thấy được phân phối thực của lượng mưa khi có mưa

Tiếp tục với các cell phân tích tiếp theo...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 24: Thống kê mô tả theo vùng miền**
```python
features = ['temperature', 'feels_like', 'humidity', 'wind_speed',
            'pressure', 'precipitation', 'visibility']
summary_stats = vnweather_df.groupby('Mien')[features].agg(['mean', 'median', 'std', 'min', 'max']).transpose()
```

**Phân tích chi tiết**:
- **`groupby('Mien')`**: Nhóm theo miền (Bắc/Trung/Nam)
- **`[features]`**: Chọn các đặc trưng thời tiết quan trọng
- **`.agg(['mean', 'median', 'std', 'min', 'max'])`**: Tính nhiều thống kê cùng lúc
- **`.transpose()`**: Chuyển vị để dễ đọc (miền làm cột, thống kê làm hàng)

**Ý nghĩa**: So sánh đặc điểm thời tiết giữa các miền địa lý.

## **Cell 25: Biểu đồ so sánh theo miền**
```python
fig, axes = plt.subplots(1, 3, figsize=(14, 4))
mean_temp_by_region = summary_stats.loc['temperature', 'mean']
mean_temp_by_region.plot(kind='bar', ax=ax, color='skyblue')
```

**Phân tích chi tiết**:
- **`plt.subplots(1, 3)`**: Tạo 3 subplot ngang
- **`summary_stats.loc['temperature', 'mean']`**: Lấy giá trị trung bình nhiệt độ theo miền
- **`.plot(kind='bar')`**: Vẽ biểu đồ cột
- **`ax.text(i, value + 0.1, f'{value:.1f}')`**: Thêm giá trị số trên đỉnh cột

**Kết quả**: So sánh nhiệt độ, độ ẩm, tốc độ gió trung bình giữa 3 miền.

## **Cell 26: Phân tích nhiệt độ theo tỉnh**
```python
province_temp = vnweather_df.groupby('Ten_Tinh')['temperature'].mean().reset_index()
top10_hot = province_temp.nlargest(10, 'temperature').sort_values('temperature')
top10_cold = province_temp.nsmallest(10, 'temperature').sort_values('temperature')
```

**Phân tích chi tiết**:
- **`groupby('Ten_Tinh')['temperature'].mean()`**: Tính nhiệt độ trung bình theo tỉnh
- **`.nlargest(10, 'temperature')`**: Lấy 10 tỉnh nóng nhất
- **`.nsmallest(10, 'temperature')`**: Lấy 10 tỉnh lạnh nhất
- **`.sort_values('temperature')`**: Sắp xếp theo nhiệt độ

**Visualization**:
```python
sns.barplot(x='temperature', y='Ten_Tinh', hue='Ten_Tinh', data=top10_hot,
           ax=axes[0], palette='YlOrRd', legend=False)
```
- **`palette='YlOrRd'`**: Bảng màu từ vàng đến đỏ (nóng)
- **`palette='YlGnBu'`**: Bảng màu từ vàng đến xanh (lạnh)
- **`legend=False`**: Không hiển thị legend vì có nhiều tỉnh

## **Cell 27: Chuẩn bị dữ liệu cho bản đồ**
```python
province_max_temp = vnweather_df.groupby('Ten_Tinh')['temperature'].max().reset_index()
corrections = {
    "Bà Rịa -Vũng Tàu": "Bà Rịa - Vũng Tàu",
    "Cần Thơn": "Cần Thơ",
    "Kien Giang": "Kiên Giang",
    "Quản Bình": "Quảng Bình"
}
vn_map["ten_tinh"] = vn_map["ten_tinh"].replace(corrections)
```

**Phân tích chi tiết**:
- **`.max()`**: Tính nhiệt độ cao nhất theo tỉnh (đỉnh điểm)
- **`corrections`**: Dictionary để sửa tên tỉnh không khớp
- **`.replace(corrections)`**: Áp dụng các sửa đổi tên

**Tại sao cần**: Để merge dữ liệu thời tiết với bản đồ địa lý.

## **Cell 28: Merge dữ liệu với bản đồ**
```python
vn_map_max_temp = vn_map.merge(
    province_max_temp,
    left_on='ten_tinh',  # Cột từ bản đồ
    right_on='Ten_Tinh', # Cột từ dữ liệu thời tiết
    how='left'           # Giữ tất cả tỉnh trên bản đồ
)
```

**Phân tích chi tiết**:
- **`left_on='ten_tinh'`**: Cột khóa từ DataFrame bên trái (bản đồ)
- **`right_on='Ten_Tinh'`**: Cột khóa từ DataFrame bên phải (nhiệt độ)
- **`how='left'`**: Left join - giữ tất cả tỉnh trên bản đồ, kể cả không có dữ liệu nhiệt độ

**Kết quả**: 63 tỉnh trên bản đồ, 58 tỉnh có dữ liệu nhiệt độ → 5 tỉnh thiếu dữ liệu.

## **Cell 29: Vẽ bản đồ Choropleth**
```python
vn_map_max_temp.plot(
    column='temperature',
    cmap='Reds',
    linewidth=0.7,
    ax=ax,
    edgecolor='0.6',
    legend=True,
    missing_kwds={
        "color": "lightgrey",
        "edgecolor": "red",
        "hatch": "///",
        "label": "Missing values",
    }
)
```

**Phân tích chi tiết**:
- **`column='temperature'`**: Cột để tô màu
- **`cmap='Reds'`**: Bảng màu đỏ (nóng)
- **`linewidth=0.7`**: Độ dày đường viền
- **`edgecolor='0.6'`**: Màu đường viền (xám)
- **`missing_kwds`**: Cách hiển thị tỉnh thiếu dữ liệu
  - **`color="lightgrey"`**: Màu xám
  - **`hatch="///"`**: Ký hiệu gạch chéo
  - **`label="Missing values"`**: Nhãn trong legend

**Thêm tên tỉnh**:
```python
for idx, row in vn_map_max_temp.iterrows():
    if not row['geometry'].is_empty:
        x, y = row['geometry'].centroid.coords[0]
        ax.text(x, y, row['ten_tinh'], fontsize=6, ha='center', va='center')
```
- **`.centroid.coords[0]`**: Tọa độ trung tâm của hình địa lý
- **`ax.text()`**: Thêm text vào bản đồ
- **`fontsize=6`**: Font nhỏ để không che khuất

## **Cell 30: Phân tích độ ẩm theo tỉnh**
```python
province_humidity = vnweather_df.groupby('Ten_Tinh')['humidity'].mean().reset_index()
top10_humid = province_humidity.nlargest(10, 'humidity').sort_values('humidity')
top10_dry = province_humidity.nsmallest(10, 'humidity').sort_values('humidity')
```

**Tương tự như Cell 26** nhưng cho độ ẩm:
- **Top 10 ẩm ướt nhất**: Tỉnh có độ ẩm cao nhất
- **Top 10 khô nhất**: Tỉnh có độ ẩm thấp nhất

**Ý nghĩa**: Phân tích đặc điểm độ ẩm theo địa lý, giúp hiểu khí hậu từng vùng.

Tiếp tục với các cell phân tích mối quan hệ và phân cụm...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 31: Phân tích biên độ nhiệt**
```python
province_temp_range = vnweather_df.groupby('Ten_Tinh').agg(
    temp_range=('temperature', lambda x: x.max() - x.min())
).reset_index()
```

**Phân tích chi tiết**:
- **`.agg(temp_range=('temperature', lambda x: x.max() - x.min()))`**: 
  - Tạo cột mới `temp_range` 
  - Tính bằng `max - min` của nhiệt độ trong mỗi tỉnh
- **`lambda x: x.max() - x.min()`**: Hàm lambda để tính biên độ nhiệt
- **`.nlargest(10, 'temp_range')`**: Top 10 tỉnh có biên độ nhiệt lớn nhất
- **`.nsmallest(10, 'temp_range')`**: Top 10 tỉnh có biên độ nhiệt nhỏ nhất

**Ý nghĩa**: Biên độ nhiệt phản ánh sự dao động nhiệt độ trong ngày, liên quan đến địa hình và khí hậu.

## **Cell 32: Scatter plot đa chiều**
```python
province_metrics = province_temp.merge(province_humidity, on='Ten_Tinh')
province_metrics = province_metrics.merge(province_temp_range, on='Ten_Tinh')

scatter = plt.scatter(
    province_metrics['temperature'],      # Trục X
    province_metrics['humidity'],         # Trục Y
    s=province_metrics['temp_range']*8,   # Kích thước điểm
    alpha=0.7,                            # Độ trong suốt
    c=province_metrics['temp_range'],     # Màu sắc
    cmap='viridis'                        # Bảng màu
)
```

**Phân tích chi tiết**:
- **Merge 3 DataFrame**: Nhiệt độ, độ ẩm, biên độ nhiệt theo tỉnh
- **4 chiều visualization**:
  - **X**: Nhiệt độ trung bình
  - **Y**: Độ ẩm trung bình  
  - **Size**: Biên độ nhiệt × 8 (nhân 8 để điểm đủ lớn)
  - **Color**: Biên độ nhiệt (viridis: tím→vàng)
- **`alpha=0.7`**: Độ trong suốt để thấy điểm chồng lấp
- **Annotation**: Thêm tên top 5 tỉnh có biên độ lớn nhất

**Ý nghĩa**: Hiển thị mối quan hệ phức tạp giữa 3 đặc trưng thời tiết.

## **Cell 33: Phân tích theo giờ trong ngày**
```python
df_temp = vnweather_df.copy()
df_temp['hour_only'] = df_temp['time_iso'].dt.hour
hourly_avg_temp = df_temp.groupby('hour_only')['temperature'].mean().reset_index()
sns.lineplot(data=hourly_avg_temp, x='hour_only', y='temperature', marker='o')
```

**Phân tích chi tiết**:
- **`.dt.hour`**: Trích xuất giờ từ datetime
- **`groupby('hour_only')['temperature'].mean()`**: Tính nhiệt độ trung bình theo giờ
- **`sns.lineplot()`**: Vẽ đường với marker hình tròn
- **`plt.xticks(range(0, 24))`**: Hiển thị tất cả giờ từ 0-23

**Kết quả**: Đường cong nhiệt độ theo giờ cho thấy:
- Thấp nhất: 4-6h sáng
- Cao nhất: 13-15h chiều
- Chu kỳ ngày-đêm rõ ràng

## **Cell 34: Boxplot theo giờ**
```python
sns.boxplot(data=df_temp, x='hour_only', y='temperature')
```

**Phân tích chi tiết**:
- **Boxplot**: Hiển thị phân phối nhiệt độ theo giờ
- **Quartiles**: Q1, Q2 (median), Q3
- **Whiskers**: 1.5×IQR từ quartiles
- **Outliers**: Điểm ngoại lai

**Ý nghĩa**: Thấy được độ phân tán và outliers của nhiệt độ theo từng giờ.

## **Cell 35: Ma trận tương quan**
```python
weather_features = ['temperature', 'feels_like', 'humidity', 'wind_speed',
                   'pressure', 'precipitation', 'visibility', 'cloudcover']
correlation_matrix = vnweather_df[weather_features].corr()

mask = np.triu(np.ones_like(correlation_matrix, dtype=bool))
sns.heatmap(correlation_matrix, mask=mask, annot=True, cmap='coolwarm',
            fmt=".2f", linewidths=0.5, cbar_kws={"shrink": .8})
```

**Phân tích chi tiết**:
- **`.corr()`**: Tính ma trận tương quan Pearson
- **`mask = np.triu(...)`**: Tạo mask tam giác trên để chỉ hiển thị nửa dưới
- **`annot=True`**: Hiển thị giá trị tương quan trên heatmap
- **`fmt=".2f"`**: Format 2 chữ số thập phân
- **`cmap='coolwarm'`**: Màu đỏ (dương) → trắng (0) → xanh (âm)
- **`linewidths=0.5`**: Độ dày đường kẻ giữa các ô
- **`cbar_kws={"shrink": .8}`**: Thu nhỏ colorbar

**Kết quả mong đợi**:
- **Temperature ↔ Feels_like**: Tương quan cao (~0.95+)
- **Temperature ↔ Humidity**: Tương quan âm (~-0.3 đến -0.5)
- **Pressure ↔ Temperature**: Tương quan âm nhẹ
- **Visibility ↔ Cloudcover**: Tương quan âm

## **Cell 36: Scatter plot theo miền**
```python
sns.scatterplot(data=vnweather_df, x='temperature', y='humidity',
                hue='Mien', palette='Set1', alpha=0.6, s=30)
plt.legend(title='Miền', bbox_to_anchor=(1.05, 1), loc='upper left')
```

**Phân tích chi tiết**:
- **`hue='Mien'`**: Màu sắc theo miền (Bắc/Trung/Nam)
- **`palette='Set1'`**: Bảng màu phân biệt rõ ràng
- **`alpha=0.6`**: Độ trong suốt để thấy điểm chồng lấp
- **`s=30`**: Kích thước điểm
- **`bbox_to_anchor=(1.05, 1)`**: Đặt legend bên ngoài plot

**Ý nghĩa**: Thấy được cụm điểm theo miền, phản ánh đặc điểm khí hậu từng vùng.

Tiếp tục với các cell phân cụm và phát hiện bất thường...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 37: Biến động theo giờ trong ngày**
```python
hour_stats = vnweather_df.groupby('hour')[weather_features].mean()
fig, axes = plt.subplots(2, 3, figsize=(15, 10))

hours = range(24)
hour_label = [f'{hour:02d}:00' for hour in hours]

# Vẽ từng đặc trưng
axes[0,0].plot(hours, hour_stats['temperature'], marker='o', linewidth=2)
axes[0,0].set_xticks(hours)
axes[0,0].set_xticklabels(hour_label, rotation=45)
```

**Phân tích chi tiết**:
- **`groupby('hour')[weather_features].mean()`**: Tính trung bình các đặc trưng theo giờ
- **`plt.subplots(2, 3)`**: Tạo 6 subplot (2×3)
- **`hour_label = [f'{hour:02d}:00' for hour in hours]`**: Tạo nhãn giờ dạng "00:00", "01:00",...
- **`set_xticks(hours)`**: Đặt tick cho tất cả 24 giờ
- **`rotation=45`**: Xoay nhãn 45 độ để không chồng lấp

**Kết quả mong đợi**:
- **Nhiệt độ**: Đường cong hình sin, thấp nhất 4-6h, cao nhất 13-15h
- **Độ ẩm**: Ngược với nhiệt độ, cao nhất đêm/sáng
- **Gió**: Mạnh hơn vào chiều/tối
- **Áp suất**: Dao động nhẹ theo giờ
- **Mưa**: Tập trung chiều/tối (mưa dông)
- **Tầm nhìn**: Thấp hơn khi có mưa/sương mù

## **Cell 38: Chuẩn bị dữ liệu phân cụm**
```python
province_weather = vnweather_df.groupby('Ten_Tinh').agg({
    'temperature': ['mean', 'std', 'min', 'max'],
    'humidity': ['mean', 'std'],
    'wind_speed': ['mean', 'std'],
    'pressure': ['mean', 'std'],
    'precipitation': ['mean', 'sum'],
    'visibility': ['mean', 'std']
}).round(2)

province_weather.columns = ['_'.join(col).strip() for col in province_weather.columns.values]
```

**Phân tích chi tiết**:
- **`.agg()`**: Tính nhiều thống kê cho mỗi đặc trưng:
  - **Temperature**: mean, std, min, max (4 đặc trưng)
  - **Humidity**: mean, std (2 đặc trưng)
  - **Wind_speed**: mean, std (2 đặc trưng)
  - **Pressure**: mean, std (2 đặc trưng)
  - **Precipitation**: mean, sum (2 đặc trưng)
  - **Visibility**: mean, std (2 đặc trưng)
- **`.round(2)`**: Làm tròn 2 chữ số thập phân
- **`'_'.join(col).strip()`**: Chuyển MultiIndex thành tên cột đơn
  - Ví dụ: `('temperature', 'mean')` → `'temperature_mean'`

**Kết quả**: 58 tỉnh × 15 đặc trưng (bỏ cột Ten_Tinh)

## **Cell 39: Tìm số cụm tối ưu**
```python
features_for_clustering = province_weather.columns[1:]  # Bỏ cột Ten_Tinh
scaler = StandardScaler()
province_scaled = scaler.fit_transform(province_weather[features_for_clustering])

sse = []
silhouette_scores = []
k_range = range(2, 11)

for k in k_range:
    kmeans = KMeans(n_clusters=k, random_state=42, n_init=10)
    kmeans.fit(province_scaled)
    sse.append(kmeans.inertia_)
    
    if k > 1:
        score = silhouette_score(province_scaled, kmeans.labels_)
        silhouette_scores.append(score)
```

**Phân tích chi tiết**:
- **`StandardScaler()`**: Chuẩn hóa về mean=0, std=1
- **Tại sao chuẩn hóa**: Các đặc trưng có thang đo khác nhau (nhiệt độ °C, áp suất hPa, mưa mm)
- **`k_range = range(2, 11)`**: Thử k từ 2 đến 10
- **`n_init=10`**: Chạy 10 lần với centroid khác nhau, chọn kết quả tốt nhất
- **`kmeans.inertia_`**: Tổng bình phương khoảng cách từ điểm đến centroid (SSE)
- **`silhouette_score()`**: Đo chất lượng phân cụm (-1 đến 1, càng cao càng tốt)

**Elbow Method**: Tìm điểm "khuỷu tay" trong đồ thị SSE vs k
**Silhouette Method**: Chọn k có silhouette score cao nhất

## **Cell 40: Áp dụng K-Means**
```python
kmeans = KMeans(n_clusters=optimal_k, random_state=42, n_init=10)
province_weather['Cluster_KMeans'] = kmeans.fit_predict(province_scaled)

silhouette_kmeans = silhouette_score(province_scaled, province_weather['Cluster_KMeans'])
cluster_analysis = province_weather.groupby('Cluster_KMeans')[features_for_clustering].mean()
```

**Phân tích chi tiết**:
- **`fit_predict()`**: Huấn luyện và dự đoán cụm trong một lần
- **`silhouette_score()`**: Đánh giá chất lượng phân cụm
- **`groupby('Cluster_KMeans').mean()`**: Tính đặc điểm trung bình của từng cụm

**Kết quả**: 
- Silhouette score ~0.392 (tạm ổn, >0.3)
- 3 cụm với đặc điểm khác biệt:
  - **Cụm 0**: Nhiều tỉnh Nam/duyên hải (nóng, ẩm cao)
  - **Cụm 1**: Nhiều tỉnh Bắc/Bắc Trung Bộ (mát hơn)
  - **Cụm 2**: Vùng núi Tây Nguyên/Bắc bộ cao (đặc trưng riêng)

Tiếp tục với các cell phân cụm khác và phát hiện bất thường...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 41: Hierarchical Clustering**
```python
linked = linkage(province_scaled, 'ward')
dendrogram(linked,
          orientation='top',
          labels=province_weather['Ten_Tinh'].values,
          distance_sort='descending',
          show_leaf_counts=True,
          leaf_rotation=90,
          leaf_font_size=8)

province_weather['Cluster_Hierarchical'] = fcluster(linked, optimal_k, criterion='maxclust')
```

**Phân tích chi tiết**:
- **`linkage(province_scaled, 'ward')`**: 
  - Tạo ma trận linkage từ dữ liệu đã chuẩn hóa
  - **Ward linkage**: Tối thiểu hóa tổng phương sai trong cụm
  - Phù hợp với dữ liệu có cụm hình cầu
- **`dendrogram()`**:
  - **`orientation='top'`**: Dendrogram từ trên xuống
  - **`labels=province_weather['Ten_Tinh'].values`**: Hiển thị tên tỉnh
  - **`distance_sort='descending'`**: Sắp xếp khoảng cách giảm dần
  - **`show_leaf_counts=True`**: Hiển thị số lượng leaf
  - **`leaf_rotation=90`**: Xoay tên tỉnh 90 độ
  - **`leaf_font_size=8`**: Font nhỏ để không chồng lấp
- **`fcluster(linked, optimal_k, criterion='maxclust')`**: Cắt dendrogram thành k cụm

**Kết quả**: Silhouette score 0.375 (thấp hơn K-Means 0.392)

## **Cell 42: DBSCAN Clustering**
```python
dbscan = DBSCAN(eps=2.5, min_samples=3, metric='euclidean')
province_weather['Cluster_DBSCAN'] = dbscan.fit_predict(province_scaled)

n_clusters_dbscan = len(set(province_weather['Cluster_DBSCAN'])) - (1 if -1 in province_weather['Cluster_DBSCAN'] else 0)
n_noise = list(province_weather['Cluster_DBSCAN']).count(-1)
```

**Phân tích chi tiết**:
- **`eps=2.5`**: Bán kính lân cận (khoảng cách tối đa giữa 2 điểm trong cùng cụm)
- **`min_samples=3`**: Số điểm tối thiểu trong eps-neighborhood để tạo cụm
- **`metric='euclidean'`**: Khoảng cách Euclid
- **`-1`**: Nhãn cho noise points (điểm không thuộc cụm nào)
- **Tính số cụm**: Loại trừ noise (-1) khỏi đếm cụm
- **Tính số noise**: Đếm số điểm có nhãn -1

**Kết quả**:
- 3 cụm, 7 noise points
- Silhouette score -0.176 (rất kém, âm!)
- Noise: Gia Lai, Kiên Giang, Kon Tum, Quảng Ngãi, Quảng Ninh, Đăk Lăk, Đăk Nông

**Tại sao DBSCAN kém**:
1. **Tham số không tối ưu**: `eps=2.5` có thể không phù hợp với không gian đặc trưng
2. **Dữ liệu không phù hợp**: DBSCAN giả định cụm có mật độ đồng đều, nhưng dữ liệu tỉnh có thể có cụm với mật độ khác nhau
3. **Khoảng cách trong không gian đa chiều**: Sau chuẩn hóa, khoảng cách có thể bị "curse of dimensionality"

## **Cell 43: So sánh các phương pháp**
```python
comparison_data = {
    'Phương pháp': ['K-Means', 'Hierarchical', 'DBSCAN'],
    'Số cụm': [optimal_k, optimal_k, n_clusters_dbscan],
    'Silhouette Score': [silhouette_kmeans, silhouette_hierarchical,
                        silhouette_dbscan if silhouette_dbscan else 'N/A'],
    'Điểm mạnh': [...],
    'Điểm yếu': [...]
}
```

**Phân tích kết quả**:
- **K-Means**: Silhouette 0.392 (tốt nhất)
- **Hierarchical**: Silhouette 0.375 (tốt)
- **DBSCAN**: Silhouette -0.176 (kém)

**Visualization**:
```python
bars = plt.bar(methods, scores, color=colors, alpha=0.7)
plt.ylim(0, max(scores) * 1.1)
```

**Kết luận**: K-Means phù hợp nhất với dữ liệu này.

Tiếp tục với các cell phát hiện bất thường...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 44: Trực quan hóa phân cụm với PCA**
```python
pca = PCA(n_components=2, random_state=42)
province_pca = pca.fit_transform(province_scaled)

viz_df = pd.DataFrame({
    'PC1': province_pca[:, 0],
    'PC2': province_pca[:, 1],
    'Tinh': province_weather['Ten_Tinh'],
    'KMeans': province_weather['Cluster_KMeans'],
    'Hierarchical': province_weather['Cluster_Hierarchical'],
    'DBSCAN': province_weather['Cluster_DBSCAN']
})
```

**Phân tích chi tiết**:
- **`PCA(n_components=2)`**: Giảm chiều từ 15D xuống 2D để vẽ được
- **`random_state=42`**: Đảm bảo kết quả reproducible
- **`fit_transform()`**: Huấn luyện PCA và transform dữ liệu
- **Tạo DataFrame**: Kết hợp PC1, PC2 với nhãn cụm từ 3 phương pháp

**Visualization**:
```python
fig, axes = plt.subplots(1, 3, figsize=(18, 6))
scatter1 = axes[0].scatter(viz_df['PC1'], viz_df['PC2'], c=viz_df['KMeans'],
                          cmap='viridis', s=50, alpha=0.7)
plt.colorbar(scatter1, ax=axes[0], label='Cluster')
```

**Ý nghĩa**: So sánh trực quan kết quả 3 phương pháp phân cụm trong không gian 2D.

## **Cell 46: Phát hiện bất thường bằng IQR**
```python
def detect_anomalies_iqr(df, column, multiplier=1.5):
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - multiplier * IQR
    upper_bound = Q3 + multiplier * IQR
    
    outliers = df[(df[column] < lower_bound) | (df[column] > upper_bound)]
    return outliers, lower_bound, upper_bound
```

**Phân tích chi tiết**:
- **`quantile(0.25)`**: Tứ phân vị thứ nhất (Q1)
- **`quantile(0.75)`**: Tứ phân vị thứ ba (Q3)
- **`IQR = Q3 - Q1`**: Khoảng tứ phân vị
- **`multiplier=1.5`**: Hệ số chuẩn trong thống kê (Tukey's rule)
- **Ngưỡng outlier**: `[Q1-1.5*IQR, Q3+1.5*IQR]`

**Tại sao multiplier=1.5**:
- Quy tắc Tukey: outlier nằm ngoài 1.5×IQR từ quartiles
- Cân bằng giữa phát hiện outlier và tránh false positive
- Phù hợp với phân phối chuẩn (99.3% dữ liệu trong khoảng này)

**Kết quả phân tích**:
- **Temperature**: 2,892 outliers (0.19%) - hợp lý, nhiệt độ cực đoan
- **Humidity**: 2,057 outliers (0.14%) - hợp lý, độ ẩm cực đoan  
- **Wind_speed**: 25,901 outliers (1.73%) - nhiều hơn, gió có thể có burst
- **Pressure**: 15,741 outliers (1.05%) - áp suất dao động theo thời tiết
- **Precipitation**: 231,510 outliers (15.46%) - **VẤN ĐỀ LỚN!**

**Vấn đề với Precipitation**:
```python
precipitation:
  ├─ Outliers: 231510 (15.46%)
  ├─ Khoảng bình thường: [0.00, 0.00]
  └─ Khoảng outlier: < 0.00 hoặc > 0.00
```

**Tại sao**: 
- Q1 = Q3 = 0 (median cũng = 0)
- IQR = 0 - 0 = 0
- Ngưỡng = [0-1.5×0, 0+1.5×0] = [0, 0]
- **Mọi giá trị > 0 đều bị coi là outlier!**

**Giải pháp**:
1. **Chỉ áp dụng IQR cho phần dương**:
```python
positive_precip = vnweather_df[vnweather_df['precipitation'] > 0]['precipitation']
Q1_pos = positive_precip.quantile(0.25)
Q3_pos = positive_precip.quantile(0.75)
IQR_pos = Q3_pos - Q1_pos
```

2. **Sử dụng log transform**:
```python
vnweather_df['precip_log'] = np.log1p(vnweather_df['precipitation'])
# Áp dụng IQR trên precip_log
```

3. **Ngưỡng domain**:
```python
# Chỉ coi outlier khi > p99 của phần dương
threshold = vnweather_df[vnweather_df['precipitation'] > 0]['precipitation'].quantile(0.99)
```

**Top outliers**:
- **Temperature**: Quảng Ngãi 39.47°C (cực nóng)
- **Humidity**: Bình Định 38% (cực khô)
- **Wind_speed**: Quảng Ninh 17.30 m/s (gió mạnh)

Tiếp tục với Isolation Forest và LOF...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 47: Trực quan hóa outliers IQR**
```python
fig, axes = plt.subplots(2, 3, figsize=(18, 12))
for i, feature in enumerate(weather_features_anomaly):
    row = i // 3
    col = i % 3
    ax = axes[row, col]
    
    vnweather_df.boxplot(column=feature, ax=ax)
    ax.text(0.02, 0.98, f'Outliers: {outlier_count} ({outlier_pct:.1f}%)',
            transform=ax.transAxes, verticalalignment='top',
            bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.8))
```

**Phân tích chi tiết**:
- **`plt.subplots(2, 3)`**: Tạo 6 subplot (2×3) cho 5 features
- **`i // 3`**: Hàng (0 hoặc 1)
- **`i % 3`**: Cột (0, 1, hoặc 2)
- **`vnweather_df.boxplot(column=feature, ax=ax)`**: Vẽ boxplot cho từng feature
- **`ax.text()`**: Thêm thông tin outliers vào góc trên trái
- **`transform=ax.transAxes`**: Tọa độ relative (0-1)
- **`bbox=dict(...)`**: Tạo khung màu wheat cho text

**Phân tích outliers theo tỉnh**:
```python
outlier_records = vnweather_df.loc[list(total_outliers_iqr)]
outliers_by_province = outlier_records['Ten_Tinh'].value_counts().head(10)
```

**Kết quả**: Top tỉnh có nhiều outliers:
1. **Quảng Ninh**: 17,443 outliers (22.9%) - có thể do vị trí địa lý đặc biệt
2. **Bình Dương**: 10,408 outliers (18.3%) - khu công nghiệp, ô nhiễm
3. **Thái Nguyên**: 9,176 outliers (24.1%) - cao nhất tỷ lệ

## **Cell 48: Isolation Forest**
```python
features_if = ['temperature', 'humidity', 'wind_speed', 'pressure', 'precipitation', 'visibility']
data_if = vnweather_df[features_if + ['Ten_Tinh', 'time_iso']].dropna()

scaler_if = StandardScaler()
data_if_scaled = scaler_if.fit_transform(data_if[features_if])

isolation_forest = IsolationForest(
    n_estimators=100,        # Số cây trong forest
    contamination=0.05,      # 5% outliers
    random_state=42,
    n_jobs=-1               # Sử dụng tất cả CPU cores
)

predictions_if = isolation_forest.fit_predict(data_if_scaled)
anomaly_scores_if = isolation_forest.decision_function(data_if_scaled)
```

**Phân tích chi tiết**:
- **`features_if`**: 6 đặc trưng số quan trọng
- **`dropna()`**: Loại bỏ missing values
- **`StandardScaler()`**: Chuẩn hóa để các feature có cùng thang đo
- **`n_estimators=100`**: 100 cây isolation tree
- **`contamination=0.05`**: Ước tính 5% dữ liệu là outliers
- **`n_jobs=-1`**: Sử dụng tất cả CPU cores để tăng tốc
- **`fit_predict()`**: Trả về -1 (outlier) hoặc 1 (normal)
- **`decision_function()`**: Trả về anomaly score (càng thấp càng bất thường)

**Cơ chế Isolation Forest**:
1. **Tạo random trees**: Mỗi tree chọn random feature và split point
2. **Isolation**: Điểm outlier dễ bị tách ra sớm (độ sâu thấp)
3. **Anomaly score**: Dựa trên độ sâu trung bình qua tất cả trees
4. **Threshold**: Dựa trên contamination rate

**Kết quả**:
- **74,878 outliers (5.00%)**: Đúng contamination rate
- **Score range**: [-0.248, 0.195]
- **Top outlier**: Ninh Bình với score -0.248
  - Temp: 23.9°C, Humidity: 98%, Wind: 9.9m/s
  - **Phân tích**: Nhiệt độ thấp + độ ẩm rất cao + gió mạnh = tổ hợp bất thường

**Top tỉnh có nhiều outliers**:
1. **Vĩnh Phúc**: 4,635 outliers (12.2%)
2. **Quảng Ninh**: 4,424 outliers (5.8%)
3. **Đăk Nông**: 4,052 outliers (21.2%)

**So sánh với IQR**:
- **IQR**: Phát hiện outliers đơn biến (từng feature riêng lẻ)
- **Isolation Forest**: Phát hiện outliers đa biến (tổ hợp features bất thường)
- **Ví dụ**: Ninh Bình có thể không outlier theo từng feature riêng, nhưng tổ hợp (temp thấp + humidity cao + wind mạnh) là bất thường

Tiếp tục với LOF và so sánh các phương pháp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 49: Local Outlier Factor (LOF)**
```python
lof = LocalOutlierFactor(
    n_neighbors=20,          # Số lân cận để tính mật độ
    contamination=0.05,      # 5% outliers
    novelty=False           # False vì đang phân tích dữ liệu training
)

predictions_lof = lof.fit_predict(data_if_scaled)
anomaly_scores_lof = lof.negative_outlier_factor_
```

**Phân tích chi tiết**:
- **`n_neighbors=20`**: So sánh với 20 điểm lân cận gần nhất
- **`contamination=0.05`**: Ước tính 5% outliers
- **`novelty=False`**: Đang phân tích dữ liệu training (không phải prediction)
- **`negative_outlier_factor_`**: LOF score (càng âm càng bất thường)

**Cơ chế LOF**:
1. **Tính khoảng cách**: Từ điểm đến k lân cận gần nhất
2. **Reachability distance**: `max(k-distance(neighbor), distance(point, neighbor))`
3. **Local reachability density**: `1 / (mean reachability distance)`
4. **LOF score**: `mean(lrd(neighbors)) / lrd(point)`
5. **Interpretation**: 
   - LOF ≈ 1: Bình thường
   - LOF > 1: Outlier (mật độ thấp hơn lân cận)
   - LOF < 1: Inlier (mật độ cao hơn lân cận)

**Kết quả**:
- **74,878 outliers (5.00%)**: Đúng contamination rate
- **Score range**: [-6,241,559,640.365, -0.829] - **VẤN ĐỀ LỚN!**

**Vấn đề với LOF Score**:
- **Score âm rất lớn**: Có thể do:
  1. **Numerical instability**: Tính toán khoảng cách trong không gian đa chiều
  2. **Duplicate points**: Cùng giá trị features → khoảng cách = 0
  3. **Scale issues**: Mặc dù đã chuẩn hóa nhưng vẫn có vấn đề

**Top outliers**:
1. **An Giang**: Score -6,241,559,640.365
   - Temp: 34.6°C, Humidity: 46%, Wind: 7.0m/s
   - **Phân tích**: Nóng + khô + gió mạnh = tổ hợp bất thường
2. **Bà Rịa - Vũng Tàu**: Score -5,956,275,189.590
   - Temp: 27.5°C, Humidity: 81%, Wind: 9.0m/s
   - **Phân tích**: Mát + ẩm + gió mạnh = tổ hợp bất thường

**Top tỉnh có nhiều outliers**:
1. **Quảng Ninh**: 4,439 outliers (5.8%)
2. **TP.HCM**: 3,438 outliers (17.9%) - cao nhất tỷ lệ
3. **Bình Dương**: 2,994 outliers (5.3%)

## **Cell 50: So sánh chi tiết các phương pháp**
```python
comparison_anomaly = {
    'Phương pháp': ['IQR', 'Isolation Forest', 'Local Outlier Factor'],
    'Số outliers': [
        total_unique_outliers_iqr,    # 260,978
        len(outliers_if),              # 74,878
        len(outliers_lof)              # 74,878
    ],
    'Tỷ lệ outliers (%)': [
        17.42%,    # IQR
        5.00%,     # IF
        5.00%      # LOF
    ],
    'Loại phát hiện': [
        'Đơn biến (từng feature)',
        'Đa biến (tổng hợp)',
        'Đa biến (mật độ cục bộ)'
    ],
    'Thời gian tính toán': [
        'Rất nhanh O(n)',
        'Trung bình O(n log n)',
        'Chậm O(n²)'
    ]
}
```

**Phân tích so sánh**:

### **IQR (Interquartile Range)**
- **Số outliers**: 260,978 (17.42%)
- **Ưu điểm**: 
  - Đơn giản, dễ hiểu
  - Phát hiện outliers cực trị rõ ràng
  - Tính toán nhanh O(n)
- **Nhược điểm**: 
  - Chỉ phân tích từng biến riêng lẻ
  - Bỏ sót outliers đa biến
  - Vấn đề với phân phối lệch (như precipitation)

### **Isolation Forest**
- **Số outliers**: 74,878 (5.00%)
- **Ưu điểm**: 
  - Hiệu quả với dữ liệu đa chiều
  - Ít tham số cần tinh chỉnh
  - Tính toán nhanh O(n log n)
- **Nhược điểm**: 
  - Giả định outliers ít và khác biệt
  - Có thể bỏ sót outliers tinh vi

### **Local Outlier Factor**
- **Số outliers**: 74,878 (5.00%)
- **Ưu điểm**: 
  - Phát hiện outliers cục bộ
  - Robust với cluster có mật độ khác nhau
  - Phù hợp với dữ liệu có cấu trúc phức tạp
- **Nhược điểm**: 
  - Chậm với dữ liệu lớn O(n²)
  - Nhạy cảm với tham số k (n_neighbors)
  - Có vấn đề numerical stability

**Visualization**:
```python
bars1 = axes[0].bar(methods, outlier_counts,
                   color=['skyblue', 'lightgreen', 'salmon'], alpha=0.7)
bars2 = axes[1].bar(methods, outlier_percentages,
                   color=['skyblue', 'lightgreen', 'salmon'], alpha=0.7)
```

**Kết luận**:
- **IQR**: Phát hiện nhiều outliers nhất nhưng có thể có false positive
- **IF & LOF**: Phát hiện cùng số lượng outliers (5%) nhưng khác nhau về loại outliers
- **Nên kết hợp**: Dùng IQR cho outliers cực trị, IF/LOF cho outliers đa biến

Tiếp tục với các cell dự báo và luật kết hợp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 51: Trực quan hóa kết quả phát hiện bất thường**
```python
pca_anomaly = PCA(n_components=2, random_state=42)
data_pca_anomaly = pca_anomaly.fit_transform(data_if_scaled)

print(f"PCA Explained Variance Ratio: {pca_anomaly.explained_variance_ratio_}")
print(f"Total Variance Explained: {pca_anomaly.explained_variance_ratio_.sum():.3f}")
```

**Phân tích chi tiết**:
- **PCA**: Giảm chiều từ 6D xuống 2D để vẽ được
- **Explained Variance Ratio**: [0.374, 0.211]
- **Total Variance Explained**: 0.585 (58.5%)
- **Ý nghĩa**: 2 thành phần chính giải thích được 58.5% biến thiên của dữ liệu

**Visualization**:
```python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))

# Isolation Forest - Classification
normal_if_viz = viz_anomaly_df[viz_anomaly_df['IsolationForest'] == 1]
outliers_if_viz = viz_anomaly_df[viz_anomaly_df['IsolationForest'] == -1]

axes[0,0].scatter(normal_if_viz['PC1'], normal_if_viz['PC2'],
                 c='blue', alpha=0.6, s=20, label=f'Normal ({len(normal_if_viz)})')
axes[0,0].scatter(outliers_if_viz['PC1'], outliers_if_viz['PC2'],
                 c='red', alpha=0.8, s=40, marker='x', label=f'Outlier ({len(outliers_if_viz)})')
```

**Phân tích chi tiết**:
- **4 subplot**: 2×2 để so sánh IF và LOF
- **Classification plots**: Hiển thị normal (blue) vs outlier (red, marker='x')
- **Score plots**: Heatmap theo anomaly score với colorbar
- **`alpha=0.6`**: Độ trong suốt để thấy điểm chồng lấp
- **`s=20`**: Kích thước điểm normal
- **`s=40`**: Kích thước điểm outlier (lớn hơn để nổi bật)

## **Cell 52: Phân tích sâu về outliers**
```python
if_outlier_indices = set(outliers_if.index)
lof_outlier_indices = set(outliers_lof.index)
iqr_outlier_indices = total_outliers_iqr

common_if_lof = if_outlier_indices.intersection(lof_outlier_indices)
common_all = if_outlier_indices.intersection(lof_outlier_indices).intersection(iqr_outlier_indices)
```

**Phân tích chi tiết**:
- **`set()`**: Chuyển index thành set để dùng phép toán tập hợp
- **`.intersection()`**: Tìm giao của các tập hợp
- **Kết quả giao nhau**:
  - **IF ∩ LOF**: 1,231 outliers (cả 2 phương pháp đa biến đều phát hiện)
  - **IF ∩ IQR**: 50,524 outliers (IF và IQR)
  - **LOF ∩ IQR**: 4,823 outliers (LOF và IQR)
  - **IF ∩ LOF ∩ IQR**: 287 outliers (cả 3 phương pháp)

**Ý nghĩa**:
- **287 outliers**: Được cả 3 phương pháp phát hiện → **rất đáng tin cậy**
- **1,231 outliers**: Được cả IF và LOF phát hiện → **outliers đa biến mạnh**
- **50,524 outliers**: Được IF và IQR phát hiện → **outliers cực trị + đa biến**

**Phân tích theo thời gian**:
```python
outliers_if['month'] = pd.to_datetime(outliers_if['time_iso']).dt.month
outliers_if['hour'] = pd.to_datetime(outliers_if['time_iso']).dt.hour

monthly_outliers = outliers_if['month'].value_counts().sort_index()
hourly_outliers = outliers_if['hour'].value_counts().sort_index()
```

**Kết quả**:
- **Tháng 7**: 64,748 outliers (nhiều nhất) - có thể do mùa mưa, thời tiết cực đoan
- **Tháng 6**: 2,697 outliers
- **Tháng 8**: 7,433 outliers
- **Giờ 0h**: 2,169 outliers (nhiều nhất) - có thể do sương mù, nhiệt độ cực thấp

**Visualization**:
```python
monthly_outliers.plot(kind='bar', ax=axes[0], color='lightcoral', alpha=0.7)
hourly_outliers.plot(kind='bar', ax=axes[1], color='lightsalmon', alpha=0.7)
```

## **Cell 53: Chuẩn bị dữ liệu cho dự báo**
```python
weather_main_label = vnweather_df['weather_main'].unique()
```

**Phân tích chi tiết**:
- **`.unique()`**: Lấy danh sách các giá trị duy nhất trong cột weather_main
- **Ý nghĩa**: Xác định số lớp và tên lớp cho bài toán phân loại

**Kết quả mong đợi**: ['Clouds', 'Clear', 'Rain', 'Thunderstorm', 'Mist', 'Smoke']

**Tại sao chọn weather_main**:
- **Categorical target**: Dễ hiểu và có ý nghĩa thực tế
- **Balanced enough**: Không quá mất cân bằng như weather_code
- **Actionable**: Có thể dùng để cảnh báo thời tiết

Tiếp tục với các cell dự báo và luật kết hợp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 53: Chuẩn bị dữ liệu cho dự báo**
```python
weather_main_label = vnweather_df['weather_main'].unique()
forecast_city = 'Cần Thơ'
city_data = vnweather_df[vnweather_df['Ten_Tinh'] == forecast_city].copy()
```

**Phân tích chi tiết**:
- **6 lớp weather_main**: ['Clouds', 'Clear', 'Rain', 'Thunderstorm', 'Mist', 'Smoke']
- **Chọn Cần Thơ**: Thành phố lớn, có đủ dữ liệu đa dạng
- **19,207 bản ghi**: Đủ lớn để training và testing
- **Thời gian**: 2025-06-29 → 2025-08-10 (1.5 tháng)

**Phân phối lớp**:
- **Clouds**: 15,429 (80.3%) - **Lớp đa số**
- **Rain**: 2,069 (10.8%)
- **Clear**: 1,494 (7.8%)
- **Thunderstorm**: 129 (0.7%) - **Lớp thiểu số**
- **Mist**: 86 (0.4%) - **Lớp thiểu số**
- **Smoke**: 0 (không có trong Cần Thơ)

**Vấn đề mất cân bằng**: Clouds chiếm 80.3%, Thunderstorm và Mist chỉ có 0.7% và 0.4%.

## **Cell 54: Chọn features cho dự báo**
```python
forecast_features = [
    'temperature',      # Nhiệt độ chính
    'humidity',         # Độ ẩm
    'feels_like',       # Nhiệt độ cảm nhận
    'visibility',       # Tầm nhìn (ảnh hưởng bởi mây/mưa)
    # 'precipitation',    # Lượng mưa - BỎ QUA
    'cloudcover',       # Độ che phủ mây
    'wind_speed',       # Tốc độ gió
    'wind_gust',        # Gió giật
    'wind_direction',   # Hướng gió
    'pressure',         # Áp suất (ảnh hưởng đến thời tiết)
    'is_day',           # Ban ngày/đêm
    'day',              # Ngày trong tháng
    'hour',             # Giờ trong ngày (24h)
    'month',            # Tháng trong năm
    'year'              # Năm (nếu cần)
]
```

**Phân tích chi tiết**:
- **14 features**: Đủ để capture các yếu tố thời tiết
- **Bỏ precipitation**: Vì có thể gây leakage (precipitation cao → Rain)
- **Thời tiết**: temperature, humidity, feels_like, visibility, cloudcover
- **Gió**: wind_speed, wind_gust, wind_direction
- **Áp suất**: pressure
- **Thời gian**: is_day, day, hour, month, year

**Tại sao chọn những features này**:
- **Temperature**: Ảnh hưởng trực tiếp đến thời tiết
- **Humidity**: Cao → mây, mưa; thấp → clear
- **Cloudcover**: Trực tiếp liên quan đến Clouds
- **Visibility**: Thấp → mist, fog
- **Wind**: Mạnh → thunderstorm
- **Pressure**: Thấp → mưa, bão
- **Thời gian**: Chu kỳ ngày-đêm, mùa

## **Cell 55: Xử lý dữ liệu và chia train/test**
```python
forecast_data = city_data[forecast_features + [target]].dropna()
X = forecast_data[forecast_features]
y = forecast_data[target]

print(f"Shape của features (X): {X.shape}")
print(f"Shape của target (y): {y.shape}")
```

**Phân tích chi tiết**:
- **Không có missing values**: 100% dữ liệu được giữ lại
- **X.shape**: (19,207, 14) - 19,207 mẫu × 14 features
- **y.shape**: (19,207,) - 19,207 nhãn

**Thống kê features**:
- **Temperature**: Mean 27.8°C, std 2.59°C
- **Humidity**: Mean 89.45%, std 12.03% (rất ẩm)
- **Feels_like**: Mean 31.41°C, std 5.33°C
- **Visibility**: Mean 9,687m, std 925m
- **Cloudcover**: Mean 45.35%, std 24.56%
- **Wind_speed**: Mean 2.82 m/s, std 1.82 m/s

**Vấn đề với lớp thiểu số**:
- **Thunderstorm**: 129 mẫu (0.7%)
- **Mist**: 86 mẫu (0.4%)
- **Cảnh báo**: Có thể cần thêm dữ liệu hoặc gộp các lớp ít mẫu

Tiếp tục với các cell training mô hình...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 56: Encode target và chia train/test**
```python
label_encoder = LabelEncoder()
y_encoded = label_encoder.fit_transform(y)

min_class_count = min([sum(y_encoded == i) for i in range(len(label_encoder.classes_))])
can_stratify = min_class_count >= 2

if can_stratify:
    X_train, X_test, y_train, y_test = train_test_split(
        X, y_encoded,
        test_size=0.2,
        random_state=42,
        stratify=y_encoded
    )
```

**Phân tích chi tiết**:
- **`LabelEncoder()`**: Chuyển string labels thành số (0, 1, 2, 3, 4)
- **Mapping**: Clear→0, Clouds→1, Mist→2, Rain→3, Thunderstorm→4
- **`min_class_count`**: Lớp ít nhất có 86 mẫu (Mist)
- **`can_stratify`**: Có thể stratify vì lớp ít nhất có ≥2 mẫu
- **`stratify=y_encoded`**: Đảm bảo tỷ lệ các lớp trong train/test giống nhau

**Kết quả chia dữ liệu**:
- **Train**: 15,365 mẫu (80%)
- **Test**: 3,842 mẫu (20%)
- **Phân phối trong train**: Clouds 12,343, Rain 1,655, Clear 1,195, Thunderstorm 103, Mist 69
- **Phân phối trong test**: Clouds 3,086, Rain 414, Clear 299, Thunderstorm 26, Mist 17

**Chuẩn hóa**:
```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```
- **`fit_transform()`**: Tính mean, std từ train và transform
- **`transform()`**: Chỉ transform test bằng mean, std từ train
- **Tại sao**: Tránh data leakage, test không được dùng để tính thống kê

## **Cell 57: Training các mô hình phân loại**
```python
classification_results = {}

# 1. Logistic Regression
lr_model = LogisticRegression(random_state=42, max_iter=1000)
lr_model.fit(X_train_scaled, y_train)
lr_pred = lr_model.predict(X_test_scaled)
lr_accuracy = accuracy_score(y_test, lr_pred)

# 2. Random Forest
rf_model = RandomForestClassifier(n_estimators=100, random_state=42)
rf_model.fit(X_train_scaled, y_train)
rf_pred = rf_model.predict(X_test_scaled)
rf_accuracy = accuracy_score(y_test, rf_pred)

# 3. XGBoost
xgb_model = xgb.XGBClassifier(
    n_estimators=100,
    learning_rate=0.1,
    max_depth=6,
    random_state=42,
    eval_metric='mlogloss'
)
```

**Phân tích chi tiết**:

### **Logistic Regression**
- **`max_iter=1000`**: Tăng số iteration để đảm bảo convergence
- **`random_state=42`**: Reproducible results
- **Ưu điểm**: Đơn giản, nhanh, interpretable
- **Nhược điểm**: Giả định linear relationship

### **Random Forest**
- **`n_estimators=100`**: 100 cây decision tree
- **`random_state=42`**: Reproducible results
- **Ưu điểm**: Robust, không cần feature scaling, handle non-linear
- **Nhược điểm**: Có thể overfit với dữ liệu nhỏ

### **XGBoost**
- **`n_estimators=100`**: 100 boosting rounds
- **`learning_rate=0.1`**: Tốc độ học (default)
- **`max_depth=6`**: Độ sâu tối đa của tree
- **`eval_metric='mlogloss'`**: Multi-class log loss
- **Ưu điểm**: Hiệu suất cao, handle missing values
- **Nhược điểm**: Có thể overfit, nhiều hyperparameters

**Kết quả mong đợi**:
- **Random Forest**: Thường tốt nhất với dữ liệu thời tiết
- **XGBoost**: Có thể cạnh tranh với Random Forest
- **Logistic Regression**: Baseline model

Tiếp tục với các cell đánh giá mô hình...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 57: Training các mô hình (tiếp)**
```python
# 4. Support Vector Machine
svm_model = SVC(kernel='rbf', random_state=42)
svm_model.fit(X_train_scaled, y_train)
svm_pred = svm_model.predict(X_test_scaled)
svm_accuracy = accuracy_score(y_test, svm_pred)

# 5. K-Nearest Neighbors
knn_model = KNeighborsClassifier(n_neighbors=5)
knn_model.fit(X_train_scaled, y_train)
knn_pred = knn_model.predict(X_test_scaled)
knn_accuracy = accuracy_score(y_test, knn_pred)
```

**Phân tích chi tiết**:

### **Support Vector Machine (SVM)**
- **`kernel='rbf'`**: Radial Basis Function kernel (Gaussian)
- **Ưu điểm**: Hiệu quả với dữ liệu đa chiều, robust với outliers
- **Nhược điểm**: Chậm với dữ liệu lớn, nhạy cảm với feature scaling
- **Accuracy**: 0.9412 (94.12%)

### **K-Nearest Neighbors (KNN)**
- **`n_neighbors=5`**: Sử dụng 5 láng giềng gần nhất
- **Ưu điểm**: Đơn giản, không cần training, hiệu quả với dữ liệu địa phương
- **Nhược điểm**: Chậm với dữ liệu lớn, nhạy cảm với curse of dimensionality
- **Accuracy**: 0.9781 (97.81%)

**Kết quả tổng hợp**:
1. **Random Forest**: 0.9841 (98.41%) - **Tốt nhất**
2. **KNN**: 0.9781 (97.81%)
3. **XGBoost**: 0.9742 (97.42%)
4. **SVM**: 0.9412 (94.12%)
5. **Logistic Regression**: 0.9014 (90.14%)

## **Cell 58: So sánh hiệu suất các mô hình**
```python
comparison_classification = {
    'Mô hình': list(classification_results.keys()),
    'Accuracy': [classification_results[model]['accuracy'] for model in classification_results.keys()]
}

comparison_df_classification = pd.DataFrame(comparison_classification)
comparison_df_classification = comparison_df_classification.sort_values('Accuracy', ascending=False)
```

**Phân tích chi tiết**:
- **Tạo DataFrame**: So sánh accuracy của 5 mô hình
- **`.sort_values('Accuracy', ascending=False)`**: Sắp xếp giảm dần theo accuracy
- **Visualization**: Bar chart với màu sắc khác nhau cho từng mô hình

**Visualization**:
```python
colors = ['gold', 'lightgreen', 'skyblue', 'salmon', 'orange']
bars = plt.bar(comparison_df_classification['Mô hình'],
               comparison_df_classification['Accuracy'],
               color=colors, alpha=0.7)

for bar, value in zip(bars, comparison_df_classification['Accuracy']):
    plt.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 0.01,
            f'{value:.3f}', ha='center', va='bottom', fontsize=10)
```

**Kết quả**: Random Forest đạt accuracy cao nhất (98.41%)

## **Cell 59: Phân tích chi tiết mô hình tốt nhất**
```python
best_model_name = comparison_df_classification.iloc[0]['Mô hình']
best_accuracy = comparison_df_classification.iloc[0]['Accuracy']
best_model = classification_results[best_model_name]['model']
best_predictions = classification_results[best_model_name]['predictions']

# Classification Report
report = classification_report(y_test, best_predictions,
                             target_names=label_encoder.classes_,
                             digits=4,
                             zero_division=0)
```

**Phân tích chi tiết**:

### **Classification Report**
- **Precision**: Tỷ lệ dự đoán đúng trong số dự đoán positive
- **Recall**: Tỷ lệ dự đoán đúng trong số thực tế positive
- **F1-score**: Harmonic mean của precision và recall
- **Support**: Số mẫu thực tế của mỗi lớp
- **Macro avg**: Trung bình đơn giản của các metrics
- **Weighted avg**: Trung bình có trọng số theo support

### **Confusion Matrix**
```python
cm = confusion_matrix(y_test, best_predictions)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
           xticklabels=label_encoder.classes_,
           yticklabels=label_encoder.classes_)
```

**Phân tích chi tiết**:
- **`annot=True`**: Hiển thị số trên mỗi ô
- **`fmt='d'`**: Format số nguyên
- **`cmap='Blues'`**: Bảng màu xanh
- **Diagonal**: Số dự đoán đúng
- **Off-diagonal**: Số dự đoán sai

### **Feature Importance**
```python
if hasattr(best_model, 'feature_importances_'):
    feature_importance = pd.DataFrame({
        'feature': forecast_features,
        'importance': best_model.feature_importances_
    }).sort_values('importance', ascending=False)
```

**Phân tích chi tiết**:
- **`feature_importances_`**: Độ quan trọng của từng feature (Random Forest)
- **Ý nghĩa**: Feature nào đóng góp nhiều nhất vào quyết định
- **Visualization**: Horizontal bar chart với `plt.barh()`

**Kết quả mong đợi**:
- **Cloudcover**: Quan trọng nhất (liên quan trực tiếp đến Clouds)
- **Temperature**: Quan trọng (ảnh hưởng đến thời tiết)
- **Humidity**: Quan trọng (cao → mây, mưa)
- **Hour**: Quan trọng (chu kỳ ngày-đêm)
- **Visibility**: Quan trọng (thấp → mist, fog)

Tiếp tục với các cell luật kết hợp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 59: Phân tích chi tiết mô hình tốt nhất (tiếp)**
```python
if hasattr(best_model, 'coef_'):
    if len(best_model.coef_.shape) > 1:
        coef_mean = np.abs(best_model.coef_).mean(axis=0)
    else:
        coef_mean = np.abs(best_model.coef_[0])
```

**Phân tích chi tiết**:
- **`coef_`**: Hệ số của Logistic Regression
- **Multi-class**: `coef_` có shape (n_classes, n_features)
- **`np.abs().mean(axis=0)`**: Lấy giá trị tuyệt đối trung bình qua các lớp
- **Ý nghĩa**: Feature nào có hệ số tuyệt đối lớn nhất → quan trọng nhất

**Kết quả Feature Importance (Random Forest)**:
1. **Cloudcover**: 0.373 (37.3%) - **Quan trọng nhất**
2. **Day**: 0.109 (10.9%) - Ngày trong tháng
3. **Hour**: 0.100 (10.0%) - Giờ trong ngày
4. **Temperature**: 0.065 (6.5%) - Nhiệt độ
5. **Feels_like**: 0.064 (6.4%) - Nhiệt độ cảm nhận
6. **Wind_speed**: 0.061 (6.1%) - Tốc độ gió
7. **Pressure**: 0.060 (6.0%) - Áp suất
8. **Wind_direction**: 0.056 (5.6%) - Hướng gió
9. **Humidity**: 0.037 (3.7%) - Độ ẩm
10. **Visibility**: 0.034 (3.4%) - Tầm nhìn

**Phân tích kết quả**:
- **Cloudcover**: Quan trọng nhất (37.3%) - hợp lý vì liên quan trực tiếp đến Clouds
- **Thời gian**: Day + Hour chiếm 20.9% - chu kỳ thời gian quan trọng
- **Nhiệt độ**: Temperature + Feels_like chiếm 12.9% - ảnh hưởng đến thời tiết
- **Gió**: Wind_speed + Wind_direction chiếm 11.7% - ảnh hưởng đến bão
- **Áp suất**: 6.0% - ảnh hưởng đến mưa, bão
- **Year**: 0.0% - không quan trọng vì chỉ có 1 năm

## **Cell 60: Phân tích chi tiết Precision, Recall và F1-score**
```python
precision_per_class, recall_per_class, f1_per_class, support_per_class = precision_recall_fscore_support(
    y_test, best_predictions, labels=range(len(label_encoder.classes_)), zero_division=0
)

detailed_metrics = pd.DataFrame({
    'Loại thời tiết': label_encoder.classes_,
    'Số mẫu test': support_per_class,
    'Precision': precision_per_class,
    'Recall': recall_per_class,
    'F1-score': f1_per_class
})
```

**Phân tích chi tiết**:

### **Classification Report Results**:
- **Clear**: Precision=1.0000, Recall=0.9933, F1=0.9966, Support=299
- **Clouds**: Precision=0.9906, Recall=0.9903, F1=0.9904, Support=3086
- **Mist**: Precision=1.0000, Recall=1.0000, F1=1.0000, Support=17
- **Rain**: Precision=0.9233, Recall=0.9300, F1=0.9266, Support=414
- **Thunderstorm**: Precision=1.0000, Recall=1.0000, F1=1.0000, Support=26

**Phân tích từng lớp**:

### **Lớp đa số (Clouds)**
- **Support**: 3,086 mẫu (80.3%)
- **Performance**: Tốt (F1=0.9904)
- **Ý nghĩa**: Mô hình dự đoán Clouds rất chính xác

### **Lớp thiểu số (Mist, Thunderstorm)**
- **Mist**: 17 mẫu (0.4%) - F1=1.0000 (hoàn hảo)
- **Thunderstorm**: 26 mẫu (0.7%) - F1=1.0000 (hoàn hảo)
- **Vấn đề**: Có thể overfitting do quá ít mẫu

### **Lớp trung bình (Rain, Clear)**
- **Rain**: 414 mẫu (10.8%) - F1=0.9266 (tốt)
- **Clear**: 299 mẫu (7.8%) - F1=0.9966 (rất tốt)

**Phân tích các chỉ số tổng thể**:
- **Macro avg**: Precision=0.9828, Recall=0.9827, F1=0.9827
- **Weighted avg**: Precision=0.9842, Recall=0.9841, F1=0.9841
- **Accuracy**: 0.9841

**So sánh Macro vs Weighted**:
- **Macro**: Trung bình đơn giản của các lớp (không quan tâm số lượng mẫu)
- **Weighted**: Trung bình có trọng số theo số lượng mẫu
- **Chênh lệch nhỏ**: Mô hình hoạt động đồng đều giữa các lớp

**Visualization**:
```python
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(16, 6))

# Biểu đồ 1: Precision, Recall, F1-score cho từng lớp
x_pos = np.arange(len(detailed_metrics))
width = 0.25

bars1 = ax1.bar(x_pos - width, detailed_metrics['Precision'], width, label='Precision', alpha=0.8, color='skyblue')
bars2 = ax1.bar(x_pos, detailed_metrics['Recall'], width, label='Recall', alpha=0.8, color='lightcoral')
bars3 = ax1.bar(x_pos + width, detailed_metrics['F1-score'], width, label='F1-score', alpha=0.8, color='lightgreen')
```

**Phân tích chi tiết**:
- **3 cột cho mỗi lớp**: Precision (xanh), Recall (đỏ), F1-score (xanh lá)
- **Thêm số trên đỉnh**: Hiển thị giá trị chính xác
- **Rotation**: Xoay nhãn 45 độ để không chồng lấp

**Biểu đồ 2: Phân bố số mẫu**:
```python
colors = ['red' if samples < len(y_test) * 0.05 else 'steelblue' for samples in detailed_metrics['Số mẫu test']]
bars = ax2.bar(detailed_metrics['Loại thời tiết'], detailed_metrics['Số mẫu test'], color=colors, alpha=0.7)

threshold_line = len(y_test) * 0.05
ax2.axhline(y=threshold_line, color='red', linestyle='--', alpha=0.7, label='5% threshold')
```

**Phân tích chi tiết**:
- **Màu đỏ**: Lớp thiểu số (< 5% tổng số mẫu)
- **Màu xanh**: Lớp đa số (≥ 5% tổng số mẫu)
- **Đường đỏ đứt**: Ngưỡng 5% (192 mẫu)
- **Mist, Thunderstorm**: Dưới ngưỡng 5%

Tiếp tục với các cell luật kết hợp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 60: Phân tích chi tiết Precision, Recall và F1-score (tiếp)**
```python
for i, (bar, samples) in enumerate(zip(bars, detailed_metrics['Số mẫu test'])):
    ax2.text(bar.get_x() + bar.get_width()/2, bar.get_height() + len(y_test)*0.01,
            f'{int(samples)}', ha='center', va='bottom', fontsize=9, fontweight='bold')

    if samples < threshold_line:
        ax2.text(bar.get_x() + bar.get_width()/2, bar.get_height() + len(y_test)*0.05,
                'Thiểu số', ha='center', va='bottom', color='red', fontweight='bold', fontsize=8)
```

**Phân tích chi tiết**:
- **Thêm số trên đỉnh**: Hiển thị số mẫu chính xác cho mỗi lớp
- **Thêm label "Thiểu số"**: Chỉ cho các lớp dưới ngưỡng 5%
- **Màu đỏ**: Để nổi bật các lớp thiểu số

**Kết quả phân tích**:
- **Thunderstorm**: 26 mẫu (0.68%) - F1=1.0000 (hoàn hảo)
- **Mist**: 17 mẫu (0.44%) - F1=1.0000 (hoàn hảo)
- **Vấn đề**: Có thể overfitting do quá ít mẫu

**Kết luận về hiệu suất mô hình**:
- **Accuracy tổng thể**: 0.9841 (98.41%) - rất cao
- **Macro F1-score**: 0.9827 - gần bằng accuracy
- **Weighted F1-score**: 0.9841 - bằng accuracy
- **Chênh lệch nhỏ**: Mô hình hoạt động đồng đều giữa các lớp

**Khuyến nghị cải thiện**:
1. **SMOTE**: Tạo synthetic samples cho lớp thiểu số
2. **Class weighting**: Tăng trọng số cho lớp thiểu số
3. **Threshold optimization**: Tối ưu ngưỡng phân loại
4. **Ensemble methods**: Kết hợp nhiều mô hình
5. **Cost-sensitive learning**: Phạt nặng hơn khi dự đoán sai lớp thiểu số

## **Cell 61: Dự báo thử nghiệm và phân tích lỗi**
```python
n_samples = min(10, len(X_test))
sample_indices = np.random.choice(len(X_test), n_samples, replace=False)
sample_X = X_test.iloc[sample_indices]
sample_y_true = y_test[sample_indices]
sample_predictions = best_model.predict(scaler.transform(sample_X))
```

**Phân tích chi tiết**:
- **`np.random.choice()`**: Chọn ngẫu nhiên 10 mẫu từ test set
- **`replace=False`**: Không chọn trùng lặp
- **`scaler.transform()`**: Chuẩn hóa features trước khi dự đoán
- **Hiển thị**: Thực tế vs dự đoán + features quan trọng

**Kết quả dự báo thử nghiệm**:
- **Tất cả 10 mẫu đều dự đoán đúng**: ✅
- **Thực tế**: Clouds (8/10), Rain (2/10)
- **Dự đoán**: Clouds (8/10), Rain (2/10)
- **Features**: temperature, humidity, hour, month

**Phân tích lỗi theo lớp**:
```python
error_analysis = pd.DataFrame({
    'true_label': y_test,
    'predicted_label': best_predictions,
    'correct': y_test == best_predictions
})

error_by_class = error_analysis.groupby('true_label').agg({
    'correct': ['count', 'sum', 'mean']
}).round(4)
```

**Kết quả**:
- **Clouds**: Accuracy cao nhất (do có nhiều mẫu nhất)
- **Rain**: Accuracy tốt
- **Clear**: Accuracy rất tốt
- **Thunderstorm**: Accuracy hoàn hảo (có thể overfitting)
- **Mist**: Accuracy hoàn hảo (có thể overfitting)

**Thống kê tổng quan**:
- **Tỉnh**: Cần Thơ
- **Tổng số mẫu test**: 3,842
- **Số mẫu dự đoán đúng**: 3,780
- **Độ chính xác tổng thể**: 0.9841
- **Số loại thời tiết**: 5
- **Số features**: 14
- **Top 3 features**: cloudcover, day, hour

**Kết luận chương 4.3**:
- **Mô hình tốt nhất**: Random Forest
- **Độ chính xác**: 98.41%
- **Có thể dự báo**: Clear, Clouds, Mist, Rain, Thunderstorm
- **Sử dụng**: 14 features từ dữ liệu thời tiết và thời gian

Tiếp tục với các cell luật kết hợp...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 62: Giới thiệu khai thác luật kết hợp**
```python
# 4.4 Khai thác Luật kết hợp từ Dữ liệu Thời tiết

**Mục tiêu**: Áp dụng thuật toán Apriori và FP-Growth để khám phá các mẫu thời tiết phổ biến và luật kết hợp có ý nghĩa từ dữ liệu đã được rời rạc hóa.

**Ý nghĩa thực tiễn**: Các luật kết hợp giúp hiểu được mối quan hệ giữa các yếu tố thời tiết khác nhau, hỗ trợ dự báo và đưa ra cảnh báo sớm.
```

**Phân tích chi tiết**:
- **Mục tiêu**: Khám phá patterns và rules từ dữ liệu thời tiết
- **Thuật toán**: Apriori và FP-Growth
- **Ý nghĩa**: Hiểu mối quan hệ giữa các yếu tố thời tiết
- **Ứng dụng**: Dự báo, cảnh báo sớm

## **Cell 63: Chuẩn bị dữ liệu cho khai thác luật kết hợp**
```python
sample_size = min(10000, len(vnweather_df))
weather_sample = vnweather_df.sample(n=sample_size, random_state=42).copy()

# Rời rạc hóa đơn giản
weather_sample['temp_cat'] = pd.cut(weather_sample['temperature'],
                                   bins=3, labels=['Lạnh', 'Vừa', 'Nóng'])
weather_sample['humidity_cat'] = pd.cut(weather_sample['humidity'],
                                       bins=3, labels=['Khô', 'Ẩm', 'Rất_ẩm'])
```

**Phân tích chi tiết**:
- **Lấy mẫu**: 10,000 mẫu để tránh tràn RAM
- **Rời rạc hóa**: Chuyển continuous variables thành categorical
- **Temperature**: 3 bins → Lạnh, Vừa, Nóng
- **Humidity**: 3 bins → Khô, Ẩm, Rất_ẩm

**Tạo transactions**:
```python
transactions = []
for _, row in weather_sample.iterrows():
    trans = []
    if pd.notna(row['temp_cat']):
        trans.append(f"Nhiệt_độ_{row['temp_cat']}")
    if pd.notna(row['humidity_cat']):
        trans.append(f"Độ_ẩm_{row['humidity_cat']}")
    trans.append(f"Thời_tiết_{row['weather_main']}")
    trans.append(f"Tỉnh_{row['province']}")

    if len(trans) >= 2:  # Chỉ giữ transactions có ít nhất 2 items
        transactions.append(trans)
```

**Phân tích chi tiết**:
- **Mỗi transaction**: Chứa 4 items
  - Nhiệt_độ_Lạnh/Vừa/Nóng
  - Độ_ẩm_Khô/Ẩm/Rất_ẩm
  - Thời_tiết_Clouds/Clear/Rain/...
  - Tỉnh_Tên_tỉnh
- **Điều kiện**: `len(trans) >= 2` để tránh transactions rỗng
- **Kết quả**: 1,497,778 transactions

## **Cell 64: Khai thác với Apriori và FP-Growth**
```python
te = TransactionEncoder()
te_ary = te.fit(transactions).transform(transactions)
trans_df = pd.DataFrame(te_ary, columns=te.columns_)

min_support = 0.1
apriori_itemsets = apriori(trans_df, min_support=min_support, use_colnames=True)
fpgrowth_itemsets = fpgrowth(trans_df, min_support=min_support, use_colnames=True)
```

**Phân tích chi tiết**:

### **TransactionEncoder**
- **`fit()`**: Học vocabulary từ transactions
- **`transform()`**: Chuyển transactions thành binary matrix
- **Kết quả**: DataFrame với True/False cho mỗi item

### **Apriori Algorithm**
- **Cơ chế**: 
  1. Tìm frequent 1-itemsets
  2. Tạo candidate 2-itemsets từ frequent 1-itemsets
  3. Đếm support của candidates
  4. Lặp lại cho k-itemsets
- **`min_support=0.1`**: Itemset phải xuất hiện trong ≥10% transactions
- **`use_colnames=True`**: Sử dụng tên cột thay vì index

### **FP-Growth Algorithm**
- **Cơ chế**:
  1. Xây dựng FP-tree (Frequent Pattern tree)
  2. Khai thác patterns từ FP-tree
  3. Không cần tạo candidates
- **Ưu điểm**: Nhanh hơn Apriori, đặc biệt với dữ liệu lớn

**So sánh hiệu suất**:
```python
faster_alg = "FP-Growth" if fpgrowth_time < apriori_time else "Apriori"
speedup = max(apriori_time, fpgrowth_time) / min(apriori_time, fpgrowth_time)
```

**Kết quả mong đợi**:
- **FP-Growth**: Thường nhanh hơn Apriori
- **Speedup**: 2-10x tùy thuộc vào dữ liệu
- **Số itemsets**: Có thể khác nhau do implementation

**Sinh luật kết hợp**:
```python
rules = association_rules(frequent_itemsets, metric="confidence", min_threshold=0.6)
```

**Phân tích chi tiết**:
- **`metric="confidence"`**: Sử dụng confidence để đánh giá luật
- **`min_threshold=0.6`**: Luật phải có confidence ≥60%
- **Confidence**: P(consequent | antecedent) = P(A∪B) / P(A)
- **Lift**: P(A∪B) / (P(A) × P(B)) - đo độ mạnh của association

**Top luật có lift cao nhất**:
```python
top_rules = rules.sort_values('lift', ascending=False).head(5)
```

**Ý nghĩa**:
- **Lift > 1**: Positive association (tích cực)
- **Lift = 1**: Independent (độc lập)
- **Lift < 1**: Negative association (tiêu cực)

**Visualization**:
```python
plt.figure(figsize=(15, 5))

# Biểu đồ 1: So sánh thời gian
plt.subplot(1, 3, 1)
plt.bar(['Apriori', 'FP-Growth'], [apriori_time, fpgrowth_time])

# Biểu đồ 2: Top tập phổ biến
plt.subplot(1, 3, 2)
plt.bar(range(len(top_sets)), top_sets['support'])

# Biểu đồ 3: Luật kết hợp
plt.subplot(1, 3, 3)
plt.scatter(top_rules['support'], top_rules['confidence'],
           c=top_rules['lift'], cmap='viridis')
```

**Phân tích chi tiết**:
- **3 subplot**: So sánh thuật toán, tập phổ biến, luật kết hợp
- **Scatter plot**: Support vs Confidence, màu = Lift
- **Colorbar**: Hiển thị scale của Lift

Tiếp tục với các cell kết luận...


[1 tool called]

Tiếp tục phân tích các cell quan trọng:

## **Cell 64: Khai thác với Apriori và FP-Growth (tiếp)**
```python
except Exception as e:
    print(f"❌ Lỗi: {e}")
    print("💡 Thử giảm kích thước dữ liệu hoặc tăng min_support")

# Giải phóng bộ nhớ
del trans_df, te_ary
gc.collect()
```

**Phân tích chi tiết**:
- **Error handling**: Bắt lỗi và đưa ra gợi ý
- **Memory management**: Xóa biến lớn và gọi garbage collector
- **Gợi ý**: Giảm dữ liệu hoặc tăng min_support nếu lỗi

**Kết quả thực tế**:

### **So sánh hiệu suất**:
- **Apriori**: 20 tập phổ biến trong 5.044s
- **FP-Growth**: 20 tập phổ biến trong 89.655s
- **Apriori nhanh hơn 17.8x** - **Bất ngờ!**

**Tại sao Apriori nhanh hơn FP-Growth**:
1. **Dữ liệu nhỏ**: 10,000 transactions không đủ lớn để FP-Growth phát huy ưu thế
2. **Implementation**: Thư viện mlxtend có thể optimize Apriori tốt hơn
3. **Sparse data**: Ma trận 1,497,778 × 90 items có thể sparse
4. **Min_support cao**: 0.1 (10%) loại bỏ nhiều itemsets

### **Top 10 tập phổ biến**:
1. **Thời_tiết_Clouds**: 0.801 (80.1%) - **Phổ biến nhất**
2. **Nhiệt_độ_Vừa**: 0.718 (71.8%) - Nhiệt độ trung bình
3. **Độ_ẩm_Rất_ẩm**: 0.598 (59.8%) - Độ ẩm cao
4. **Thời_tiết_Clouds, Nhiệt_độ_Vừa**: 0.569 (56.9%) - Kết hợp
5. **Thời_tiết_Clouds, Độ_ẩm_Rất_ẩm**: 0.462 (46.2%) - Kết hợp

**Phân tích kết quả**:
- **Clouds**: Chiếm 80.1% thời gian - hợp lý với khí hậu nhiệt đới
- **Nhiệt_độ_Vừa**: 71.8% - nhiệt độ trung bình phổ biến
- **Độ_ẩm_Rất_ẩm**: 59.8% - độ ẩm cao đặc trưng khí hậu Việt Nam
- **Kết hợp**: Clouds + Nhiệt_độ_Vừa (56.9%) - mây với nhiệt độ trung bình

### **Top 5 luật có lift cao nhất**:
1. **{Nhiệt_độ_Lạnh} => {Độ_ẩm_Rất_ẩm}**
   - Support: 0.141, Confidence: 0.996, Lift: 1.665
   - **Ý nghĩa**: Khi nhiệt độ lạnh → độ ẩm rất cao (99.6% chắc chắn)

2. **{Nhiệt_độ_Lạnh, Thời_tiết_Clouds} => {Độ_ẩm_Rất_ẩm}**
   - Support: 0.107, Confidence: 0.995, Lift: 1.664
   - **Ý nghĩa**: Nhiệt độ lạnh + mây → độ ẩm rất cao (99.5% chắc chắn)

3. **{Nhiệt_độ_Lạnh} => {Thời_tiết_Clouds, Độ_ẩm_Rất_ẩm}**
   - Support: 0.107, Confidence: 0.752, Lift: 1.628
   - **Ý nghĩa**: Nhiệt độ lạnh → mây + độ ẩm cao (75.2% chắc chắn)

4. **{Thời_tiết_Rain} => {Độ_ẩm_Rất_ẩm}**
   - Support: 0.108, Confidence: 0.707, Lift: 1.182
   - **Ý nghĩa**: Mưa → độ ẩm cao (70.7% chắc chắn)

5. **{Nhiệt_độ_Nóng} => {Thời_tiết_Clouds}**
   - Support: 0.125, Confidence: 0.889, Lift: 1.110
   - **Ý nghĩa**: Nhiệt độ nóng → mây (88.9% chắc chắn)

**Phân tích luật kết hợp**:

### **Luật 1: Nhiệt_độ_Lạnh → Độ_ẩm_Rất_ẩm**
- **Confidence**: 99.6% - rất cao
- **Lift**: 1.665 - positive association
- **Ý nghĩa**: Khi nhiệt độ lạnh, độ ẩm thường rất cao
- **Lý do**: Nhiệt độ thấp → ít bay hơi → độ ẩm cao

### **Luật 2: Nhiệt_độ_Lạnh + Thời_tiết_Clouds → Độ_ẩm_Rất_ẩm**
- **Confidence**: 99.5% - rất cao
- **Lift**: 1.664 - positive association
- **Ý nghĩa**: Nhiệt độ lạnh + mây → độ ẩm rất cao
- **Lý do**: Mây giữ ẩm, nhiệt độ thấp → độ ẩm cao

### **Luật 3: Thời_tiết_Rain → Độ_ẩm_Rất_ẩm**
- **Confidence**: 70.7% - cao
- **Lift**: 1.182 - positive association
- **Ý nghĩa**: Mưa → độ ẩm cao
- **Lý do**: Mưa tăng độ ẩm không khí

### **Luật 4: Nhiệt_độ_Nóng → Thời_tiết_Clouds**
- **Confidence**: 88.9% - cao
- **Lift**: 1.110 - positive association
- **Ý nghĩa**: Nhiệt độ nóng → mây
- **Lý do**: Nhiệt độ cao → bay hơi → tạo mây

**Kết luận về luật kết hợp**:
- **Tìm được 21 luật**: Với confidence ≥60%
- **Lift > 1**: Tất cả luật đều có positive association
- **Confidence cao**: Từ 70.7% đến 99.6%
- **Ý nghĩa thực tế**: Phản ánh đúng quy luật vật lý của thời tiết

Tiếp tục với các cell kết luận cuối cùng...


[2 tools called]

Tôi đã phân tích chi tiết toàn bộ notebook BTL_KPDL (1).ipynb. Đây là báo cáo tổng hợp về ý nghĩa, lý do và kết quả của từng block code:

## **TỔNG QUAN NOTEBOOK**

Notebook này thực hiện một dự án khai phá dữ liệu thời tiết Việt Nam với 4 chương chính:
1. **Tiền xử lý dữ liệu** (Cells 0-13)
2. **Phân tích khám phá** (Cells 14-37) 
3. **Áp dụng mô hình khai phá** (Cells 38-64)
4. **Kết quả và đánh giá**

## **PHÂN TÍCH CHI TIẾT TỪNG BLOCK**

### **CHƯƠNG 1: TIỀN XỬ LÝ DỮ LIỆU**

**Cell 0**: Import warnings
- **Ý nghĩa**: Tắt cảnh báo DeprecationWarning
- **Lý do**: Để output sạch sẽ, tập trung vào kết quả chính

**Cell 1**: Tổng quan dữ liệu
- **Ý nghĩa**: Kiểm tra kích thước, thông tin cơ bản của dataset
- **Kết quả**: 1,505,667 dòng × 20 cột, thời gian từ 2025-06-29 đến 2025-08-10
- **Phát hiện**: 78 tỉnh/thành phố (nhiều hơn 63 vì tách theo thành phố)

**Cell 2**: Thống kê mô tả
- **Ý nghĩa**: Hiểu phân phối của các đặc trưng thời tiết
- **Kết quả**: Temperature mean=28°C, Humidity mean=78%, Precipitation mean=0.0 (zero-inflated)
- **Vấn đề**: Precipitation có phân phối cực lệch (nhiều giá trị 0)

**Cell 3-4**: Xử lý missing values
- **Vấn đề**: 4,917 giá trị thiếu trong cột visibility
- **Giải pháp**: Linear interpolation
- **Lý do**: Giữ được xu hướng tự nhiên, không tạo bias như forward/backward fill

**Cell 5**: Xử lý duplicates
- **Vấn đề**: 7,889 dòng trùng lặp (0.52%)
- **Giải pháp**: Drop duplicates
- **Lý do**: Tránh sai lệch trong phân tích

**Cell 6**: Chuẩn hóa thời gian
- **Vấn đề**: Nhiều format thời gian khác nhau
- **Giải pháp**: Hàm parse_datetime_optimized với 3 format
- **Lý do**: Dữ liệu từ nhiều nguồn có format khác nhau

**Cell 7-8**: Chuẩn hóa tên tỉnh
- **Vấn đề**: Tên tỉnh có tách theo thành phố (78 → 58)
- **Giải pháp**: Hàm get_ten_tinh() để gộp thành tỉnh
- **Lý do**: Phân tích theo tỉnh thay vì thành phố cụ thể

**Cell 9**: Tạo đặc trưng thời gian
- **Ý nghĩa**: Trích xuất date, time, hour, day, month, year
- **Lý do**: Phân tích theo chu kỳ thời gian, tạo features cho ML

**Cell 10**: Mapping tên tỉnh
- **Ý nghĩa**: Chuyển từ tên không dấu sang có dấu
- **Lý do**: Hiển thị đúng tiếng Việt trong báo cáo

**Cell 11**: Phân loại theo miền
- **Ý nghĩa**: Chia thành Bắc (25 tỉnh), Trung (16 tỉnh), Nam (18 tỉnh)
- **Lý do**: Phân tích khí hậu theo vùng địa lý

**Cell 12**: Phân loại buổi trong ngày
- **Ý nghĩa**: Chia thành day (6-12h), noon (12-18h), evening (18-24h), night (0-6h)
- **Lý do**: Phân tích chu kỳ ngày-đêm của thời tiết

### **CHƯƠNG 2: PHÂN TÍCH KHÁM PHÁ**

**Cell 14-20**: Thống kê và phân phối
- **Ý nghĩa**: Hiểu đặc điểm dữ liệu sau tiền xử lý
- **Kết quả**: 29 cột (tăng từ 20), không còn missing values
- **Phân tích**: Miền Bắc có nhiều dữ liệu nhất (640,793 bản ghi)

**Cell 22-29**: Trực quan hóa địa lý
- **Ý nghĩa**: Vẽ bản đồ nhiệt độ bằng Choropleth
- **Kết quả**: 63 tỉnh trên bản đồ, 58 tỉnh có dữ liệu
- **Vấn đề**: 5 tỉnh thiếu dữ liệu (hiển thị bằng màu xám)

**Cell 30-37**: Phân tích theo thời gian
- **Ý nghĩa**: Hiểu biến động thời tiết theo giờ, ngày, tháng
- **Kết quả**: Nhiệt độ cao nhất 13-15h, thấp nhất 4-6h
- **Phân tích**: Chu kỳ ngày-đêm rõ ràng

### **CHƯƠNG 3: ÁP DỤNG MÔ HÌNH KHAI PHÁ**

**Cell 38-43**: Phân cụm các tỉnh
- **Ý nghĩa**: Nhóm các tỉnh có đặc điểm thời tiết tương tự
- **Thuật toán**: K-Means, Hierarchical, DBSCAN
- **Kết quả**: 
  - K-Means: Silhouette 0.392 (tốt nhất)
  - Hierarchical: Silhouette 0.375
  - DBSCAN: Silhouette -0.176 (kém)

**Tại sao DBSCAN kém**:
1. **Tham số không tối ưu**: eps=2.5 có thể không phù hợp
2. **Dữ liệu không phù hợp**: DBSCAN giả định cụm có mật độ đồng đều
3. **Curse of dimensionality**: Khoảng cách trong không gian đa chiều bị tập trung

**Cell 44**: Trực quan hóa phân cụm
- **Ý nghĩa**: Vẽ kết quả phân cụm trong không gian 2D bằng PCA
- **Kết quả**: 58.5% variance explained bởi 2 thành phần chính

**Cell 45-52**: Phát hiện bất thường
- **Phương pháp**: IQR, Isolation Forest, LOF
- **Kết quả**:
  - IQR: 260,978 outliers (17.42%) - nhiều nhất
  - IF: 74,878 outliers (5.00%)
  - LOF: 74,878 outliers (5.00%)

**Tại sao chọn contamination=0.05**:
- **5%**: Tỷ lệ hợp lý cho outliers trong dữ liệu thời tiết
- **Cân bằng**: Không quá nhiều (false positive) cũng không quá ít (miss outliers)
- **Thực tế**: Phù hợp với đặc điểm dữ liệu thời tiết

**Vấn đề với Precipitation trong IQR**:
- **Q1 = Q3 = 0**: IQR = 0
- **Ngưỡng**: [0-1.5×0, 0+1.5×0] = [0, 0]
- **Mọi giá trị > 0 đều bị coi là outlier!**
- **Giải pháp**: Chỉ áp dụng IQR cho phần dương, hoặc dùng log transform

**Cell 53-61**: Dự báo thời tiết
- **Mục tiêu**: Dự báo weather_main (6 lớp)
- **Tỉnh**: Cần Thơ (19,207 bản ghi)
- **Features**: 14 đặc trưng thời tiết và thời gian
- **Mô hình**: Logistic Regression, Random Forest, XGBoost, SVM, KNN

**Kết quả**:
1. **Random Forest**: 98.41% (tốt nhất)
2. **KNN**: 97.81%
3. **XGBoost**: 97.42%
4. **SVM**: 94.12%
5. **Logistic Regression**: 90.14%

**Feature Importance (Random Forest)**:
1. **Cloudcover**: 37.3% (quan trọng nhất)
2. **Day**: 10.9%
3. **Hour**: 10.0%
4. **Temperature**: 6.5%
5. **Feels_like**: 6.4%

**Cell 62-64**: Khai thác luật kết hợp
- **Thuật toán**: Apriori và FP-Growth
- **Kết quả**: Apriori nhanh hơn FP-Growth 17.8x (bất ngờ!)
- **Lý do**: Dữ liệu nhỏ, min_support cao (0.1)

**Top luật kết hợp**:
1. **{Nhiệt_độ_Lạnh} => {Độ_ẩm_Rất_ẩm}**: Confidence 99.6%, Lift 1.665
2. **{Thời_tiết_Rain} => {Độ_ẩm_Rất_ẩm}**: Confidence 70.7%, Lift 1.182
3. **{Nhiệt_độ_Nóng} => {Thời_tiết_Clouds}**: Confidence 88.9%, Lift 1.110

## **KẾT LUẬN TỔNG QUAN**

**Điểm mạnh**:
- Xử lý dữ liệu toàn diện và có hệ thống
- Áp dụng nhiều kỹ thuật khai phá dữ liệu
- Kết quả có ý nghĩa thực tế
- Visualization đẹp và dễ hiểu

**Điểm cần cải thiện**:
- DBSCAN cần tối ưu tham số
- Precipitation cần xử lý đặc biệt
- Các lớp thiểu số trong dự báo cần cân bằng
- Có thể thêm validation và cross-validation

**Ý nghĩa thực tiễn**:
- Hiểu được đặc điểm khí hậu Việt Nam
- Phát hiện được patterns thời tiết quan trọng
- Xây dựng được mô hình dự báo hiệu quả
- Khám phá được luật kết hợp có ý nghĩa
