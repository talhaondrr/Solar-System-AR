# AR Solar System Simulation

## Proje Başlığı

**AR Solar System Simulation**  
**Artırılmış Gerçeklik ile Güneş Sistemi Simülasyonu**

---

## Proje Özeti

Bu proje, Güneş Sistemi’ni artırılmış gerçeklik teknolojisi kullanarak üç boyutlu ve etkileşimli şekilde göstermeyi amaçlayan bir karma gerçeklilik projesidir.

Geleneksel eğitim materyallerinde Güneş Sistemi genellikle iki boyutlu görseller veya yazılı anlatımlar üzerinden öğretilmektedir. Bu durum, öğrencilerin gezegenlerin konumlarını, yörünge mantığını ve Güneş etrafındaki hareketlerini anlamasını zorlaştırabilir.

Bu projede kullanıcı, kamera aracılığıyla sanal Güneş Sistemi modelini gerçek ortam üzerinde görüntüleyebilir. Böylece gezegenlerin uzaydaki dizilimi ve hareketleri daha görsel, anlaşılır ve dikkat çekici hale getirilmiştir.

---

## Çözülen Problem

Proje, uzay ve Güneş Sistemi konularının daha etkili öğretilmesi problemine çözüm sunmayı hedeflemektedir.

İki boyutlu kitap görselleri veya sabit animasyonlar yerine artırılmış gerçeklik kullanılarak kullanıcıya daha etkileşimli bir öğrenme deneyimi sunulmaktadır.

Bu sayede özellikle öğrenciler:

- Gezegenlerin konumlarını daha kolay algılayabilir.
- Güneş Sistemi’nin genel yapısını üç boyutlu olarak inceleyebilir.
- Gezegenlerin Güneş etrafındaki hareket mantığını daha iyi anlayabilir.
- Eğitim sürecinde daha görsel ve ilgi çekici bir materyal kullanabilir.

---

## Karma Gerçeklilik / Artırılmış Gerçeklik Unsuru

Projede karma gerçeklilik unsuru olarak **telefon tabanlı artırılmış gerçeklik** kullanılmıştır.

Kullanıcı telefon kamerasını kullanarak gerçek dünyayı görüntüler. Uygulama ise bu gerçek görüntünün üzerine sanal 3D Güneş Sistemi modelini yerleştirir.

Bu yapı sayesinde gerçek dünya ortamı ile sanal gezegen modelleri bir araya getirilmiş olur. Bu nedenle proje artırılmış gerçeklik / karma gerçeklilik kapsamında değerlendirilmektedir.

---

## Kullanılan Teknolojiler

- Unity 2019.2.0f1
- C#
- Vuforia / AR altyapısı
- 3D gezegen modelleri
- Kamera tabanlı artırılmış gerçeklik
- GitHub
- Trello

---

## Proje İçeriği

Projede temel olarak aşağıdaki bileşenler bulunmaktadır:

- Güneş modeli
- Gezegen modelleri
- Markerless AR sahnesi
- Kamera ile görüntüleme yapısı
- Gezegenlerin hareket sistemi
- AR yerleştirme mantığı
- Gezegen seçme / hedef değiştirme sistemi
- Proje dokümantasyonu
- Trello görev planlaması
- SWOT analizi
- RAMS değerlendirmesi
- THS öz değerlendirmesi

---

## Ana Sahne

Projede kullanılan ana Unity sahnesi:

`Assets/Scenes/MarkerLessAR.unity`

Alternatif sahne:

`Assets/Scenes/SampleScene.unity`

---

## Kurulum ve Çalıştırma

Projeyi çalıştırmak için önerilen Unity sürümü:

`Unity 2019.2.0f1`

Kurulum adımları:

1. Proje klasörü bilgisayara indirilir.
2. Unity Hub açılır.
3. `Add project from disk` seçeneği ile proje klasörü eklenir.
4. Unity sürümü olarak `2019.2.0f1` seçilir.
5. Proje açıldıktan sonra `Assets/Scenes/MarkerLessAR.unity` sahnesi açılır.
6. Console üzerinde kırmızı hata olup olmadığı kontrol edilir.
7. Play tuşu ile proje çalıştırılır.

---

## GitHub Repo Bağlantısı

GitHub repo bağlantısı:

`https://github.com/talhaondrr/Solar-System-AR`

---

## Trello Görev Panosu

Proje yönetimi için Trello panosu oluşturulmuştur.

Trello panosunda görevler şu başlıklar altında takip edilmiştir:

- Yapılacaklar
- Devam Edenler
- Tamamlananlar
- Notlar / Eksikler

Trello pano bağlantısı:

`https://trello.com/invite/b/6a4e787311543ec81f87b4ee/ATTIbc7d3ee51b03a5cd6e02ea63bf4db5329EDF6C32/ar-solar-system-mr-project`

---

## Trello Görev Planlaması Özeti

### Yapılacaklar

