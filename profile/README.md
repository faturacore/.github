<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/faturacore/.github/main/profile/invoice-path-dark.svg">
    <img src="https://raw.githubusercontent.com/faturacore/.github/main/profile/invoice-path-light.svg" width="100%" alt="E-fatura hiç bu kadar kolay olmamıştı. Yazılımınızdan, panelden ya da Agent'ınızla gelen fatura tek çizgide ilerler: belge türü, tutarlar, XML, imza, GİB'e iletim, sonuç takibi.">
  </picture>
</p>

**Faturacore, e-fatura entegrasyon süreçlerini modernleştiren ve kolaylaştıran bir çözümdür.** Geliştiriciler için tasarlanmış olsa da herkes kullanabilir.

> **Yapım aşamasında.** Faturacore henüz kullanıma açılmadı. Ayrıntılı tanıtımı ve e-fatura rehberleri [faturacore.com](https://faturacore.com) adresinde.

## Yazılımınızdan, panelden ya da Agent'ınızla

- **Yazılımınızdan:** Tek istek gönderirsiniz. Faturacore belge türünü seçer, tutarları hesaplar, faturanın imzalanıp GİB'e iletilmesini sağlar ve sonucu size bildirir.
- **Panelden:** Kod yazmazsınız. Alıcıyı vergi numarasıyla bulur, satırları girer, faturayı kesersiniz.
- **Agent'ınızla:** Agent'ınız dokümanı okur, faturayı MCP üzerinden hazırlar. Canlı ortamda son onay sizdedir.
- **Mağazanızdan:** Shopify ve diğer e-ticaret altyapıları için hazır entegrasyonlar sonraki yayınlarda gelecek.

Panelde yeni bir fatura. Alıcının unvanı ve adresi vergi numarasından gelir, belge türü ve tutarlar siz yazarken hazırlanır:

<p>
  <picture>
    <source media="(max-width: 560px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/faturacore/.github/main/profile/panel-phone-dark.png">
    <source media="(max-width: 560px)" srcset="https://raw.githubusercontent.com/faturacore/.github/main/profile/panel-phone-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/faturacore/.github/main/profile/panel-dark.png">
    <img src="https://raw.githubusercontent.com/faturacore/.github/main/profile/panel-light.png" width="100%" alt="Faturacore panelinde “Fatura oluşturun” ekranı: alıcı bilgileri dolu, sağdaki ön izlemede toplam 1.200,00 TRY yazıyor, altında “Test faturasını kes” düğmesi var.">
  </picture>
</p>

<details>
<summary>Aynı fatura tek istekle</summary>

`POST /v1/invoices`

```json
{
  "company": "cmp_01JF…",
  "customer": { "tax_id": "1111111114", "name": "Örnek Ticaret A.Ş." },
  "lines": [
    { "name": "Danışmanlık hizmeti", "quantity": "1", "unit_price": "1000.00", "vat_rate": "20" }
  ]
}
```

Bu örnek açılışa kadar değişebilir.

</details>

## Bugün ve Faturacore ile

| Bugün | Faturacore ile |
| :-- | :-- |
| Görüşmek, sözleşme imzalamak, test hesabı beklemek | **Kayıt olursunuz,** test anahtarı hazırdır. |
| Alıcının unvanını ve adresini elle yazmak | **Modern bir panel:** unvan ve adres vergi numarasından gelir. |
| Sayfalarca UBL-TR XML yazmak | **Üç alanlı JSON:** firma, alıcı, satırlar. |
| “Fatura gitti mi?” diye sormak | **Webhook:** durum değişince size haber gelir. |
| Fiyatı öğrenmek için teklif istemek | **Fiyat sayfada yazar.** |
| Dokümanı Agent'ınıza elle aktarmak | **llms.txt ve MCP:** Agent'ınız dokümanı kendisi okur. |

## Burada yayımlanacaklar

- **Go SDK:** Go programınızdan fatura keser, sonucunu izler, webhook'ların imzasını doğrular.
- **Komut satırı aracı:** Terminalden test faturası keser, webhook'ları kendi bilgisayarınıza getirir.
- **Editör eklentileri ve Agent becerileri:** Kod editörünüzü ve Agent'ınızı Faturacore'a bağlar.
- **Örnek projeler:** Çalışan küçük uygulamalardan başlamanızı sağlar.

Hepsi MIT lisansıyla yayımlanacak. İlk depo açıldığında haber almak için sayfanın üstündeki **Follow** düğmesini kullanabilirsiniz.

## E-invoicing has never been this easy

**Faturacore modernises and simplifies e-invoicing integration in Türkiye.** Designed for developers, but open to everyone. Issue e-Fatura and e-Arşiv Fatura from your software, from the dashboard, or with your Agent.

It has not launched yet; the full introduction and the e-invoicing guides are at [faturacore.com](https://faturacore.com/en). When it launches, you will sign up, get a test key and issue your first invoice in the test environment without talking to anyone. The Go SDK, the command line tool, the editor extensions, the Agent skills and the sample projects will be published here under the MIT licence.
