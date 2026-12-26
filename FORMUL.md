# Formül, adım adım

Girdiler:

| Girdi | KDV durumu |
|---|---|
| Satış fiyatı | KDV dahil |
| Ürün maliyeti | KDV hariç |
| Komisyon oranı | KDV dahil satış fiyatına uygulanır |
| Kargo | KDV dahil |
| Platform hizmet bedeli | KDV dahil, koli başına |
| Stopaj oranı | KDV hariç satışa uygulanır |

## 1. Satışın KDV'sini ayır

    KDV hariç satış = satış fiyatı ÷ (1 + KDV oranı)

KDV oranı ürüne göre değişir. Örneklerde %20 alındı. Marj bu rakama göre hesaplanır.

## 2. Komisyon

    komisyon (KDV dahil) = satış fiyatı × komisyon oranı
    komisyon (kâra giren) = komisyon ÷ 1,20

Komisyon KDV dahil satış fiyatı üzerinden kesilir. Kesilen tutarın içinde KDV vardır, kâr hesabına KDV hariç hâli girer.

Satıcı indirimi varsa komisyon tabanı (satış tutarı − satıcı indirimi) olur.

## 3. Kargo ve hizmet bedeli

    kargo (kâra giren) = kargo ÷ 1,20
    hizmet bedeli (kâra giren) = hizmet bedeli ÷ 1,20

İkisi de koli başına bir kez kesilir. Bir kolide üç ürün varsa kargo üçe bölünmez, üç kez de sayılmaz.

## 4. Stopaj

    stopaj = KDV hariç satış × stopaj oranı

## 5. Net kâr ve marj

    net kâr = KDV hariç satış − ürün maliyeti − komisyon − kargo − hizmet bedeli − stopaj
    marj = net kâr ÷ KDV hariç satış

## Bu formülde olmayanlar

- İade: iade olan siparişte kargo iki kez ödenir, satış geliri sıfırlanır.
- Reklam harcaması.
- Mağazanın sabit giderleri (personel, depo, paketleme).
- Kampanya, kupon ve Trendyol'un karşıladığı indirimler.

Kardayız paneli bunları sipariş bazında ayrıca hesaba katar. Bu depo yalnız tek satışın temel hesabını anlatır.

## Yuvarlama

Ara adımlarda yuvarlama yapılmaz. Tutarlar yalnız gösterilirken iki haneye yuvarlanır. Bu yüzden CSV'deki kalemleri elle topladığında son hanede bir kuruş fark görebilirsin.
