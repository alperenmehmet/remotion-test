# Short-form tasarım sistemi

Reels ve Shorts için tasarım kuralları. Görsel referans: [`design-system.html`](design-system.html).

Kanvas **1080 × 1920 px (9:16), 30 fps**. Bu dosyadaki ölçüler, aksi belirtilmedikçe kanvas pikselidir.

## 1. Renkler

| Ad | Hex | Kullanım |
|---|---|---|
| frost | `#F7F9FC` | Açık zemin |
| mist | `#E8EEF7` | İkincil zemin |
| steel | `#B6C1D3` | Noktalar, çizgiler |
| slate | `#56627A` | Soluk yazı |
| ink | `#121A2B` | Ana yazı |
| navy | `#35425C` | İkincil koyu |
| blue | `#3171E2` | Ana vurgu |
| blue soft | `#BDD3F8` | Açık bant |
| blue deep | `#1D54B4` | Koyu bant |
| snow | `#FCFDFF` | Açık yazı |

Saf siyah ve saf beyaz kullanılmaz; yerlerine `ink` ve `snow` geçer.

## 2. Fontlar

| Aile | Stiller | Kullanım |
|---|---|---|
| Montserrat | Medium 500, Bold 700 | Altyazı, başlık, sayılar, arayüz |
| Playfair Display | SemiBold 600 Italic, Bold 700, Bold 700 Italic | Yalnızca vurgu |

Font dosyaları (`woff2`, latin ve latin-ext) [`fonts/`](fonts/) klasöründe; HTML sayfaları fontları buradan yükler.

### Kurallar

- Serif hiçbir zaman tüm satır ya da blok için kullanılmaz.
- Sayılar her zaman sans.
- Serif italik, altyazıların en fazla %10'una uygulanır; yalnızca Reels/Shorts'un konusuna göre en dikkat çeken kelimelerde.

### Tip ölçeği

| Kullanım | Boyut | Tracking |
|---|---|---|
| Altyazı, küçük satır | 64 px | −0.035em |
| Altyazı, büyük kelime | 84 px | −0.045em |
| Altyazı, serif büyük kelime | 84 px | −0.01em |
| Hook altyazısı | 80 / 108 px | aynı |
| Vurgu kelimeleri | 88 / 120 px | −0.045em |

## 3. Plate (zeminler)

Üç desen, her biri light ve dark olarak altı zemin.

| Zemin | Light (zemin / nokta) | Dark (zemin / nokta) |
|---|---|---|
| Dalga | frost / steel | ink / navy |
| Seyrek nokta | frost / steel | ink / slate |
| Sık nokta | frost / steel | ink / slate |

### Çizim değerleri

- **Seyrek nokta:** düz grid, aralık 78 px, yarıçap 3.2 px. İlk nokta x 33, y 39.
- **Sık nokta:** satır aralığı 11 px, sütun aralığı 22 px, tek satırlar 11 px kaydırılır, yarıçap 2.2 px. İlk nokta x 6, y 6.
- **Dalga (yarım ton):** satır aralığı 10.4 px, sütun aralığı 12 px, tek satırlar 6 px kaydırılır. Yarıçap `0.7 + 6.3 × yoğunluk^1.25`.

Dalga yoğunluğu, −0.96 radyan döndürülmüş yumuşak eliptik lekelerin toplamıdır (taban 0.08, üst sınır 1):

`yoğunluk = min(1, 0.08 + Σ güç × e^−((u/uzun)² + (t/kısa)²))`

Burada `dx`, `dy` noktanın leke merkezine uzaklığı; `u = dx·cos + dy·sin`, `t = dy·cos − dx·sin`.

| Merkez x (oran) | Merkez y (oran) | Uzun yarıçap | Kısa yarıçap | Güç |
|---|---|---|---|---|
| 0.00 | 0.04 | 520 | 170 | 1.00 |
| 0.02 | 0.35 | 430 | 130 | 1.00 |
| 0.30 | 0.22 | 420 | 100 | 0.65 |
| 0.46 | 0.31 | 360 | 100 | 0.85 |
| 0.76 | 0.60 | 330 | 130 | 0.75 |
| 1.02 | 0.68 | 330 | 110 | 0.95 |
| 0.14 | 0.82 | 440 | 95 | 0.95 |
| 0.92 | 0.97 | 380 | 130 | 0.70 |

## 4. Altyazı

| | Light zemin | Dark zemin |
|---|---|---|
| Yazı | ink | snow |
| Bant | blue soft | blue deep |
| Gölge | yok | yok |

Sayfadaki örnek: Montserrat Bold satır ve Playfair Display italik vurgu kelimesi, ortalı.

## 5. Vurgu

Örnekler sık nokta light zemin üzerinde gösterilir. Yazı rengi değişmez.

| Stil | Tanım | Renk |
|---|---|---|
| Highlighter band | Satır kutusunun %44–94'ü, yanlarda 0.1em boşluk | blue soft |
| Full band | Satır kutusunun %4–96'sı, yanlarda 0.2em boşluk | blue soft |
| Underline | Metnin altında düz çizgi, kalınlık 0.12em | blue |
| Ellipse | Kelimeyi saran, elle çizilmiş görünümlü ince hat | blue |

## 6. Radius ve gölge

| Değer | Kullanım |
|---|---|
| 8 px radius | Ekran kayıtları |
| 12 px radius | Fotoğraflar |
| 40 px gölge (blur) | Tüm kartlar |

Gölge (`shadows.media`): `-14px 18px 40px -10px rgba(18, 26, 43, 0.14)`

## 7. Yerleşim

### 1 · Güvenli alan

Yazılar ve yüzler burada kalır.

| Kenar | Boşluk |
|---|---|
| Üst | 250 px |
| Alt | 420 px |
| Sol | 70 px |
| Sağ | üstte 55 px, altta 193 px (sınır y 860) |

### 2 · Görsel alanı

Fotoğraf ve kartlar burayı doldurur.

| Öğe | Ölçü |
|---|---|
| Alan | 955 × 1035 px (x 70–1025, y 250–1285) |
| Tek foto (4:5) | 834 × 1035 px |
| Dörtlü dizilimde her biri | 409 × 507.5 px |

### 3 · Altyazı alanı

Altyazı görsellerin altında durur.

| Öğe | Ölçü |
|---|---|
| En fazla genişlik | 694 px |
| Hizalama çizgisi | üstten 1440 px |

### 4 · Boş bırakılacak kenarlar

Uygulamanın düğme ve yazıları buraları kapatabilir.
