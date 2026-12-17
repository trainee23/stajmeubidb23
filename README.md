# stajmeubidb23

# Otomatik Veritabanı, Tablo ve Web Formu Kayıt Uygulaması

Mersin Üniversitesi Bilgi İşlem Daire Başkanlığı (Yazılım Hizmetleri Şube Müdürlüğü) bünyesinde gerçekleştirilen 40 iş günlük Web Programlama stajı kapsamında geliştirilen uygulama. Kullanıcı tarafından girilen bilgileri/dataları HTML form sayfası aracılığıyla backend tarafında PHP betiği üzerinden veritabanı ve tablonun otomatik oluşumunun sağlanması, oluşumun başarıyla sağlanıp sağlanamaması ile ilgili PHP ve Javascript ile geri dönüş bildirimlerinin yapılması, veritabanına verilerin aktarılması ve farklı yöntemlerle (PHP, phpMyAdmin ve CMD/SQL) veritabanı, veritabanı tablosu oluşturma ve veritabanı yönetim süreçlerini (veri ekleme, silme, düzenleme, satır ve sütün ekleyip kaldırma, veri filtreleme vb. işlemler) kapsar.

## Temel İşlevler

* **PHP ile Otomatik Veritabanı ve Tablo Oluşturma:** Uygulama çalıştırıldığında veya ilgili PHP betiği işlendiğinde gerekli veritabanını ve tabloyu kod üzerinden otomatik olarak oluşturma.
* **Form Verilerinin Tabloya Aktarılması:** Web formu aracılığıyla girilen bilgileri işleyerek oluşturulan veritabanındaki ilgili tabloya kayıt ekleme.
* **Çoklu Yöntemle Veritabanı ve Tablo Kurulumu:**
  * PHP kodu ile otomatik oluşturma
  * **phpMyAdmin** arayüzü üzerinden manuel veritabanı ve tablo oluşturma
  * **CMD / Terminal** üzerinden doğrudan SQL komutlarıyla veritabanı ve tablo oluşturma
* **Veritabanı Yönetim İşlemleri:** Tablo yapısı düzenleme, kayıt ekleme/görüntüleme/yönetme ve veritabanı bakım/yönetim operasyonları.

## Kullanılan Teknolojiler ve Araçlar

* **Backend:** PHP
* **Veritabanı:** MySQL / MariaDB
* **Frontend:** HTML, JavaScript
* **Veritabanı Yönetimi:** phpMyAdmin, Komut Satırı / Terminal (CMD & SQL)

## Kurulum ve Çalıştırma

1. Web sunucusu (örneğin Apache/XAMPP/WAMP) ve MySQL servisinin çalışır durumda olduğundan emin olun.
2. Proje dosyalarını web sunucusunun yayın dizinine yerleştirin.
3. İlgili HTML dosyasını tarayıcı üzerinden çalıştırarak PHP sayfasının tetiklenmesini ve veritabanı ile tablonun otomatik  olarak oluşturularak verilerin veritabanına aktarılmasını sağlayın (ayrıca işlemin sonunda isteğe bağlı bir alternatif olarak phpMyAdmin ya da CMD üzerinden SQL komutlarıyla veritabanı oluşum/kurulumlarını yapın).
4. Form ekranı üzerinden yapılan veri girişlerinin başarıyla veritabanının oluşturularak tabloya eklendiği bildirimlerini aldığınızdan emin olun. 
