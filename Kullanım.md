# Kullanım

1. Taslak fatura → **Tevkifat** sekmesi.
2. GİB kodunu seçin (601–627, tebliğ oranı otomatik gelir; ayar izin veriyorsa oran değiştirilebilir).
3. **Tevkifat uygula** → satır eklenir, hesaplama tablosu ödenecek tutarı gösterir. Satırlar değişirse sekme "yeniden hesaplayın" uyarısı verir; **Yeniden hesapla** satırı günceller. **Tevkifatı kaldır** satırı siler.
4. Yalnızca taslakta değiştirilebilir. Her uygulama/kaldırma faturanın **Olaylar** sekmesine yazılır.


## Onay koruması

Fatura onaylanırken modül şunları kontrol eder (ayar: *Tevkifat tutarsızsa onayı engelle*, varsayılan açık):

- kod seçili ama tevkifat satırı yok → onay reddedilir, "Tevkifat uygula" istenir
- satırlar değiştiği için tevkifat tutarı artık KDV × oran değil → "Yeniden hesapla" istenir

Böylece muhasebeye ve e-Faturaya yanlış tevkifat gitmez.

## Alacak dekontu

Alacak dekontlarında KDV negatiftir; tevkifat satırı pozitif çıkar ve aynı hesaba ters kayıt atar.

## Yetkiler

Kullanıcı → Yetkiler → KDV Tevkifatı: *görüntüle* ve *uygula/kaldır*. Yazma için ayrıca ilgili fatura türünde oluşturma yetkisi gerekir.
