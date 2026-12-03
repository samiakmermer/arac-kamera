# Araç Kamerası (Android)

Eski bir Samsung Galaxy A telefonu araç kamerasına dönüştüren uygulama. Araç çalışınca kendiliğinden kayda başlar, isterse bir MP3 çalar; araç kapanınca durur.

## Ne yapar?

- **Döngüsel kayıt:** Arka kamerayla 1–10 dakikalık parçalar hâlinde kayıt yapar (720p, 1080p veya 4K). Kayıtlar belirlediğiniz alanı (varsayılan 20 GB) aşınca en eski kayıtlar silinir.
- **Kaydı koruma:** Bildirimdeki **Kaydı koru** düğmesi, o anki ve bir önceki parçayı silinmekten korur. Kaza veya olay anında basın.
- **Ekran kapalıyken kayıt:** Kayıt, kalıcı bir bildirimle arka planda sürer.
- **Şarj kesilince durma:** Araç kapanıp USB'den güç kesilince belirlediğiniz süre sonra (varsayılan 60 sn) kayıt durur. Bu sürede güç geri gelirse devam eder.
- **Isı koruması:** Pil sıcaklığı belirlediğiniz değeri (varsayılan 45 °C) geçerse veya Android aşırı ısınma uyarısı verirse kayıt durur ve uyarı gösterilir.
- **Açılış müziği:** Kayıt başladıktan birkaç saniye sonra (Bluetooth'un araca bağlanması için) seçtiğiniz MP3'ü çalar.
- **Otomatik başlatma:** Uygulama açılınca kayıt kendiliğinden başlar ve 4 saniye sonra uygulama arka plana geçer. Böylece Samsung'un **Modlar ve Rutinler** özelliği uygulamayı açıp ardından YouTube'u açabilir. Ayar yapmak için uygulama açılınca ekrana dokunmanız yeterli; arka plana geçmez.
- **Telefon yönü:** Telefon araçta yatay takılıyken videonun dik kaydedilmesi için montaj yönünü seçersiniz.
- Kayıtlar: **Galeri › Albümler › AracKamera** (telefonda veya SD kartta `Movies/AracKamera` klasörü).

Gereksinim: Android 11 veya üstü. 2025 model Galaxy A telefonlar (Android 15) için hazırlandı.

---

## 1. APK'yı oluşturma

Bu klasör bir Android Studio projesidir. APK dosyasını iki yoldan biriyle elde edersiniz.

### Yol A: GitHub ile, bilgisayara program kurmadan (karekodla kurulum için)

1. [github.com](https://github.com) üzerinde ücretsiz bir hesap açın.
2. `arac-kamera` adlı yeni bir depo (repository) oluşturun. Telefonun bağlantıyı giriş yapmadan açabilmesi için **Public** seçin.
3. Bu klasördeki **tüm dosyaları** depoya yükleyin. En kolayı **GitHub Desktop** programıdır. Tarayıcıdan yüklerseniz `.github` klasörünün de yüklendiğinden emin olun.
4. **Actions** sekmesinde "APK derle ve yayınla" işi kendiliğinden başlar (yaklaşık 5 dakika).
5. İş yeşil tikle bitince APK şu sabit adreste yayınlanır; karekod bu adresi gösterir:

   `https://github.com/samiakmermer/arac-kamera/releases/latest/download/AracKamera.apk`

6. Simülasyon sayfasındaki karekod bölümüne kullanıcı adınızı yazın, çıkan karekodu telefonun kamerasıyla okutun.

Her yeni yüklemede (push) APK yeniden derlenir ve aynı adreste güncellenir. Uygulama sabit bir anahtarla imzalandığı için güncelleme eski sürümün üstüne, ayarlar ve kayıtlar silinmeden kurulur. Bu anahtar (`app/arackamera.keystore`) kişisel kullanım içindir; depo herkese açık olduğundan başkaları da aynı anahtarla imzalı bir APK üretebilir, bu yüzden bu uygulamayı yalnızca kendi karekodunuzdan güncelleyin.

### Yol B: Android Studio ile

1. [Android Studio](https://developer.android.com/studio)'yu kurun.
2. **Open** ile bu klasörü açın. İlk açılışta gerekli dosyaları indirir; birkaç dakika sürebilir.
3. Sürüm güncellemesi önerirse kabul edebilirsiniz.
4. **Build › Build App Bundle(s) / APK(s) › Build APK(s)**. APK, `app/build/outputs/apk/debug/` klasöründe oluşur.
5. Telefonu USB kablosuyla bağlayıp "geliştirici seçenekleri"nden USB hata ayıklamayı açtıysanız, ▶ **Run** düğmesiyle doğrudan telefona da yükleyebilirsiniz.

---

## 2. Telefona kurma ve ilk ayarlar

1. **APK'yı telefona kopyalayın** (USB, Google Drive veya e-posta ile) ve dosyaya dokunun.
2. "Bilinmeyen uygulamaları yükle" izni istenirse dosyayı açtığınız uygulamaya (ör. Dosyalarım) izin verin.
3. **Araç Kamerası**'nı açın. Kamera ve bildirim izinlerini verin. Ses kaydı açacaksanız mikrofon iznini de verin.
4. Uygulamadaki **Pil optimizasyonunu kapat** düğmesine basıp onaylayın.
5. Samsung'un uygulamaları uyutmasını engelleyin: **Ayarlar › Pil › Arka plan kullanım sınırları › Hiç uyutulmayan uygulamalar › + › Araç Kamerası**. (Menü adları sürüme göre biraz farklı olabilir.)
6. **SD kart** kullanacaksanız sürekli yazmaya dayanıklı ("High Endurance") bir kart takın. Kart yoksa kayıtlar telefon hafızasına yapılır.
7. Ayarları yapın ve **Ayarları kaydet**'e basın. **Kaydı başlat** ile deneyin, birkaç dakika sonra Galeri'de AracKamera albümünü kontrol edin.

### Önerilen ayarlar

| Ayar | Öneri |
| --- | --- |
| Çözünürlük | 1080p. 4K hem çok yer kaplar hem telefonu ısıtır. |
| Parça uzunluğu | 3 dakika |
| En fazla alan | 128 GB SD kartta 80–100 GB; dahili hafızada 20 GB |
| Ses kaydı | İhtiyaç yoksa kapalı. Araç içi konuşmalar da kaydedilir. |
| Şarj kesilince bekleme | 60 sn (kısa duraklamalarda kayıt kesilmez) |
| Sıcaklık sınırı | 45 °C |

---

## 3. Araç çalışınca otomatik başlatma (Modlar ve Rutinler)

Telefonda **Ayarlar › Modlar ve Rutinler › Rutinler › +** ile yeni bir rutin oluşturun.

**Eğer (tetikleyici)** — birini seçin:
- **Şarj durumu › Şarj oluyor**: Araç çalışınca USB'den güç geliyorsa en güvenilir tetikleyici budur. Ancak evde şarja taktığınızda da çalışır.
- **Bluetooth cihazı › bağlandı › (aracınızın radyosu)**: Yalnızca araçta çalışır. Telefonun Bluetooth'unun açık kalması gerekir.
- İkisini birlikte seçip **"Tüm koşullar"** derseniz yalnızca araçta ve şarjdayken çalışır.

**O zaman (eylemler)** — bu sırayla:
1. **Bluetooth › Aç** (araç radyosuyla bir kez eşleştirdiyseniz kendiliğinden bağlanır)
2. **Uygulamayı aç › Araç Kamerası** (kayıt kendiliğinden başlar, 4 sn sonra arka plana geçer)
3. **Medya sesi** ayarı (isteğe bağlı)
4. **Uygulamayı aç › YouTube** (isteğe bağlı, aşağıdaki uyarıya bakın)

Rutin bitince (araç kapanınca) kamera, şarj kesildiği için kendiliğinden durur.

**Açılış müziği:** Uygulamada **Kayıt başlarken MP3 çal**'ı açın, **MP3 dosyası seç** ile dosyanızı seçin ve gecikmeyi 5–10 sn yapın. Bu süre Bluetooth'un radyoya bağlanmasına yeter.

> **YouTube uyarısı:** Sürüş sırasında YouTube'u yalnızca ses (müzik, podcast) için kullanın. Sürücünün görebileceği yerde video oynatmak dikkat dağıtır ve trafik kurallarına aykırıdır. Ayrıca kamera kaydı sürerken YouTube çalıştırmak telefonu daha çok ısıtır.

---

## 4. Güvenlik ve bilinen sınırlar

- **Isı ve pil:** Lityum piller sıcakta ve sürekli şarjda şişebilir. Telefonu doğrudan güneş alan yere koymayın, yaz aylarında araçta bırakmayın. Pil şişerse kullanmayı hemen bırakın.
- **Parçalar arası boşluk:** Bir parça biterken yenisi başlarken yaklaşık 1 saniyelik boşluk olabilir.
- **Ayar değişikliği:** Kayıt sürerken değiştirilen ayarlar bir sonraki başlatmada geçerli olur.
- **Uygulamayı silip yeniden kurarsanız:** Android, eski kayıtların artık bu uygulamaya ait olmadığını kabul eder. Döngüsel silme eski kayıtları silemez; onları Galeri'den elle silin.
- **Arka planda başlatma:** Android, kameranın uygulama ekrana gelmeden açılmasına izin vermez. Bu yüzden rutin uygulamayı **açmalıdır**; yalnızca arka planda çalıştırmak yetmez.
- **Gizlilik ve yasal durum:** Kişisel kullanım için araç kamerası kaydı genelde serbesttir. Ancak kayıtları paylaşırken başkalarının yüzlerini ve plakalarını gizlemeniz, ses kaydında araçtaki kişileri bilgilendirmeniz önerilir.

## Proje yapısı

```
app/src/main/java/com/arackamera/app/
  MainActivity.kt     Ayar ekranı, izinler, otomatik başlatma
  DashcamService.kt   Kayıt servisi: kamera, döngü, şarj/ısı takibi, MP3
  StorageCleaner.kt   Alan sınırını aşan en eski kayıtları siler
  Settings.kt         Ayarların saklanması
.github/workflows/apk.yml   GitHub'da APK derleme
```
