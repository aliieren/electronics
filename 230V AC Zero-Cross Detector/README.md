# ⚡ 230V AC Zero-Cross Detector
### AMC1200 Isolation Amplifier & LM2901 Comparator Based Design

230V AC şebeke geriliminin sıfır geçiş noktalarını algılamak amacıyla geliştirilen, galvanik izolasyon ve analog sinyal işleme tabanlı bir Zero-Cross Detector devresi.

Bu projede, AC giriş sinyalinin kontrol devresine izole şekilde aktarılması için **AMC1200 izolasyon yükselteci**, analog sinyalin dijital kare dalgaya dönüştürülmesi için ise **LM2901 karşılaştırıcı** kullanılmıştır.

Tasarımın temel amacı; UPS, DC-AC inverter ve diğer güç elektroniği uygulamalarında kullanılabilecek, şebeke sinyaliyle senkronize bir sıfır geçiş algılama devresi geliştirmektir.

## 1. Proje Özellikleri

| Özellik | Açıklama |
|---|---|
| AC giriş | 230V AC |
| İzolasyon entegresi | AMC1200 |
| Karşılaştırıcı | LM2901 |
| Algılama yöntemi | Analog sinyal karşılaştırma |
| Çıkış | Kare dalga (Square Wave) |
| Histerezis | Pozitif geri besleme |
| Tasarım durumu | Şematik ve simülasyon tamamlandı |

## 2. Çalışma Prensibi

Devre iki temel aşamadan oluşmaktadır:

**1. AMC1200 – İzole Gerilim Algılama**

AMC1200, uygun giriş ölçeklendirme ve koruma devresi üzerinden uygulanan AC sinyalini galvanik izolasyon sağlayarak kontrol tarafına aktarır. Böylece yüksek gerilim giriş bölümü ile düşük gerilimli sinyal işleme bölümü elektriksel olarak ayrılır.

**2. LM2901 – Sıfır Geçiş Algılama**

AMC1200 çıkışından elde edilen analog sinyal LM2901 karşılaştırıcısına uygulanır. Karşılaştırıcı, sinyali referans gerilimiyle değerlendirerek AC giriş sinyaliyle senkronize kare dalga üretir.

Ayrıca R5 (1 MΩ) üzerinden oluşturulan pozitif geri besleme ile histerezis davranışı sağlanarak karşılaştırıcı çıkışında gürültü kaynaklı istenmeyen anahtarlamaların önlenmesi hedeflenmiştir.

## 3. Devre Şematiği

AMC1200 izolasyon katı ve LM2901 karşılaştırıcı katından oluşan devrenin tam şematiği:

![Zero-Cross Detector Schematic](zero-cross-schematic.png)

*Şekil 1. Zero-Cross Detector devre şematiği.*

## 4. Simülasyon ve Performans Analizi

Devrenin çalışma performansı simülasyon ortamında incelenmiştir. Simülasyonda VG1 giriş sinyali, AMC1200 çıkış sinyali ve LM2901_OUT1 kare dalga çıkışı birlikte değerlendirilmiştir.

**Simülasyonda gözlemlenen temel sonuçlar:**

- **Sıfır Geçiş Senkronizasyonu:** VG1 AC sinyalinin sıfır geçişleri ile LM2901_OUT1 çıkışının durum değişimleri arasında görsel olarak belirgin bir faz kayması gözlemlenmemiştir.
- **%50 Duty Cycle:** Kare dalganın HIGH ve LOW süreleri eşit olacak şekilde gözlemlenmiştir.
- **Histerezis Davranışı:** R5 (1 MΩ) pozitif geri besleme direnci, karşılaştırma eşiğinin çıkış durumuna bağlı olarak değişmesini sağlayarak gürültü kaynaklı hızlı anahtarlamaları önlemeye yardımcı olmaktadır.
- **Referans ve Sinyal Uyumu:** AMC1200 VOUTP sinyalinin ortalama değeri yaklaşık 1,3 V, VF1 referans sinyalinin ortalama değeri ise yaklaşık 1,27 V olarak gözlemlenmiştir.

Bu sonuçlar, tasarlanan izolasyon ve karşılaştırıcı katlarının simülasyon ortamında beklenen sinyal işleme davranışını sergilediğini göstermektedir.

![Zero-Cross Detector Simulation](zero-cross-simulation.png)

*Şekil 2. AC giriş, AMC1200 sinyali, referans gerilimi ve LM2901 kare dalga çıkışının simülasyon sonuçları.*

## 5. Kullanılan Bileşenler

| Bileşen | Görevi |
|---|---|
| AMC1200 | Galvanik izolasyon ve analog sinyal aktarımı |
| LM2901 | Karşılaştırma ve kare dalga üretimi |
| BYV26C | Hızlı toparlanmalı diyot |
| R5 (1 MΩ) | Histerezis için pozitif geri besleme |
| Dirençler ve kondansatörler | Sinyal ölçeklendirme ve filtreleme |

## 6. Kullanım Alanları

- Kesintisiz Güç Kaynakları (UPS)
- DC-AC inverter sistemleri
- AC şebeke senkronizasyonu
- Mikrodenetleyici tabanlı güç elektroniği
- AC anahtarlama ve zamanlama uygulamaları

## 7. Proje Durumu

**Şematik tasarım ve simülasyon tamamlanmıştır.**

AMC1200 tabanlı izolasyon katı ve LM2901 karşılaştırıcı katı tasarlanmış, simülasyonda kare dalga çıkışı başarıyla elde edilmiştir.

Gelecek geliştirme aşamaları:

- PCB tasarımının tamamlanması
- Gerçek donanım üzerinde testler
- Sıfır geçiş gecikmesinin ölçülmesi
- Mikrodenetleyici ile senkronizasyon testleri
- UPS ve inverter sistemlerine entegrasyon

## 8. Güvenlik Uyarısı

**DİKKAT: Bu devre 230V AC şebeke gerilimiyle çalışacak şekilde tasarlanmıştır.**

Şebeke gerilimi ölümcül elektrik çarpması riski taşır. PCB tasarımında uygun izolasyon mesafeleri (Creepage & Clearance), giriş koruması ve güvenli test koşulları sağlanmalıdır.

AMC1200 kullanılması tek başına tüm sistemin güvenli olduğunu garanti etmez.

Bu proje eğitim, araştırma ve mühendislik geliştirme amacıyla paylaşılmaktadır.

---

**Geliştirme Alanları:** Analog Elektronik • Galvanik İzolasyon • Sinyal İşleme • Güç Elektroniği • UPS ve İnverter Sistemleri

⭐ Projeyi faydalı bulduysanız GitHub deposuna yıldız vererek destek olabilirsiniz.
