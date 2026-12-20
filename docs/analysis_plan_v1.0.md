# URL ve İçerik Tabanlı Özniteliklerle Oltalama (Phishing) Web Sitesi Tespiti: Öznitelik Seçimi ve Model Karşılaştırması

**Araştırma önerisi ve ön kayıt protokolü — Sürüm 1.0**

## 1. Problem Tanımı ve Motivasyon

Oltalama (phishing) web siteleri, kullanıcıları meşru web sitelerini taklit ederek kişisel bilgilerini, hesap kimlik bilgilerini ve finansal verilerini paylaşmaya yönlendiren önemli bir siber güvenlik tehdididir. Geleneksel kara liste ve kural tabanlı tespit yöntemleri daha önce tanımlanmamış veya sürekli değişen oltalama sitelerini belirlemekte yetersiz kalabilmektedir. Bu nedenle URL yapısı ve web sayfası içeriğinden elde edilen özniteliklerin makine öğrenmesi yöntemleriyle değerlendirilmesi önem taşımaktadır.

Bununla birlikte, yüksek sınıflandırma başarısı tek başına güvenilir bir tespit sistemi anlamına gelmemektedir. Eğitim ve test kümelerinde aynı domain'e ait kayıtların bulunması, model performansının olduğundan yüksek tahmin edilmesine neden olabilir. Ayrıca çok sayıda özniteliğin kullanılması hesaplama maliyetini artırabileceği gibi gereksiz veya tekrarlı bilgilerin model üzerindeki etkisini de artırabilmektedir.

Bu çalışmada PhiUSIIL Phishing URL (Website) veri setinden yararlanılarak URL ve web sayfası içerik tabanlı özniteliklerin phishing tespitine katkısı incelenecek; farklı makine öğrenmesi algoritmaları, öznitelik seçimi yöntemleri ve veri bölme stratejileri karşılaştırılacaktır.

## 2. Literatürdeki Boşluk ve Araştırmanın Katkısı

Önceki çalışmalar URL, HTML ve hibrit özniteliklerin phishing tespitindeki etkisini ve çeşitli makine öğrenmesi modellerini incelemiştir. PhiUSIIL üzerinde gerçekleştirilen güncel araştırmalarda hibrit öznitelik seçimi ve model karşılaştırmaları ele alınmış; ayrıca domain ayrımlı değerlendirme ve adversarial dayanıklılık üzerine çalışmalar yayımlanmıştır.

Bununla birlikte, incelenen çalışmalar kapsamında PhiUSIIL'in hazır tablosal özniteliklerinin URL tabanlı, web sayfası içerik tabanlı ve birleşik gruplarının hem standart rastgele hem de domain ayrımlı değerlendirme koşullarında karşılaştırılması araştırılmaya değer bir konu olarak belirlenmiştir.

Çalışmanın beklenen katkıları şunlardır:

1. URL ve web sayfası içerik özniteliklerinin sınıflandırma başarısına bağımsız ve birleşik katkılarının değerlendirilmesi.
2. Rastgele örneklem ayrımı ile domain ayrımlı veri bölme stratejilerinin genellenebilirlik üzerindeki etkisinin incelenmesi.
3. Farklı öznitelik seçimi yöntemlerinin model performansı, kullanılan öznitelik sayısı ve hesaplama maliyeti açısından karşılaştırılması.

## 3. Araştırma Soruları ve Hipotezler

**RQ1:** PhiUSIIL veri setinde URL tabanlı, web sayfası içerik tabanlı ve birleşik öznitelik gruplarının phishing web sitesi tespit performansına katkıları nasıl farklılaşmaktadır?

**RQ2:** Rastgele örneklem bazlı veri bölme ile domain bazlı veri bölme yöntemleri arasında phishing tespit performansı açısından ne ölçüde farklılık bulunmaktadır?

**RQ3:** Öznitelik seçimi yöntemleri, phishing tespit performansını korurken kullanılan öznitelik sayısını ve hesaplama maliyetini azaltabilir mi?

Araştırma sorularını test etmek için aşağıdaki hipotezler belirlenmiştir:

**H1:** URL ve web sayfası içerik özniteliklerinin birlikte kullanılması, bu öznitelik gruplarının ayrı ayrı kullanılmasına kıyasla daha yüksek PR-AUC ve phishing Recall performansı sağlayacaktır.

