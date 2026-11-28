<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/keedesk-logo-dark.png">
    <img src="docs/images/keedesk-logo-light.png" alt="KeeDesk — EGEROBOT'tan Mac ve Windows için uçtan uca şifreli uzaktan erişim yazılımı" width="420">
  </picture>
</p>

<h1 align="center">KeeDesk — Mac ve Windows için uçtan uca şifreli uzaktan erişim</h1>

<p align="center">
  Uçtan uca şifreli uzaktan erişim yazılımı: kendi bilgisayarlarınıza ya da izin veren birinin bilgisayarına ulaşın. Ekranın başındaki kişi evet demeden hiçbir şey başlamaz.
</p>

<p align="center">
  <img alt="macOS yayında" src="https://img.shields.io/badge/macOS-yay%C4%B1nda-00696F">
  <a href="https://apps.microsoft.com/detail/9P2GW8ZSNHW7"><img alt="Windows, Microsoft Store'da" src="https://img.shields.io/badge/Windows-Microsoft%20Store-00696F"></a>
  <img alt="Şifreleme" src="https://img.shields.io/badge/%C5%9Fifreleme-u%C3%A7tan%20uca-00696F">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/language-English-844D3E"></a>
</p>

---

> **Mac için KeeDesk yayında.** En son sürümü [Releases](https://github.com/egerobot/keedesk-releases/releases/latest) sayfasından ya da [keedesk.com](https://keedesk.com/tr/download.html) adresinden indirin. Yeni sürümlerden haberdar olmak için yukarıdan **Watch → Custom → Releases** seçin.

Bu depo **KeeDesk'in GitHub'daki resmî indirme kanalıdır**. Yalnız sürüm dosyalarını tutar, kaynak kodu içermez. Her macOS sürümünde Developer ID ile imzalı, Apple noter onaylı bir disk görüntüsü ve uygulamanın zip arşivi, her sürümde de bir `SHA256SUMS` dosyası bulunur. Windows uygulaması [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7) üzerinden dağıtılır.

<img src="docs/images/main-tr.jpg" alt="KeeDesk ana penceresi: bu Mac'in 9 haneli ID'si ve güvenlik kodu, tek kullanımlık davet kodu, planlı oturumlar ve ağdaki cihazlar (örnek veri)" width="100%">

## Mac için KeeDesk'i indirin

- **[KeeDesk.dmg'yi indirin](https://github.com/egerobot/keedesk-releases/releases/latest/download/KeeDesk.dmg)** — her zaman en son sürüm.
- **macOS 14 Sonoma ya da sonrası**, Apple silicon ve Intel (tek evrensel uygulama).
- Developer ID ile imzalı, Apple noter onaylı.
- Kurulumdan sonra KeeDesk güncellemeleri açılışta denetler; kararlı ya da beta kanalını seçebilirsiniz.
- Bağlanmak için hesap gerekmez. E-posta koduyla oturumu yalnız bir plan istediğinizde açarsınız.

## Platformlar

| Platform | Durum |
|---|---|
| **macOS 14 ya da sonrası** (Apple silicon ve Intel) | Yayında — [indir](https://github.com/egerobot/keedesk-releases/releases/latest/download/KeeDesk.dmg) |
| **Windows 10 (1809) ve 11** (yerel WinUI uygulaması, x64 ve ARM64) | Yayında — [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7) |
| **iOS ve iPadOS** | Geliştiriliyor, henüz yayında değil |

KeeDesk her sistem için yerel olarak yazılır — Mac'te Swift, Windows'ta C# ve WinUI — ve her sürüm aynı şifreli protokolü konuşur.

## 9 haneli ID ile bağlanın

Her bilgisayar kendi anahtar çiftinden türeyen bir **KeeDesk ID**'si alır; hiçbir sunucu bunu uyduramaz ya da başkasına veremez. Karşı tarafın ID'sini yazıp Bağlan'a basın. KeeDesk **aynı ağdaki** diğer KeeDesk cihazlarını da bulur, **son oturumlarınızı** ve **favorilerinizi** tutar, onlara ad vermenize izin verir. Bir bağlantı **linki ya da QR kodu** ID'yi ve güvenlik kodunun tamamını taşır; böylece ilk bağlantı bile doğrulanır.

KeeDesk önce iki bilgisayar arasında doğrudan bağlantı dener. Doğrudan bağlantı mümkün değilse şifreli bir aktarma sunucusu, okuyamadığı veriyi iletir.

## Kararı ekranın başındaki kişi verir

<img src="docs/images/access-tr.jpg" alt="KeeDesk erişim ayarları: gelen bağlantılara izin ver ya da kapat, yalnız şifreyle erişim" width="100%">

- Bir **kabul penceresi** kimin istediğini gösterir; ekranın başındaki kişi karşı tarafın neler yapabileceğini seçer ve oturum sırasında değiştirebilir.
- Tek bir oturum için **tek kullanımlık davet kodu**: bir kez çalışır ve bir saat belirlemezseniz iki saat sonra geçersiz olur.
- **Gelen istekler bir listede bekler** ve siz onları sırayla kabul edersiniz. Listede olmak onay sayılmaz — kabul penceresi yine açılır.
- **Bir oturumda birden fazla kişi.**
- Video dosyasına **oturum kaydı**; kayıt başladığında karşı tarafa **her zaman bildirilir**.
- **Beyaz tahta**: uzak ekranın üzerine çizin.

## Kendi bilgisayarlarınıza erişin

- Kendi bilgisayarlarınıza erişin; **şifre**, **iki aşamalı kodlar (TOTP)** ve ID'lerden oluşan bir **izin listesi** ile korunur; siz açana kadar kapalıdır.
- **İzin profilleri** bir bağlantının neler yapabileceğini belirler (varsayılan, yalnız ekran, tam erişim ya da kendi profiliniz).
- Güvendiğiniz bilgisayarlar için **hatırlanan cihazlar**; tek adımda geri alınabilir.
- **Gelen bağlantıları** tek anahtarla kapatın ya da **yalnız şifreyi bilenleri** içeri alın.

## Baştan uçtan uca şifreli

- **Uçtan uca şifreleme**: X25519 anahtar değişimi, Ed25519 ile imzalı el sıkışma, her yön için ayrı anahtarla ChaCha20-Poly1305. Anahtarlar yalnız iki cihazda durur.
- İki tarafın karşılaştırabileceği bir **güvenlik kodu** (parmak izi); bilinen bir cihazın anahtarı değişirse KeeDesk durur ve size söyler.
- **Erişim şifresi hiç gönderilmez.** Bağlanan taraf, yalnız o bağlantıya bağlı bir soruyu yanıtlayarak şifreyi bildiğini kanıtlar. Ulaşılan bilgisayar, cihaza özel Anahtar Zinciri kaydında yalnız tuzlanmış bir **PBKDF2-SHA256** değeri (310.000 tur) tutar.
- Yanlış denemeler frenlenir: beş hatadan sonra her cihaz bekler; bekleme 30 saniyeden başlar, iki katına çıkarak 15 dakikaya kadar uzar. Bir **istek seli koruması** aynı anda kaç isteğin çalabileceğini sınırlar.
- Biri bağlıyken ekranınızın çevresinde **renkli bir çerçeve**, isterseniz **oturum bitince ekran kilidi** ve kimin bağlandığını, nasıl içeri alındığını, ne yaptığını ve hangi dosyaların taşındığını gösteren bir **bağlantı geçmişi**.

## Anlaşılır dille izinler

<img src="docs/images/permissions-tr.jpg" alt="KeeDesk macOS izinleri, her biri anlaşılır dille açıklanmış" width="100%">

KeeDesk, Mac'te macOS'un istediği her izni gösterir, ne işe yaradığını söyler ve hepsini tek yerden denetlemenize, istemenize ya da sıfırlamanıza izin verir: karşı taraf ekranı görebilsin diye **Ekran Kaydı**, fareyi ve klavyeyi kullanabilsin diye **Erişilebilirlik**, ve yalnız macOS'un koruduğu klasörlerden dosya göndermek isterseniz **Tam Disk Erişimi**.

## Mac'te hızlı, net görüntü

<img src="docs/images/picture-tr.jpg" alt="KeeDesk oturum ayarları: çözünürlük, kare hızı ve bit hızı sınırları" width="100%">

- **ScreenCaptureKit** ile yakalama (KeeDesk'in kendi çerçevesi ve kamera penceresi dışarıda bırakılır) ve **VideoToolbox** ile donanımda **HEVC ya da H.264** kodlama ve çözme.
- Durağan yazı kayıpsız, tam renkli karolarla netleştirilir.
- Kalite ön ayarları (hız · dengeli · en iyi) ve oturum başına **çözünürlük, kare hızı ve bit hızı** sınırları.
- Birden fazla monitör, ayrı bir **uzak imleç** kanalı, özgün boyut ya da pencereye sığdırma.

## Bir oturumun ihtiyacı olan her şey

- Fare ve klavyeyle **uzaktan kontrol**, Unicode yazma ve kısayol aktarımı (⌘-Tab Mac'inizde kalır); oturum bitince takılı kalan değiştirici tuşlar temizlenir.
- İki bölmeli dosya yöneticisiyle **dosya aktarımı**: göndermek için **dosyayı uzak ekranın üzerine sürükleyin**, almak için uzak dosyayı Finder'a sürükleyin.
- Yazı ve görseller için **pano eşitleme**.
- **Sohbet**, **sistem sesi**, mikrofon seçimi ve deneme ile **iki yönlü ses**, ve iki tarafta da siz açana kadar kapalı **kamera**.
- İzleyen tarafta **ekran görüntüsü**.
- **Linkten bağlanma** — bir `keedesk://` linki oturum değil, bir soru açar.
- Ayarlar'dan değiştirilen **41 arayüz dili**: pencereler hemen, menü çubuğu bir sonraki açılışta değişir; sağdan sola diller pencereyi aynalar.

<img src="docs/images/link-tr.jpg" alt="KeeDesk linkten bağlanma penceresi: Bağlan'a basmadan hiçbir şey olmaz" width="100%">

## Planlar

KeeDesk **kişisel kullanım için ücretsizdir**: aynı ağdaki oturumlar sınırsızdır; internet üzerindeki oturumlar her biri en çok 30 dakika ve günde 3 saat sürer. Planlar [keedesk.com/tr/subscription.html](https://keedesk.com/tr/subscription.html) sayfasında anlatılır.

## İndirdiğiniz dosyayı doğrulayın

Her sürümde bir `SHA256SUMS` dosyası vardır.

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing         # beklenen: KeeDesk.dmg: OK
xcrun stapler validate KeeDesk.dmg                    # beklenen: The validate action worked!
codesign -dv --verbose=2 /Applications/KeeDesk.app    # kurulumdan sonra
```

Uygulama **Developer ID Application: EGEROBOT OTOMASYON MUHENDISLIK PROJE DANISMANLIK SANAYI VE TICARET LIMITED SIRKETI (9S8KV52JV4)** ile imzalı ve Apple noter onaylıdır.

## Sık sorulan sorular

**Bir Mac'ten başka bir Mac'e nasıl bağlanırım?**
KeeDesk'i iki Mac'e de kurun. Ulaşmak istediğiniz Mac'te 9 haneli KeeDesk ID'sini okuyun; diğer Mac'te bu ID'yi yazıp Bağlan'a basın. İlk Mac'in başındaki kişi isteği kabul eder ve iki ekranda da aynı güvenlik kodu görünür. Aynı ağda KeeDesk diğer Mac'i sizin için listeler de.

**Başında kimse yokken kendi bilgisayarıma ulaşabilir miyim?**
Evet, bunu kendiniz açarsanız. Kendi bilgisayarlarınıza erişim şifre, iki aşamalı kodlar ve bir izin listesiyle korunur ve siz açana kadar kapalıdır.

**KeeDesk ücretsiz mi?**
Kişisel kullanım için evet. Aynı ağdaki oturumlar sınırsızdır; internet oturumları her biri en çok 30 dakika ve günde 3 saat sürer.

**Bilgisayarıma birinin bağlı olduğunu nasıl anlarım?**
Varsayılan olarak bir KeeDesk oturumu ancak siz kabul penceresinde kabul ettikten sonra başlar. Biri bağlıyken ekranınızın çevresinde renkli bir çerçeve olur; her bağlantı bağlantı geçmişine yazılır; oturum kaydediliyorsa size bildirilir.

**Bağlantı şifreli mi? Aktarma sunucusu ekranımı görebilir mi?**
Her oturum iki bilgisayar arasında uçtan uca şifrelidir. Doğrudan bağlantı mümkün değilse şifreli bir aktarma sunucusu, okuyamadığı veriyi iletir; onu açacak anahtar onda yoktur.

**Uzak bilgisayara nasıl dosya kopyalarım?**
İki bölmeli dosya yöneticisini açın ya da dosyayı uzak ekranın üzerine bırakın. Dosya almak için onu uzak taraftan Finder'a sürükleyin.

**Windows sürümü var mı?**
Evet. Windows 10 (1809) ve 11 için KeeDesk [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7)'dadır. Yerel bir WinUI uygulamasıdır ve Mac uygulamasıyla aynı şifreli protokolü konuşur.

**KeeDesk hangi macOS izinlerine neden ihtiyaç duyar?**
Ekran Kaydı (karşı taraf ekranı görebilsin diye) ve Erişilebilirlik (fareyi ve klavyeyi kullanabilsin diye). Tam Disk Erişimi yalnız macOS'un koruduğu klasörlerden dosya göndermek için gerekir. KeeDesk her birini açıklar ve doğru Sistem Ayarları sayfasını açar.

## Güvenlik bildirimleri

[SECURITY.md](SECURITY.md) dosyasına bakın.

---

<sub>KeeDesk, **EGEROBOT**'un (EGEROBOT OTOMASYON MÜHENDİSLİK PROJE DANIŞMANLIK SAN. VE TİC. LTD. ŞTİ.), İzmir, Türkiye, ürünüdür. KeeDesk tescilli yazılımdır; bkz. [LICENSE](LICENSE).</sub>
