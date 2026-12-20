# URL ve İçerik Tabanlı Özniteliklerle Oltalama (Phishing) Web Sitesi Tespiti

Bu depo, **"URL ve İçerik Tabanlı Özniteliklerle Oltalama (Phishing) Web Sitesi Tespiti: Öznitelik Seçimi ve Model Karşılaştırması"** başlıklı akademik çalışma kapsamında gerçekleştirilen veri analizi, makine öğrenmesi deneyleri ve sonuç değerlendirmelerini içermektedir.

Çalışmanın temel amacı, URL ve web sayfası içeriğinden elde edilen öznitelikleri kullanarak oltalama (phishing) web sitelerinin tespit edilmesini incelemek; farklı öznitelik gruplarının ve öznitelik seçimi yöntemlerinin sınıflandırma performansına etkisini değerlendirmektir.

## 1. Veri Seti

Deneylerde, Prasad ve Chandra tarafından sunulan **PhiUSIIL Phishing URL (Website)** veri seti kullanılmıştır.

- **Kaynak:** [UCI Machine Learning Repository – PhiUSIIL Phishing URL (Website)](https://archive.ics.uci.edu/dataset/967/phiusiil-phishing-url-dataset)
- **Toplam kayıt sayısı:** 235.795
- **Öznitelik sayısı:** 54
- **Eksik değer:** Bulunmamaktadır.
- **Oltalama kayıtları:** 100.945 (%42,81)
- **Meşru kayıtlar:** 134.850 (%57,19)

Veri setindeki öznitelikler üç grupta incelenmiştir:

| Öznitelik Grubu | Öznitelik Sayısı |
|---|---:|
| URL tabanlı | 25 |
| İçerik tabanlı | 27 |
| Hibrit | 2 |
| **Toplam** | **54** |

Hedef değişken olan `label` sütununda `0` oltalama, `1` ise meşru web sitelerini temsil etmektedir.

Ham URL, Domain, Title ve FILENAME alanları doğrudan model girdisi olarak kullanılmamıştır. Modelleme öncesinde TLD kategorik değişken olarak ele alınmıştır.

## 2. Öznitelik Profilleri

Farklı öznitelik gruplarının ve öznitelik azaltma yaklaşımlarının performansa etkisini incelemek amacıyla üç profil oluşturulmuştur.

| Profil | Öznitelik Sayısı | Açıklama |
|---|---:|---|
| Baseline | 48 | Ana deneylerde kullanılan temel öznitelik profili |
| Sensitivity | 42 | Temel profilden altı HTML/kaynak sayım özniteliğinin çıkarılmasıyla oluşturulan duyarlılık profili |
| MI Top 10 | 10 | Mutual Information yöntemiyle seçilen en bilgilendirici 10 öznitelik |

Başlangıçtaki model adayı öznitelikler arasından `URLSimilarityIndex`, `TLDLegitimateProb` ve `URLCharProb`, hedef değişkenle olağan dışı düzeyde ilişkili olabilecekleri değerlendirildiği için ana modellemeden çıkarılmıştır. Bu durum, söz konusu değişkenlerin kesin olarak veri sızıntısı içerdiği anlamına gelmemektedir.

42 öznitelikli duyarlılık profilinde ayrıca `NoOfExternalRef`, `NoOfSelfRef`, `NoOfImage`, `NoOfJS`, `NoOfCSS` ve `NoOfEmptyRef` değişkenleri çıkarılmıştır.

MI Top 10 profili, temel profile göre öznitelik sayısını **%79,17 azaltmaktadır**. Öznitelik seçimi yalnızca eğitim verisi kullanılarak gerçekleştirilmiştir.

## 3. Veri Bölme ve Deney Tasarımı

Değerlendirmede, aynı URL veya domain'e ait kayıtların eğitim ve test kümelerine birlikte dağılmasından kaynaklanabilecek iyimser performans sonuçlarını azaltmak amacıyla iki ayrı veri bölme protokolü uygulanmıştır:

- **URL bazlı bölme:** Aynı tam URL'ye ait kayıtlar aynı veri bölümünde tutulmuştur.
- **Domain bazlı bölme:** Aynı kayıtlı alan adına (eTLD+1) ait kayıtlar aynı veri bölümünde tutulmuştur.

Her iki protokolde de veri seti %70 eğitim, %15 doğrulama ve %15 test olacak şekilde ayrılmıştır. Eğitim, doğrulama ve test kümeleri arasında grup örtüşmesi bulunmamaktadır.

## 4. Kullanılan Makine Öğrenmesi Modelleri

Çalışmada dört sınıflandırma algoritması karşılaştırılmıştır:

1. Lojistik Regresyon (Logistic Regression)
2. Rastgele Orman (Random Forest)
3. XGBoost
4. CatBoost

Hiperparametre seçimi, grup yapısını koruyan çapraz doğrulama yaklaşımıyla gerçekleştirilmiştir. Temel öznitelik profili üzerinde yapılan model seçimi sonucunda elde edilen hiperparametreler, diğer öznitelik profillerinin karşılaştırılmasında da kullanılmıştır.

## 5. Değerlendirme Metrikleri ve İstatistiksel Analiz

Modellerin performansını değerlendirmek için aşağıdaki metriklerden yararlanılmıştır:

- Accuracy (Doğruluk)
- Precision (Kesinlik)
- Recall (Duyarlılık)
- F1-score
- Average Precision (AP)

Oltalama sınıfı pozitif sınıf olarak tanımlanmış ve eşik değerine bağlı sınıflandırma metriklerinde 0,5 karar eşiği kullanılmıştır.

Model karşılaştırmalarının istatistiksel değerlendirmesinde tekrarlı grup çapraz doğrulama sonuçları, Friedman testi, grup bazlı bootstrap güven aralıkları ve Holm düzeltmeli McNemar testlerinden yararlanılmıştır.

## 6. Temel Bulgular

Deneyler sonucunda öne çıkan bulgular şunlardır:

- İçerik tabanlı öznitelikler, URL tabanlı özniteliklere kıyasla daha yüksek doğrulama başarımı sağlamıştır.
- URL ve içerik tabanlı özniteliklerin birlikte kullanılması en yüksek doğrulama performansını elde etmiştir.
- 48 öznitelikli temel profilde en yüksek test performansı XGBoost modeliyle elde edilmiştir.
- Domain bazlı test protokolünde XGBoost, doğruluk ve Average Precision metriklerinde 1,0000 değerine ulaşmıştır.
- Mutual Information ile seçilen 10 öznitelikli profil, öznitelik sayısını %79,17 azaltırken tüm model ve veri bölme protokolü karşılaştırmalarında Average Precision kaybını 0,01'in altında tutmuştur.
- Bununla birlikte, özellikle Lojistik Regresyon modelinde öznitelik azaltımı doğruluk değerinde daha belirgin bir düşüşe neden olmuştur.

Sonuçlar, öznitelik sayısının azaltılmasıyla yüksek sıralama performansının korunabildiğini; ancak performans değerlendirmesinde Accuracy ve Average Precision gibi farklı metriklerin birlikte ele alınması gerektiğini göstermektedir.

## 7. Depo İçeriği

Bu depoda çalışmaya ait aşağıdaki materyallere yer verilmektedir:

- Veri keşfi ve ön işleme analizleri
- Veri sızıntısı incelemesi ve veri bölme çalışmaları
- Makine öğrenmesi modellerinin eğitim ve değerlendirme kodları
- Öznitelik seçimi ve karşılaştırma analizleri
- İstatistiksel analiz çıktıları
- Makalede kullanılan sonuç tabloları ve grafikler

## 8. Veri Seti Kaynağı

Prasad, A. ve Chandra, S. (2024). *PhiUSIIL Phishing URL (Website).* UCI Machine Learning Repository.

Veri setine UCI Machine Learning Repository üzerinden erişilebilir:  
https://archive.ics.uci.edu/dataset/967/phiusiil-phishing-url-dataset


