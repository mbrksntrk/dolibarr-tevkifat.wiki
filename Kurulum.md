# Kurulum

1. Modül klasörünü `htdocs/custom/trtevkifat/` altına kopyalayın ya da [Releases](https://github.com/mbrksntrk/dolibarr-tevkifat/releases) sayfasındaki `module_trtevkifat-x.y.z.zip` dosyasını Kurulum → Modüller → **Harici modül yükle** ile kurun.
2. Kurulum → Modüller → **KDV Tevkifatı (TR)** → aktif edin (ek alanlar ve tetikleyici otomatik kurulur).
3. Ayar sayfasında hesap eşlemesini hesap planınıza göre kontrol edin; sayfa her hesabın planda olup olmadığını gösterir.
4. Kullanıcı yetkileri: *Tevkifat bilgilerini görüntüle* / *Tevkifat uygula-kaldır* (fatura oluşturma yetkisi de gerekir).


## v1.x'ten geçiş

v2 tamamen yeniden yazıldı (v1: hook tabanlı, tek kod 625, `llx_trtevkifat` tablosu). Modülü kapatıp açmak eski yetki/menü kayıtlarını temizler; eski tablo silinmez, v1 ile girilmiş tevkifatlar yeni sekmede görünmez (faturadaki satır olduğu gibi kalır).