**H2:** Domain bazlı veri ayrımı sonucunda elde edilen sınıflandırma performansı, rastgele örneklem bazlı veri ayrımına kıyasla daha düşük olacaktır.

**H3:** Öznitelik seçimi yöntemleri, kullanılan öznitelik sayısını azaltırken PR-AUC değerinde önceden belirlenen 0,01 mutlak kayıp sınırını aşmadan sınıflandırma performansını koruyabilecektir.

H3 kapsamında eğitim, tahmin ve öznitelik seçimi süreleri ayrıca değerlendirilecek; toplam işlem maliyetindeki değişim de raporlanacaktır.

## 4. Veri Seti

Çalışmada Prasad ve Chandra (2024) tarafından yayımlanan PhiUSIIL Phishing URL (Website) veri seti kullanılacaktır. Veri seti UCI Machine Learning Repository üzerinden erişilebilir durumdadır ve 235.795 örnek ile 54 öznitelikten oluşmaktadır. Veri setinde 134.850 meşru ve 100.945 phishing örneği bulunmaktadır.

Öznitelikler URL yapısından ve ilgili web sayfalarının kaynak kodlarından elde edilen sayısal, kategorik ve tamsayı değişkenlerden oluşmaktadır. Veri setinin resmî açıklamasında eksik değer bulunmadığı belirtilmekte; `FILENAME` sütununun modelleme açısından göz ardı edilmesi önerilmektedir.

Hedef değişken `Label` olarak tanımlanmıştır. Orijinal etiketlemede 0 phishing, 1 meşru web sitesini ifade etmektedir. Değerlendirme sırasında phishing sınıfı pozitif sınıf olarak ele alınacaktır.

Veri seti CC BY 4.0 lisansına sahiptir. UCI veri seti ve orijinal araştırma makalesi uygun biçimde kaynak gösterilecektir. Veri dosyasının sürüm, indirme tarihi ve SHA-256 kontrol özeti kaydedilecektir.

## 5. Öznitelik Grupları ve Deney Koşulları

Öznitelikler, veri setinin resmî değişken açıklamaları ve kaynak bilgileri dikkate alınarak üç temel grupta sınıflandırılacaktır:

- **URL tabanlı öznitelikler:** URL uzunluğu, domain uzunluğu, alt domain sayısı, karakter dağılımları, özel karakterler, TLD ve HTTPS gibi URL yapısına ilişkin değişkenler.
- **Web sayfası içerik tabanlı öznitelikler:** HTML satır yapısı, başlık, favicon, form alanları, gizli alanlar, iframe, JavaScript, CSS, görseller ve sayfa referanslarına ilişkin değişkenler.
- **Birleşik/türetilmiş öznitelikler:** URL-domain ve web sayfası başlığı arasındaki benzerlik gibi birden fazla bilgi kaynağını bir araya getiren değişkenler.

Öznitelik grupları, performans sonuçlarından bağımsız olarak veri sözlüğüne göre belirlenecek ve modelleme başlamadan önce sabitlenecektir.

Aşağıdaki altı deney koşulu uygulanacaktır:

| Deney | Öznitelik koşulu |
|---|---|
| E1 | Yalnızca URL tabanlı öznitelikler |
| E2 | Yalnızca web sayfası içerik tabanlı öznitelikler |
| E3 | URL ve içerik özniteliklerinin birleşimi |
| E4 | URL, içerik ve birleşik/türetilmiş özniteliklerin tamamı |
| E5 | Mutual Information ile seçilen ilk 15 öznitelik |
| E6 | Random Forest Feature Importance ile seçilen ilk 15 öznitelik |

Ham URL ve domain alanları model girdisi olarak doğrudan kullanılmayacak; URL yinelenen kayıt kontrolünde, domain ise gruplu veri bölme işleminde değerlendirilecektir. Düşük kardinaliteli kategorik özellikler gerekli durumlarda eğitim verisi içinde kodlanacaktır. `FILENAME` model girdisinden çıkarılacaktır.

## 6. Karşılaştırılacak Makine Öğrenmesi Modelleri

Araştırmada beş sınıflandırma algoritması kullanılacaktır:

1. **Logistic Regression:** Baseline model olarak kullanılacaktır.
2. **Decision Tree:** Temel karar ağacı yaklaşımını temsil edecektir.
3. **Random Forest:** Ensemble öğrenme yaklaşımını değerlendirecektir.
4. **XGBoost:** Gradient Boosting tabanlı sınıflandırma performansını değerlendirecektir.
5. **CatBoost:** Boosting tabanlı ve kategorik değişkenleri destekleyen alternatif model olarak kullanılacaktır.

