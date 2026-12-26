# Trendyol kâr hesaplama: formül ve örnek veri

Trendyol'da tek bir satışın net kârı nasıl hesaplanır? Bu depo formülü adım adım anlatır ve aynı formülle hesaplanmış örnek satışları CSV olarak verir.

Hesabı kendi rakamlarınla denemek için: [Kardayız Trendyol kâr hesaplama aracı](https://kardayiz.com/araclar/trendyol-kar-hesaplama). Giriş istemez.

## Kısa hâli

    net kâr = KDV hariç satış − ürün maliyeti − komisyon − kargo − hizmet bedeli − stopaj

Her kalemin tabanı ve KDV durumu [FORMUL.md](FORMUL.md) içinde.

## Örnek

KDV dahil ₺500'lük satış, ₺200 ürün maliyeti (KDV hariç), %15 komisyon, ₺60 kargo:

| Kalem | Tutar |
|---|---|
| KDV hariç satış | ₺416,67 |
| Ürün maliyeti | −₺200,00 |
| Komisyon (KDV hariç) | −₺62,50 |
| Kargo (KDV hariç) | −₺50,00 |
| Hizmet bedeli (KDV hariç) | −₺10,99 |
| Stopaj | −₺4,17 |
| **Net kâr** | **₺89,01** |

Marj %21,4.

## Veri

[veri/ornek-satislar.csv](veri/ornek-satislar.csv): farklı fiyat ve komisyon oranlarında on örnek satış. Her satırda girdiler, kalem kalem kesintiler, net kâr ve marj var. Dosya Kardayız'ın hesap motoruyla üretildi.

## Rakamların kaynağı

| Rakam | Değer | Son kontrol |
|---|---|---|
| Platform hizmet bedeli | Koli başına ₺13,19 (KDV dahil) | 12.12.2026, Trendyol satıcı paneli |
| Aynı gün kargoda hizmet bedeli | Koli başına ₺5,99 (KDV dahil) | 12.12.2026, Trendyol satıcı paneli |
| Stopaj | KDV hariç satışın %1'i | Kardayız varsayılanı |

Kargo tutarı ve komisyon oranı örnek değerdir. Kendi kategorine ve kargo anlaşmana göre değişir.

## Lisans

Metin ve veri [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) ile lisanslıdır. Kullanırken kaynak olarak kardayiz.com adresini göster.

## Uyarı

Kardayız, Trendyol'un resmi ürünü ya da iş ortağı değildir. Rakamlar değişebilir, son kontrol tarihine bak. Bu depo muhasebe ya da vergi danışmanlığı yerine geçmez.