- Proje başlığının belirlenmesi
- Proje amacının belirlenmesi
- Unity projesinin incelenmesi
- AR sahnesinin test edilmesi
- Video senaryosunun hazırlanması

### Devam Edenler

- Gezegen boyutlarının düzenlenmesi
- AR kamera görüntüsünün kontrol edilmesi
- Proje dokümantasyonunun hazırlanması
- Video anlatımı için içeriklerin düzenlenmesi

### Tamamlananlar

- Proje fikrinin seçilmesi
- Hazır Unity projesinin temin edilmesi
- Unity 2019.2.0f1 sürümünün kurulması
- MarkerLessAR sahnesinin açılması
- Console üzerinde kırmızı hata olmadığı kontrol edilmesi
- GitHub reposunun oluşturulması
- Trello panosunun oluşturulması

### Notlar / Eksikler

- Proje prototip aşamasındadır.
- Gerçek kullanıcı testi yapılmamıştır.
- Mobil cihaz testleri sınırlıdır.
- iOS cihazlarda test için Mac ve Xcode gereksinimi bulunmaktadır.
- AR kamera görüntüsünde ölçek ve konumlandırma ayarları geliştirilebilir.

---

# SWOT Analizi

## Güçlü Yönler

- Proje, Güneş Sistemi’ni üç boyutlu ve etkileşimli şekilde göstermektedir.
- Artırılmış gerçeklik sayesinde daha dikkat çekici bir öğrenme deneyimi sunmaktadır.
- Eğitim alanında kullanılabilecek görsel bir materyal oluşturur.
- Unity üzerinde geliştirildiği için proje genişletilebilir yapıdadır.
- Gezegenler ve sahne yapısı ileride yeni özellikler eklemeye uygundur.

## Zayıf Yönler

- Proje eski bir Unity sürümü ve eski AR altyapısı ile geliştirilmiştir.
- Yeni Unity sürümlerinde uyumluluk problemleri yaşanabilir.
- AR kamera görüntüsünde ölçek ve konumlandırma sorunları oluşabilir.
- Mobil cihaz performansına bağlı olarak görüntüleme kalitesi değişebilir.
- Proje henüz son kullanıcılar üzerinde kapsamlı şekilde test edilmemiştir.

## Fırsatlar

- Fen bilimleri ve astronomi derslerinde eğitim materyali olarak kullanılabilir.
- Okullarda, müzelerde veya bilim etkinliklerinde geliştirilebilir.
- Gezegen bilgi ekranı, sesli anlatım ve quiz sistemi eklenerek daha kapsamlı hale getirilebilir.
- Mobil AR teknolojilerinin yaygınlaşmasıyla daha geniş kullanıcı kitlesine ulaşabilir.
- Proje ileride farklı uzay konuları için genişletilebilir.

## Tehditler

- Benzer artırılmış gerçeklik eğitim uygulamaları bulunmaktadır.
- Bazı mobil cihazlar AR özelliklerini yeterli düzeyde desteklemeyebilir.
- Eski AR kütüphanelerinin desteklenmemesi ileride bakım sorunları oluşturabilir.
- Performans sorunları kullanıcı deneyimini olumsuz etkileyebilir.
- Gerçek eğitim ortamında test edilmediği için kullanım verimliliği henüz kesinleşmemiştir.

---

# RAMS Değerlendirmesi

RAMS; güvenilirlik, erişilebilirlik, bakım yapılabilirlik ve emniyet ilkelerinden oluşmaktadır.

## Reliability - Güvenilirlik

Projenin temel çalışma mantığı Unity sahnesi üzerinde test edilmiştir. Güneş Sistemi modeli, kamera ve AR yerleştirme sistemi belirli koşullar altında çalışmaktadır. Ancak farklı mobil cihazlarda testler artırılarak güvenilirlik seviyesi geliştirilebilir.

## Availability - Erişilebilirlik

Proje mobil cihazlar üzerinden kullanılabilecek şekilde tasarlanmıştır. Kullanıcı, telefon kamerası ile uygulamayı çalıştırarak Güneş Sistemi modelini görüntüleyebilir. Ancak iOS cihazlarda test için Mac ve Xcode gereksinimi erişilebilirliği sınırlayabilir.

## Maintainability - Bakım Yapılabilirlik

Projede gezegen modelleri, sahne yapısı ve script dosyaları ayrı bileşenler halinde bulunmaktadır. Bu sayede ileride yeni gezegen bilgileri, kullanıcı arayüzü, sesli anlatım veya quiz sistemi gibi özellikler eklenebilir.

Bu proje için en belirgin RAMS ilkesi **bakım yapılabilirliktir**. Çünkü proje yapısı geliştirilmeye ve yeni özellik eklenmesine uygundur.

## Safety - Emniyet

AR uygulamalarında kullanıcı telefon kamerasına odaklandığı için çevresindeki fiziksel nesneleri fark etmeyebilir. Bu nedenle uygulama kullanılırken güvenli ve açık bir alanda olunması önemlidir. Kullanıcıların yürürken veya kalabalık ortamlarda uygulamayı kullanmaması önerilir.