Tüm algoritmalar aynı veri bölmeleri ve karşılaştırılabilir öznitelik koşulları üzerinde değerlendirilecektir.

Sürekli değişkenlerin ölçeklenmesi yalnızca ihtiyaç duyan modellerin işlem hattında gerçekleştirilecek; ağaç tabanlı modeller için gereksiz ölçekleme uygulanmayacaktır. Kategorik değişkenlerin kodlanması ve eksik değer işlemleri, gerekli olmaları durumunda, yalnızca eğitim verisinden öğrenilecektir.

## 7. Deney Tasarımı ve Veri Bölme Stratejisi

Araştırmada iki farklı veri bölme protokolü karşılaştırılacaktır:

**A. Rastgele örneklem bazlı bölme:** Sınıf dağılımını koruyan tabakalı veri bölme yöntemi kullanılarak yaklaşık %70 eğitim, %15 doğrulama ve %15 test kümesi oluşturulacaktır.

**B. Domain bazlı bölme:** Aynı kayıtlı domain'e ait örneklerin eğitim, doğrulama ve test kümelerinde birlikte bulunmasını engelleyen gruplu veri bölme yaklaşımı uygulanacaktır. Veri dağılımı ve grup büyüklüklerine bağlı olarak yaklaşık %70 eğitim, %15 doğrulama ve %15 test oranları hedeflenecektir.

Her iki protokolde veri bölme işlemi bütün ön işleme adımlarından önce gerçekleştirilecektir. Kodlama, ölçekleme, eksik değer işlemleri ve öznitelik seçimi yalnızca ilgili eğitim verisinden öğrenilecek; doğrulama ve test verilerine öğrenilmiş dönüşümler uygulanacaktır.

Hiperparametre optimizasyonu yalnızca eğitim kümesi içinde beş katlı çapraz doğrulama ile gerçekleştirilecektir. Çapraz doğrulama sonuçları ortalama ve standart sapma ile raporlanacaktır. Doğrulama kümesi, model yapılandırmalarının ve gerekli karar eşiklerinin nihai seçiminde kullanılacaktır.

Model ve deney yapılandırmaları sabitlendikten sonra eğitim ve doğrulama kümeleri birleştirilerek model yeniden eğitilecek, bağımsız test kümesi yalnızca nihai performans değerlendirmesi için kullanılacaktır.

Rastgele ve domain bazlı değerlendirmelerde aynı model, öznitelik koşulları ve değerlendirme metrikleri kullanılacak; iki protokol arasındaki performans farklılıkları genellenebilirlik açısından yorumlanacaktır.

Öznitelik seçimi ve hiperparametre optimizasyonunda test verisi kesinlikle kullanılmayacaktır. Aynı rastgele tohum ve kat bölmeleri karşılaştırılan modeller arasında korunacaktır.

## 8. Performans Metrikleri

Phishing tespitinde yanlışlıkla meşru olarak sınıflandırılan phishing örnekleri önemli güvenlik riski oluşturduğundan değerlendirmede yalnızca doğruluk oranı kullanılmayacaktır.

Birincil performans metriği **PR-AUC (Average Precision)** olarak belirlenmiştir. Phishing sınıfına ait Recall temel güvenlik göstergesi olarak ayrıca değerlendirilecektir.

İkincil metrikler:

- Accuracy
- Precision
- Recall
- F1-Score
- Balanced Accuracy
- ROC-AUC
- Confusion Matrix
- Eğitim süresi
- Tahmin süresi
- Öznitelik seçimi süresi
- Kullanılan öznitelik sayısı

Performans sonuçları beş tekrar üzerinden ortalama ve standart sapma ile raporlanacaktır.

## 9. İstatistiksel Analiz Planı

Model ve öznitelik gruplarının performansları aynı veri bölme koşullarındaki eşleştirilmiş sonuçlar üzerinden karşılaştırılacaktır.

İki yöntemin karşılaştırılmasında eşleştirilmiş Wilcoxon işaretli sıralar testi kullanılacaktır. Birden fazla algoritmanın karşılaştırılmasında öncelikle Friedman testi uygulanacak, gerekli durumlarda önceden belirlenmiş ikili karşılaştırmalar Wilcoxon testi ve Holm düzeltmesiyle değerlendirilecektir.

