# ⚡ 230V AC Zero-Cross Detector
### AMC1200 İzolasyon Yükselteci ve LM2901 Karşılaştırıcı Tabanlı Sıfır Geçiş Algılama Devresi

230V AC şebeke geriliminin sıfır geçiş noktalarını algılamak amacıyla geliştirilen, galvanik izolasyon ve analog sinyal işleme tabanlı bir Zero-Cross Detector tasarımı.

Bu projede, şebeke geriliminin kontrol elektroniğine izole şekilde aktarılması için **AMC1200 izolasyon yükselteci**, analog sinyalin kare dalga formuna dönüştürülmesi için ise **LM2901 karşılaştırıcı** kullanılmıştır.

Geliştirilen devre, AC şebeke sinyaliyle senkronizasyon gerektiren UPS, inverter ve diğer güç elektroniği uygulamalarında kullanılabilecek bir sıfır geçiş algılama altyapısı sunmaktadır.

---

## 📌 1. Proje Hakkında

Güç elektroniği sistemlerinde AC şebeke geriliminin sıfır geçiş noktalarının doğru şekilde algılanması, senkronizasyon ve anahtarlama kontrolü açısından önemli bir gereksinimdir.

Bu proje kapsamında, 230V AC giriş gerilimini algılayarak kontrol tarafında kullanılabilecek dijital seviyeli kare dalga sinyali üreten bir devre tasarlanmıştır.

Tasarımın temelinde iki aşamalı bir sinyal işleme mimarisi bulunmaktadır:

1. **İzolasyon ve gerilim algılama:** AMC1200 kullanılarak girişteki AC sinyalinin galvanik izolasyon altında kontrol tarafına aktarılması.
2. **Sinyal karşılaştırma ve kare dalga üretimi:** LM2901 kullanılarak izole analog sinyalin karşılaştırılması ve kare dalga çıkışının elde edilmesi.

Devrenin tasarımı ve simülasyon çalışmaları tamamlanmış, LM2901 çıkışında kare dalga sinyali elde edilmiştir.

## ⚙️ 2. Temel Özellikler

| Özellik | Açıklama |
|---|---|
| Giriş gerilimi | 230V AC |
| İzolasyon entegresi | AMC1200 |
| Karşılaştırıcı | LM2901 |
| Algılama yöntemi | Analog sinyal karşılaştırma |
| Çıkış sinyali | Kare dalga (Square Wave) |
| Temel fonksiyon | Zero-Cross Detection |
| Tasarım aşaması | Şematik ve simülasyon tamamlandı |

## 🔬 3. Devrenin Çalışma Prensibi

Devre, yüksek gerilim algılama ve düşük gerilimli sinyal işleme olmak üzere iki temel bölümden oluşmaktadır.

### 3.1. AMC1200 – Galvanik İzolasyon ve Gerilim Algılama

Devrenin giriş katında Texas Instruments tarafından üretilen AMC1200 izolasyon yükselteci kullanılmaktadır.

230V AC giriş sinyali, uygun giriş ölçeklendirme ve koruma elemanları üzerinden AMC1200 girişine uygulanır.

AMC1200, giriş tarafındaki analog sinyal bilgisini galvanik izolasyon sağlayarak çıkış tarafına aktarır. Böylece şebeke geriliminin bulunduğu bölüm ile düşük gerilimli kontrol elektroniği birbirinden elektriksel olarak ayrılır.

Bu aşamada elde edilen izole analog sinyal, sonraki karşılaştırıcı katı için kullanılır.

### 3.2. LM2901 – Analog Sinyalden Kare Dalga Üretimi

AMC1200 çıkışından elde edilen analog sinyal LM2901 karşılaştırıcısına uygulanır.

LM2901, giriş sinyalini belirlenen referans gerilimiyle karşılaştırarak lojik seviyeli bir çıkış oluşturur.

AC sinyalinin referans seviyesini geçtiği ve altına indiği noktalar, karşılaştırıcının çıkış durumunun değişmesini sağlar.

Böylece AC giriş sinyaliyle ilişkili bir kare dalga elde edilir.

Bu sinyal, mikrodenetleyici tarafından okunarak şebeke senkronizasyonu ve zamanlama işlemlerinde kullanılabilir.

### 3.3. Sinyal Akış Diyagramı

```text
       230V AC MAINS INPUT
                |
                v
      INPUT SCALING & PROTECTION
                |
                v
          AMC1200
      ISOLATION AMPLIFIER
                |
                v
       ISOLATED ANALOG SIGNAL
                |
                v
             LM2901
          COMPARATOR
                |
                v
        SQUARE WAVE OUTPUT
                |
                v
       MICROCONTROLLER INPUT
```

## 🖥️ 4. Devre Şematiği

Aşağıdaki görselde projenin AMC1200 izolasyon yükselteci ve LM2901 karşılaştırıcı katından oluşan elektronik şematiği gösterilmektedir.

