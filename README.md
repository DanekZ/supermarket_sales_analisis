# 🛒 Supermarket Sales Analysis (Data Manipulation)

Proyek analisis data penjualan supermarket yang mencakup teknik-teknik data manipulation menggunakan Python di Google Colab. Dataset terdiri dari 3 tabel yang digabungkan untuk menjawab pertanyaan bisnis secara end-to-end layaknya seorang data analyst.

---

## 📌 Business Question

> **"Bagaimana performa penjualan supermarket di Q1 2019 — dilihat dari sisi Region, Supplier, dan pola waktu transaksi?"**

---

## 📁 Dataset

| File | Deskripsi | Jumlah Baris |
|------|-----------|--------------|
| `supermarket_sales.csv` | Data transaksi utama | 1.000 baris, 17 kolom |
| `branch_info.csv` | Informasi cabang (Region, Manager, Opened Year) | 3 baris, 4 kolom |
| `product_info.csv` | Informasi produk (Category, Supplier, Warranty) | 3 baris, 4 kolom |

---

## 🔧 Teknik Data Manipulation yang Digunakan

### 1. Join / Merging
Menggabungkan 3 tabel menjadi 1 dataframe utama menggunakan `left join` berdasarkan kolom `Branch` dan `Product line`.

```python
df = sales.merge(branch, on='Branch', how='left')
df = df.merge(product, on='Product line', how='left')
```

### 2. Filtering
Membersihkan data missing values dengan `fillna` dan memfokuskan analisa pada data yang relevan.

```python
df['Supplier'] = df['Supplier'].fillna('Unknown')
df['Category'] = df['Category'].fillna('Unknown')
df['Warranty (months)'] = df['Warranty (months)'].fillna(0)
```

### 3. Grouping / Aggregasi
Mengelompokkan data untuk menghitung total revenue, gross income, rata-rata rating, dan jumlah transaksi per Supplier dan Region.

```python
supplier_perf = df.groupby('Supplier').agg(
    total_revenue    = ('Total', 'sum'),
    total_gi         = ('gross income', 'sum'),
    avg_rating       = ('Rating', 'mean'),
    jumlah_transaksi = ('Invoice ID', 'count')
).round(2)
```

### 4. Sorting
Mengurutkan hasil grouping untuk membuat ranking supplier terbaik per region.

```python
sorted_supplier = supplier_region_reset.sort_values(
    by=['Region', 'total_gi'], 
    ascending=[True, False]
)
```

### 5. Pivot Table
Mengubah format data panjang ke format lebar untuk mempermudah pembacaan performa Supplier × Region.

```python
pivot_gi = df.pivot_table(
    values  = 'gross income',
    index   = 'Supplier',
    columns = 'Region',
    aggfunc = 'sum'
).round(2)
```

### 6. Crosstab
Menganalisa frekuensi transaksi per Supplier per bulan untuk melihat pola waktu.

```python
cross_month = pd.crosstab(
    df['Supplier'], 
    df['Date'].dt.month_name()
)[['January', 'February', 'March']]
```

### 7. Datetime Operations
Mengekstrak komponen waktu untuk analisa tren bulanan dan hari tersibuk.

```python
df['Month'] = df['Date'].dt.month_name()
df['Day']   = df['Date'].dt.day_name()
df['Week']  = df['Date'].dt.isocalendar().week.astype(int)
```

### 8. Appending
Proses penggabungan data dari 3 sumber berbeda (merge) yang secara implisit merupakan bentuk appending data antar tabel.

---

## 📊 Feature Scaling untuk EDA

### Standard Scaler
Normalisasi kolom numerik sehingga memiliki mean = 0 dan std = 1, digunakan untuk membandingkan distribusi antar kolom.

```python
from sklearn.preprocessing import StandardScaler

cols = ['Total', 'Unit price', 'Quantity', 'gross income']
scaler = StandardScaler()
df_scaled = df[cols].copy()
df_scaled[cols] = scaler.fit_transform(df[cols])
```

### MinMax Scaler
Normalisasi kolom numerik ke dalam range 0 sampai 1.

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
df_minmax = df[cols].copy()
df_minmax[cols] = scaler.fit_transform(df[cols])
```

---

## 💡 Key Insights

- **Supplier B** adalah supplier paling stabil — gross income-nya konsisten di semua region (Central: 812, North: 903, South: 872)
- **Supplier C** paling fluktuatif — sangat kuat di South (1.067) tapi lemah di North (661)
- Setiap region punya "jagoan" masing-masing: Central → Supplier A, North → Supplier B, South → Supplier C
- **Hari Sabtu** adalah hari dengan gross income tertinggi, sedangkan **Senin** terendah — potensi untuk program promo di hari Senin
- **Februari** menjadi bulan dengan performa terlemah untuk hampir semua supplier, terutama Supplier C yang turun ~36%
- Distribusi **Total** dan **Gross income** sama-sama right skewed — mayoritas transaksi bernilai kecil, mengkonfirmasi korelasi positif keduanya

---

## 🛠️ Tools & Libraries

- **Python 3**
- **Pandas** — data manipulation
- **Scikit-learn** — Standard Scaler & MinMax Scaler
- **Matplotlib** — visualisasi distribusi
- **Seaborn** — correlation heatmap
- **Google Colab** — environment pengerjaan

---

## 📂 Struktur File

```
📦 supermarket-sales-analysis
 ┣ 📄 supermarket_sales.csv
 ┣ 📄 branch_info.csv
 ┣ 📄 product_info.csv
 ┣ 📓 supermarket_sales_analysis.ipynb
 ┗ 📄 README.md
```

---

## 🚀 Cara Menjalankan

1. Upload semua file CSV ke Google Colab
2. Buka file notebook `.ipynb`
3. Jalankan cell secara berurutan dari atas ke bawah
4. Pastikan library berikut sudah terinstall:
```bash
pip install pandas scikit-learn matplotlib seaborn
```