---

# Teknoloji Hazırlık Seviyesi - THS

Bu proje **THS 4** seviyesinde değerlendirilmektedir.

## THS 4 Gerekçesi

Projenin temel bileşenleri Unity geliştirme ortamında hazırlanmış ve çalıştırılabilir prototip düzeyine getirilmiştir. AR sahnesi, kamera yapısı, Güneş Sistemi modeli ve gezegen hareketleri proje içerisinde bulunmaktadır.

Ancak proje henüz gerçek kullanıcılarla kapsamlı olarak test edilmemiştir. Ayrıca mobil cihazlarda geniş çaplı performans ve kullanılabilirlik testleri yapılmamıştır. Bu nedenle proje tam ürün seviyesinde değil, geliştirme ortamında doğrulanmış prototip seviyesindedir.

Bu sebeple proje için uygun seviye:

**THS 4 - Laboratuvar / geliştirme ortamında doğrulanmış prototip**

---

## Proje Durumu

Proje şu an prototip aşamasındadır.

Tamamlanan kısımlar:

- Proje fikri belirlenmiştir.
- Unity projesi incelenmiştir.
- Ana AR sahnesi açılmıştır.
- Console üzerinde kırmızı hata olmadığı kontrol edilmiştir.
- GitHub reposu oluşturulmuştur.
- Trello görev panosu hazırlanmıştır.
- SWOT analizi yapılmıştır.
- RAMS değerlendirmesi hazırlanmıştır.
- THS öz değerlendirmesi yapılmıştır.

Devam eden / geliştirilebilecek kısımlar:

- Gezegen ölçeklerinin daha iyi ayarlanması
- Mobil cihazlarda daha kapsamlı test yapılması
- Gezegenlere tıklayınca detaylı bilgi ekranı eklenmesi
- Sesli anlatım desteği eklenmesi
- Quiz veya etkileşimli öğrenme bölümü eklenmesi
- Kullanıcı deneyiminin iyileştirilmesi

---

## Karşılaşılan Zorluklar

Proje geliştirme sürecinde bazı zorluklarla karşılaşılmıştır:

- Projenin eski Unity sürümüyle geliştirilmiş olması
- Yeni Unity sürümlerinde uyumluluk sorunları yaşanma ihtimali
- AR kamera görüntüsünde ölçeklendirme problemleri
- Mid Air Positioner yapısının sahne yerleşiminde zorunlu olması
- iOS cihazda test için Mac ve Xcode gereksinimi
- Mobil cihazlarda performansın cihaza göre değişebilmesi

---

## Gelecekte Eklenebilecek Özellikler

İlerleyen aşamalarda projeye şu özellikler eklenebilir:

- Gezegenlere tıklanınca detaylı bilgi ekranı
- Gezegenlerin büyük gösterildiği ayrı inceleme sayfası
- Sesli anlatım
- Gezegenler arası karşılaştırma
- Quiz sistemi
- Kullanıcı dostu arayüz
- Daha gerçekçi ölçeklendirme
- Daha güncel AR Foundation altyapısına geçiş
- Android ve iOS cihazlarda kapsamlı test

---

## Video Tanıtım İçeriği

Proje tanıtım videosunda şu başlıklar anlatılacaktır:

1. Proje başlığı ve kısa özet
2. Hangi problemi çözdüğü
3. Karma gerçeklilik / AR unsurunun nasıl kullanıldığı
4. Unity projesinin gösterilmesi
5. GitHub reposunun gösterilmesi
6. Trello görev panosunun gösterilmesi
7. SWOT analizi özeti
8. RAMS ilkelerinden örnek
9. THS seviyesi ve gerekçesi
10. Eksikler ve karşılaşılan zorluklar

---

## Video İçin Kısa Açıklama

Bu proje, artırılmış gerçeklik teknolojisi kullanarak Güneş Sistemi’ni gerçek dünya görüntüsü üzerine yerleştirmeyi amaçlayan bir eğitim prototipidir. Projede Unity ve AR altyapısı kullanılmıştır. Proje prototip aşamasında olup THS 4 seviyesinde değerlendirilmektedir.

---

## Geliştirici Bilgileri

Ad Soyad: **Talha Nuri Önder**  
Okul Numarası: **210541054**  

Grup Bilgisi:

**Tek kişilik grup – tüm sorumluluk bana aittir.**

Projede üstlenilen sorumluluklar:

- Proje fikrinin belirlenmesi
- Unity projesinin incelenmesi
- AR sahnesinin açılması ve test edilmesi
- GitHub reposunun oluşturulması
- Trello görev panosunun hazırlanması
- SWOT analizi
- RAMS değerlendirmesi
- THS öz değerlendirmesi
- Video içerik planlaması
- Proje dokümantasyonu

---

## Lisans / Not

Bu proje eğitim amacıyla hazırlanmıştır. Proje, karma gerçeklilik dersi kapsamında prototip olarak sunulacaktır.