# ⚡ 230V AC Zero-Cross Detector
### 1N4007 Diode Network & LM2901 Comparator Based Design

230V AC şebeke geriliminin sıfır geçiş noktalarını algılamak amacıyla geliştirilen, diyot tabanlı sinyal koşullandırma ve analog karşılaştırma mimarisine sahip bir **Zero-Cross Detector** devresidir.

Bu tasarımda yüksek gerilimli AC giriş sinyali, `1N4007` doğrultma/sınırlandırma diyotları ve pasif ölçeklendirme elemanları üzerinden karşılaştırıcı girişine uygun seviyeye koşullandırılmakta; ardından **`LM2901` karşılaştırıcı** ile şebeke sinyaliyle senkronize kare dalga (square wave) çıkışına dönüştürülmektedir.

Tasarımın temel amacı; **UPS**, **DC-AC inverter** ve **mikrodenetleyici tabanlı güç elektroniği** uygulamalarında şebeke faz/frekans takibi ve anahtarlama senkronizasyonu için sade ve kararlı bir sıfır geçiş algılama katı sunmaktır.

---

## 1. Proje Özellikleri

| Özellik | Açıklama |
|---|---|
| **AC Giriş** | 230V AC Şebeke Gerilimi (`VG1`, ~±325 V tepe, 50 Hz) |
| **Giriş / Sinyal Koşullandırma** | `1N4007` diyotlar + gerilim bölücü / filtre elemanları |
| **Karşılaştırıcı** | `LM2901` (Quad Differential Comparator) |
| **Algılama Yöntemi** | Referans gerilimi ile analog sinyal karşılaştırma |
| **Çıkış Sinyali** | Kare dalga (`LM2901_OUT1`, `0 V – ~3,3 V`, 50 Hz, ~%50 duty cycle) |
| **Gürültü Bastırma** | `R5 (1 MΩ)` pozitif geri besleme ile histerezis |
| **Mevcut Durum** | Şematik ve zaman domaini simülasyonu tamamlandı |

---

## 2. Çalışma Prensibi

Devre temelde iki ana işlevsel bloktan oluşur:

1. **Diyot Tabanlı Giriş ve Sinyal Koşullandırma (`1N4007` Katı):**  
   230V AC şebeke sinyali, seri/bölücü dirençler ve `1N4007` diyotlar aracılığıyla karşılaştırıcı girişine uygun aralıkta şekillendirilir. Diyot yapısı, giriş dalga formunu sınırlandırarak sıfır geçiş bölgesinde tutarlı bir analog sinyal elde edilmesini sağlar. *(Not: Tam galvanik izolasyon gerektiren senaryolarda giriş katının izolasyon/güvenlik kuralları uygulamaya göre ayrıca değerlendirilmelidir.)*

2. **Karşılaştırma ve Histerezis (`LM2901` Katı):**  
   Koşullandırılan analog sinyal (`Voutp`) ve referans/histerezis düğümü (`VF1`), `LM2901` karşılaştırıcısı tarafından değerlendirilerek şebeke sinyaliyle senkronize kare dalga (`LM2901_OUT1`) üretir.  
   `R5 (1 MΩ)` üzerinden sağlanan **pozitif geri besleme**, karşılaştırma eşiğinde histerezis oluşturarak sıfır geçiş çevresindeki gürültü kaynaklı istenmeyen anahtarlamaları önler.

---

## 3. Devre Şematiği

Güncel `1N4007` giriş/şekillendirme ve `LM2901` karşılaştırıcı katlarını içeren şematik:

![Zero-Cross Detector Schematic](zero-cross-schematic.png)

*Şekil 1. Güncel 230V AC Zero-Cross Detector devre şematiği.*

---

## 4. Simülasyon ve Performans Analizi

Devrenin `0 – 100 ms` zaman aralığında (5 tam `50 Hz` periyot, her biri `20 ms`) gerçekleştirilen simülasyonunda `VG1`, `Voutp`, `VF1` ve `LM2901_OUT1` dalga şekilleri incelenmiştir.

