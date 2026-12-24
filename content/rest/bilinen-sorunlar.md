---
title: Bilinen sorunlar ve açık sorular
description: Logo dokümanı ve örnek kodlardaki tutarsızlıklar, doğrulanmamış noktalar.
---

# Bilinen sorunlar ve açık sorular

Logo'nun örnek kodları çalışma garantisi vermez. Kopyalamadan önce derleyin ve test şirketinde sınayın.

## Dokümantasyon ve örneklerdeki tutarsızlıklar

- **POST/PUT açıklaması ters.** "Temel" sayfası PUT'u oluşturma, POST'u güncelleme olarak anlatır; uç kataloğu ve davranış standarttır (POST oluşturur).
- **`GLSlps` yazımı.** Muhasebe fişi silme yolu sayfada `api/v2/GLSlps/{id}` yazılı; servis şeması `GLSlips` gösteriyor.
- **Varsayılan `limit`.** Bir sayfada 20, diğerinde 10. Her zaman açıkça verin.
- **`ContractsMain` şeması.** Açıklama alanında yanlışlıkla "BatchInvoicing" yazılı.
- **Değişken adları.** Örneklerde `_ArpsManager`, `_ARPsManager` ve tanımsız `_CustomersManager` karışık kullanılmış.
- **"Cari Ekle" örneği önce siler.** `DeleteInternalById` ardından `PostInternal` çağrılıyor; var olan kaydı siler.
- **Tip uyumsuzlukları.** `CheckAndPNotesMainParam.BordroNo` bir yerde tam sayı, diğerinde metin; döviz örneğinde `string sira = 5;` derlenmez; fatura JSON'unda `"STra_DOVTIP": "2"` tırnaklı.
- **`FaturaTip` iki yerde.** `ItemSlips.FaturaTip` ve `FatUst.Tip` birlikte veriliyor; hangisinin öncelikli olduğu yazmıyor. Denemede yalnız üst düzey `FaturaTip` yeterli oldu.
- **Numara çakışması.** Bir örnekte `FATIRS_NO` elle verilmiş ve `KayitliNumaraOtomatikGuncellensin = true` aynı anda ayarlı; sunucunun hangisini kullanacağı belirsiz. Kayıt sonrası dönen numarayı okuyun.
- **Müstahsil Postman örneği** çek/senet gövdesinin kopyası; müstahsil için doğru gövde değil.
- **Serbest üretim alan adları:** `UretSon_MalY1` / `UretSon_Maly2` yazımı tutarsız; `definitions` çıktısından doğrulayın.
- **Örnek projelerde her işlemde yeniden login** yapılıyor; token yeniden kullanılmıyor.
- **Postman token gövdesinde** `dbpassword={{}}` değişken adı eksik.
- **Tarih biçimi.** Bir örnekte tarih `DateTime.Now.ToString()` ile gönderiliyor; bölgesel ayara bağlıdır. ISO 8601 kullanın.
- **Token yanıtı** bir örnekte elle virgül/iki nokta ile ayrıştırılıyor; gerçek bir JSON ayrıştırıcı kullanın.

## Açık sorular (doğrulanmadı)

`TBLCARISK` içindeki banka teminatı terimi veriyle sınanmadı; `SC_SONDUR = 'P'` ve `SC_YERI = 'I'` anlamları da doğrulanmadı ([Cari risk](/veritabani/cari-risk/), [Finans tabloları](/veritabani/finans-tablolari/#cek-ve-senet)).

1. Token yanıtının tam alan listesi (`access_token`, `expires_in`, `token_type`…).
2. `dbtype` için `0` MSSQL'de çalıştı; diğer değerler bilinmiyor.
3. `TokenRestSettings.Init`'in ikinci ve üçüncü parametreleri.
4. Yazma çağrılarının transaction'a nasıl bağlandığı. Bir denemede `RollBackTransaction` hatalı `POST`'un yarım satırını geri almadı.
5. HTTP hata kodlarının tam eşlemesi.
6. `Hka`, `Hareket_Turu`, `AS_C`, `SC_YERI`, `SC_SONDUR`, `IO`, `Tip`, `Kdv_Dahil` alanlarının tam değer listeleri. `SonKayitNoAl: true` kayıt kimliğini döndürür. Tabloda görülen değerler [Finans tabloları](/veritabani/finans-tablolari/) sayfasında; tam liste hâlâ yok.
7. `BatchInvoicing.FaturaTip: 2` değerinin karşılığı. `TIPI: 2` için bkz. [Kimlikler ve enum'lar](/rest/kimlikler-ve-enumlar/#sayisal-enum-degerleri).
8. `api/v2/public/CompanyList`'in hangi kurulumlarda çalıştığı (bazılarında `DBMONITOR..TBLSUBELER` hatası).
9. Sipariş onayının (`TBLSIPAMAS.TIPI` 3 → 2) REST ile yapılıp yapılamayacağı. İki denemede de (9.0.71 ve 9.0.72.5) bir yol bulunamadı; çözüm SQL'dir ([Onay](/rest/siparis-islemleri/#onay)).
10. Servisin [denemelerde kesilme](/rest/canli-denemeler/#servis-kesintisi) nedeni.
11. `CheckAndPNotesMain` listesinin neden `[null]` döndüğü ve bordronun REST ile nasıl silineceği.
12. `SafeDeposits` kaydında `Fisno` verilmezse numaranın nasıl üretildiği.
13. `GET services/SafeDeposits` yanıtı geçersiz JSON (sondaki virgül) ve `helpinfo?apiId=SafeDeposits` `API not found` döner; başka kaynaklarda da olup olmadığı taranmadı.
14. `POST api/v2/BOM` ile yazılan yeni reçete satırının neden REST ile okunamadığı (`OPKODU` boş metin mi, `BASLANGIC_TARIHI` yazım günü mü) ve ertesi gün okunup okunmadığı ([Üretim işlemleri](/rest/uretim-islemleri/#yeni-recete)).

Bu soruların yanıtını biliyorsanız [GitHub'da](https://github.com/bahadirdogru/netsis-documentation-examples) katkıda bulunun.
