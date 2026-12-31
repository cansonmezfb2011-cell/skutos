# Skutos — Dolandırıcılığa karşı cep koruması

<img src="skutos-ikon.png" alt="Skutos maskotu" width="120">

**Skutos**, sahte SMS'leri, QR kodlarını ve şüpheli telefon aramalarını anlamana yardım eden bir mobil koruma uygulamasıdır. Kullanıcı bir mesajı yazar, fotoğrafını çeker, QR kodu tarar ya da numarayı girer; Skutos sade bir dille "ne kadar tehlikeli" olduğunu ve ne yapılması gerektiğini söyler. Maskotumuz **Skutos** (kalkanlı robot) kullanıcıya bu süreçte eşlik eder.

> Yarışma: Üsküdar Amerikan Lisesi — CS Fest
> Ekip: Shield  ·  İletişim: jaemsgdestek@gmail.com

**Canlı uygulama (web):** https://skutos.netlify.app
**Gizlilik politikası:** https://skutos.netlify.app/gizlilik.html

## Neden Skutos?

Sahte kargo mesajları, banka taklitleri ve "hemen öde" baskısı özellikle büyüklerimiz ve çocuklarımız için gerçek bir tehlike. Çoğu zaman insanlar mesajın sahte olduğunu, tıklamadan önce kimseye soramadıkları için fark edemiyor. Skutos bu soruyu anında, anlaşılır bir dille cevaplıyor ve nedenini de gösteriyor: "Neden böyle düşündük?"

## Ekran görüntüleri

| Ana ekran | Şüpheli mesajı yaz | Sonuç ve nedenleri | Yakınlarım |
| --- | --- | --- | --- |
| <img src="ekran-goruntuleri/1-ana-ekran.png" width="180"> | <img src="ekran-goruntuleri/2-mesaj-yaz.png" width="180"> | <img src="ekran-goruntuleri/3-sonuc.png" width="180"> | <img src="ekran-goruntuleri/4-yakinlarim.png" width="180"> |

## Ne yapar?

- **Kontrol:** Metin, fotoğraf (OCR), QR kod ve telefon numarası kontrolü.
- **Açıklanabilir kurallar:** Basit kurallarla riskli işaretleri (sahte alan adı, acele ettirme, para ya da kod isteme, kargo bahanesi vb.) bulur ve her sonucun nedenini kullanıcıya gösterir.
- **Asistan:** Yazarak ya da sesle sorulan soruları cevaplar.
- **Simülatör ve oyun:** Dolandırıcı rolünde bir arama simülasyonu ve çoktan seçmeli sorularla öğrenme oyunu. Amaç, gerçek hayatta tuzağa düşmeden önce prova yaptırmak.
- **Yakınlarım:** Sevdiklerini eklersin; birine tehlikeli bir mesaj gelince diğerine haber gider.
- **Topluluk:** Gördüğün sahte mesajları bildirir, başkalarını uyarırsın (topluluk uyarıları doğrulanmış bilgi değildir).
- **Kostümler ve maskot:** Skutos'un farklı kostümleri ve animasyonları.
- **5 dil:** Türkçe, İngilizce, İspanyolca, Fransızca, Almanca.
- **iPhone:** Paylaş menüsünden mesajı Skutos'a gönderme, Kısayollar eylemi.
- **Android:** Gelen SMS için bildirim (yalnızca doğrudan indirilen sürümde; Google Play sürümü SMS izni istemez).

## Nasıl yapıldı?

| Parça | Teknoloji |
| --- | --- |
| Uygulama arayüzü | Tek sayfalık web uygulaması (HTML, CSS, JavaScript) |
| Sunucu | Supabase (giriş, veritabanı) |
| Yayın | Netlify (statik site) |
| iPhone | SwiftUI + WKWebView kabuğu, Paylaş uzantısı, Kısayollar |
| Android | Java + WebView kabuğu |

Arayüz tek bir web uygulaması olarak yazıldı; iPhone ve Android uygulamaları bu web uygulamasını sarmalayan, telefona özgü özellikleri (paylaşma, bildirim, ses tanıma, kısayollar) ekleyen yerel kabuklardır.

## Kaynak kod

Uygulamanın kaynak kodu (Android ve iOS projeleri dahil) ayrı, **gizli** bir depoda tutulur ve bu depoda yer almaz. Bu depo yalnızca projeyi tanıtmak içindir.

## Durum ve sınırlar (dürüst not)

- iPhone ve Android'de gerçek cihazlarda denendi. Mağaza yayını henüz yapılmadı.
- Android'de ses tanıma ve sesli okuma, telefondaki Google/üretici servislerine bağlıdır; bu servisler olmayan cihazlarda çalışmayabilir.
- Android'de fotoğraf yükleme akışı henüz tam doğrulanmadı.
- Skutos bir yardımcıdır, kesin hüküm vermez. Şüphede kalırsan kurumu kendi resmi kanalından ara.

## Lisans

Tüm hakları saklıdır. İçerikler (metinler, görseller, maskot, tasarım) izinsiz kopyalanamaz, dağıtılamaz veya yeniden yayımlanamaz. Ayrıntı için `LICENSE`.

---

## English summary

**Skutos** helps people recognise scam SMS messages, QR codes and suspicious phone calls. A user pastes a message, takes a photo, scans a QR code or enters a phone number, and Skutos explains in plain language how risky it is, why, and what to do. It has explainable rules, a typed and voice assistant, a scam-call simulator, a learning game, five languages (TR/EN/ES/FR/DE), an iOS Share Extension and Shortcuts action, and Android SMS notifications. The UI is a single-page web app; the iOS and Android apps are native shells around it. Backend: Supabase; hosting: Netlify.

Live web app: https://skutos.netlify.app. The source code is kept in a separate private repository. All rights reserved.
