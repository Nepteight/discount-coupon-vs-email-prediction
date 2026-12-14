<div align="center">

# 🛒 Dự đoán khách hàng nên nhận mã giảm giá hay email thường

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14xtSfhxTrsqKtGmm19oAg-E6FUXa0l6J?usp=sharing)

</div>

> 🎯 Project Machine Learning giải bài toán tối ưu giảm giá cho khách bỏ giỏ hàng trong thương mại điện tử.

---

## 📑 Mục lục

| # | Phần |
|:-:|---|
| 1 | [📌 Giới thiệu project](#gioi-thieu-project) |
| 2 | [🗂️ Giới thiệu dataset](#gioi-thieu-dataset) |
| 3 | [❓ Vấn đề được đưa ra](#van-de) |
| 4 | [🧭 Hướng giải quyết](#huong-giai-quyet) |
| 5 | [🧪 Bài làm](#bai-lam) |
| 6 | [🏁 Kết luận](#ket-luan) |

---

<a id="gioi-thieu-project"></a>

## 📌 1. Giới thiệu project

| | |
|---|---|
| 🏷️ **Tên project** | Dự đoán khách hàng nên nhận mã giảm giá hay email thường |
| 🎯 **Mục tiêu** | Xây dựng mô hình phân loại nhị phân để quyết định, với từng khách hàng đang có hàng trong giỏ, nên gửi **mã giảm giá** hay **email giá trị** (không giảm giá). |
| 🏢 **Lĩnh vực** | Thương mại điện tử, ngành mỹ phẩm/skincare. |
| 🛠️ **Công cụ** | Python, Google Colab, pandas, scikit-learn, matplotlib. |
| 👤 **Tác giả** | Phạm Đức Vinh |

---

<a id="gioi-thieu-dataset"></a>

## 🗂️ 2. Giới thiệu dataset

| | |
|---|---|
| 🌐 **Nguồn** | Kaggle |
| 🔗 **Link** | https://www.kaggle.com/datasets/prabhanshukamal2121/e-commerce |
| 📄 **File** | `customer_segmentation_discount.csv` |
| 📏 **Quy mô** | 1.000 dòng, 24 cột. Mỗi dòng là một phiên mua sắm của một khách hàng. |
| ✅ **Chất lượng** | Không có ô thiếu, `user_id` không trùng. |
| 🎯 **Biến mục tiêu** | `should_receive_discount` (0 = email giá trị, 1 = mã giảm giá). |

### 📖 Từ điển dữ liệu

| Nhóm | Cột | Ý nghĩa |
|---|---|---|
| 👤 **Nhân khẩu học** | `age`, `gender`, `annual_income` | Tuổi, giới tính (0: nam, 1: nữ), thu nhập năm (USD) |
| 🧭 **Bối cảnh phiên** | `device_mobile`, `traffic_source`, `product_category` | Thiết bị, nguồn truy cập (1: Quảng cáo, 2: Email, 3: TikTok, 4: Tìm kiếm), loại sản phẩm (0: Serum, 1: SPF, 2: Night Lipids, 3: Cleanser) |
| 🛒 **Hành vi trong phiên** | `current_session_duration_sec`, `time_spent_deviation`, `pages_viewed`, `basket_icon_click`, `cart_items_count_this_session`, `cart_total_value`, `scrolled_to_reviews`, `checked_delivery_pdp`, `saw_checkout` | Thời lượng, độ lệch so với thói quen, số trang xem, tương tác với giỏ hàng, xem đánh giá, xem giao hàng, vào trang thanh toán |
| 🧾 **Lịch sử khách hàng** | `sign_in`, `is_returning_user`, `lifetime_purchases_count`, `customer_conversion_rate`, `days_since_last_discount`, `previous_review_sentiment`, `social_channels_followed_count` | Đăng nhập, khách quay lại, số đơn đã mua, tỷ lệ chuyển đổi, số ngày từ lần giảm giá gần nhất (999 = chưa từng), cảm xúc đánh giá trước (0: tiêu cực, 1: chưa có, 2: tích cực), số kênh mạng xã hội theo dõi |
| 🏷️ **Nhãn** | `should_receive_discount` | 0: email giá trị, 1: mã giảm giá |

---

<a id="van-de"></a>

## ❓ 3. Vấn đề được đưa ra

Khi khách bỏ hàng trong giỏ mà chưa thanh toán, cửa hàng muốn gửi email để kéo họ quay lại. Có hai lựa chọn:

| 🎟️ Email có mã giảm giá | ✉️ Email giá trị |
|---|---|
| Dễ thuyết phục mua, nhưng làm giảm lợi nhuận. | Không tốn chi phí, nhưng có thể không đủ sức thuyết phục. |

Nếu giảm giá cho tất cả thì lãng phí, vì nhiều khách vốn đã định mua. Nếu không giảm giá cho ai thì mất những khách cần thêm động lực. Hai loại khách này nhìn bề ngoài giống nhau, nên cần dựa vào hành vi và lịch sử để phân biệt.

> **❓ Câu hỏi cần trả lời:** Với mỗi khách, nên gửi mã giảm giá hay email giá trị?

---

<a id="huong-giai-quyet"></a>

## 🧭 4. Hướng giải quyết

Đây là bài toán **phân loại nhị phân** (supervised learning). Các bước thực hiện:

1. 🔎 Đọc và khám phá dữ liệu.
2. 🧐 Kiểm tra chất lượng dữ liệu (phiên giỏ trống, mâu thuẫn giữa các cột).
3. 🧹 Xử lý đặc trưng: tách cờ "chưa từng giảm giá" từ mã 999, mã hóa biến phân loại, bỏ các cột nhạy cảm (tuổi, giới tính, thu nhập) và `user_id`.
4. ✂️ Chia dữ liệu train/test (80/20, giữ nguyên tỷ lệ nhãn).
5. 🤖 So sánh 3 mô hình: Logistic Regression (mốc cơ bản), Random Forest, Gradient Boosting, bằng kiểm tra chéo 5 lần.
6. 📏 Đánh giá trên tập test bằng Accuracy, Precision, Recall, F1, ROC-AUC và ma trận nhầm lẫn. So với mốc "luôn đoán tặng mã".
7. 🎚️ Chọn ngưỡng quyết định dựa trên chi phí gửi nhầm và bỏ sót.
8. 💬 Giải thích mô hình bằng độ quan trọng của đặc trưng.

> **Lưu ý:** Nhãn là quyết định marketing có sẵn, không phải kết quả mua hàng. Mô hình học cách bắt chước quyết định đó, chưa đo được hiệu quả thực sự của mã giảm giá.

---

<a id="bai-lam"></a>

## 🧪 5. Bài làm

> ▶️ **Chạy thử bài này:** bấm vào nút bên dưới để mở notebook trên Google Colab, tải file `customer_segmentation_discount.csv` (link Kaggle ở phần 2) lên khi được yêu cầu, rồi chạy lần lượt từng cell từ trên xuống.
>
> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14xtSfhxTrsqKtGmm19oAg-E6FUXa0l6J?usp=sharing)

### 🔹 Bước 1: Nhập thư viện

Nhập các thư viện xử lý dữ liệu, vẽ biểu đồ và máy học.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.inspection import permutation_importance
from sklearn.metrics import (accuracy_score, precision_score, recall_score, f1_score,
                             roc_auc_score, ConfusionMatrixDisplay)

from google.colab import files
```

---

### 🔹 Bước 2: Tải file và đọc dữ liệu

Tải file csv lên Colab và đọc thành bảng dữ liệu.

```python
uploaded = files.upload()
df = pd.read_csv('customer_segmentation_discount.csv')
print('Kích thước (dòng, cột):', df.shape)
display(df.head())
```

**📤 Output:**

![CELL 2](/assets/cell2_1.png)

![CELL 2](/assets/cell2_2.png)

![CELL 2](/assets/cell2_3.png)

---

### 🔹 Bước 3: Tổng quan dữ liệu

Kiểm tra ô thiếu, dòng trùng, tỷ lệ nhãn và thống kê cơ bản.

```python
print('Tổng ô bị thiếu:', df.isna().sum().sum())
print('Số user_id bị trùng:', df['user_id'].duplicated().sum())
print('\nTỷ lệ nhãn (1 = tặng mã, 0 = email thường):')
print(df['should_receive_discount'].value_counts(normalize=True).round(3))
display(df.describe().T)
```

**📤 Output:**

![CELL 3](/assets/cell3.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** 1.000 dòng x 24 cột, không có ô thiếu, không có `user_id` trùng. Nhãn gồm 74,3% mã giảm giá (743 dòng) và 25,7% email giá trị (257 dòng). Giỏ hàng trung bình 44,65 USD (trung vị 34,84 USD), 80,6% phiên có click giỏ, 45,6% vào trang thanh toán, 52,4% là khách quay lại.

> **⚖️ So sánh đối chiếu:** Mọi cột đều nằm trong khoảng từ điển quy định: tuổi 18-64 (so với 18-65), thu nhập 18.000-112.476 USD (trần 150.000), giỏ hàng 2,99-216,70 USD (trần 250), số trang 1-13 (trần 15), số đơn 0-9 (trần 12). Giỏ hàng trung bình cao hơn trung vị, nghĩa là có một số ít giỏ rất lớn kéo lệch.

> **🔍 Tìm nguyên nhân/lỗi:** Không có lỗi định dạng hay giá trị ngoài khoảng. Có hai chi tiết cần lưu ý: `days_since_last_discount` có tứ phân vị thứ 75 và giá trị lớn nhất đều là 999, theo từ điển đây là mã "chưa từng được giảm giá", nên con số trung bình 529 ngày không có ý nghĩa. `customer_conversion_rate` có giá trị nhỏ nhất 0,005 trùng với tứ phân vị thứ 25, trong khi công thức `purchases / total_page_views` sẽ cho 0 với khách chưa mua, cho thấy giá trị này đã được làm mịn thành 0,005.

> **💡 Ý nghĩa thực tế:** Vì nhãn lệch, một mô hình luôn đoán "tặng mã" đã đúng khoảng 74%, nên accuracy phải được so với mốc này. Dữ liệu không cần xử lý giá trị thiếu, nhưng phải tách mã 999 thành cờ riêng.

---

### 🔹 Bước 4: Kiểm tra chất lượng dữ liệu

Kiểm tra phiên giỏ trống, mâu thuẫn giữa các cột và số khách chưa từng được giảm giá.

```python
same = (df['device_mobile'] == df['sign_in']).mean() * 100
print(f'device_mobile giống sign_in ở {same:.1f}% số dòng')

empty_cart = df['cart_items_count_this_session'] == 0
print('Số phiên giỏ trống (0 món):', empty_cart.sum())
print('Giỏ trống nhưng cart_total_value > 0:', (empty_cart & (df['cart_total_value'] > 0)).sum())
print('Không click giỏ nhưng có món trong giỏ:',
      ((df['basket_icon_click'] == 0) & (df['cart_items_count_this_session'] > 0)).sum())
print('Có click giỏ nhưng giỏ trống:',
      ((df['basket_icon_click'] == 1) & empty_cart).sum())
print('Số khách chưa từng được giảm giá (999):', (df['days_since_last_discount'] == 999).sum())

print('\nTỷ lệ được tặng mã, chia theo giỏ trống / có hàng:')
display(df.groupby(empty_cart)['should_receive_discount'].agg(['count', 'mean']).round(3))
```

**📤 Output:**

![CELL 4](/assets/cell4.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** `device_mobile` giống `sign_in` ở 54,2% số dòng. Có 246 phiên giỏ trống (24,6%), cả 246 phiên đều có `cart_total_value` lớn hơn 0. Có 52 phiên click giỏ nhưng giỏ trống, và 0 phiên có hàng mà không click giỏ. Có 495 khách (49,5%) mang mã 999. Tỷ lệ được tặng mã là 61,8% ở nhóm giỏ trống (246 phiên) và 78,4% ở nhóm có hàng (754 phiên).

> **⚖️ So sánh đối chiếu:** Hai cột `device_mobile` và `sign_in` cùng có tỷ lệ 64,2% / 35,8%. Nếu hai cột hoàn toàn độc lập thì mức khớp kỳ vọng là 0,642² + 0,358² ≈ 54,0%, gần đúng bằng 54,2% quan sát được, nên hai cột không trùng lặp. Nhóm giỏ trống được tặng mã ít hơn nhóm có hàng 16,6 điểm phần trăm.

> **🔍 Tìm nguyên nhân/lỗi:** Theo từ điển, `cart_total_value` là giá trị giỏ hàng đang có và nhỏ nhất là 2,99 USD, nghĩa là không phiên nào có giá trị 0. Trong khi đó 24,6% phiên có 0 món. Đây là mâu thuẫn logic, vì giỏ không có món nào thì giá trị phải bằng 0. Có thể giá trị giỏ được ghi nhận độc lập với số món, hoặc ghi trước khi khách xóa hàng. Với 52 phiên click giỏ nhưng giỏ trống, hiện chưa đủ cơ sở kết luận là lỗi, vì khách có thể đã xóa hết hàng.

> **💡 Ý nghĩa thực tế:** 246 phiên này không thật sự là "bỏ giỏ hàng" theo vấn đề đặt ra. Vì giá trị giỏ và số món là hai tín hiệu ảnh hưởng mạnh đến nhãn, sai lệch này có thể ảnh hưởng đến mô hình. Nên hỏi nguồn dữ liệu và chạy thử lại mô hình khi loại 246 phiên này để so sánh. Bản chính vẫn giữ lại.

---

### 🔹 Bước 5: Chuẩn bị đặc trưng

Tách cờ "chưa từng giảm giá", mã hóa biến phân loại, bỏ cột không dùng.

```python
data = df.copy()

data['never_discounted'] = (data['days_since_last_discount'] == 999).astype(int)
real_median = data.loc[data['days_since_last_discount'] != 999, 'days_since_last_discount'].median()
data['days_since_last_discount'] = data['days_since_last_discount'].replace(999, real_median)

cat_cols = ['traffic_source', 'product_category', 'previous_review_sentiment']
data = pd.get_dummies(data, columns=cat_cols, dtype=int)

data = data.drop(columns=['user_id', 'age', 'gender', 'annual_income'])

X = data.drop(columns=['should_receive_discount'])
y = data['should_receive_discount']
print('Số đặc trưng dùng để học:', X.shape[1])
print(list(X.columns))
```

**📤 Output:**

```text
Số đặc trưng dùng để học: 28
['device_mobile', 'current_session_duration_sec', 'time_spent_deviation', 'pages_viewed', 'basket_icon_click', 'cart_items_count_this_session', 'cart_total_value', 'scrolled_to_reviews', 'checked_delivery_pdp', 'saw_checkout', 'sign_in', 'is_returning_user', 'lifetime_purchases_count', 'customer_conversion_rate', 'days_since_last_discount', 'social_channels_followed_count', 'never_discounted', 'traffic_source_1', 'traffic_source_2', 'traffic_source_3', 'traffic_source_4', 'product_category_0', 'product_category_1', 'product_category_2', 'product_category_3', 'previous_review_sentiment_0', 'previous_review_sentiment_1', 'previous_review_sentiment_2']
```

---

### 🔹 Bước 6: Chia train/test

Chia 80% để học, 20% để kiểm tra, giữ nguyên tỷ lệ nhãn.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y)

print('Train:', X_train.shape, '| Test:', X_test.shape)
print('Tỷ lệ nhãn 1 ở train:', round(y_train.mean(), 3), '| ở test:', round(y_test.mean(), 3))
```

**📤 Output:**

![CELL 6](/assets/cell6.png)

---

### 🔹 Bước 7: So sánh 3 mô hình bằng kiểm tra chéo

```python
models = {
    'Logistic Regression': Pipeline([
        ('scale', StandardScaler()),
        ('model', LogisticRegression(max_iter=1000))]),
    'Random Forest': RandomForestClassifier(n_estimators=300, random_state=42),
    'Gradient Boosting': GradientBoostingClassifier(random_state=42),
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for name, m in models.items():
    scores = cross_val_score(m, X_train, y_train, cv=cv, scoring='roc_auc')
    print(f'{name:22s} ROC-AUC trung bình: {scores.mean():.3f} (±{scores.std():.3f})')
```

**📤 Output:**

![CELL 7](/assets/cell7.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** ROC-AUC trung bình (kiểm tra chéo 5 lần trên 800 dòng train): Logistic Regression 0,764 (±0,016), Random Forest 0,758 (±0,018), Gradient Boosting 0,758 (±0,020).

> **⚖️ So sánh đối chiếu:** Chênh lệch lớn nhất giữa ba mô hình chỉ 0,006, nhỏ hơn độ lệch chuẩn (0,016-0,020), nên không thể nói mô hình nào tốt hơn. Cả ba đều cao hơn mức đoán ngẫu nhiên (0,5) khoảng 0,26.

> **🔍 Tìm nguyên nhân/lỗi:** Không có lỗi. Lý do khả dĩ là tập học nhỏ (800 dòng) nên mô hình phức tạp khó khai thác thêm, và các dấu hiệu mạnh như giá trị giỏ, số ngày từ lần giảm giá gần nhất có tác động khá đơn giản nên mô hình tuyến tính đã nắm được.

> **💡 Ý nghĩa thực tế:** ROC-AUC 0,76 nghĩa là khi lấy ngẫu nhiên một khách nên nhận mã và một khách nên nhận email, mô hình xếp đúng thứ tự khoảng 76% số lần. Mức này khá nhưng chưa đủ để tin hoàn toàn vào quyết định tự động. Vì mô hình đơn giản đã ngang bằng, nên ưu tiên Logistic Regression do dễ giải thích và nhẹ.

---

### 🔹 Bước 8: Huấn luyện và đánh giá trên tập test

```python
results = []
fitted = {}
for name, m in models.items():
    m.fit(X_train, y_train)
    fitted[name] = m
    pred = m.predict(X_test)
    proba = m.predict_proba(X_test)[:, 1]
    results.append({
        'Mô hình': name,
        'Accuracy': accuracy_score(y_test, pred),
        'Precision': precision_score(y_test, pred),
        'Recall': recall_score(y_test, pred),
        'F1': f1_score(y_test, pred),
        'ROC-AUC': roc_auc_score(y_test, proba)})

base = y_test.mean()
print(f'Mốc so sánh: luôn đoán "tặng mã" cũng đúng {base:.1%}')
display(pd.DataFrame(results).round(3).set_index('Mô hình'))

fig, axes = plt.subplots(1, 3, figsize=(15, 4))
for ax, (name, m) in zip(axes, fitted.items()):
    ConfusionMatrixDisplay.from_estimator(
        m, X_test, y_test, ax=ax, display_labels=['Email thường', 'Tặng mã'], colorbar=False)
    ax.set_title(name)
plt.tight_layout()
plt.show()
```

**📤 Output:**

![CELL 8](/assets/cell8.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** Accuracy: Logistic Regression 0,805, Random Forest 0,825, Gradient Boosting 0,815. Recall từ 0,953 đến 0,973, Precision từ 0,816 đến 0,826, F1 từ 0,879 đến 0,892. ROC-AUC: Gradient Boosting 0,786, Logistic Regression 0,779, Random Forest 0,754.

> **⚖️ So sánh đối chiếu:** Accuracy cao hơn mốc 74,5% (luôn đoán "tặng mã") từ 6,0 đến 8,0 điểm phần trăm. Recall rất cao (95-97%) nhưng Precision chỉ khoảng 82%. Thứ hạng ROC-AUC trên test (Gradient Boosting > Logistic Regression > Random Forest) khác với kiểm tra chéo (Logistic Regression đứng đầu).

> **🔍 Tìm nguyên nhân/lỗi:** Tập test chỉ có 200 dòng, trong đó khoảng 51 khách có nhãn 0, nên vài dự đoán đổi chỗ cũng đủ làm thay đổi thứ hạng. Với Gradient Boosting ở ngưỡng 0,5 (số liệu từ bước 9): mô hình bắt đúng 142 trong 149 khách cần mã, nhưng chỉ nhận ra 21 trong 51 khách nhãn 0 (khoảng 41%). Mô hình thiên về đoán "tặng mã" vì đây là nhãn chiếm đa số.

> **💡 Ý nghĩa thực tế:** Mô hình ít bỏ sót khách cần mã, nhưng chưa tiết kiệm được nhiều. Khoảng 59% khách lẽ ra chỉ cần email thường vẫn bị gửi mã. Mục tiêu cốt lõi của bài toán (tránh lãng phí giảm giá) mới đạt một phần, và chỉ nhìn accuracy sẽ dễ đánh giá quá cao.

---

### 🔹 Bước 9: Chọn ngưỡng quyết định

```python
best_name = 'Gradient Boosting'
proba = fitted[best_name].predict_proba(X_test)[:, 1]

rows = []
for t in [0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9]:
    pred = (proba >= t).astype(int)
    rows.append({
        'Ngưỡng': t,
        'Số mã gửi đi': int(pred.sum()),
        'Gửi nhầm (khách không cần mã)': int(((pred == 1) & (y_test == 0)).sum()),
        'Bỏ sót (khách cần mã)': int(((pred == 0) & (y_test == 1)).sum())})
display(pd.DataFrame(rows).set_index('Ngưỡng'))
```

**📤 Output:**

![CELL 9](/assets/cell9.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** Với tập test 200 khách (149 khách nhãn 1, 51 khách nhãn 0): ngưỡng 0,3 gửi 180 mã (nhầm 35, sót 4); 0,5 gửi 172 (nhầm 30, sót 7); 0,6 gửi 167 (nhầm 28, sót 10); 0,7 gửi 148 (nhầm 25, sót 26); 0,8 gửi 115 (nhầm 15, sót 49); 0,9 gửi 62 (nhầm 5, sót 92).

> **⚖️ So sánh đối chiếu:** Từ 0,3 đến 0,6, gửi nhầm giảm 7 trong khi bỏ sót tăng 6, gần như đổi ngang. Từ 0,6 lên 0,7, gửi nhầm chỉ giảm 3 nhưng bỏ sót tăng 16. Từ 0,8 lên 0,9, gửi nhầm giảm 10 nhưng bỏ sót tăng 43. Số mã gửi ở ngưỡng 0,5 là 172, nhiều hơn số khách thật sự cần (149), còn ở ngưỡng 0,7 là 148, gần bằng 149.

> **🔍 Tìm nguyên nhân/lỗi:** Vì nhãn 1 chiếm đa số nên phần lớn khách có xác suất dự đoán cao (167 trong 200 khách có xác suất từ 0,6 trở lên). Do đó tăng ngưỡng trong khoảng 0,3-0,6 hầu như không đổi kết quả, chỉ khi từ 0,7 trở lên mới bắt đầu cắt vào nhóm khách thật sự cần mã, làm bỏ sót tăng nhanh.

> **💡 Ý nghĩa thực tế:** Ngưỡng 0,5-0,6 phù hợp khi ưu tiên giữ khách (bỏ sót chỉ 7-10 người, đổi lại gửi nhầm 28-30). Ngưỡng 0,7 giữ số mã gửi đi gần bằng chính sách hiện tại (148 so với 149) nhưng phân bổ lại: gửi nhầm 25 và bỏ sót 26. Ngưỡng từ 0,8 trở lên chỉ hợp lý khi mỗi mã giảm giá rất đắt. Lưu ý "gửi nhầm" và "bỏ sót" ở đây tính theo nhãn marketing có sẵn, không phải kết quả mua hàng thực tế, nên chọn ngưỡng cuối cùng cần dựa vào chi phí mã so với lợi nhuận của một đơn hàng.

---

### 🔹 Bước 10: Đặc trưng nào ảnh hưởng nhiều nhất

```python
imp = permutation_importance(fitted[best_name], X_test, y_test,
                             scoring='roc_auc', n_repeats=10, random_state=42)
imp_df = pd.Series(imp.importances_mean, index=X.columns).sort_values(ascending=False).head(10)

imp_df[::-1].plot(kind='barh', figsize=(8, 5), color='#4c78a8')
plt.title('10 đặc trưng ảnh hưởng nhiều nhất đến quyết định')
plt.xlabel('Mức giảm ROC-AUC khi xáo trộn đặc trưng này')
plt.tight_layout()
plt.show()
```

**📤 Output:**

![CELL 10](/assets/cell10.png)

**📝 Nhận xét:**

> **📊 Đọc số liệu cốt lõi:** Mức giảm ROC-AUC khi xáo trộn từng đặc trưng: `days_since_last_discount` 0,200, `cart_total_value` 0,085, `saw_checkout` 0,025, `pages_viewed` 0,022, `current_session_duration_sec` 0,018, `customer_conversion_rate` 0,016, `product_category_2` 0,012, `time_spent_deviation` 0,006, `lifetime_purchases_count` 0,005, `cart_items_count_this_session` 0,002.

> **⚖️ So sánh đối chiếu:** `days_since_last_discount` gấp khoảng 2,4 lần đặc trưng đứng thứ hai và khoảng 8 lần đặc trưng đứng thứ ba. Đối chiếu với dữ liệu gốc: khách chưa từng được giảm giá nhận mã ở mức 83,8% so với 65,0% ở nhóm đã từng; khách mới nhận mã 83,2% so với 66,2% ở khách quay lại.

> **🔍 Tìm nguyên nhân/lỗi:** Theo từ điển, `days_since_last_discount` là "rào chắn biên lợi nhuận chống nghiện giảm giá", nên chính sách gán nhãn ưu tiên khách chưa quen với giảm giá. `cart_total_value` phản ánh giá trị giỏ hàng. Ba cột `is_returning_user`, `lifetime_purchases_count`, `customer_conversion_rate` đều có quan hệ ngược chiều với nhãn nhưng điểm riêng thấp (0,016 trở xuống), có thể vì ba cột cùng đo mức độ thân thiết nên chia sẻ vai trò với nhau. Các đặc trưng dưới khoảng 0,01 gần mức nhiễu của tập test 200 dòng, nên `product_category_2` (Night Lipids) và các cột nhỏ hơn không nên diễn giải quá mức.

> **💡 Ý nghĩa thực tế:** Quyết định chủ yếu dựa vào hai điều: khách đã quen với giảm giá chưa, và giỏ hàng đáng bao nhiêu tiền. Có thể chuyển thành quy tắc kinh doanh đơn giản: đặt khoảng nghỉ giữa hai lần giảm giá, ưu tiên mã cho giỏ giá trị cao. Cần cẩn trọng vì khách chưa từng được giảm giá lại nhận mã nhiều nhất, dễ tạo thói quen chờ giảm giá. Mô hình không dùng tuổi, giới tính, thu nhập nên quyết định không dựa vào đặc điểm cá nhân.

---

### 🔹 Bước 11: Thử dự đoán cho một khách

```python
sample = X_test.sample(1, random_state=7)
p = fitted[best_name].predict_proba(sample)[0, 1]

print(f'Xác suất nên tặng mã giảm giá: {p:.1%}')
print('Quyết định:', 'GỬI MÃ GIẢM GIÁ' if p >= 0.5 else 'GỬI EMAIL THƯỜNG')
print('Đáp án thật trong dữ liệu:', 'Tặng mã' if y_test.loc[sample.index[0]] == 1 else 'Email thường')
display(sample.T.head(12))
```

**📤 Output:**

![CELL 11](/assets/cell11.png)

---

<a id="ket-luan"></a>

## 🏁 6. Kết luận

> **🏆 Kết quả chính:** Cả ba mô hình đều vượt mốc "luôn đoán tặng mã" (74,5%), với accuracy 80,5-82,5% và ROC-AUC 0,75-0,79 trên tập test. Chênh lệch giữa các mô hình nhỏ hơn độ dao động của kiểm tra chéo (ROC-AUC 0,758-0,764, độ lệch chuẩn 0,016-0,020), nên chưa thể nói mô hình nào vượt trội. Logistic Regression ngang bằng các mô hình phức tạp nên là lựa chọn hợp lý vì dễ giải thích. Mô hình bắt tốt khách cần mã (recall 95-97%) nhưng chỉ nhận ra khoảng 41% khách nên nhận email thường (Gradient Boosting, ngưỡng 0,5), nên mục tiêu tránh lãng phí giảm giá mới đạt một phần.

> **🔑 Dấu hiệu quan trọng:** Quyết định chủ yếu dựa vào `days_since_last_discount` (độ quan trọng 0,200) và `cart_total_value` (0,085), vượt xa các đặc trưng còn lại (dưới 0,03). Khách chưa từng được giảm giá nhận mã ở mức 83,8% so với 65,0% ở nhóm đã từng, và khách mới nhận mã nhiều hơn khách quay lại (83,2% so với 66,2%). Điều này phù hợp với logic "rào chắn biên lợi nhuận": ưu tiên mã cho giỏ giá trị cao và khách chưa quen với giảm giá.

> **🎚️ Ngưỡng đề xuất**
>
> - 🎯 **Ngưỡng chọn: 0,6.** Nghĩa là chỉ gửi mã giảm giá khi mô hình cho xác suất "nên nhận mã" từ 60% trở lên, còn lại gửi email giá trị.
> - 📌 **Lý do:**
>   1. **Đây là mức cao nhất trước khi bỏ sót tăng vọt.** Từ 0,6 lên 0,7, gửi nhầm chỉ giảm 3 (28 xuống 25) nhưng bỏ sót tăng 16 (10 lên 26). Tăng ngưỡng thêm nữa là đổi nhiều khách thật sự cần mã lấy rất ít mã tiết kiệm được.
>   2. **Tiết kiệm hơn ngưỡng 0,5 mà gần như không mất khách.** So với 0,5, ngưỡng 0,6 gửi ít hơn 5 mã (167 so với 172), gửi nhầm ít hơn 2 (28 so với 30), bỏ sót nhiều hơn 3 (10 so với 7). Tổng số quyết định sai gần như không đổi (38 so với 37 trên 200 khách).
>   3. **Phù hợp mục tiêu của bài toán.** Bài toán muốn tránh giảm giá cho người vốn sẽ mua, nhưng vẫn giữ được khách cần cú hích. Ngưỡng 0,6 nghiêng nhẹ về phía tiết kiệm mà chưa làm mất khách đáng kể.
> - 🔧 **Điều kiện điều chỉnh:** Nếu mỗi mã giảm giá rất tốn kém, có thể nâng lên 0,7 (số mã gửi 148, gần bằng số khách thật sự cần là 149, nhưng bỏ sót tăng lên 26). Nếu việc mất khách đắt hơn, giữ ngưỡng 0,5 (bỏ sót chỉ 7).
> - 📝 **Lưu ý:** Chênh lệch giữa 0,5 và 0,6 chỉ vài khách trên tập test 200 dòng, nên đây là lựa chọn hợp lý chứ chưa phải điểm tối ưu tuyệt đối. Ngưỡng cuối cùng cần được xác định lại khi có chi phí thực tế của mã giảm giá và lợi nhuận mỗi đơn hàng.

> **⚠️ Hạn chế:**
>
> - Nhãn là quyết định marketing có sẵn, nên mô hình chỉ bắt chước chính sách đó. "Gửi nhầm" và "bỏ sót" tính theo nhãn, chưa đo được mã giảm giá có làm khách mua thêm hay không.
> - Dataset nhỏ (1.000 dòng) và tập test chỉ có 200 dòng (khoảng 51 khách nhãn 0), nên thứ hạng giữa các mô hình không ổn định (khác nhau giữa kiểm tra chéo và tập test).
> - Có 246 phiên giỏ trống (0 món) nhưng `cart_total_value` vẫn lớn hơn 0, mâu thuẫn với từ điển. Các phiên này cũng không thật sự là "bỏ giỏ hàng".
> - Mô hình thiên về đoán "tặng mã" vì đây là nhãn chiếm đa số.
> - Một số đặc trưng có độ quan trọng thấp (dưới 0,01) nằm trong mức nhiễu của tập test nên không nên diễn giải quá mức.

> **🚀 Hướng phát triển:**
>
> - Làm rõ với nguồn dữ liệu về 246 phiên giỏ trống, và chạy lại mô hình khi loại các phiên này để so sánh.
> - Thu thập dữ liệu kết quả mua sau email, chạy thử nghiệm A/B và thử mô hình uplift để đo hiệu quả thực sự của mã giảm giá.
> - Xử lý lệch nhãn (trọng số lớp, điều chỉnh ngưỡng) để cải thiện khả năng nhận ra khách chỉ cần email thường.
> - Dùng chi phí thực tế của mã giảm giá để chọn ngưỡng, và mở rộng dữ liệu để kết quả ổn định hơn.