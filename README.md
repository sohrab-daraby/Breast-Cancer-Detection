# 🩺 Breast Cancer Detection using Random Forest

تشخیص سرطان سینه با استفاده از الگوریتم **Random Forest** در پایتون، بر پایه‌ی داده‌های استاندارد **Breast Cancer Wisconsin** از کتابخانه‌ی `sklearn.datasets`.
این مدل با دقت **99%** در پیش‌بینی نوع تومور (خوش‌خیم یا بدخیم) عملکردی بسیار قابل قبول دارد.

---

## 🚀 ویژگی‌ها

* استفاده از **الگوریتم Random Forest Classifier**
* داده‌های آماده از `sklearn.datasets.load_breast_cancer`
* **دقت نهایی: 99%**
* تحلیل ویژگی‌ها و مصورسازی داده‌ها
* پیاده‌سازی ساده و تمیز برای فهم بهتر فرآیند یادگیری ماشین

---

## 🧠 الگوریتم مورد استفاده

الگوریتم **Random Forest** یکی از قدرتمندترین مدل‌های یادگیری نظارت‌شده (Supervised Learning) است که با ترکیب چندین درخت تصمیم (Decision Trees) و رأی‌گیری بین آن‌ها، عملکرد دقیق‌تری نسبت به درخت تصمیم تکی ارائه می‌دهد.
در این پروژه از این الگوریتم برای **طبقه‌بندی نمونه‌های سرطان سینه** به دو گروه `Malignant` (بدخیم) و `Benign` (خوش‌خیم) استفاده شده است.

---

## 📊 دیتاست

داده‌ها از تابع `load_breast_cancer()` در `sklearn.datasets` بارگذاری شده‌اند.
این دیتاست شامل **569 نمونه** و **30 ویژگی عددی** مربوط به ویژگی‌های سلول‌های سینه است.

برخی از ویژگی‌ها:

* mean radius
* mean texture
* mean perimeter
* mean area
* mean smoothness

---

## ⚙️ نصب و اجرا

### 1. کلون کردن مخزن

```bash
git clone https://github.com/YourUsername/Breast-Cancer-RandomForest.git
cd Breast-Cancer-RandomForest
```

### 2. نصب پیش‌نیازها

```bash
pip install -r requirements.txt
```

یا در صورت نبود فایل:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

### 3. اجرای پروژه

```bash
python main.py
```

---

## 🧾 ساختار پروژه

```
Breast-Cancer-RandomForest/
│
├── main.py                # فایل اصلی اجرای مدل
├── data_visualization.py  # تحلیل و مصورسازی داده‌ها (اختیاری)
├── requirements.txt       # کتابخانه‌های مورد نیاز
├── README.md              # توضیحات پروژه
└── results/
    └── confusion_matrix.png
```

---

## 🎯 نتایج مدل

* **دقت (Accuracy):** 99%
* **Precision:** 0.99
* **Recall:** 0.99
* **F1-Score:** 0.99

📈 عملکرد مدل روی داده‌های تست نشان‌دهنده‌ی توانایی بالا در تشخیص دقیق نوع تومور است.

---

## 📸 نمونه خروجی

<p align="center">
  <img src="results/confusion_matrix.png" alt="Confusion Matrix" width="400"/>
</p>

---

## 🧩 وابستگی‌ها

* Python 3.8+
* scikit-learn
* numpy
* pandas
* matplotlib
* seaborn

---

## 📚 منابع

* [Scikit-learn Documentation](https://scikit-learn.org/stable/)
* [Breast Cancer Dataset Info](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html)

---

## 🪪 لایسنس

این پروژه تحت مجوز MIT منتشر شده است.
آزاد هستید از کد برای یادگیری، تغییر و استفاده در پروژه‌های شخصی خود بهره ببرید.

---

## 🤝 مشارکت

اگر ایده یا بهبودی برای این پروژه دارید، خوشحال می‌شوم **Pull Request** ارسال کنید یا در بخش **Issues** پیشنهاد دهید 🌟

---

**Developed with ❤️ by [Your Name]**
