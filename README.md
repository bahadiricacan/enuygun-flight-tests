🚀 Enuygun Uçuş Arama Otomasyon Test Paketi

Selenium + Robot Framework + Python Analiz Modülü

Bu proje, Enuygun.com üzerinde uçuş arama, uçuş verilerini toplama,
CSV çıktı üretme ve Python ile fiyat analizi & ısı haritası oluşturma işlemlerini tamamen otomatik olarak yapan bir QA Automation paketidir.

📌 Özellikler
🛫 1. Uçuş Arama Otomasyonu
İstanbul → Lefkoşa (Case 4)
Tek yön uçuş senaryoları
Form doldurma
Tarih seçme
Arama sonuçlarının yüklenmesini bekleme
Pop-up yönetimi

📊 2. Uçuş Verilerini Toplama
Her uçuş kartından otomatik olarak şu bilgiler çekilir:
Veri	Açıklama
✈ Havayolu adı	Pegasus, AJet, THY…
🕒 Kalkış Saati	data-testid="departureTime"
🕒 Varış Saati	data-testid="arrivalTime"
⏱ Uçuş Süresi	data-testid="departureFlightTime"
🔁 Aktarma Bilgisi	Direkt / Aktarmalı
💸 Fiyat	TL karşılığı — tam sayı + kuruş ayrımı dahil

📄 3. CSV Çıktısı (ucus_sonuclari.csv)
Aşağıdaki kolonlarla kayıt oluşturulur:
firma; kalkis; varis; saat; fiyat; transfer; sure

📈 4. Python Analiz Modülü (flight_analysis.py)
Robot Framework testlerinin sonunda Python modülü otomatik çalışır ve:
📌 Havayolu Bazlı Fiyat Analizi
En düşük fiyat
En yüksek fiyat
Ortalama fiyat
✔ Grafik: havayolu_istatistikleri.png
🕒 Saat Dilimi Fiyat Isı Haritası
0–6, 6–12, 12–18, 18–24 dilimlerinde fiyat yoğunluğu
✔ Grafik: fiyat_heatmap.png
🥇 En Uygun Uçuş Analizi
En ucuz N uçuş listesi konsola yazdırılır.
🧱 Proje Klasör Yapısı
deneme/
│
├── tests/
│   └── flight_search_cases.robot
│
├── pages/
│   ├── home_page.robot
│   └── results_page.robot
│
├── resources/
│   ├── browser_keywords.robot
│   ├── flight_analysis.py
│   └── config.robot
│
├── output/
│   ├── log.html
│   ├── report.html
│   └── output.xml
│
└── ucus_sonuclari.csv

▶️ Testlerin Çalıştırılması
1. Sanal ortam oluştur
python -m venv venv

2. Ortamı aktif et
Windows:
venv\Scripts\activate
Mac/Linux:
source venv/bin/activate

3. Gereksinimleri yükle
pip install -r requirements.txt

4. Test paketi çalıştır
robot tests/flight_search_cases.robot

📌 Desteklenen Testler
Case No	Senaryo
Case 1	Kalkış/Varış filtreleme
Case 2	Öğlen sonrası uçuş + havayolu filtreleme
Case 3	Temel tek yön bilet seçimi
Case 4	Uçuş verisi toplama + CSV + analiz (Bu projenin ana deliverable'ı)
🔍 Kullanılan Teknolojiler
Teknoloji	Amaç
Robot Framework	Ana test senaryoları
SeleniumLibrary	Web otomasyonu
Python	Veri analizi
Pandas	CSV işleme
Matplotlib	Grafik çizimi
Seaborn	Isı haritası
🎯 Öne Çıkan Başarılar
✔ Tamamen otomatik fiyat toplama sistemi
✔ Gerçek uçuş verileri üzerinden analiz
✔ Enuygun ekranından dinamik verilerin çekilmesi
✔ Otomatik grafik üretimi
✔ QA + Data Science hibrit proje

Bu proje, hem test otomasyonu hem veri analitiği isteyen şirketler için mükemmel bir örnektir.
