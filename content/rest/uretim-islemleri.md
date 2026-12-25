---
title: Üretim işlemleri
description: Reçete, iş emri ve üretim sonu uçlarının bir test şirketinde denenmiş davranışı.
---

# Üretim işlemleri

Reçete (`BOM`), iş emri (`ProductionOrder`) ve değişiklikli üretim sonu (`FinishedGoodsReceiptWChanges`) uçları 9.0.72.5 sürümünde bir test şirketinde denendi. Aşağıdakiler o denemenin sonucudur; «doğrulanmadı» yazanlar açık kalmıştır. Örneklerdeki kodlar uydurmadır.

## Özet

| İş | Sonuç |
|----|-------|
| İş emri yazma ve silme | Çalışıyor |
| İş emri güncelleme (`PUT`) | Uygulanmamış: «Metot veya işlem uygulanmadı» |
| Üretim sonu, tüketim miktarını değiştirerek | Çalışıyor (üç çağrı) |
| Var olan fişin tüketimini düzeltme, kısmi üretim, fiş silme | Çalışıyor |
| Var olan reçeteyi güncelleme (`PUT`) | Çalışıyor |
| Yeni reçete açma (`POST`) | Mamulün `TBLESNSTMAS` satırı varsa çalışıyor; yoksa okunamayan satır bırakıyor |
| Reçetede hammadde kodunu değiştirme (`PUT`) | Çalışıyor |
| Reçetesi okunamayan mamule iş emri | **Servisi düşürüyor** |

## İş emri

`POST api/v2/ProductionOrder` gövdesini var olan bir iş emrinin `GET api/v2/ProductionOrder/{no}` yanıtından kurmak en güvenli yoldur.

```json
{
  "IsEmriNo": "ORNEK0000000001",
  "Tarih": "2026-01-15 00:00:00",
  "TeslimTarihi": "2026-01-31 00:00:00",
  "StokKodu": "ORNEK-MAMUL",
  "Miktar": 10.0,
  "DepoKodu": 1,
  "CikisDepoKodu": 2,
  "Aciklama": "Deneme",
  "Kapali": false,
  "OnayTipi": "A",
  "UskDurumu": 1,
  "ReceteSaklansin": false
}
```

| Alan | Sütun (`TBLISEMRI`) | Not |
|------|---------------------|-----|
| `IsEmriNo` | `ISEMRINO` | 15 hane; denemelerde hep verildi |
| `DepoKodu` | `DEPO_KODU` | Mamulün gireceği depo |
| `CikisDepoKodu` | `CIKIS_DEPO_KODU` | Hammaddenin çıkacağı depo |
| `UskDurumu` | `USK_STATUS` | 1 → `B`, 3 → `T` |
| `Kapali` | `KAPALI` | `E` / `H` |

- Kayıt kullanıcısı `NETOPENX` olur.
- `ReceteSaklansin: true` mamulün reçetesini iş emrine kopyalar: `TBLISEMRIREC` tablosuna reçete satırı başına bir satır düşer (miktar birim başınadır). `false` iken bu tabloya satır yazılmaz. İş emri silinince kopya da silinir.
- Miktarın tamamı üretildiğinde `USK_STATUS` `T` olur, `KAPALI` `H` kalır; üretim sonu fişleri silinince `USK_STATUS` geri dönmez.
- `PUT api/v2/ProductionOrder/{no}` tam ve kısmi gövdede «Metot veya işlem uygulanmadı» döner. Değişiklik için iş emri silinip yeniden yazılır.
- `DELETE api/v2/ProductionOrder/{no}` iş emrini siler; denemede önce üretim sonu fişleri silindi.

### Reçetesiz mamul servisi düşürür {#recetesiz-mamul}

