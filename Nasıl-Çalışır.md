# Nasıl Çalışır

Tevkifat, faturaya eklenen **tek bir negatif satır** olarak temsil edilir:

- açıklama: `KDV Tevkifatı 3/10 (GİB 625)` (şablon ayarlanabilir)
- KDV %0, miktar 1, tutar = −(toplam KDV × oran)
- muhasebe hesabı orana göre ayarlardan (alışta `360.50.00x`, satışta `391.10.020`)
- satır `special_code = 99` ile işaretlenir; modül ve İşNet e-Fatura modülü bu satırı normal satırlardan ayırır

Böylece fatura toplamı **ödenecek tutarı** gösterir, ödeme/mutabakat ve alış-satış yevmiyeleri çekirdek Dolibarr ile aynen çalışır; çekirdeğe hook/patch yoktur.

Faturaya ait bilgiler (kod, oran, tutar, satır id) faturanın ek alanlarında tutulur (`trtevkifat_code/rate/amount/line`); listelerde filtrelenebilir, dışa aktarılabilir.


## Neden satır yaklaşımı?

Alternatifler ve neden seçilmedikleri:

| Yaklaşım | Sorun |
|---|---|
| Çekirdek `total_ttc` hesaplamasına hook/patch | Her Dolibarr sürümünde kırılır; ödeme, mutabakat, yevmiye, PDF ayrı ayrı düzeltilmeli |
| Tevkifatı yalnızca ek alanda tutup ödemede düşmek | Fatura "ödenmemiş" kalır, yevmiye 360/391 hesaplarını görmez |
| **Negatif fatura satırı** (bu modül) | Dolibarr toplamları, ödeme, yevmiye ve PDF **kendiliğinden** doğru; satır `special_code=99` ile ayırt edilir |

Tek yan etki: faturanın "KDV hariç toplam"ı da tevkifat kadar düşer. Tevkifat sekmesi brüt matrahı ayrıca gösterir; e-Fatura UBL'sinde brüt toplamlar satırlardan yeniden hesaplanır.
