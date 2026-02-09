# AI Hakkındaki Yaygın Yanılgılar ve Gerçekler

Bu dokümanın amacı, yapay zekâ projelerinde en sık karşılaşılan yanlış beklentileri netleştirmek ve AI’ın neden yalnızca “model doğruluğu” üzerinden değerlendirilmemesi gerektiğini açıklamaktır.

Bilinçli olarak sadeleştirilen teknik kavramlar (ROC, FPR, latency vb.) burada **kavramsal düzeyde**, iş ve regülasyon bağlamıyla ele alınır.

---

## 1) Yanılgı #1 — “İyi Bir Model Kurarsak AI Problemi Çözer”

### Yanlış Varsayım
Bir AI projesinin başarısı, büyük ölçüde kullanılan modelin karmaşıklığına veya doğruluğuna (accuracy) bağlıdır.

### Gerçek
AI sistemlerinin performansı, modelden çok **veri kalitesi**, **operasyonel süreçler** ve **üretim ortamındaki izleme (monitoring)** ile belirlenir.

Birçok bankacılık senaryosunda:
- Ortalama bir model + yüksek kaliteli veri  
- Karmaşık bir model + düşük kaliteli veriden  
daha iyi sonuç üretir.

### Bankacılık Perspektifi
Dolandırıcılık veya kredi risk sistemlerinde “iyi model”:
- Yanlış alarmları (false positive) minimize eden  
- Operasyonel yükü kontrol altında tutan  
- Regülasyon sorularına cevap verebilen  
modeldir.

Bu, yalnızca matematiksel doğrulukla ölçülemez.

---

## 2) Yanılgı #2 — “Veri Ne Kadar Çoksa AI O Kadar İyi Çalışır”

### Yanlış Varsayım
Daha fazla veri, otomatik olarak daha iyi model performansı sağlar.

### Gerçek
Veri miktarı kadar, hatta çoğu zaman ondan daha fazla **veri kalitesi** belirleyicidir.

Sorunlu veri örnekleri:
- Yanlı (bias içeren) veri
- Güncelliğini yitirmiş veri
- Yanlış etiketlenmiş geçmiş vakalar
- Kaynağı belirsiz veya izlenemeyen veri

### Bankacılık Açısından Kritik Nokta
Finans sektöründe veri:
- Denetlenebilir (audit edilebilir)
- İzlenebilir (data lineage)
- Gizlilik ve KVKK/GDPR uyumlu

olmak zorundadır.

Kalitesiz veri ile eğitilmiş bir AI modeli:
- Yanlış risk skorları üretir
- Regülasyon riski doğurur
- Ticari kayıplara yol açabilir

---

## 3) Yanılgı #3 — “Yüksek Accuracy = Yüksek Ticari Değer”

### Yanlış Varsayım
Model doğruluğu (accuracy) ne kadar yüksekse, sistem o kadar başarılıdır.

### Gerçek
Bankacılıkta başarı, **tek bir metrikle** ölçülmez.

Örnek:
- Çok hassas bir fraud modeli  
  → Çok fazla işlemi “şüpheli” işaretler  
  → Operasyonel maliyet ve müşteri memnuniyetsizliği artar

Bu durumda model:
- Teknik olarak “başarılı”
- İş açısından “zararlı” olabilir

### Doğru Yaklaşım
AI sistemleri şu sorularla değerlendirilmelidir:
- Yanlış alarmın maliyeti nedir?
- Kaç işlem manuel incelemeye düşüyor?
- Müşteri deneyimine etkisi ne?
- Regülasyon açısından açıklanabilir mi?

---

## 4) Yanılgı #4 — “AI Karar Verir”

### Yanlış Varsayım
AI sistemleri otonom olarak karar alır.

### Gerçek
AI sistemleri **karar değil, tahmin üretir**.

Karar:
- İş kuralları
- Regülasyon çerçevesi
- İnsan onayı (Human-in-the-Loop)
ile birlikte verilir.

### Bankacılıkta Doğru Konumlama
AI:
- Risk skoru üretir  
- Olasılık hesaplar  
- Önceliklendirme yapar  

Son karar:
- Sistem orkestrasyonu + insan kontrolüyle alınır

Bu yaklaşım hem operasyonel hem de hukuki açıdan zorunludur.

---

## 5) Yanılgı #5 — “AI Objektiftir”

### Yanlış Varsayım
AI sistemleri insanlardan daha tarafsızdır.

### Gerçek
AI, eğitildiği verinin istatistiksel özelliklerini öğrenir.
Eğer veri yanlıysa, model de yanlı olur.

### Finansal Risk
- Belirli müşteri gruplarının sistematik olarak dezavantajlı kalması
- Açıklanamayan red/limit kararları
- Regülasyon ve itibar riski

Bu nedenle:
- Bias analizi
- Model izleme
- Periyodik yeniden değerlendirme

AI yaşam döngüsünün parçası olmalıdır.

---

## 6) Tek Cümlelik Yönetici Özeti

> Yapay zekâ projeleri, model doğruluğundan çok; veri kalitesi, iş hedefleri ve regülasyon uyumuyla başarılı olur.

