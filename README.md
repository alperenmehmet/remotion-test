# Short-form tasarım ve hareket rehberi

Reels ve Shorts için hazırlanmış görsel kimlik ve hareket rehberi. Kanvas **1080 × 1920 px (9:16)**.

Rehber iki ayrı parçadan oluşur ve her biri hem sunum sayfası (HTML) hem de yazılı doküman (Markdown) olarak vardır.

## İçindekiler

| Dosya | Ne olduğu |
|---|---|
| `design-system.html` | Tasarım sisteminin sunum sayfası |
| `DESIGN.md` | Aynı tasarım sisteminin yazılı hali |
| `motion.html` | Hareket örneklerinin sunum sayfası |
| `MOTION.md` | Aynı hareket örneklerinin yazılı hali |
| `fonts/` | Sayfaların kullandığı font dosyaları (Montserrat, Playfair Display) |

`DESIGN` ve `MOTION` dosyaları birbirinden bağımsızdır; biri diğerine bağlı değildir.

### Tasarım sistemi (`design-system.html`, `DESIGN.md`)

Yedi bölümden oluşur:

1. **Renkler:** on renk ve kullanımları
2. **Fontlar:** Montserrat (Medium 500, Bold 700), Playfair Display (yalnızca vurgu), tip ölçeği ve font kuralları
3. **Plate:** dalga, seyrek nokta ve sık nokta zeminleri; her biri light ve dark
4. **Altyazı:** altı zemin üzerinde altyazı örnekleri
5. **Vurgu:** Highlighter band, Full band, Underline, Ellipse
6. **Radius ve gölge:** ekran kayıtları 8 px, fotoğraflar 12 px, tüm kartlarda tek gölge
7. **Yerleşim:** güvenli alan, görsel alanı, altyazı alanı ve boş bırakılacak kenarlar

### Hareket (`motion.html`, `MOTION.md`)

Oniki sayfadan oluşur:

- **01–06 Altyazı girişleri:** Word by word blur, Slide up, Slide from right, Slide from left, Slide down, Reveal
- **07–12 Image entrance:** 4:5 görselin Ease-out, Ease-in, Ease-in-out, Linear, Cubic-bezier ve Asymmetric easing ile girişi; her biri sağdan, soldan ve aşağıdan

## Nasıl kullanılır?

### Sunum sayfalarını açmak

1. `design-system.html` ya da `motion.html` dosyasına çift tıkla; tarayıcıda açılır.
2. Sayfayı kaydırdıkça her seferinde tek bölüm görünür ve ekrana oturur.

**Önemli:** HTML dosyalarını başka yere taşırsan ya da birine gönderirsen **`fonts/` klasörünü de yanlarında götür**. Klasör olmazsa sayfalar farklı bir fontla açılır.

Tek ekran düzeni en az 900 piksel genişliğindeki ekranlarda çalışır. Daha dar ekranlarda sayfa normal şekilde aşağı kayar.

### Sayfalardaki etkileşimler

| Sayfa | Ne yapar |
|---|---|
| `design-system.html` · Renkler | Renk kartına tıkla, hex kodu kopyalanır |
| `design-system.html` · Vurgu | "Animasyonu oynat" vurgu animasyonlarını yeniden başlatır |
| `motion.html` | Sayfa ekrana gelince efekt oynar ve tekrarlar |
| `motion.html` | Karta ya da "Tekrar oynat" düğmesine tıkla, efekt baştan başlar |

Tarayıcıda "hareketi azalt" tercihi açıksa `motion.html` kendiliğinden oynatmaz; kartlara tıklayarak oynatabilirsin.

### Markdown dokümanlarını kullanmak

`DESIGN.md` ve `MOTION.md`, sayfalardaki bilgilerin yazılı halidir. Bir editörde okuyabilir, bir tasarım ya da geliştirme aracına kaynak olarak verebilirsin.

- Renk, font, boyut ve yerleşim değerleri için `DESIGN.md`
- Efekt adları, süreler ve easing eğrileri için `MOTION.md`

## Dikkat edilecekler

- Sayfalar ve dokümanlar elle yazıldı; birbirine otomatik bağlı değil. Bir sayfada değişiklik yaparsan ilgili `.md` dosyasını da güncelle.
- Fontlar Google Fonts'tan indirildi.

## Kaynaklar

- [Coolors, trend paletler](https://coolors.co/palettes/trending): palet ilhamı
- [Adobe Color, renk çarkı](https://color.adobe.com/create/color-wheel): renk uyumu ve ton türetme
- [Fontshare](https://www.fontshare.com/): ücretsiz fontlar
- [Google Fonts](https://fonts.google.com/): ücretsiz fontlar