Etki büyüklükleri eşleştirilmiş karşılaştırmalar için rank-biserial correlation ile raporlanacaktır. Ana test sonuçları için domain gruplarını koruyan bootstrap yaklaşımıyla %95 güven aralıkları hesaplanacaktır.

H3 kapsamında öznitelik seçimi sonrasında PR-AUC performansının tam özellikli modele göre 0,01'den fazla düşmediği, önceden belirlenen tek yönlü eşdeğerlik/alt sınır yaklaşımıyla değerlendirilecektir.

İstatistiksel anlamlılık düzeyi 0,05 olarak belirlenecektir. p-değerleri tek başına yorumlanmayacak; etki büyüklüğü, güven aralığı ve ortalama performans farkları birlikte raporlanacaktır.

Beş tekrarın istatistiksel gücü sınırlı olabileceğinden test sonuçları bu kısıt dikkate alınarak yorumlanacaktır.

## 10. Araştırma Etiği ve p-Hacking / HARKing Önlemleri

Araştırma soruları ve hipotezler model eğitimine başlamadan önce belirlenerek bu protokolde kayıt altına alınacaktır.

P-hacking ve HARKing riskini azaltmak amacıyla:

- Rastgele tohumlar, veri bölme yöntemleri, birincil metrik ve deney koşulları önceden sabitlenecektir.
- Hiperparametre arama alanları test sonuçları görülmeden belirlenecektir.
- Test verisi model seçimi, özellik seçimi veya hiperparametre optimizasyonunda kullanılmayacaktır.
- Planlanan bütün model ve öznitelik koşullarının sonuçları raporlanacaktır.
- Başarısız veya beklenmedik deneyler sonuç tablolarından çıkarılmayacaktır.
- Sonradan gerçekleştirilen analizler keşifsel olarak etiketlenecek; araştırma hipotezleri geriye dönük değiştirilmiş gibi sunulmayacaktır.
- Protokolde gerekli değişiklikler tarih, gerekçe ve sürüm bilgisiyle kaydedilecektir.

Kod, kullanılan kütüphane sürümleri, rastgelelik tohumları ve deney günlükleri saklanarak tekrarlanabilirlik sağlanacaktır.

Üretken yapay zekâ araçlarından alınan kodlama ve dil desteği bildiride açıklanacak; bilimsel kaynak ve sonuçların doğrulanması araştırmacının sorumluluğunda olacaktır.

## 11. Riskler ve Sınırlılıklar

Çalışmada karşılaşılması beklenen temel riskler şunlardır:

- Yinelenen URL veya aynı domain'e ait kayıtların farklı veri kümelerine dağılması nedeniyle veri sızıntısı oluşması.
- Domain bazlı bölmede sınıf dağılımının rastgele bölmeye göre farklılaşması.
- Bazı türetilmiş özniteliklerin kaynak veya hedefle ilişkili bilgi taşıması.
- URL ve HTML özellik gruplarının semantik olarak tamamen bağımsız olmaması.
- Hiperparametre optimizasyonu ve tekrarlı deneylerin hesaplama süresini artırması.
- Tek veri seti kullanılması nedeniyle farklı zaman dönemlerine ve farklı phishing kaynaklarına genellenebilirliğin sınırlı kalması.

Bu riskler EDA, veri bölme kontrolü, öznitelik kaynağı incelemesi ve duyarlılık analizleriyle değerlendirilecektir.

## 12. Zaman ve İş Planı

| Aşama | Planlanan faaliyet 
| 1 | Literatür taraması ve araştırma önerisinin tamamlanması 
| 2 | Veri setinin edinilmesi, EDA ve öznitelik sınıflandırması 
| 3 | Veri ön işleme ve veri bölme protokollerinin uygulanması 
| 4 | Baseline ve karşılaştırmalı model deneyleri 
| 5 | Öznitelik seçimi, optimizasyon ve duyarlılık analizleri 
| 6 | İstatistiksel değerlendirme ve sonuçların yorumlanması 

**Araştırma protokolünün durumu:** Bu belge, model eğitiminden önce hazırlanmış ön kayıt planıdır. EDA sırasında tespit edilecek veri yapısı sorunları ve uygulanabilirlik kısıtları, model performansları incelenmeden önce gerekçeli biçimde kaydedilecek ve gerektiğinde yeni protokol sürümü oluşturulacaktır.