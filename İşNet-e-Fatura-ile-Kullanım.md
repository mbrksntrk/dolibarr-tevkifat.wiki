# İşNet e-Fatura ile Kullanım

`isnetefatura` modülü yüklüyse satış faturasında bu modülün kodu/oranı UBL'deki `WitholdingTaxes` bloğuna aktarılır, tevkifat satırı UBL'ye satır olarak **girmez**; `TotalPayableAmount` tevkifat düşülmüş gelir.


Akış: taslak satış faturası → Tevkifat sekmesinden kod/oran uygula → onayla → İşNet modülü faturayı **TEVKIFAT** tipinde e-Fatura olarak gönderir; satır bazında `WitholdingTaxes{TaxCode, TaxRate, TaxAmount}`, `TotalPayableAmount` = brüt − tevkifat. Tevkifat satırının kendisi UBL'ye girmez.

İşNet modülü: [dolibarr-isnet-nettefatura](https://github.com/mbrksntrk/dolibarr-isnet-nettefatura)