Reçetesi `GET api/v2/BOM/{mamul}` ile okunamayan bir mamule iş emri gönderildiğinde yanıt gelmeden bağlantı koptu (`Connection reset by peer`), servis `HealthCheck`'e 45 saniye ile 3 dakika arasında yanıt vermedi ve iş emri yazılmadı. Üç denemede üç kez görüldü: reçete satırı hiç olmayan mamul, satırı tabloda olup REST ile okunamayan mamul ve numarasız gövde. Reçetesi okunabilen mamulde aynı gövde sorunsuz yazıldı.

Servis bütün şirketlere ortaktır; kesinti canlı şirketin yazımlarını da durdurur. İş emri göndermeden önce `GET api/v2/BOM/{mamul}` çağrısının başarılı olduğunu denetleyin.

## Üretim sonu: tüketimi değiştirerek kayıt

Reçeteden hesaplanan hammadde tüketimi gerçekleşenle uyuşmadığında (fire payı, fazla gelen ürün) tüketim miktarı kayıttan önce değiştirilebilir. Netsis ekranında fişteki hareket satırına çift tıklanıp kullanılan miktarın değiştirilmesinin REST karşılığı üç çağrıdır:

1. `GET api/v2/FinishedGoodsReceiptWChanges/GetFromProductionOrder/{iş emri no}` fişin başlığını döndürür: önerilen `UretSon_FisNo`, `UretSon_Depo`, kalan `UretSon_Miktar`, `BelgeTipi` 1. Kısmi bir fişten sonra `UretSon_Miktar` kalan miktardır.
2. Başlıkta `UretSon_FisNo`, `UretSon_Miktar`, `I_Yedek1` (çıkış deposu) verilir, `KayitlaraGecilsin: false` ve `ReceteGetir: true` ile `POST …/ReceiptProduce` çağrılır. Hiçbir şey yazılmaz; yanıt `Kalem` listesini taşır.
3. `Kalem` içindeki tüketim satırının `Miktar` değeri değiştirilir, `KayitlaraGecilsin: true` yapılır ve gövde `POST …/Save` ile gönderilir.

`Kalem` satırları:

| Alan | Değer |
|------|-------|
| `GC` | Sayıdır: `1` çıkış (tüketim), `0` giriş (mamul) |
| `DepoKodu` | Tüketimde başlıktaki `I_Yedek1`, mamulde `UretSon_Depo` |
| `Miktar` | Tüketimde reçete miktarı × üretim miktarı; değiştirilebilir |
| `IncKeyNo` | Kayıttan önce `0`; kayıtlı fişte hareketin kimliği |

Kayıttan sonra tabloda:

- `TBLSTOKURS`: bir satır, `BELGE_TIPI` `D`, `URETSON_SIPNO` iş emri numarası.
- `TBLSTHAR`: mamul girişi `STHAR_GCKOD` `G`, `STHAR_BGTIP` `U`; tüketim `C`, `V`. İkisinde `STHAR_HTUR` `C` ve `STHAR_SIPNUM` iş emri numarasıdır. Tüketim hareketinin miktarı gönderilen değerdir, reçetenin hesapladığı değil.

Ek davranışlar:

- **Var olan fişi düzeltme:** `GET …/{fiş no}` kalemleri `IncKeyNo` ile döndürür. Miktar değiştirilip aynı fiş numarasıyla `Save` gönderilince hareket güncellenir, ikinci satır açılmaz.
- **Kısmi üretim:** aynı iş emrine ayrı numarayla ikinci fiş yazılır; her fişin tüketimi ayrı verilir.
- **Silme:** `DELETE …/{fiş no}` `TBLSTOKURS` satırını ve hareketlerini siler.

### Operasyon satırlı reçete (hammaddesiz üretim) {#operasyon-satirli-recete}

Reçetesinde bileşen olmayan, yalnız operasyon satırı (`OPR_BIL = 'O'`) bulunan mamulde akış aynıdır, sonuç farklıdır (test şirketinde denendi; fason dijital baskı gibi bütün harcamanın fasoncuya ait olduğu işlerde bu kalıp kullanılır):

