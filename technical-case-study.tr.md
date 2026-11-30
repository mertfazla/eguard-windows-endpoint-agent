# E-Guard teknik incelemesi

[Proje özeti](README.tr.md) · [Uygulama ekranları](screenshots.tr.md) · [English technical case study](technical-case-study.md)

## Kullanım senaryosu

Ortak depo terminallerini, ofis bilgisayarlarını ve üretim istasyonlarını yöneten BT ekibi yeni cihazları onaylar, erişim kurallarını belirler ve vardiya içindeki etkinlikleri inceler. E-Guard erişim kararlarını cihazda uygulayarak ve olayları yerelde saklayarak bağlantı kesildiğinde de kayıt toplamaya devam edecek şekilde tasarlandı.

## Mimari

```mermaid
flowchart LR
    agent["Windows ajanı<br/>.NET 8 ve WinForms"]
    ui["Masaüstü arayüzü<br/>WebView2 içinde React"]
    store["Yerel SQLite<br/>Politikalar ve bekleyen kayıtlar"]
    api["ASP.NET Core API<br/>Kayıt, politika, durum ve denetim"]
    db["SQL Server<br/>Cihaz ve olay kayıtları"]
    web["Yönetim konsolu<br/>Next.js ve React"]

    ui <-->|"Yerel durum ve ayarlar"| agent
    agent <--> store
    agent -->|"Aktivasyon, durum bildirimi ve olay paketleri"| api
    api -->|"Ayarlar ve erişim kuralları"| agent
    api <--> db
    web <-->|"Cihaz onayı, denetim ve politika yönetimi"| api
```

| Katman | Sorumluluk |
| --- | --- |
| Windows ajanı | .NET 8 WinForms, WebView2’de React arayüzünü barındırır. Windows tarafı olay toplama, erişim kararları, yerel kayıt ve eşitlemeyi yürütür. |
| Yerel veri | SQLite, ayarları ve erişim listelerini tutar. Uygulama, URL, USB, yazdırma ve kurulum olayları gönderim için yerelde bekler. Ekran görüntüleri ayrı aktarılır. |
| Sunucu | ASP.NET Core .NET 9 ve SQL Server. Hesap, lisans, cihaz, grup, politika, durum, etkinlik kaydı ve fatura akışlarına hizmet eder. |
| Yönetim konsolu | Next.js, React ve TypeScript. Envanter cihaz, grup ve özet bilgileri birleştirir. Durum bilgisi ayrı sorgulanarak düzenli güncellenir. |

## Cihaz yaşam döngüsü

Web hesabı e-posta doğrulama ve tek kullanımlık giriş koduyla çalışır. Windows ajanı üyelik bilgisiyle aktivasyon ister. Lisans durumu, cihaz kotası ve yönetici onayı cihazın kaydını belirler. Envanterdeki görünen ad ve grup değiştirilebilir, cihaz kaldırılabilir. Çevrimiçi göstergesi son durum bildiriminin güncelliğine dayanır.

Ajan, durum panelinden etkin uygulama ve adresi, USB ve yazdırma durumunu gösterir. Yazılım bakımında sürüm kontrolü ve kurulum paketiyle güncelleme ayrı bir akıştır. Web konsolunda plan süresi ve cihaz sayısı seçimi, fatura profilleri ve fatura talebi bulunur.

## Politika ve kayıt akışı

Uygulama ve URL kuralları ile cihaz ayarları kendi eşitleme servislerine sahiptir. Ajan, yerel erişim kararında önbellekteki ayarları kullanabilir. Etkinlikler önce SQLite’a yazılır. Toplu gönderici biriken kayıtları sayı veya süre eşiğinde gönderir ve incelenen gönderim yollarında başarılı sunucu yanıtından sonra bekleyen kayıtları temizler.

URL takibinde öndeki pencere bağlamı ve desteklenen tarayıcılarda Windows UI Automation kullanılır. USB, yazdırma, kurulum ve seçili Windows araçlarının ayrı kontrol yolları vardır. Uygulama ve URL ekranları kuralların eklenmesi ve kaldırılması için kullanılır. Ekran yakalamada açık veya kapalı durumu, kaynak, aralık ve geçmiş sınırı yapılandırılabilir. Görüntüler merkezi konsolda cihaz ve tarihe göre incelenebilir.

## Denetim ve raporlama

Yönetici, cihazın envanter kaydından uygulama ve URL geçmişine geçer. Tarih aralığı ve arama ile kayıtları süzer ve sonucu Excel’e alır. Masaüstündeki yerel kayıt ekranları bunlara ek olarak USB, yazdırma ve kurulum engelleri için Excel çıktısı verir.

## Yerel doğrulama

Konsol örnek API verisiyle, masaüstü arayüzü örnek WebView2 mesajlarıyla çalıştırıldı. Envanterden cihazın uygulama kaydına geçiş ve filtreli Excel çıktısı doğrulandı. İngilizce ekran görüntülerinde aynı yerel arayüzün etiketleri ve örnek başlıkları çevrildi. Windows’ta kuralların uygulanması, canlı ekran yakalama, gerçek cihaz iletişimi, güncelleme kurulumu ve fatura akışı bu yerel denemenin dışında kaldı.

[Resmî ürün sayfası](https://www.epromguard.com/tr) · [Gizlilik politikası](https://www.epromguard.com/tr/privacy-policy) · [Kullanım koşulları](https://www.epromguard.com/tr/terms-of-service)
