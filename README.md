# 🛒 E-Ticaret Satış Analizi ve Müşteri Segmentasyonu

Merhaba! Bu proje, 2010-2011 yılları arasındaki Birleşik Krallık merkezli bir e-ticaret firmasının satış verilerini kullanarak derinlemesine bir analiz sunar. Amacım, satış performansını anlamak ve müşteri davranışlarını temel alarak stratejik iş kararları için somut içgörüler sağlamaktı.

<br>

## 📊 Analiz Adımları

Bu projede aşağıdaki adımları izleyerek ham veriyi eyleme geçirilebilir bilgilere dönüştürdüm:

1.  **Veri Temizliği ve Ön İşleme:** Eksik ve hatalı veriler ayıklandı, veri tipleri düzenlendi ve analiz için gerekli formatlara dönüştürüldü.
2.  **Özellik Mühendisliği (Feature Engineering):** Toplam harcama (`TotalPrice`) ve işlem tarihi gibi yeni özellikler oluşturuldu.
3.  **Keşifçi Veri Analizi (EDA):** Aylık ve haftalık satış trendleri, en çok satan ürünler ve en kârlı ülkeler keşfedildi.
4.  **RFM (Recency, Frequency, Monetary) Analizi:** Müşteriler, satın alma davranışlarına göre 6 farklı segmente ayrıldı.

<br>

## 📈 Temel Bulgular ve Grafiksel Sunumlar

Analizin en dikkat çekici bulgularını aşağıda, ilgili grafiklerle birlikte görebilirsiniz.

### Aylık Satış Trendi 🗓️

Aşağıdaki çizgi grafiği, aylık satışlarda gözlemlenen dalgalanmaları göstermektedir. Özellikle **Kasım ve Aralık aylarındaki satış artışı**, tatil sezonunun e-ticaret üzerindeki güçlü etkisini ortaya koymaktadır. Bu bilgi, gelecek yıllar için pazarlama bütçesi ve stok yönetimi planlamasında kritik öneme sahiptir.

![Aylık Satış Trendi](images/AylikSatisTrendi.png)

### En Çok Satan 10 Ürün 📦

Bu çubuk grafik, satış adedine göre en popüler ürünleri sıralamaktadır. Listenin başındaki ürünlerin genellikle düşük birim fiyatlı ve hediyelik/dekoratif eşyalar olması, site trafiğinin bu tür ürünlere olan talepten kaynaklandığını göstermektedir.

![En Çok Satan Ürünler](images/EnCokSatilanIlkOnUrun.png)

### Müşteri Segmentasyonunun Dağılımı 🎯

RFM analizi, müşterilerimizi 6 farklı gruba ayırdı. Pasta grafik, her bir segmentin toplam müşteri tabanındaki payını göstermektedir. Bu segmentasyon, her gruba özel pazarlama ve sadakat programları tasarlamak için bir temel oluşturur.

![RFM Müşteri Segmentleri](images/MusteriSegmentasyonuGrafigi.png)

<br>

## 🚀 Sonuç ve Öneriler

* En değerli müşterilerimiz olan **"Şampiyonlar"** segmenti, en son alışveriş yapan, en sık ve en çok harcayan gruptur. Bu müşterilerle ilişkiyi güçlendirmek için VIP indirimleri ve özel önizleme etkinlikleri düzenlenmelidir.
* **"Riskli Müşteriler"** segmenti, bir zamanlar sadıkken artık alışveriş yapmayan gruptur. Onları geri kazanmak için kişiselleştirilmiş "Seni Özledik" kampanyaları başlatılabilir.
* Satışların zirve yaptığı Kasım ve Aralık aylarında stokların tam olması ve pazarlama faaliyetlerinin artırılması, kârlılığı maksimize edecektir.

<br>

## 🛠️ Kullanılan Teknolojiler

* `Python`
* `Pandas`
* `NumPy`
* `Matplotlib`
* `Seaborn`

<br>

---

### Nasıl Kullanılır?

1.  Bu repository'yi bilgisayarınıza indirin (`git clone`).
2.  Gerekli kütüphaneleri yükleyin (`pip install pandas numpy matplotlib seaborn`).
3.  `OnlineRetail.csv` dosyasını ana dizine yerleştirin.
4.  Jupyter Notebook dosyasını (`.ipynb`) açarak tüm kodu çalıştırın ve analizi adımları kendiniz görün.

---

Bu düzeltmeyle, `README.md` dosyan hem yerel olarak hem de GitHub'da sorunsuz bir şekilde görüntülenecektir. Projen artık paylaşılmaya hazır!