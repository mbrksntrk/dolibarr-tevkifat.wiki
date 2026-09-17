# Ayarlar

Kurulum → Modüller → KDV Tevkifatı (TR) → ⚙. Fatura Tevkifat sekmesinin sağ üstünde de bağlantı vardır (yöneticiler).

| Ayar | Varsayılan |
|---|---|
| Tedarikçi / müşteri faturalarında tevkifat | açık / açık |
| Kod varsayılanından farklı oran girilebilsin | açık |
| Oran → hesap (alış) | `20=360.50.002; 30=360.50.001; 40=360.50.003; 50=360.50.004; 70=360.50.005; 90=360.50.006` |
| Eşleşmeyen oran için hesap (alış) | `360.50` |
| Tevkifat hesabı (satış) | `391.10.020` |
| Satır açıklaması | `KDV Tevkifatı %RATE% (GİB %CODE%)` |
| Satırın yeri | son satır |
| Tevkifat tutarsızsa onayı engelle | açık |

Ayar sayfası tüm hesapların aktif hesap planında olup olmadığını denetler; ayar değişiklikleri güvenlik denetim günlüğüne yazılır.


## Satır açıklaması yer tutucuları

`%RATE%` → 3/10 · `%CODE%` → 625 · `%DESC%` → kodun tebliğdeki açıklaması.

## Oran → hesap listesi biçimi

Her satır `oran=hesap`; ayraç `;` ya da satır sonu. Oran yüzde olarak (20, 30, 40, 50, 70, 90). Listede olmayan oran için *Eşleşmeyen oran için hesap* kullanılır. Hesap numarası aktif hesap planında (Muhasebe → Hesap planı) **tam olarak** bulunmalıdır; sayfa altındaki kontrol tablosu eksikleri gösterir.

## Denetim

Ayar değişiklikleri Kurulum → Güvenlik → Denetim günlüğüne (eski → yeni değer) yazılır; her tevkifat uygulama/kaldırma faturanın Olaylar sekmesine düşer.
