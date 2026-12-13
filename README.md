![Poseidon Eye Banner](docs/images/poseidon_eye_banner.png)

<div align="center">

# 🔱 POSEIDONEYE COMMAND CENTER v1.0

### **Deniz Makine Dairesi İçin Derin Öğrenme Tabanlı Kestirimci Bakım Ekosistemi**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg?style=for-the-badge&logo=python)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Operational-success.svg?style=for-the-badge)]()
[![AI](https://img.shields.io/badge/AI-Isolation_Forest-orange.svg?style=for-the-badge)]()
[![IoT](https://img.shields.io/badge/Connectivity-MQTT%20Over%20Satellite-blueviolet?style=for-the-badge)]()

**[📖 Masterclass Dokümantasyon](#-görev-brifingi)** • **[🚀 Kurulum ve Entegrasyon](#-hızlı-başlangıç)** • **[🧠 Yapay Zeka Çekirdeği](#-yapay-zeka-çekirdeği)** • **[📊 Komuta Merkezi](#-dashboard)** • **[🛠 Sistem Mimarisi](#-sistem-mimarisi)**

</div>

---

## 📜 GÖREV BRİFİNGİ

**PoseidonEye**, sadece bir yazılım projesi değil, denizcilik endüstrisinin asırlık "arıza bekleme" paradigmasını kökten değiştirmeyi hedefleyen, IoT ve Yapay Zeka destekli devrim niteliğinde bir **Kestirimci Bakım (Predictive Maintenance)** ekosistemidir. Geleneksel denizcilik anlayışı, makineler bozulduğunda tamir etmeye veya üretici kataloglarındaki katı saat limitlerine göre parça değiştirmeye odaklanır. PoseidonEye ise makinenin "sesini" dinler. Gemi ana makineleri, jeneratörler ve yardımcı sistemlerden saniyeler içinde binlerce veri noktası toplayarak, bu verileri gelişmiş makine öğrenmesi algoritmalarıyla işler. Sonuç? Mekanik arızaların, henüz fiziksel bir belirti vermeden, günler hatta haftalar öncesinden matematiksel bir kesinlikle öngörülmesi. Bu sistem, gemiyi yaşayan bir organizma, veriyi ise onun nabzı olarak kabul eder.

### 🎯 Stratejik Vizyon ve Hedefler

Denizcilik sektörü, operasyonel verimlilik ve maliyet optimizasyonu baskısı altındadır. PoseidonEye, bu baskıyı bir avantaja çevirmek için tasarlanmıştır. Hedefimiz sadece arızayı önlemek değil, gemi işletmeciliğini veri odaklı bir bilim dalına dönüştürmektir.

| Kritik Hedef | Mevcut Endüstri Standardı | PoseidonEye Dönüşümü |
|--------------|---------------------------|----------------------|
| **Bakım Stratejisi** | Planlı Bakım Sistemi (PMS) - Saat bazlı değişim | Durum Tabanlı Bakım (CBM) - Gerektiğinde değişim |
| **Operasyonel Risk** | Beklenmedik duruşlar (Blackout) riski yüksek | %99.9 Operasyonel Süreklilik ve %30 Arıza Azalımı |
| **Finansal Etki** | Reaktif harcamalar ve yüksek yedek parça stoğu | %20-25 Bakım Bütçesi Tasarrufu ve Optimize Stok |
| **Öngörü Kapasitesi** | Yok - Semptomlar (ses, ısı) oluşunca fark etme | 48-72 Saat Önceden Dijital Anomali Sinyali |

---

## 🌊 SİSTEM LORE: POSEIDON'UN GÖZÜ

> *"Okyanusların sonsuz maviliğinde ve makine dairesinin boğucu sıcağında, çelik devler sessizce çalışır. Her piston vuruşu, her valf hareketi, her yağ damlası bir hikaye anlatır. Ancak bu hikaye, insan kulağının duyamayacağı frekanslarda, insan gözünün göremeyeceği desenlerde saklıdır. PoseidonEye, okyanusların hükümdarı Poseidon'un bilgeliğiyle donatılmış dijital bir kahindir. O, makinenin ruhunu dinler, metalin yorgunluğunu hisseder ve ufukta bekleyen fırtınaları gemi mürettebatına fısıldar."*

Geleneksel denizcilikte, okyanusun ortasında yaşanan bir ana makine arızası (main engine failure) en büyük kâbustur. En yakın limanın yüzlerce deniz mili uzakta olduğu, fırtınalı bir havada makinenin susması, sadece ticari bir kayıp değil, can ve mal güvenliği için varoluşsal bir tehdittir. **PoseidonEye**, bu senaryoyu denizcilik tarihinin tozlu sayfalarına gömmek için var edilmiştir.

Sistem, **Yapay Zeka** ve **İleri İstatistiksel Analiz** yöntemlerini birleştirerek, makine dairesindeki binlerce sensörden gelen karmaşık veri akışını anlamlandırır. Bir krankşaft yatağının mikron düzeyindeki aşınması, bir süperşarjın hava emişindeki milimetrik sapma veya yağ basıncındaki en ufak bir düzensizlik... Hiçbiri PoseidonEye'ın **"Perception Core"** (Algı Çekirdeği) modülünden kaçamaz. Biz makineleri sadece izlemiyoruz; onların geleceğini yazıyoruz.

---

## ✨ OPERASYONEL YETENEKLER VE TEKNİK DERİNLİK

### 🔍 Ultra-Düşük Gecikmeli Veri İşleme
PoseidonEye, gemi üzerindeki heterojen sensör ağlarından gelen verileri işlemek için endüstriyel standartlarda bir altyapı kullanır.
- **MQTT (Message Queuing Telemetry Transport)** protokolü ile hafif, bant genişliği dostu ve kesintisiz veri akışı sağlanır. Uydu internetinin (VSAT) kısıtlı olduğu açık deniz şartlarında bile kayıpsız veri iletimi garanti edilir.
- Sensör verileri (Egzoz Gazı Sıcaklıkları, Yağ Basınçları, Yatak Sıcaklıkları, Titreşim Analizleri, Turboşarj Devirleri) her 2 saniyede bir (`2000ms`) örneklenir ve işlenir.
- **Hibrit Veri Motoru**: Sistem, hem fiziksel sensörlerden gelen gerçek zamanlı verileri (Real-time Physical Data) hem de eğitim/test amaçlı simülasyon verilerini (Synthetic Engine Data) aynı hassasiyetle işleyebilir.

### 🧠 Isolation Forest Destekli Yapay Zeka Çekirdeği
Sıradan kural tabanlı sistemlerin aksine, PoseidonEye "normal"in ne olduğunu kendi öğrenir. **Isolation Forest** algoritması, bu iş için özel olarak seçilmiştir.
- **Neden Isolation Forest?**: Gemi makineleri karmaşıktır ve "arızalı" veri setleri bulmak zordur (arızalar nadirdir). Isolation Forest, anomalileri tanımlamak için arızalı veriye ihtiyaç duymaz. Normal çalışma paternini öğrenir ve bu paterne uymayan her şeyi "anomali" olarak izole eder.
- **Adaptif Öğrenme**: Her geminin karakteristiği farklıdır. Model, geminin seyir tecrübeleriyle (sea trials) kendini sürekli eğitir ve o gemiye özel bir "Dijital Parmak İzi" oluşturur.
- **Güvenilirlik Skoru**: Her tespit için sadece "Arıza Var/Yok" demekle kalmaz, 0 ile -1 arasında bir **Anomaly Score** üreterek mühendise riskin büyüklüğünü matematiksel bir dille anlatır.

### ⏳ RUL (Remaining Useful Life) - Kalan Ömür Tahmini
Bir parçanın bozulacağını bilmek iyidir; ne zaman bozulacağını bilmek ise paha biçilemezdir.
- **Degradasyon Modeli**: Kritik komponentlerin (özellikle Yataklar ve Enjektörler) zaman içindeki performans kaybını (degradation curve) analiz eder.
- **Tahmin Motoru**: Mevcut aşınma hızı ve operasyonel yük profili (engine load profile) baz alınarak, parçanın iflas edeceği tahmini saati (Time-to-Failure) hesaplar.
- **Karar Destek**: Gemi kaptanına ve başmühendisine, "Bu parça ile bir sonraki limana (örneğin Singapur'a) kadar güvenle gidebilir miyiz?" sorusunun cevabını verir.

### 🚨 Akıllı Alarm ve Olay Yönetimi
Alarm yorgunluğunu (alarm fatigue) önlemek için tasarlanmış akıllı bir filtreleme mekanizmasıdır.
- **Dinamik Eşikler**: Statik limitler yerine, makine yükü ve deniz durumuna göre değişen dinamik alarm eşikleri kullanır.
- **Severity Matrix**: Olayları ciddiyetine göre 3 seviyede sınıflandırır:
    - **NORMAL**: Her şey yolunda, optimizasyon mümkün.
    - **WARNING**: Trend bozuldu, dikkatli izlenmeli, planlı bakım önerilir.
    - **CRITICAL**: Anlık müdahale veya yük düşürme (slow steaming) gerekli.
- Gelecek sürümde, uydu üzerinden kara ofisine (Fleet Manager) şifreli raporlama özelliği entegre edilecektir.

### 📊 Premium Komuta Merkezi (Dashboard)
**Streamlit** teknolojisi ile güçlendirilmiş, yeni nesil bir kullanıcı arayüzü.
- **Dark Mode UI**: Geceleri makine kontrol odasında (ECR) göz yormayacak şekilde, siyah ve neon tonlarında tasarlanmıştır.
- **Canlı Telemetri**: 4 ana kritik parametre (EGT, LOP, MBT, VIB) için milisaniyelik gecikmeyle güncellenen canlı çizgisel grafikler.
- **Uyarı Zaman Çizelgesi (Alert Timeline)**: Olası bir kazada "Kara Kutu" (VDR) gibi çalışarak, arıza öncesi son 10 uyarının detaylı dökümünü tutar.

---

## 🛠 DETAYLI SİSTEM MİMARİSİ

Aşağıdaki diyagram, PoseidonEye'ın katmanlı mimarisini göstermektedir. Veri, makine dairesindeki zorlu fiziksel ortamdan alınır, dijitalleştirilir, yapay zeka tarafından işlenir ve son kullanıcıya rafine bilgi olarak sunulur.

```mermaid
graph TD
    %% Bileşenler ve Akışlar
    subgraph Sensors [Sensör Katmanı]
        S1[Egzoz Sıcaklık]
        S2[Yağ Basıncı]
        S3[Yatak Sıcaklık]
        S4[Titreşim]
    end

    subgraph Core [İşlem Çekirdeği]
        MQTT[MQTT Broker]
        AI[Yapay Zeka Motoru]
        RUL[Ömür Tahmini]
    end

    subgraph UI [Kullanıcı Arayüzü]
        DASH[Dashboard]
        ALERT[Alarm Sistemi]
    end

    %% Bağlantılar
    S1 & S2 & S3 & S4 --> MQTT
    MQTT --> AI
    AI --> RUL
    AI --> DASH
    RUL --> DASH
    AI --> ALERT

    %% Basit Stil
    classDef default fill:#1a1f3a,stroke:#00d4ff,stroke-width:2px,color:#fff;
```

---

## 🚀 HIZLI BAŞLANGIÇ VE KURULUM

Bu bölüm, PoseidonEye sistemini geliştirme ortamınızda veya gemi sunucularında ayağa kaldırmak için adım adım talimatları içerir.

### 📋 Ön Gereksinimler (Prerequisites)
Sistemi sorunsuz çalıştırmak için aşağıdaki bileşenlerin yüklü olduğundan emin olun:
- **Python 3.9 veya üzeri**: Yapay zeka kütüphanelerinin (scikit-learn, pandas) en verimli çalıştığı sürümler.
- **Docker & Docker Compose**: Servisleri izole ortamlarda (container) çalıştırmak ve bağımlılık cehenneminden (dependency hell) kaçınmak için şiddetle önerilir.
- **MQTT Broker**: Eclipse Mosquitto gibi hafif ve güvenilir bir mesaj aracısı.

### ⚡ Kurulum Adımları

#### Yöntem 1: Geliştirici Kurulumu (Manuel)

Bu yöntem, kod üzerinde değişiklik yapmak ve sistemi debug etmek isteyenler içindir.

```bash
# 1. Proje kopyasını yerel makinenize çekin
# GitHub üzerinden en güncel kaynak kodunu indirin.
git clone https://github.com/bahattinyunus/PoseidonEye.git
cd PoseidonEye

# 2. İzole bir Python sanal ortamı oluşturun
# Bu, sistem genelindeki Python paketlerinizi bozmadan çalışmanızı sağlar.
python -m venv venv
source venv/bin/activate  # Windows kullanıcıları için: venv\Scripts\activate

# 3. Gerekli kütüphaneleri yükleyin
# numpy, pandas, scikit-learn, streamlit ve paho-mqtt gibi kritik paketler yüklenir.
pip install -r requirements.txt

# 4. MQTT Broker Servisini Başlatın
# Veri akışının sağlanması için broker'ın arka planda çalışması şarttır.
# Linux/Mac (Mosquitto kurulu ise):
mosquitto -v
# Veya Docker ile hızlıca:
docker run -it -p 1883:1883 eclipse-mosquitto

# 5. Motor Simülasyonunu Başlatın (Ayrı Terminalde)
# Gerçek bir gemide olmadığınız için, bu script sensör verilerini taklit eder.
python src/engine_simulator.py

# 6. Komuta Merkezini (Dashboard) Çalıştırın
# Web arayüzünü başlatır ve tarayıcınızda otomatik olarak açar.
streamlit run src/app.py
```

#### Yöntem 2: Production Deployment (Docker Compose)

Bu yöntem, sistemi bir sunucuda tek komutla, servisleri otomatik yapılandırarak başlatmak için en temiz yoldur.

```bash
# Tüm ekosistemi (Broker + Simulator + AI Core + Dashboard) tek komutla ayağa kaldırın.
# -d bayrağı servislerin arka planda (detached mode) çalışmasını sağlar.
docker-compose up -d

# Kurulum tamamlandığında:
# Dashboard Erişim: http://localhost:8501
# MQTT Broker Port: 1883
```

### 🎮 İlk Kullanım Senaryosu

1.  **Dashboard Erişimi**: Tarayıcınızdan `http://localhost:8501` adresine gidin. Karşınıza PoseidonEye'ın fütüristik arayüzü gelecektir.
2.  **Sisteme Bağlanma**: Sol menüdeki (Sidebar) kontrol panelinden "Connect to Engine" butonuna basın. Bu işlem, sistemin MQTT broker'a abone olmasını sağlar.
3.  **Veri Akışı**: Ekranda grafiklerin canlandığını göreceksiniz. EGT (Egzoz Sıcaklığı) ve LOP (Yağ Basıncı) değerlerini takip edin.
4.  **Anomali Testi**: Simülatör, rastgele zamanlarda sisteme "kirli veri" (anomali) enjekte edecektir. Bu anlarda Dashboard'un kırmızıya dönerek **"CRITICAL ALERT"** verdiğini ve RUL tahmininin düştüğünü gözlemleyin.

---

## 🧠 YAPAY ZEKA ÇEKİRDEĞİ: TEKNİK DERİN BAKIŞ

### Algoritma Mimarisi: Isolation Forest
PoseidonEye, normalden sapmaları tespit etmek için "Density-Based" (Yoğunluk Tabanlı) veya "Distance-Based" (Mesafe Tabanlı) yöntemler yerine, **Isolation Forest** (İzolasyon Ormanı) algoritmasını kullanır.

- **Çalışma Prensibi**: Algoritma, veri setini rastgele özellikler seçerek ve rastgele kesme noktalarıyla (split values) bölerek "karar ağaçları" (decision trees) oluşturur.
- **Mantık**: Normal bir veri noktasını izole etmek (yalnız bırakmak) için çok sayıda kesim yapmak gerekir (ağacın derinliklerindedir). Ancak bir anomali, diğer verilerden zaten çok farklı olduğu için, çok az sayıda kesimle izole edilebilir (ağacın köküne yakındır).
- **Matematiksel Avantaj**: Bu yöntem, $O(n \log n)$ değil, $O(n)$ karmaşıklığına yakın çalışır, bu da onu yüksek hacimli canlı veri akışları için mükemmel kılar.

### Model Yaşam Döngüsü

```python
from src.perception_core import PerceptionCore, generate_training_data

# Adım 1: Referans Veri Setinin Oluşturulması
# Makinenin "sağlıklı" durumdaki operasyonel verileri (Sea Trial verileri) yüklenir.
training_data = generate_training_data(n_samples=5000)

# Adım 2: Çekirdek Başlatma ve Hiperparametre Ayarı
# contamination=0.05: Verinin %5'inin gürültü/anomali olabileceği varsayımı.
core = PerceptionCore(contamination=0.05, n_estimators=100) 

# Adım 3: Model Eğitimi (Unsupervised Learning)
# Etiketlenmiş (labeled) veriye ihtiyaç duymadan paternleri öğrenir.
core.train(training_data)

# Adım 4: Modelin Kalıcı Hale Getirilmesi
# Eğitilen "beyin", daha sonra tekrar yüklenmek üzere serileştirilir (pickle).
core.save_model('models/ship_engine_v1.pkl')
```

### Anomali Tespit Mantığı

```python
# Sensörlerden gelen anlık veri paketi
sensor_reading = {
    'exhaust_gas_temp_c': 495,       # Kritik: Çok yüksek
    'lube_oil_pressure_bar': 1.8,    # Kritik: Çok düşük
    'main_bearing_temp_c': 92,       # Kritik: Yatak ısınıyor
    'vibration_rms_mm_s': 14.2       # Kritik: Şiddetli titreşim
}

# AI Motorunun Kararı
result = core.predict_anomaly(sensor_reading)

# Çıktı Analizi
# Anomaly Score ne kadar negatifse (-1'e yakınsa), anomali o kadar şiddetlidir.
print(f"Durum: {result['severity']}")       # Çıktı: CRITICAL
print(f"Güven Skoru: {result['anomaly_score']}") # Çıktı: -0.85
```

---

## 📊 KOMUTA MERKEZİ (DASHBOARD) DETAYLARI

PoseidonEye Dashboard'u, sadece verileri göstermek için değil, verilerin anlattığı hikayeyi bir bakışta anlatmak için tasarlanmıştır.

### Modüler Arayüz Bileşenleri

| Dashboard Modülü | Fonksiyon ve Tasarım Felsefesi |
|------------------|--------------------------------|
| **Canlı Metrik Paneli** | En kritik 4 parametre (KPI) ekranın en üstünde, büyük fontlarla gösterilir. Değerler normal aralıkta ise yeşil, sınırda ise sarı, tehlikede ise kırmızı yanıp sönen bir çerçeve ile vurgulanır. Delta değerleri (önceki okumaya göre değişim) anlık trendi gösterir. |
| **Dinamik Grafikler** | Geçmiş 50-100 veri noktasını kayan bir pencere (sliding window) içinde gösterir. Bu, operatörün anlık değerin, genel trend içindeki yerini (bir artış eğilimi mi var, yoksa anlık bir pik mi?) görmesini sağlar. |
| **Olay Günlüğü (Timeline)** | Sistem tarafından üretilen her uyarı, zaman damgasıyla (timestamp) kaydedilir. Bu liste, vardiya değişimlerinde mühendislerin önceki vardiyada neler olduğunu saniyeler içinde anlamasını sağlar. |
| **RUL Projeksiyonu** | AI'ın en güçlü olduğu yerdir. Sadece şu anki durumu değil, geleceği gösterir. "Tahmini Kalan Ömür: 48 Saat" gibi net bir ifadeyle, bakım planlaması için hayati bir veri sunar. |

### Kullanıcı Deneyimi (UX) Kararları

- **Göz Yorgunluğu Yönetimi**: Makine kontrol odaları genellikle loş ışıklıdır veya ekranlar gece vardiyalarında sürekli izlenir. Parlak beyaz arka planlar gözü yorar ve dikkati dağıtır. PoseidonEye'ın "Deep Sea Dark Mode" teması, uzun süreli izlemelerde maksimum ergonomi sağlar.
- **Renk Psikolojisi**: Renkler rastgele seçilmemiştir. Kırmızı, içgüdüsel olarak "Tehlike/Dur" anlamına gelirken, Poseidon Mavisi ve Turkuaz tonları "Normal/Sakin" durumu, Amber/Turuncu ise "Dikkat/Hazırlıklı Ol" durumunu simgeler.

---

## 📈 OPERASYONEL PROTOKOLLER VE EMNİYET

Sistemin ürettiği veriler, gemideki aksiyon planlarını doğrudan etkiler. PoseidonEye standardizasyonu için aşağıdaki protokoller tanımlanmıştır.

### 🔴 Karar Matrisi ve Kritik Eşikler

Her makine tipi (Wärtsilä, MAN B&W, Caterpillar) için bu değerler özelleştirilebilir, ancak varsayılan güvenlik sınırları şöyledir:

| İzlenen Parametre | Birim | Normal Operasyon (Yeşil) | Uyarı / Pre-Alarm (Sarı) | Kritik / Shutdown (Kırmızı) |
|-------------------|-------|--------------------------|--------------------------|-----------------------------|
| **Exhaust Gas Temp** | °C | 360 - 420 | 420 - 450 | > 450 (Yangın Riski) |
| **Lube Oil Pressure** | bar | 3.0 - 4.0 | 2.5 - 3.0 | < 2.5 (Yatak Sarma Riski) |
| **Main Bearing Temp** | °C | 65 - 80 | 80 - 85 | > 85 (Mekanik İflas) |
| **Vibration (RMS)** | mm/s | 3.0 - 6.0 | 6.0 - 10.0 | > 10.0 (Yapısal Hasar) |

### 🚨 Acil Durum Müdahale Planı (Emergency Response)

Sistem **CRITICAL** seviyesinde bir alarm (kırmızı kod) ürettiğinde, mürettebat aşağıdaki prosedürü (SOP) izlemelidir:

1.  **Doğrulama**: Dashboard üzerindeki veriyi, makine üzerindeki analog göstergelerle (lokal manometreler ve termometreler) çapraz kontrol edin. Sensör hatası olma ihtimalini eleyin.
2.  **Fiziksel Kontrol**: Makine dairesine inerek ilgili silindir veya ünitede anormal ses, koku veya duman kontrolü yapın.
3.  **Yük Düşürme (Slow Steaming)**: Makine yükünü derhal güvenli seviyeye (%40-50 MCR) indirin. Bu, parçalar üzerindeki stresi azaltarak zaman kazandırır.
4.  **Raporlama**: Başmühendisi (Chief Engineer) bilgilendirin. RUL tahminine bakarak (örneğin < 100 saat), geminin rotasını en yakın güvenli limana çevirme veya yedek parça siparişi verme kararını değerlendirin.

---

## 🗺️ GELECEK VİZYONU VE YOL HARİTASI

PoseidonEye, sürekli evrimleşen bir platformdur. Gelecek sürümler için planlanan özellikler, sistemi basit bir izleme aracından, tam otonom bir dijital mühendise dönüştürecektir.

### v1.1 - Genişletilmiş Durumsal Farkındalık (Q1 2025)
- [ ] **LSTM (Long Short-Term Memory) Ağları**: Zaman serisi tahminlerinde daha yüksek başarı için Isolation Forest'a ek olarak Derin Öğrenme (Deep Learning) entegrasyonu.
- [ ] **Filo Yönetim Modülü**: Birden fazla geminin (Fleet) verilerini tek bir merkezden izleme yeteneği.
- [ ] **Proaktif Bildirimler**: Uydu bağlantısı üzerinden gemi sahibine ve teknik müdüre otomatik SMS/Email raporları.

### v2.0 - Dijital İkiz (Digital Twin) Dönemi (Q2 2025)
- [ ] **3D Sanal Makine**: Geminin ana makinesinin 1:1 ölçekli, interaktif 3D modelinin dashboard'a entegrasyonu. Arızalı parça 3D model üzerinde kırmızı yanarak gösterilecek.
- [ ] **"What-If" Senaryoları**: "Eğer yükü %10 artırırsam, bu yatak ne kadar daha dayanır?" gibi sorulara yanıt veren simülasyon modu.

### v3.0 - Tam Otonom Bakım (Q3 2025)
- [ ] **Otomatik Tedarik Zinciri**: Sistem, parça ömrü dolmadan önce üretici firmanın ERP sistemine bağlanıp otomatik olarak yedek parça siparişi (Purchase Order) oluşturacak.
- [ ] **Görev Atama**: Bakım ekiplerinin iş emirlerini (Work Orders) tabletlerine otomatik gönderecek.
- [ ] **Blockchain Entegrasyonu**: Bakım kayıtlarının ve parça değişimlerinin değiştirilemez bir şekilde blok zincirine işlenmesi (Classification Society denetimleri için).

---

## 🤝 AÇIK KAYNAK VE KATKI

PoseidonEye, denizcilik teknolojilerinin demokratikleşmesi gerektiğine inanan bir topluluk projesidir. Kodlarımız herkese açıktır ve küresel geliştirici topluluğunun katkılarıyla büyür.

1. **Fork**: Projeyi kendi GitHub hesabınıza çatallayın.
2. **Branch**: `feature/AmazingFeature` adında yeni bir dal oluşturun.
3. **Develop**: Yeniliklerinizi kodlayın ve test edin.
4. **Commit**: Değişikliklerinizi net ve açıklayıcı mesajlarla kaydedin.
5. **Push & PR**: Kodunuzu gönderin ve ana projeye dahil edilmesi için bir Pull Request açın.

---

## 📄 LİSANS VE YASAL UYARI

Bu proje **MIT Lisansı** altında sunulmaktadır. Yazılım "olduğu gibi" sağlanır ve herhangi bir garanti içermez. Denizcilik operasyonları yüksek risk içerir; PoseidonEye bir destek sistemidir ve asla eğitimli bir gemi mühendisinin ve sertifikalı güvenlik prosedürlerinin yerini alamaz. Detaylar için [LICENSE](LICENSE) dosyasına bakınız.

---

## 📞 İLETİŞİM & GELİŞTİRİCİ KÜNYESİ

Bu proje, denizcilik tutkusu ve yazılım mühendisliği disiplininin birleştiği noktada hayata geçirilmiştir.

**Geliştirici**: Bahattin Yunus Çetin  
**Unvan**: IT Architect & Marine Software Visionary  
**Akademik Durum**: Üniversite Öğrencisi - Of Teknoloji Fakültesi, Trabzon  
**Misyon**: Denizcilik endüstrisini Endüstri 4.0 ve Yapay Zeka ile tanıştırmak.

🔗 **Profesyonel Ağlar**:  
- **GitHub**: [@bahattinyunus](https://github.com/bahattinyunus) - *Kodlarımızı inceleyin.*
- **LinkedIn**: [Bahattin Yunus Çetin](https://www.linkedin.com/in/bahattinyunus/) - *Profesyonel bağlantı kurun.*

---

<div align="center">

### ⚓ **"Denizlerin Gözü, Makinelerin Koruyucusu"** ⚓

**Made with 🔱 by Marine Engineers, for Marine Engineers**

![Footer](https://img.shields.io/badge/Status-Operational-success?style=for-the-badge&color=2ea44f)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge&color=0366d6)
![AI](https://img.shields.io/badge/Powered_by-AI-orange?style=for-the-badge&color=f90)

</div>ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🔱 POSEIDONEYE COMMAND CENTER v1.0 — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/PoseidonEye#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/PoseidonEye#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
