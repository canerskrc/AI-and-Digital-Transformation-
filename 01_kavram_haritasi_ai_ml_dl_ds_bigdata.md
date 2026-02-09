# Kavram Haritası: AI, ML, DL, Veri Bilimi ve Büyük Veri
Yapı Kredi – Yapay Zekâ Okuryazarlığı ve Farkındalık Eğitimi (Modül 1)

Bu dokümanın amacı, sunumda tek slayta sığmayan kavramları netleştirmek ve katılımcılara ortak bir dil kazandırmaktır. Buradaki tanımlar “kurumsal kullanım” perspektifinde yazılmıştır: teknik doğruluk korunur, gereksiz matematik ve implementasyon detaylarına girilmez.

---

## 1) Kavramlar Arası İlişki (Zihinsel Model)

Aşağıdaki şema, kavramların birbirine göre konumunu gösterir:

AI (Artificial Intelligence / Yapay Zekâ)
└── ML (Machine Learning / Makine Öğrenimi)
    └── DL (Deep Learning / Derin Öğrenme)

Veri Bilimi (Data Science) ise bu katmanların “iş değeri üretim” sürecindeki uygulama disiplinidir.
Büyük Veri (Big Data) çoğu senaryoda bu sistemlerin veri altyapısı ölçeğini ifade eder.

Bu ayrım kritik bir noktayı netleştirir:
- AI/ML/DL: “Modelleme ve karar destek üretimi”
- Veri Bilimi: “Problemi tanımla → veriyi hazırla → analizi/modeli kur → sonuçları iş değerine bağla”
- Büyük Veri: “Hacim/hız/çeşitlilik nedeniyle özel altyapı ihtiyacı”

---

## 2) AI (Yapay Zekâ): Nedir, Ne Değildir?

### 2.1 Tanım (Kurumsal bağlam)
Yapay zekâ, bir sistemin çevresinden (veri, metin, görüntü, ses, işlem logları vb.) aldığı sinyallerle belirli hedefler doğrultusunda tahmin, sınıflandırma, öneri veya üretim yapabilmesini sağlayan yöntemler bütünüdür.

Bu eğitim bağlamında pratik tanım:
AI, “insan kararını ikame etmekten” çok “insan kararını desteklemek” için kullanılan karar destek katmanıdır.

### 2.2 AI ne değildir?
- Bilinç, niyet veya “anlama” değildir.
- Kendi kendine hedef belirleyen bir varlık değildir (hedefi biz tanımlarız).
- Doğruluğu yüksek diye otomatik olarak regülasyon uyumlu değildir.
- Her problem için uygun değildir (nedensellik, etik, politika gibi alanlarda sınırları vardır).

### 2.3 Bankacılık örneği (AI üst şemsiye)
- Müşteri hizmetlerinde metin sınıflandırma
- Dolandırıcılık şüphesi skoru üretimi
- Kredi risk tahmini
- Ürün/teklif öneri sistemleri

Not: Bu örneklerin çoğu ML/DL altına girer; AI burada “çatı kavram”dır.

---

## 3) ML (Makine Öğrenimi): Öğrenen Sistemler

### 3.1 Tanım
Makine öğrenimi, modelin karar kurallarını tek tek elle yazmak yerine, örnek verilerden istatistiksel olarak öğrenmesini sağlayan AI alt alanıdır.

Kural tabanlı yaklaşımla fark:
- Kural tabanlı: “Kuralları insan yazar”
- ML: “Kuralı model veriden çıkarır”

### 3.2 ML hangi tip problemleri hedefler?
- Sınıflandırma: Fraud mı değil mi?
- Regresyon: Risk skoru / PD tahmini
- Kümeleme: Müşteri segmentasyonu
- Sıralama/öneri: Teklif/ürün önerileri

### 3.3 Bankacılıkta net örnekler
- Dolandırıcılık tespiti: İşlem özelliklerinden (tutar, zaman, lokasyon, cihaz, alışkanlık) “risk skoru” üretme
- Kredi risk analizi: Müşteri profilinden geri ödeme olasılığı tahmini
- Müşteri segmentasyonu: Benzer davranış gruplarını keşfetme

### 3.4 ML’in temel sınırı (farkındalık için kritik)
ML çoğu zaman korelasyon öğrenir. “Neden” sorusu, çoğu model için doğal olarak cevaplanmaz. Bu yüzden bankacılıkta:
- Açıklanabilirlik ihtiyacı
- Model risk yönetimi
- Veri kalitesi ve veri izlenebilirliği (data lineage)

önemlidir.

---

## 4) DL (Derin Öğrenme): Ölçekli Öğrenme ve Temsil Öğrenimi

### 4.1 Tanım
Derin öğrenme, makine öğreniminin çok katmanlı sinir ağlarıyla çalışan alt alanıdır. Özellikle büyük veri ve yüksek işlem gücü gerektiren problemlerde endüstri standardı haline gelmiştir.

