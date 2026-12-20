## 5.1. Öznitelik Kaynağı ve Veri Sızıntısı Denetimi

UCI tarafından türetilmiş olarak tanımlanan CharContinuationRate, URLTitleMatchScore, URLCharProb ve TLDLegitimateProb değişkenleri hesaplama kaynakları açısından incelenecektir. Ayrıca URLSimilarityIndex gibi yüksek sınıf ayırt ediciliği gösterebilecek özellikler ve web sayfası içeriğinden elde edilen değişkenler, veri toplama sürecine bağlı yanlılık ve olası hedef bilgisi taşınması açısından denetlenecektir.

Özelliklerin hedef etiketten bağımsız, tekil gözlemden veya önceden mevcut bağımsız referans kaynaklarından elde edilip edilmediği değerlendirilecektir. Etiketlerden veya bütün veri setinden öğrenilen özelliklerin eğitim ve test verilerine ortak bilgi taşıması durumunda bunlar ana modelleme kümesinden çıkarılacaktır.

Özellik ve hedef değişken arasındaki tekil ilişki analizleri veri bölme işleminden sonra yalnızca eğitim verisi üzerinde gerçekleştirilecektir. Şüpheli özellikler için tüm aday özellikleri içeren referans değerlendirme ile sızıntı ve veri toplama yanlılığı açısından denetlenmiş özellik grubunun sonuçları duyarlılık analizi kapsamında karşılaştırılacaktır.

Veri bölme işlemi tamamlandıktan sonra test kümesi, model ve özellik seçimi kararlarında kullanılmayacak; yalnızca nihai performans değerlendirmesinde açılacaktır. Tüm öğrenilen dönüşümler ve öznitelik seçimi işlemleri eğitim verisi veya çapraz doğrulama katlarının eğitim bölümleri üzerinde gerçekleştirilecektir.