- `GET api/v2/BOM/{mamul}` operasyon satırını `Opr_Bil` `O`, `Miktar` 1 olarak döndürür.
- `POST api/v2/ProductionOrder` (`ReceteSaklansin` açık) iş emrini ve iş emri reçetesini yazar.
- `GetFromProductionOrder` çıkış deposunu (`I_Yedek1`) boş döndürür; göndermek gerekmez.
- `ReceiptProduce` (`ReceteGetir` açık) yalnız **bir kalem** verir: mamul girişi (`GC` 0). `Save` sonrası `TBLSTHAR`'da tek hareket oluşur (giriş, `STHAR_BGTIP` `U`, `STHAR_HTUR` `C`); tüketim hareketi yoktur.
- Kısmi teslimden sonra iş emri açık kalır; fiş ve iş emri `DELETE` ile silinir.

## Reçete

- `GET api/v2/BOM/{mamul}` başlığı (`PrmMamulKodu`, `PrmOtoUret`, `PrmOprBil`, `ReceteToplami`, `OlcuBirimi`) ve `BOMItemList` satırlarını döndürür. `GET api/v2/BOM` listesi yalnız `PrmMamulKodu`, `OlcuBirimi`, `ReceteToplami` taşır.
- `PUT api/v2/BOM/{mamul}` var olan reçetede `Miktar` değerini günceller (`TBLSTOKURM.MIKTAR`); `INCKEYNO` aynı kalır.
- `GET` yanıtı `SimTezMiktari` alanını `0` döndürür, `PUT` ise bu alanı `OPMIK` sütununa yazar. Ekranın yazdığı satırlarda `OPMIK` 1'dir; `GET` yanıtını olduğu gibi geri göndermek sütunu sıfırlar. `PUT` gövdesinde `SimTezMiktari: 1` gönderin.
- `PUT` ayrıca `C_YEDEK1` sütununa `E` ve düzeltme kullanıcısına `NETOPENX` yazar.

| Gövde alanı | Sütun (`TBLSTOKURM`) |
|-------------|----------------------|
| `Miktar` | `MIKTAR` |
| `Stok_Maliyet` | `STOK_MALIYET` (ekran `S` yazar) |
| `OpNo` | `OPNO` |
| `Opr_Bil` | `OPR_BIL` (`B` bileşen, `O` operasyon) |
| `SimTezMiktari` | `OPMIK` |
| `Planlama_Orani` | `PLANLAMA_ORANI` |

### Yeni reçete (`POST`) {#yeni-recete}

`POST api/v2/BOM` mamul kodunun `TBLESNSTMAS` tablosunda bir satırı olmasını ister.

**Satır varsa:** çağrı başarıyla döner, reçete satırı `TBLSTOKURM`'a yazılır ve `TBLESNSTMAS.MAMULMU` `E` olur. `GET`, `PUT` ve `DELETE` çalışır; `DELETE` reçeteyi siler ve `MAMULMU`'yu `H`'ye döndürür.

**Satır yoksa:** reçete satırı yine `TBLSTOKURM`'a yazılır ama çağrı şu hatayla döner:

```
Hata Kodu : 401 Detay : Reçete kaydı bulunamadı! Lütfen kısıtlarınızı kontrol edin
```

