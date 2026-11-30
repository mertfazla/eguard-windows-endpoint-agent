# E-Guard | Windows Uç Nokta Yönetimi ve Denetimi

E-Guard, BT ekiplerinin Windows bilgisayarları kaydetmesini, erişim kuralları uygulamasını ve cihaz etkinliğini tek yerden incelemesini sağlar. Windows ajanı kuralları cihazda uygular ve olayları kaydeder. Yönetim konsolu bu kayıtları cihaz bazında gösterir.

**Katkım** · E-Guard’ı Windows ajanından ASP.NET Core API’sine, SQLite ve SQL Server veri katmanlarından Next.js yönetim konsoluna kadar uçtan uca geliştirdim. Lisanslama, cihaz kaydı, politika yönetimi, etkinlik toplama ve raporlama akışlarını kurdum.

[Ekran galerisi](screenshots.tr.md) · [Mimari ve teknik inceleme](technical-case-study.tr.md) · [Ürün sitesi](https://www.epromguard.com/tr) · [English](README.md)

## Cihaz kaydından denetim raporuna

### Windows cihazlarını onayla ve gruplandır

BT ekibi bekleyen cihazları inceler, onaylananları gruplara atar ve bilgisayarların en son ne zaman durum bildirdiğini görür. Envanterden doğrudan uygulama ve URL kayıtlarına geçilebilir.

![E-Guard cihaz envanterinde bekleyen onaylar, gruplar ve bağlantı durumları](assets/console-device-inventory.png)

### Cihazdaki erişim kurallarını incele

Windows ajanı USB, yazdırma, program kurulumu ve Windows yönetim araçları için geçerli ayarları gösterir. Aynı cihazın politikaları merkezi konsoldan da incelenebilir.

![E-Guard Windows ajanında erişim kuralları ve geçerli ayarlar](assets/agent-access-controls.png)

### Etkinliği izle ve raporu dışa aktar

Depo terminalinin uygulama kayıtlarından pencere başlıkları ve işlemler incelenebilir. Tarih veya metin filtresi uygulandıktan sonra sonuçlar Excel’e aktarılabilir. Bu akış yerelde örnek kayıtlarla doğrulandı.

![Depo terminalinin uygulama kayıtlarında tarih aralığı, arama ve Excel aktarımı](assets/console-application-audit.png)

## Özellikler

| Alan | Sistem ne yapıyor? |
| --- | --- |
| Hesap ve oturum | Hesap kaydı, e-posta doğrulama, tek kullanımlık kodla giriş, hesap parolası değiştirme ve ajan işlemleri için ayrı uygulama parolası sağlar. |
| Lisans ve cihaz kaydı | Lisansla aktivasyon, cihaz kotası ve bitiş tarihi takibi yapar. Yönetici bekleyen cihazı onaylar veya reddeder. Ajan onay ve lisans durumunu gösterir. |
| Envanter ve gruplar | Cihaz ve grup adıyla arama, grup ve durum filtresi, görünen ad ve grup ataması düzenleme, cihaz kaldırma ve grup yönetimi sunar. Son durum bildirimi çevrimiçi göstergesini belirler. |
| Uygulama denetimi | Uygulama adı, pencere başlığı, erişim zamanı ve izin veya engel durumunu listeler. Uygulama veya pencere kuralları eklenip kaldırılabilir. |
| Web erişimi | Desteklenen tarayıcılarda ziyaret edilen adresleri kaydeder ve web adresi kurallarının eklenmesini veya kaldırılmasını sağlar. |
| USB bellek | USB bağlantılarını kaydeder ve USB depolama kullanımını kısıtlayabilir. |
| Yazdırma | Yazdırma girişimlerinde belge ve yazıcı bilgisini kaydeder ve politikaya göre yazdırmayı kısıtlayabilir. |
| Yazılım kurulumu | Kurulum politikasına göre engellenen yazılım yükleme girişimlerini tespit eder ve kaydeder. |
| Windows araçları | Görev Yöneticisi, Kayıt Defteri Düzenleyicisi, Kullanıcı Hesapları, Aygıt Yöneticisi, Sistem Yapılandırması, MMC, Windows Ayarları ve seçili Denetim Masası öğelerine erişimi yönetir. |
| Ekran görüntüleri | Tam ekrandan veya seçili uygulamadan belirli aralıklarla görüntü alabilir. Yakalama aralığı ve geçmiş sınırı ayarlanabilir. Kayıtlar cihaz ve tarih bazında incelenebilir. |
| Arama ve Excel çıktısı | Konsolda uygulama ve URL kayıtları filtrelenip Excel’e aktarılır. Masaüstü ajanı USB, yazdırma ve kurulum engeli kayıtlarını da dışa aktarır. |
| Yerel kayıt ve eşitleme | SQLite, geçerli politikaları ve gönderilmeyi bekleyen olayları saklar. Ajan kayıtları toplu gönderir, politikaları ayrı eşitler ve cihaz durumunu ayrı bildirir. |
| Ajan bakımı | Ajanın durum paneli etkinliği ve erişim kontrollerini gösterir. Sürüm kontrolü ve kurulum paketiyle güncelleme akışı bulunur. |
| Plan ve fatura talepleri | Web arayüzünde plan süresi ve cihaz sayısı seçimi, fatura profilleri ve fatura talebi akışı bulunur. |

Görsellerdeki cihazlar, politikalar ve etkinlikler kurgusaldır. Merkezi politika ekranı [galeride](screenshots.tr.md) yer alıyor. Yerelde doğrulanan akışlar [teknik incelemede](technical-case-study.tr.md#yerel-doğrulama) açıklanıyor.
