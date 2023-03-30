Senaryo Birbirleri ile haberleşen minimum iki microservice'in olduğu bir yapı tasarlayarak, basit bir telefon rehberi uygulaması oluşturulması sağlanacaktır. <br />
Beklenen işlevler: <br />
• Rehberde kişi oluşturma <br />
• Rehberde kişi kaldırma <br />
• Rehberdeki kişiye iletişim bilgisi ekleme <br />
• Rehberdeki kişiden iletişim bilgisi kaldırma <br />
• Rehberdeki kişilerin listelenmesi <br />
• Rehberdeki bir kişiyle ilgili iletişim bilgilerinin de yer aldığı detay bilgilerin getirilmesi <br />
• Rehberdeki kişilerin bulundukları konuma göre istatistiklerini çıkartan bir rapor talebi <br />
• Sistemin oluşturduğu raporların listelenmesi <br />
• Sistemin oluşturduğu bir raporun detay bilgilerinin getirilmesi <br />
<br />
Teknik Tasarım <br />
Kişiler: Sistemde teorik anlamda sınırsız sayıda kişi kaydı yapılabilecektir. Her kişiye bağlı iletişim bilgileri de yine sınırsız bir biçimde eklenebilmelidir. <br />
<br />
Karşılanması beklenen veri yapısındaki gerekli alanlar aşağıdaki gibidir:<br />
 • UUID <br />
 • Ad <br />
 • Soyad <br />
 • Firma <br />
 • İletişim Bilgisi <br />
     o Bilgi Tipi: Telefon Numarası, E-mail Adresi, Konum <br />
     o Bilgi İçeriği<br />

Rapor: Rapor talepleri asenkron çalışacaktır. Kullanıcı bir rapor talep ettiğinde, sistem arkaplanda bu çalışmayı darboğaz yaratmadan sıralı bir biçimde ele alacak; rapor tamamlandığında ise kullanıcının "raporların listelendiği" endpoint üzerinden raporun durumunu "tamamlandı" olarak gözlemleyebilmesi gerekmektedir. <br />
<br />
Rapor basitçe aşağıdaki bilgileri içerecektir: <br />
• Konum Bilgisi <br />
• O konumda yer alan rehbere kayıtlı kişi sayısı <br />
• O konumda yer alan rehbere kayıtlı telefon numarası sayısı <br />
<br />
Veri yapısı olarak da:<br />
  • UUID <br />
  • Raporun Talep Edildiği Tarih <br />
  • Rapor Durumu (Hazırlanıyor, Tamamlandı) <br />
<br />
NOT: Değerlendirme ile ilgili beklentiler için Teknik Beklentiler bölümünü dikkatli okuyunuz. 
<br />
Teknik Beklentiler 
<br />
• Kullanılacak Teknolojiler: <br />
  o .NET Core <br />
  o Git <br />
  o Postgres veya MongoDB <br />
  o Kafka v.b. Message Queue sistemi <br />
• Kısıtlamalar ve Gereksinimler:<br />
  o Projenin sık commitlerle Git üzerinde geliştirilmesi <br />
  o Git üzerinde master, development branchleri ve sürüm taglemelerinin kullanımı o Minimum %60 unit testing code coverage o Projenin veritabanını oluşturacak migration yapısının oluşturulmuş olması <br />
  o Projenin nasıl çalıştırılacağına dair README.md dokümantasyonu <br />
  o Servislerin HTTP üzerinden REST veya GraphQL protokolleri üzerinden iletişimi sağlanmalı o Rapor kısmındaki asenkron yapının sağlanması için message queue gibi sistemler kullanılmalıdır<br />
