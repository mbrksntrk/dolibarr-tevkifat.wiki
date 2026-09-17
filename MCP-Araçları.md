# MCP Araçları (Dolibarr 24 AI modülü)

Modül, AI modülünün MCP sunucusuna dört araç ekler (Kurulum → AI → araç yapılandırmasında görünür; MCP kullanıcısının Dolibarr yetkileriyle çalışır):

| Araç | Ne yapar |
|---|---|
| `tevkifat_codes` | 601–627 kod sözlüğü, oranlar ve oran→hesap eşlemesi |
| `tevkifat_info` | Faturanın tevkifat durumu ve hesaplaması (salt okunur) |
| `tevkifat_apply` | Taslak faturaya tevkifat uygula / yeniden hesapla |
| `tevkifat_remove` | Tevkifat satırını kaldır |

Örnek: "PROV7 alış faturasına 625 koduyla tevkifat uygula" → asistan onay ister, satırı ekler, ödenecek tutarı bildirir.


## Nasıl çalışır

Dolibarr 24 AI modülünün MCP sunucusuna `addMcpTools` hook'u ile kaydolur; ek kurulum yoktur. Araçlar MCP kullanıcısının Dolibarr yetkileriyle çalışır; `tevkifat_apply` / `tevkifat_remove` yalnız taslak faturada çalışır ve asistan önce onay ister.

Claude Code ile bağlanma:

```bash
claude mcp add --transport http dolibarr "https://<dolibarr-adresiniz>/ai/server/mcp_server.php" \
  -H "Authorization: Bearer <AI modülünde üretilen MCP anahtarı>"
```
