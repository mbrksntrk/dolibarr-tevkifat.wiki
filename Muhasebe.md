# Muhasebe

Alış faturasında tevkifat satırı `360.50.00x` (2 no'lu KDV beyannamesi ile ödenecek) hesabına, satış faturasında `391.10.020` hesabına gider; böylece hesaplanan/indirilecek KDV yalnızca tahsil edilen/ödenen kısımla kalır. Hesap kodları kendi hesap planınıza göre ayarlanmalıdır.


## Örnek: alış faturası, 10.000 ₺ + %20 KDV, 3/10 tevkifat (kod 625)

| Satır | Tutar | Hesap |
|---|---|---|
| Hizmet | 10.000,00 | 7xx gider |
| KDV %20 | 2.000,00 | 191 indirilecek KDV |
| **KDV Tevkifatı 3/10** | **−600,00** | **360.50.001** (sorumlu sıfatıyla ödenecek KDV, 2 no'lu beyanname) |
| Ödenecek (320 satıcılar) | 11.400,00 | |

Yevmiye: 7xx 10.000 B / 191 2.000 B / 360.50.001 600 A / 320 11.400 A. Dolibarr alış yevmiyesi satırları kendi hesaplarıyla, tevkifat satırını `fk_code_ventilation` ile eşlenen hesaba atar.

## Örnek: satış faturası, aynı tutarlar

| Satır | Tutar | Hesap |
|---|---|---|
| Hizmet | 10.000,00 | 600 satış |
| KDV %20 | 2.000,00 | 391 hesaplanan KDV |
| **KDV Tevkifatı 3/10** | **−600,00** | **391.10.020** (hesaplanan KDV alt hesabı) |
| Tahsil edilecek (120 alıcılar) | 11.400,00 | |

Net 391 = 1.400 (tahsil edilen kısım). Hesap kodları ayarlardan kuruluma göre değiştirilir; mali müşavirinizle teyit edin.