![Zero-Cross Detector Circuit Schematic](230V AC Zero-Cross Detector/zero-cross-schematic.png)

*Şekil 1. AMC1200 ve LM2901 tabanlı Zero-Cross Detector devre şematiği.*

## 📊 5. Simülasyon Sonuçları

Tasarlanan devre, simülasyon ortamında incelenerek sinyal işleme aşamaları doğrulanmıştır.

Simülasyon çalışmasında:

- 230V AC giriş sinyali uygulanmıştır.
- AMC1200 üzerinden izole analog sinyal elde edilmiştir.
- LM2901 karşılaştırıcı katı kullanılarak analog sinyal kare dalga formuna dönüştürülmüştür.
- LM2901 çıkışında sıfır geçiş algılamasında kullanılabilecek kare dalga sinyali gözlemlenmiştir.

![Zero-Cross Detector Simulation](zero-cross-simulation.png)

*Şekil 2. Zero-Cross Detector devresinin simülasyon sonuçları.*

## 🔧 6. Kullanılan Bileşenler

| Bileşen | Görevi |
|---|---|
| AMC1200 | İzole analog sinyal aktarımı |
| LM2901 | Karşılaştırma ve kare dalga üretimi |
| BYV26C | Hızlı toparlanmalı diyot |
| Dirençler | Gerilim ölçeklendirme ve sinyal işleme |
| Kondansatörler | Filtreleme ve sinyal düzenleme |

## 🎯 7. Uygulama Alanları

Bu tasarım, AC şebeke sinyaliyle senkronizasyon gerektiren çeşitli güç elektroniği uygulamalarında değerlendirilebilir.

- **UPS Sistemleri:** Şebeke geriliminin sıfır geçiş noktalarının algılanması ve senkronizasyon.
- **DC-AC İnverterler:** AC çıkış sinyalinin zamanlama ve senkronizasyon işlemleri.
- **Şebeke Senkronizasyonu:** AC sinyalinin faz ve zaman bilgilerinin izlenmesi.
- **Güç Elektroniği Kontrol Sistemleri:** Mikrodenetleyici tabanlı anahtarlama kontrolü.
- **AC Güç Kontrolü:** Şebekeye bağlı kontrol ve zamanlama uygulamaları.

## 🚧 8. Proje Durumu ve Geliştirme Planı

**Mevcut durum: Şematik tasarım ve simülasyon tamamlandı.**

| Geliştirme aşaması | Durum |
|---|---|
| Devre mimarisinin oluşturulması | Tamamlandı |
| AMC1200 izolasyon katının tasarlanması | Tamamlandı |
| LM2901 karşılaştırıcı katının tasarlanması | Tamamlandı |
| Simülasyon çalışmaları | Tamamlandı |
| Kare dalga çıkışının elde edilmesi | Başarılı |
| PCB tasarımı | Geliştirme aşamasında |
| Gerçek donanım testi | Planlanıyor |
| Mikrodenetleyici entegrasyonu | Planlanıyor |

### Gelecekteki geliştirmeler

- PCB tasarımının tamamlanması.
- Gerçek donanım üzerinde testlerin gerçekleştirilmesi.
- Sıfır geçiş algılama gecikmesinin ölçülmesi.
- Farklı giriş gerilimlerinde devre performansının incelenmesi.
- Mikrodenetleyici ile senkronizasyon testlerinin yapılması.
- UPS inverter kontrol sistemine entegrasyon.

## ⚠️ 9. Güvenlik Uyarısı

**DİKKAT: Bu proje 230V AC şebeke gerilimiyle çalışacak şekilde tasarlanmıştır.**

Şebeke gerilimi ölümcül elektrik çarpması ve yangın riski oluşturabilir.

- Yüksek gerilim ve düşük gerilim bölümleri arasında uygun galvanik izolasyon sağlanmalıdır.
- PCB tasarımında creepage ve clearance mesafeleri ilgili güvenlik standartlarına uygun belirlenmelidir.
- Giriş koruma elemanları ve uygun sigorta kullanılmalıdır.
- Testler yalnızca uygun izolasyon, koruma ve ölçüm ekipmanlarına sahip laboratuvar ortamında yapılmalıdır.
- AMC1200 kullanılması tek başına tüm sistemin güvenli olduğunu garanti etmez.

Bu proje eğitim, araştırma ve mühendislik geliştirme amacıyla paylaşılmaktadır.

## 👨‍💻 10. Geliştirici Hakkında

Bu proje; analog elektronik, galvanik izolasyon, sinyal işleme ve güç elektroniği alanlarında gerçekleştirilen bir mühendislik geliştirme çalışmasıdır.

**İlgi Alanları:** Güç Elektroniği • Gömülü Sistemler • Analog Elektronik • PCB Tasarımı • UPS ve İnverter Sistemleri

---

⭐ Projeyi faydalı bulduysanız GitHub deposuna yıldız vererek destek olabilirsiniz.
