# Java EE Örnekleri: JSF, JPA, REST ve SOAP

Java EE eğitimi sırasında yazılmış örnek projeler: JSF + PrimeFaces ile personel skor yönetimi, JPA/Hibernate denemeleri, Jersey ile REST servisi ve Apache Axis ile SOAP servis/istemci örnekleri.

> **Not:** Bu depo 2017 yılında eğitim/örnek amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

| Klasör | Ne yapar |
|---|---|
| `PersonelSkorYonetimi` | JSF 2.1 + PrimeFaces 6.1 web uygulaması. Giriş ekranı ve `/secure` altını koruyan `LoginFilter`, kullanıcı ve personel ekleme/listeleme, personele skor (değerlendirme) girme ve görüntüleme, PrimeFaces `gmap` ile harita sayfası, Apache POI ile Excel dışa aktarma. Veritabanı erişimi JPA (Hibernate) ile, ayrıca düz JDBC örneği (`jdbc/MyDatabase`). Klasördeki `README.md` Servlet ve JSF yaşam döngüsü üzerine ders notlarını içerir. |
| `Skor` | Konsoldan çalışan JPA/Hibernate denemeleri (`run/Islem*.java`): kayıt ekleme, ilişkiler (personel, adres, il, yol). |
| `Restfull` | Jersey 1.x REST servisi: `/merhaba`, iki sayıyı toplayan/çarpan `/mat` ve JSON kişi döndüren/ekleyen `/person` uçları. |
| `ServerSOAP` | Apache Axis 1 ile yayınlanan `Matematik` SOAP servisi (WSDL: `WebContent/wsdl/Matematik.wsdl`). |
| `clientSoap` | WSDL'den üretilmiş Axis istemcileri: `Matematik` servisi ve herkese açık GlobalWeather servisi (bu dış servis artık yayında değil). |

## Teknolojiler

- Java 8, Maven (`war`) — `ServerSOAP` ve `clientSoap` Maven değil, Eclipse Dynamic Web projesidir; jar'ları `WebContent/WEB-INF/lib` içindedir
- JSF 2.1.7, PrimeFaces 6.1, Hibernate 5.2.10 (JPA 2.1), MySQL Connector 5.1, Apache POI 3.7
- Jersey 1.8, Gson 2.8.1
- Apache Axis 1.x
- Tomcat 9

## Çalıştırma

1. Projeleri Eclipse'e alın (Maven olanları "Existing Maven Projects", diğerlerini "Existing Projects into Workspace") ve bir Tomcat 9 sunucusu tanımlayıp web projelerini ona ekleyin.
2. MySQL'de `skor` adlı bir veritabanı oluşturun. Bağlantı bilgileri `PersonelSkorYonetimi/src/META-INF/persistence.xml`, `Skor/src/META-INF/persistence.xml` ve `PersonelSkorYonetimi/src/com/mustafaergan/skor/jdbc/MyDatabase.java` içindedir; kendi kullanıcı adı ve şifrenizi yazın.
3. Harita sayfası (`secure/map.xhtml`) için kendi Google Maps API anahtarınızı `YOUR_KEY` yerine yazmanız gerekir.
4. `Skor` projesindeki örnekler `main` metodlu sınıflardır; Eclipse'te "Run As > Java Application" ile çalıştırılır. Bu proje `hbm2ddl.auto=create` kullandığı için her çalıştırmada tabloları silip yeniden oluşturur.
