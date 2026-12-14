# 🛒 E-Ticaret Veri Seti Analizi (E-Commerce Dataset Analysis)

Bu depo, e-ticaret verileri üzerinde gerçekleştirilen veri ön işleme (data preprocessing), eksik veri yönetimi, veri tipi dönüşümleri ve keşifçi veri analizi (EDA) adımlarını içeren çalışma dosyalarını barındırmaktadır.

## 🎯 Projenin Amacı
Ham haldeki e-ticaret veri setini analize uygun, temiz ve tutarlı bir hale getirmek; ardından veri seti içerisindeki örüntüleri, satış dinamiklerini ve temel istatistikleri ortaya çıkarmaktır.

## 📂 Depo İçeriği ve Dosya Yapısı

| Dosya Adı | Açıklama |
| :--- | :--- |
| `e_ticaret_veri_seti.csv` | İşlem görmemiş ham e-ticaret veri seti. |
| `e_ticaret_veri_seti_eksikveriler_düzenlendi.csv` | Eksik (NaN/Null) değerlerin tespit edilip temizlendiği veya uygun yöntemlerle doldurulduğu ara veri seti. |
| `e_ticaret_veri_seti_veri_tipleri_duzenlendi.csv` | Tarih, sayısal ve kategorik sütunların doğru veri tiplerine dönüştürüldüğü analize hazır temiz veri seti. |
| `VeriBilimiÖdev.ipynb` | Veri temizleme, dönüşüm ve analiz adımlarının uygulandığı ana Jupyter Notebook dosyası. |
| `veribilimiegitimi.ipynb` | Eğitim süreci boyunca yapılan pratik uygulamaları ve denemeleri içeren çalışma defteri. |

## 🔄 Uygulanan Veri Ön İşleme Adımları
1. **Veri İnceleme:** Veri setinin boyutları, sütun yapıları ve genel istatistiksel özetinin çıkarılması.
2. **Eksik Veri Yönetimi:** Boş ve hatalı kayıtların tespit edilerek veri bütünlüğünü koruyacak şekilde düzenlenmesi.
3. **Veri Tipi Dönüşümleri:** Tarih ve sayısal alanların analiz ve görselleştirme kütüphaneleriyle uyumlu formatlara çevrilmesi.
4. **Keşifçi Veri Analizi (EDA):** Temizlenen veri seti üzerinden temel çıkarımların yapılması.

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler
* **Dil:** Python
* **Ortam:** Jupyter Notebook
* **Kütüphaneler:** Pandas, NumPy, Matplotlib / Seaborn *(kullandığın görselleştirme kütüphanelerine göre güncelleyebilirsin)*