### Simülasyon Bulguları

* **Giriş Sinyali (`VG1`):** `50 Hz` (`20 ms` periyot) frekansında, yaklaşık `±325 V` tepe değerine sahip sinüzoidal AC giriş sinyali olarak gözlemlenmiştir.
* **Koşullandırılmış Sinyal (`Voutp`):** Yaklaşık `1,27 V` DC merkez etrafında `~1,15 V – 1,40 V` bandında salınan sinüzoidal dalga üretmiş ve `VG1` ile aynı fazda (`50 Hz`) ilerlemiştir.
* **Histerezis ve Referans Düğümü (`VF1`):** Yaklaşık `1,27 V` referans seviyesi etrafında çalışmış; `LM2901_OUT1` durum değiştirdiği geçiş noktalarında (`~10 ms, 20 ms, 30 ms...`) histerezis basamağı göstermiştir. *(Not: Grafik dışa aktarımında `VF1` eksen sınır etiketlerindeki `1.27` tekrarını kendi simülasyon pencerenizdeki gerçek alt/üst değerlerle netleştirmeniz önerilir.)*
* **Karşılaştırıcı Çıkışı (`LM2901_OUT1`):** `0 V` ile yaklaşık `3,3 V` arasında (`MCU` lojik seviyelerine uygun) temiz geçişli kare dalga üretmiştir; çıkış periyodu `20 ms` (`50 Hz`) ve duty cycle değeri yaklaşık `%50` olarak gözlemlenmiştir.
* **Sıfır Geçiş Senkronizasyonu:** `VG1` sıfır geçişleri ile `LM2901_OUT1` anahtarlama geçişleri arasında görsel olarak belirgin bir faz kayması gözlemlenmemiştir.

![Zero-Cross Detector Simulation](zero-cross-simulation.png)

*Şekil 2. 0–100 ms zaman aralığında VG1, Voutp, VF1 ve LM2901_OUT1 simülasyon dalga şekilleri.*

---

## 5. Kullanılan Bileşenler

| Bileşen | Görevi |
|---|---|
| `LM2901` | Analog sinyal karşılaştırma ve kare dalga çıkışı üretimi |
| `1N4007` | Yüksek ters gerilim dayanımlı doğrultma / sinyal şekillendirme diyodu |
| `R5 (1 MΩ)` | Histerezis için pozitif geri besleme direnci |
| Dirençler ve Kondansatörler | Gerilim bölme, akım sınırlama ve sinyal filtreleme |

---

## 6. Kullanım Alanları

* Kesintisiz Güç Kaynakları (UPS)
* DC-AC inverter sistemleri
* Şebeke frekansı ve sıfır geçiş senkronizasyonu
* Mikrodenetleyici (`MCU`) kesme/zamanlama girişleri
* Faz kontrollü anahtarlama ve güç elektroniği uygulamaları

---

## 7. Güvenlik Uyarısı

> **DİKKAT:** Bu devre **230V AC** şebeke gerilimiyle çalışacak şekilde tasarlanmıştır. Şebeke gerilimi hayati elektrik çarpması, ark ve donanım hasarı riski taşır.

* PCB tasarımında şebeke hattı ile düşük gerilim/kontrol tarafı arasında yeterli **Creepage ve Clearance** mesafeleri bırakılmalıdır.
* İlk donanım testleri mutlaka **izolasyon trafosu**, **variac / akım sınırlı kaynak** ve uygun güvenlik önlemleri altında yapılmalıdır.
* Bu dokümantasyon eğitim, araştırma ve mühendislik geliştirme amaçlıdır.

---

**Geliştirme Alanları:** Analog Elektronik • Sinyal Koşullandırma • Karşılaştırıcı Tasarımı • Güç Elektroniği • UPS ve İnverter Sistemleri

⭐ Projeyi faydalı bulduysanız GitHub deposuna yıldız vererek destek olabilirsiniz.
```[cite: 6]
