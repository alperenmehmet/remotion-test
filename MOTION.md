# Motion

Reels ve Shorts için hareket örnekleri. Tüm örnekler 9:16 kartta, seyrek nokta zemin üzerindedir.

## 1. Altyazı girişleri

Metin iki satırdır: önce **tutarlı**, sonra italik serif ve vurgulu **görseller**. Altyazı güvenli alanda durur.

| No | Efekt | Değer |
|---|---|---|
| 01 | Word by word blur | 600 ms · bulanıktan nete |
| 02 | Slide up | 700 ms · alttan 24 px |
| 03 | Slide from right | 750 ms · sağdan 80 px |
| 04 | Slide from left | 750 ms · soldan 80 px |
| 05 | Slide down | 700 ms · üstten 24 px |
| 06 | Reveal | 900 ms · soldan sağa |

## 2. Image entrance

Görsel 4:5 oranındadır ve kartın ortasında durur. Her easing üç yönden gösterilir: **From right, From left, From bottom**. Süre 1200 ms.

| No | Easing | Açıklama | Eğri |
|---|---|---|---|
| 07 | Ease-out | Hızlı başlar, yavaş biter. | `cubic-bezier(0.16, 1, 0.3, 1)` |
| 08 | Ease-in | Yavaş başlar, hızlı biter. | `cubic-bezier(0.4, 0, 1, 1)` |
| 09 | Ease-in-out | Yavaş, hızlı, yavaş. | `cubic-bezier(0.65, 0, 0.35, 1)` |
| 10 | Linear | Sabit hız. | `linear` |
| 11 | Cubic-bezier | Tam kontrol için kendi tanımladığın özel eğri. | `cubic-bezier(0.7, 0.1, 0.2, 0.9)` |
| 12 | Asymmetric easing | Farklı oranlarda hızlanıp yavaşlayan eğri. | `cubic-bezier(0.5, 0, 0.05, 1)` |
