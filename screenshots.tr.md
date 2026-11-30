# E-Guard uygulama ekranları

[Proje özeti](README.tr.md) · [Mimari ve teknik inceleme](technical-case-study.tr.md) · [English screenshots](screenshots.md)

Dört ekran, kurgusal bir depo kurulumunda kullanılan web konsolunu ve masaüstü ajanını gösteriyor. Cihaz adları, üyelik kodu, politikalar ve etkinlik kayıtları örnek veridir.

## Cihaz envanteri ve bekleyen onaylar

Konsolda yedi onaylı bilgisayar ve üç bekleyen cihaz bulunuyor. Her satırda grup, bağlantı durumu, son bildirim ve cihazın kayıtlarına giriş yer alıyor.

![E-Guard envanterinde bekleyen onaylar, gruplar ve bağlantı durumları](assets/console-device-inventory.png)

## Uygulama kayıtları ve Excel çıktısı

Depo terminali için izin verilen ve engellenen etkinlikler, pencere başlıkları ve erişim zamanları listeleniyor. Rapor Excel’e aktarılmadan önce tarih ve metinle daraltılabiliyor.

![E-Guard uygulama geçmişinde tarih filtresi, arama ve Excel dışa aktarımı](assets/console-application-audit.png)

## Merkezi erişim ayarları

Aynı cihaz için USB, yazdırma, kurulum ve Windows araçları merkezi konsoldan yönetiliyor. Örnek cihazda ekran yakalama kapalı.

![Depo terminalinin merkezi erişim ve ekran görüntüsü ayarları](assets/console-endpoint-policy.png)

## Windows ajanı

Ajan arayüzü cihazda geçerli erişim kontrollerini gösteriyor. Görsel, E-Guard Agent 1.2.14’ün özgün masaüstü arayüzünden, örnek WebView2 mesajlarıyla alındı.

![Windows ajanında yerel erişim kuralları](assets/agent-access-controls.png)

Web konsolu örnek API yanıtlarıyla çalıştırıldı. Envanterden cihaz kaydına geçiş ve filtreli Excel aktarımı yerel tarayıcıda doğrulandı. [Resmî ürün sayfası](https://www.epromguard.com/tr)