Bu mamul için `GET`, `PUT`, `DELETE` ve `POST api/v2/BOM/DeleteBOMItem` aynı hatayı verir, reçete `GET api/v2/BOM` listesinde görünmez, satır REST ile silinemez ve mamule iş emri yazmak [servisi düşürür](#recetesiz-mamul).

`TBLESNSTMAS` satırı hakkında:

- Satırı Netsis'in ürün ağacı (reçete) ekranı açar. Stok kartı ekranı ve `POST api/v2/Items` açmaz; REST ile açılan bir kart bu yüzden doğrudan reçete alamaz.
- Bir kurulumda son bir yılda açılıp reçetesi olan kartların hepsinde satır vardı; satırı olmayan kartların çoğu hiçbir reçetede geçmiyordu.
- Tipik satır: `MAMULMU` `H` (reçete yazılınca `E`), `BILESENMI` `H`, `ESKIBILESENMI` `H`, `OTOREC` `H`, `XFORMUL_TOPLAMI` 1, `XURET_OLCU_BR` 1, `YAPKOD` boş.
- `POST api/v2/Company/RecipeStockLinkCreate` satır eklemez; yalnız var olan satırlarda `MAMULMU` bayrağını reçeteye göre düzeltir (reçetesi kalmamış mamulde `E` → `H`).
- `FlexibleConfiguration` uçları yapılandırma kodu üretir; bu amaçla denenmedi. `ItemCodeList` boş gönderilirse bütün kartlar seçilir.
- REST'te bu satırı açan bir uç bulunamadı.
- Tablonun içeriği ve satırın ne zaman oluştuğu: [TBLESNSTMAS](/veritabani/temel-tablolar/#tblesnstmas).

**Satırı elle ekleme denemesi.** Test şirketinde, REST ile açılmış ve reçetesi okunamayan bir karta `TBLESNSTMAS` satırı SQL ile eklendi (`STOKKODU`, `MAMULMU` `H`, `BILESENMI` `H`, `ESKIBILESENMI` `H`, `OTOREC` `H`, `XFORMUL_TOPLAMI` 1, `XURET_OLCU_BR` 1). Ardından reçete `GET` ile okundu, `RecipeStockLinkCreate` `MAMULMU`'yu `E` yaptı; `PUT`, «reçete saklansın» ile iş emri, tüketimi değiştirilmiş üretim sonu ve hepsinin silinmesi çalıştı, servis kesilmedi. Hammadde kartında satır olması gerekmedi. Bu, Netsis'in desteklediği bir yol değildir: SQL ile yazma Netsis'in kendi kurallarını atlar; önce test şirketinde deneyin.

Satır varken `GET api/v2/BOM/{mamul}` reçete satırı olmasa da başarıyla (boş listeyle) döner. İş emri göndermeden önce hem `TBLESNSTMAS` satırını hem en az bir reçete satırını denetleyin.

Elenen adaylar (sonucu değiştirmedi): reçete satırındaki `OPKODU` (servis boş metin yazar, ekran `NULL`), `BASLANGIC_TARIHI` (ertesi gün de okunmadı), mamul ve hammadde kartındaki `Eski_Recete`, `FIKTIF_MAM`, `YAPILANDIR`, `SBOMVARMI`, `OnayTipi`, `PLANLANACAK`, `Kilit`, grup ve kod alanları.

### Reçeteyi yenileme

- `PUT` var olan satırda `Ham_Kodu` ve `Miktar` değerini birlikte değiştirir; `INCKEYNO` aynı kalır.
- `PUT` gövdesine eklenen yeni kalem yok sayılır. Satır eklemek için okunabilen reçeteye farklı hammaddeyle `POST` gönderilir; yeni satır ayrı `INCKEYNO` alır.
- Aynı mamul ve hammaddeyle ikinci `POST` üzerine yazmaz, SQL ekleme hatası döner.
- `OpKodu` `TBLOPERATIONS_KATALOG` tablosunda yoksa «Geçersiz operasyon kodu» hatası gelir ve satır yazılmaz.
- `POST api/v2/BOM/DeleteBOMItem`, `GET` yanıtındaki kalem gövdesiyle «Reçete kaydı bulunamadı» döndü; tek satır silmenin doğru gövdesi **doğrulanmadı**.
- Hammadde kartında ikinci ve üçüncü ölçü birimi tanımsızken tam başlıklı gövde «Ölçü birimi TBLSTSABIT tablosunda tanımsız» hatasıyla reddedilir ve satır yazılmaz.

## Deneme için öneriler

- Her yazma çağrısından sonra `HealthCheck`'e bakın; servis düştüyse geri gelmesini bekleyin.
- Deneme kayıtlarına tanınır bir önek verin; iş emrini silmeden önce üretim sonu fişlerini silin.
- Üretim denemelerini mesai dışında yapın: iş emri ucu servisi düşürebilir.
