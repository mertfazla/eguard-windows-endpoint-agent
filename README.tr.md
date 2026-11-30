# E-Guard | Windows Uç Nokta Yönetimi ve Denetimi

**Türkçe** · [English](README.md)

E-Guard, BT ekiplerinin Windows bilgisayarları kaydetmesini, erişim kuralları uygulamasını ve cihaz etkinliğini tek yerden incelemesini sağlar. Windows ajanı kuralları cihazda uygular ve olayları kaydeder. Yönetim konsolu bu kayıtları cihaz bazında gösterir.

**Katkım** · E-Guard’ı Windows ajanından ASP.NET Core API’sine, SQLite ve SQL Server veri katmanlarından Next.js yönetim konsoluna kadar uçtan uca geliştirdim. Lisanslama, cihaz kaydı, politika yönetimi, etkinlik toplama ve raporlama akışlarını kurdum.

[Ekran galerisi](screenshots.tr.md) · [Mimari ve teknik inceleme](technical-case-study.tr.md) · [Ürün sitesi](https://www.epromguard.com/tr)

## Depo terminalinin kaydından denetim raporuna

Üç ekran aynı kurgusal depo terminalini gösteriyor.

### 1. Terminali kaydet ve bağlantı durumunu kontrol et

- **Aktivasyon ve onay** · Windows ajanı lisansla etkinleştirilir. BT ekibi isteği **Onay Bekleyenler** listesinden onaylar veya reddeder.
- **Cihaz ve grup** · **WH-OPS-07** makinesine **Depo Çıkış Terminali** adı verilebilir ve cihaz **Depo Operasyonları** grubuna atanabilir.
- **Bağlantı durumu** · Ajanın düzenli bildirimleri çevrimiçi durumunu belirler. Envanterde son bildirim zamanı, uygulama kayıtları ve URL kayıtlarına geçiş yer alır.

![E-Guard cihaz envanterinde bekleyen onaylar, gruplar ve bağlantı durumları](assets/console-device-inventory.png)

- **Örnek envanter** · 25 cihazlık lisansın 7 hakkı kullanılıyor. Üç kayıt isteği onay bekliyor.

---

### 2. Erişim kurallarını uygula ve olayları cihazda kaydet

- **Merkezi politikalar** · BT ekibi USB bellek, yazdırma, yazılım kurulumu, Windows araçlarına erişim ve ekran yakalama ayarlarını yönetebilir. [Merkezi politika ekranı](screenshots.tr.md#merkezi-erişim-ayarları)
- **Cihazdaki kurallar** · Windows ajanı aldığı kuralları uygular. Masaüstü ekranı hangi kontrollerin etkin olduğunu gösterir. Örnekte ekran yakalama kapalıdır.

![E-Guard Windows ajanında erişim kuralları ve geçerli ayarlar](assets/agent-access-controls.png)

- **Bağlantı kesildiğinde** · Ajan önbellekteki kuralları kullanabilir ve olayları SQLite’a yazmayı sürdürebilir.
- **Bağlantı geri geldiğinde** · Ayrı bir servis bekleyen olayları toplu gönderebilir. Sunucu başarılı yanıt verdiğinde gönderilen kayıtlar kuyruktan çıkarılır. Politika eşitleme ve durum bildirimi ayrı yürür.

---

### 3. Etkinliği incele ve ilgili satırları Excel’e aktar

- **Cihaz etkinliği** · Uygulama geçmişinde uygulama adı, pencere başlığı, son erişim zamanı ve işlem sonucu görünür. Örnekte rutin stok mutabakatı ve engellenen kurulum girişimleri yer alıyor.
- **Filtre ve Excel** · BT ekibi tarih aralığını ilgili vardiyaya daraltabilir ve uygulama adı veya pencere başlığıyla arama yapabilir. Excel çıktısı filtreye uyan satırları içerir.

![Depo terminalinin uygulama kayıtlarında tarih aralığı, arama ve Excel aktarımı](assets/console-application-audit.png)

- **Yerelde doğruladığım akış** · Uygulama kaydını stok mutabakatına göre filtreledim. İndirilen Excel’de eşleşen satırın yer aldığını ve elenen kurulum kaydının dışarıda kaldığını kontrol ettim. [Doğrulama ayrıntıları](technical-case-study.tr.md#yerel-doğrulama)

## Windows ajanı ve yönetim konsolu

- **Windows ajanı** · .NET 8 ve WinForms olayları toplar ve kuralları uygular. WebView2 içindeki React arayüzü cihazın etkinliğini ve politika durumunu gösterir.
- **Yerel veri** · SQLite ayarları, önbellekteki kuralları ve gönderim bekleyen olayları saklar.
- **Merkezi API ve veri katmanı** · ASP.NET Core ve SQL Server cihaz kaydı, politika alımı, durum bildirimleri ve merkezi denetim kayıtlarını yönetir.
- **Web konsolu** · Next.js cihaz onayını, grup yönetimini, politika değişikliklerini ve kayıt incelemeyi tek yerden sunar.

## Özellikler

### Hesap ve cihaz yönetimi

- **Hesap ve oturum** · Hesap kaydı, e-posta doğrulama, tek kullanımlık kodla giriş, hesap parolası değiştirme ve ajan işlemleri için ayrı uygulama parolası sağlar.
- **Lisans ve cihaz kaydı** · Lisansla aktivasyon, cihaz kotası ve bitiş tarihi takibi yapar. Yönetici bekleyen cihazı onaylar veya reddeder. Ajan onay ve lisans durumunu gösterir.
- **Envanter ve gruplar** · Cihaz ve grup adıyla arama, grup ve durum filtresi, görünen ad ve grup ataması düzenleme, cihaz kaldırma ve grup yönetimi sunar. Son durum bildirimi çevrimiçi göstergesini belirler.

### Etkinlik kaydı ve erişim denetimi

- **Uygulama denetimi** · Uygulama adı, pencere başlığı, erişim zamanı ve izin veya engel durumunu listeler. Uygulama veya pencere kuralları eklenip kaldırılabilir.
- **Web erişimi** · Desteklenen tarayıcılarda ziyaret edilen adresleri kaydeder ve web adresi kurallarının eklenmesini veya kaldırılmasını sağlar.
- **USB bellek** · USB bağlantılarını kaydeder ve USB depolama kullanımını kısıtlayabilir.
- **Yazdırma** · Yazdırma girişimlerinde belge ve yazıcı bilgisini kaydeder ve politikaya göre yazdırmayı kısıtlayabilir.
- **Yazılım kurulumu** · Kurulum politikasına göre engellenen yazılım yükleme girişimlerini tespit eder ve kaydeder.
- **Windows araçları** · Görev Yöneticisi, Kayıt Defteri Düzenleyicisi, Kullanıcı Hesapları, Aygıt Yöneticisi, Sistem Yapılandırması, MMC, Windows Ayarları ve seçili Denetim Masası öğelerine erişimi yönetir.
- **Ekran görüntüleri** · Tam ekrandan veya seçili uygulamadan belirli aralıklarla görüntü alabilir. Yakalama aralığı ve geçmiş sınırı ayarlanabilir. Kayıtlar cihaz ve tarih bazında incelenebilir.

### Raporlama ve eşitleme

- **Arama ve Excel çıktısı** · Konsolda uygulama ve URL kayıtları filtrelenip Excel’e aktarılır. Masaüstü ajanı USB, yazdırma ve kurulum engeli kayıtlarını da dışa aktarır.
- **Yerel kayıt ve eşitleme** · SQLite, geçerli politikaları ve gönderilmeyi bekleyen olayları saklar. Ajan kayıtları toplu gönderir, politikaları ayrı eşitler ve cihaz durumunu ayrı bildirir.

### Bakım ve fatura

- **Ajan bakımı** · Ajanın durum paneli etkinliği ve erişim kontrollerini gösterir. Sürüm kontrolü ve kurulum paketiyle güncelleme akışı bulunur.
- **Plan ve fatura talepleri** · Web arayüzünde plan süresi ve cihaz sayısı seçimi, fatura profilleri ve fatura talebi akışı bulunur.

Görsellerdeki cihazlar, politikalar ve etkinlikler kurgusaldır. Merkezi politika ekranı [galeride](screenshots.tr.md) yer alıyor. Yerelde doğrulanan akışlar [teknik incelemede](technical-case-study.tr.md#yerel-doğrulama) açıklanıyor.
