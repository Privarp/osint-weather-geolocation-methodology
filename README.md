Hava Durumu İle Coğrafi Konum Analizi
Açık Kaynak İstihbaratı (OSINT) süreçlerinde bir hedefin konumunu daraltmak için genellikle meta veriler veya coğrafi işaretler
kullanılır. Ancak bu verilerin bulunamadığı senaryolarda başka yollara başvurulur. Örneğin hedef kaynaktan elde edilen
anlık meteorolojik durum örnek olarak sıcaklık, havanın rüzgarlı/rüzgarsız olması veya sis durumu hedef kişinin konumunu
tespit ederken arama bölgesini daraltmak için kullanılabilir.
Bu çalışma dinamik hava durumu parametreleri üzerinden coğrafi konum tahmini yapılabilmesi için mantıksal altyapıyı, veri
kaynaklarını ve eşleştirme algoritmasını açıklamaktadır.
1. Veri Kaynakları ve Toplama süreci
Sistemin çalışabilmesi için iki temel veri kümesine ihtiyaç duyulmaktadır:
Sabit Coğrafi Veri
Analiz yapılmak istenen bölgeye (Örneğin Türkiye genelindeki il ve ilçelere) ait enlem, boylam ve rakım bilgilerini
içeren bir statik veri kümesi oluşturulur. Bu veri kümesi meteoroloji istasyonlarından dönen verilerin
haritalandırılmasında kullanılır.
2. Dinamik Meteorolojik Veri
Analiz anlık için küresel veya bölgesel hava durumu API'lerinden (Tercihen Open-Meteo) yararlanır. Her coğrafi nokta için
eş zamanlı olarak şu veriler/parametreler çekilir:
Sıcaklık (Santigrat cinsinden)
Rüzgar hızı ve yönü
WMO (Dünya Meteoroloji Örgütü) standart hava durumu kodları yani açık, sisli, yağmurlu vb.

Eşleştirme ve Puanlama Algoritması
Elde edilen veri (Örneğin bir fotoğraftan veya metinden tespit edilen tahmini hava durumu) mevcut tüm istasyon verileriyle
kıyaslanırken statik bir doğru/yanlış filtresi kıyaslanırsa fazlasıyla hata yapar en ufak bir detayın eksikliğinde direkt
olarak eleme yapar bu yüzden direkt olarak bir doğru/yanlış algoritması yerine ağırlıklı bir puanlama algoritması gerekir.
Tüm veriler doğru ve eksiksiz girilse bile hava durumu verilerinin istasyonlar arasında küçük sapmalar gösterebilmesi mümkündür.
Eşleşme skoru hesaplanırken kullanılan ağırlık dağılımı örneğin şu şekilde olabilir:
Sıcaklık payı (%45): Hedef sıcaklık değeri ile istasyondan alınan güncel veri arasındaki matematiksel fark (sapma) incelenir.
Fark büyüdükçe konumun olasılık puanı düşer.
Hava durumu eşleşmesi (%35) WMO kodlarının (Örneğin Kod 45 - Yoğun Sis) birebir uyuşamsı durumunda konuma tam puan eklenir
bulutlu ve yağış tipi, konum elemede en yüskek ayırt ediciliğe sahip unsurdur.
Rüzgar hızı sapması (%20) Rüzgar hızındaki benzerlik, özellikler birbirine yakın sıcaklıktaki bögleleri ayırt etmek için çok
yardımcıdır.

Analiz ve Görselleştirme Aşaması
Matematiksel kodlama sonucunda tüm lokasyonlar %0 ile %100 arasında bir olasılık skoruna sahip olur.
Yüksek olasılıklı alanlar (%85 ve üzeri): hedef parametrelerle neredeyse kusursuz eşleşen öncelikli araştırılması
gereken coğrafi bölgeleri temsil eder.
Orta Olasılıklı Alanlar (%65 - %84) Küçük sıcaklık veya rüzgar sapmaları nedeniyle ikincil öncelikle bırakılan bölgeledir.

Belirlenen eşik değerlerinin üzerindeki koordinatlar, coğrafi bilgi sistemleri (GIS) veya harita küütphaneleri üzerinden belirli
yarıçaplardaki çemberler halinde görselleştirilerek analistin arama uzayı yüzlerce kilometrekareden birkaç ilçelik dar bir alana
indirgenir. Yukarıda yazılan gibi Open-Meteo gibi bir API kullanılarakta yapılabileceği gibi direkt olarak Türkiyenin resmi
web sitesi'de kullanılabilir (mgm.gov.tr) Fakat bu web sitesinde geçmişe yönelik arama yoktur. Geçmişe yönelik arama için
e-Devlet üzerinden veriler talep edilmeli onay sürecinden geçmeli ve karşılığında belirli bir ücret ödenmelidir.