### 4.2 DL neden önemlidir?
DL, ham veriden (metin, görüntü, ses) temsil (representation) çıkarma konusunda güçlüdür.
Bu, özellikle NLP (doğal dil) ve multimodal senaryolarda belirleyicidir.

### 4.3 Bankacılıkta DL kullanım örnekleri
- Çağrı merkezi konuşmalarından metin/duygu analizi
- Doküman işleme: sözleşme, form, kimlik/evrak sınıflandırma
- Müşteri etkileşimleri üzerinden ileri seviye öneri/segmentasyon

### 4.4 DL her zaman gerekli mi?
Hayır. Birçok bankacılık probleminde “klasik ML” daha düşük maliyetle yeterli performans verir. DL genelde şu koşullarda anlamlıdır:
- Metin/görüntü/ses gibi “ham” veri yoğun ise
- Veri hacmi yüksek, görev karmaşıksa
- Modelin sürekli iyileştirilmesi için veri akışı güçlü ise

---

## 5) Veri Bilimi (Data Science): İş Değerine Giden Uçtan Uca Süreç

### 5.1 Tanım
Veri bilimi, veriyi iş problemine dönüştüren ve çözümü ölçülebilir hale getiren uçtan uca disiplindir. Model kurmak veri biliminin sadece bir parçasıdır.

Basit süreç:
Problem tanımı → veri toplama → veri kalitesi/temizleme → analiz → modelleme (gerekiyorsa) → değerlendirme → iş etkisi → izleme/iyileştirme

### 5.2 Bankacılıkta veri bilimi neden kritiktir?
Çünkü bankacılıkta “model doğruluğu” tek başına başarı değildir. Başarı; risk, maliyet, operasyon yükü, müşteri deneyimi ve regülasyon uyumu ile birlikte ölçülür.

Örnek:
Fraud modelinde “çok hassas” bir model, çok fazla yanlış alarm üretip operasyonu kilitleyebilir.
Dolayısıyla veri bilimi burada iş metriğini doğru kurar: yanlış pozitif maliyeti, inceleme kapasitesi, müşteri memnuniyeti gibi.

### 5.3 DS olmadan ne olur?
- Model teknik olarak “iyi” görünür
- Üretimde sürdürülemez
- İş birimi çıktıyı sahiplenmez
- Regülasyon sorularında savunma zayıf kalır

---

## 6) Büyük Veri (Big Data): Ölçek ve Altyapı Boyutu

### 6.1 Tanım
Büyük veri, klasik veri tabanı/işleme yöntemlerinin zorlandığı; hacim, hız ve çeşitlilik açısından yüksek ölçekli veri ekosistemini ifade eder.

Pratikte büyük veri “AI yakıtı” olabilir, ancak şu not önemli:
Büyük veri tek başına avantaj değildir. Kalitesiz/yanlı veri, daha büyük risk üretebilir.

### 6.2 Bankacılıkta büyük veri örnekleri
- İşlem akışları (transaction streams)
- Cihaz ve oturum telemetrileri
- Çağrı merkezi logları ve konuşma transkriptleri
- Dijital kanal tıklama akışları

### 6.3 Büyük veri ne zaman gerekir?
- Gerçek zamanlı (near-real-time) risk skorlaması
- Çoklu kanallardan yüksek hacimli event akışları
- Uzun dönem davranış analizi (history) gerektiren senaryolar

---

## 7) Sık Sorulan Yanlış Eşleştirmeler (Kafa Karışıklığını Önlemek)

- “AI = ChatGPT” değildir. ChatGPT, AI uygulamalarının bir alt sınıfıdır (generative AI / LLM tabanlı).
- “Veri bilimi = model kurma” değildir. DS, değer üretim sürecidir.
- “Büyük veri varsa AI kesin iyi çalışır” doğru değildir. Veri kalitesi belirleyicidir.
- “Derin öğrenme her zaman en iyisidir” doğru değildir. Maliyet/uyum/sürdürülebilirlik dengesi gerekir.

---

## 8) Banka İçi Dil Birliği için Tek Cümlelik Özetler (Slayta Taşınabilir)

- AI: Karar destek üretmek için yöntemler çatısı
- ML: Veriden öğrenerek tahmin/sınıflandırma yapan alt alan
- DL: Büyük veri ve güçlü donanım ile metin/görüntü gibi ham verilerde güçlü ML alt alanı
- Veri Bilimi: Problemi tanımlayıp çıktıyı iş değerine bağlayan uçtan uca disiplin
- Büyük Veri: Ölçek nedeniyle özel veri altyapısı gerektiren ekosistem

---

## 9) Modül-1 ile Bağlantı: Bu Dokümanın Sunumdaki Rolü
Sunumda amaç “zihinsel model” kurmaktır; tanımlar bu dokümana taşınır.
Bu sayede:
- Slayt sadeleşir
- Eğitmenin anlatımı güçlenir
- Katılımcı eğitim sonrası tek kaynaktan geri dönebilir

