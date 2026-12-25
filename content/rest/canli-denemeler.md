---
title: Canlı denemeler
description: REST uçlarının test şirketinde sınanması; hangi uç çalıştı, hangi alan gerekti, nerede sorun çıktı.
---

# Canlı denemeler

Bu sayfa NetOpenX REST uçlarının bir test şirketinde (canlı şirketin yedekten geri yüklenmiş kopyası) denenmesiyle öğrenilenleri toplar. Denemeler 2026-11'de yapıldı. Sonuçlar bir kuruluma aittir; şirket parametreleri farklıysa davranış da farklı olabilir. Kendi test şirketinizde yeniden sınayın.

Sürümler: ilk tur 9.0.71 ile yapıldı. `NetOpenX50.dll` güncellenince servis 9.0.72.5 oldu; cari kartı ile sipariş yazma bu sürümde yeniden denendi, ardından ikinci turda ([aşağıda](#ikinci-tur-9-0-72-5)) kasa, cari hareket, cari ve stok kartı güncelleme ve çek girişi 9.0.72.5 ile sınandı. Başka sürüm yazmayan satırlar 9.0.71 sonucudur.

## Özet

| Kaynak | Sonuç | Bilinmesi gereken |
|--------|-------|-------------------|
| Sipariş (`ftSSip`, `ftASip`) | Yazma ve silme çalışıyor; revizyona uğramış kaynak silinemiyor | `KosulluHesapla: false`, `STra_BF` ve `STra_KDV` açıkça verilmeli; `OrderRevision` kaynağı kapatır ([Sipariş revizyonu](/rest/siparis-islemleri/#siparis-revizyonu-orderrevision)) |
| Satış ve alış irsaliyesi | Yazma ve silme çalışıyor | `TBLFATUIRS`, `TBLSTHAR`, `TBLFATUEK` yazılıyor |
| Satış faturası | Yazma ve silme çalışıyor | `Seri` e-belge birim kodu olmalı, stok kartında muhasebe detay kodu gerekli |
| Alış faturası | Yazma ve silme çalışıyor | Elle `FATIRS_NO`, `GIB_FATIRS_NO` ve kalemde `MuhasebeKodu` |
| `SiparisToIrsFat`, `IrsToFat` | Onaylı siparişte çalışıyor | Hedef `FATIRS_NO` zorunlu |
| Sipariş onayı | REST ile yapılamadı | Yeni sipariş `TIPI = 3` kalıyor |
| Ambar fişleri, `ftLokalDepo` | Yazma ve silme çalışıyor | Ambarda `CariKod` çıkış yeridir |
| Stok kartı | `POST`, `GET`, `PUT`, `DELETE` | `Payda_1`, `Payda2` zorunlu; kısmi `PUT` diğer alanları koruyor, `Muh_DetayKodu` tabloya yazılıyor; `En`/`Boy`/`Genislik`/`Birim_Agirlik` ve `Kull1S`/`Kull3S`/`Kull1N..3N` yazılıyor ([ayrıntı](#cari-hareket-ve-kartlar)) |
| Stok hareketi | `POST`, `DELETE` | `SonKayitNoAl: true` ile kimlik döner |
| Cari kartı (9.0.72.5) | `POST`, `GET`, `PUT`, `DELETE` | DLL veritabanıyla uyumlu olmalı; kısmi `PUT` diğer alanları koruyor |
| Cari hareket | `POST`, `GET`, `DELETE` | `Hka` zorunlu; kimlik `Inc_Key_Number` |
| Kasa | `POST`, `GET`, `DELETE` | Proje ve plasiyer kodu zorunlu; kimlik `Sira`; kayıt cari hareket de yazıyor, silme ikisini birden siliyor |
| Çek/senet | Yazılıyor, silinemedi | `Plasiyer_Kodu` zorunlu; `DELETE` hata verdi; liste ucu kullanılamaz |
| Hızlı tahsilat | Kaydedilemedi | `SozKodu` tanımı gerekli |
| `Print/*` | Çalışmadı | Sunucuda varsayılan yazıcı yok |

Üçüncü turda (9.0.72.5) sipariş ve cari kartı ayrıntılı sınandı: [Sipariş hesaplama ve değiştirme](/rest/siparis-islemleri/) (`Calculate`, risk reddi, koşul alanları, numara sayacı, `ChangeNumber`, `ChangeCode`, `OrderRevision`) ve [Cari kartı özellikleri](#cari-karti-ozellikleri). Bu turun bulguları da tek test şirketine ve Netsis çekirdeği 9.0.72.5'e aittir.

Denenmedi: `CopyItemSlip`, `GLSlips` yazma, `StatementsHeader`, üretim uçları ve e-belge uçları. `ReadAndSave` denendi ama zaman aşımına düştü; [Servis kesintisi](#servis-kesintisi).

## Sipariş

Çalışan en küçük gövde:

```json
{
  "FaturaTip": 7,
  "Seri": "S",
  "KayitliNumaraOtomatikGuncellensin": true,
  "EPostaGonderilsin": false,
  "RiskKontrol": false,
  "KosulluHesapla": false,
  "FatUst": { "CariKod": "120-01-001", "Tarih": "2026-11-06", "TIPI": 2, "KDV_DAHILMI": false, "EKACK1": "Referans" },
  "Kalems": [ { "StokKodu": "STK001", "DEPO_KODU": 1, "STra_GCMIK": 3, "STra_BF": 100, "STra_KDV": 20, "STra_SatIsk": 10 } ]
}
```

- **Toplam 0 yazılması.** `KosulluHesapla` verilmezse varsayılanı `true`. Fiyatı olmayan stok kartında `STra_BF` sıfırlandı, satır ve başlık 0 yazıldı. `false` ile gövdedeki fiyat kullanıldı. Fiyatlı kartta davranış doğrulanmadı.
- **Fiyat.** Yalnız `STra_NF` vermek yetmedi; `STra_BF` gerekli. Net fiyat sunucuda brüt ve iskontodan hesaplanıyor.
- **KDV.** `STra_KDV` verilmezse stok kartındaki oran kullanılıyor; oran 0 olan kartta KDV 0 geldi.
- **`Calculate` ile kayıt** aynı toplamı verdi. `Calculate` yanıtında satırdaki `STra_NF` 0 döndü (`STra_KDV` stokun KDV oranını taşır: KDV'siz stokta 0, %20'lik stokta 20); ilk turda net fiyat `YedekKalems` içinde görülmüştü. Net fiyatı `STra_BF` ve iskontolardan hesaplamak güvenlidir: [Calculate](/rest/siparis-islemleri/#calculate).
- **`Calculate` yanıtındaki `FATIRS_NO`** kullanılmamalı. Boş serili bir `TBLFATUNO` satırından üretilen, belgeyle ilgisiz bir değer döndü.

### Sipariş onayı

Yeni sipariş `TBLSIPAMAS.TIPI = 3` (onaysız) kaydedildi. Üçüncü turda da aynı çıktı; onay ucu yok, çözüm SQL'dir ([Onay](/rest/siparis-islemleri/#onay)). Gövdede `TIPI` için `2`, `1` ve `ft_YurtIci`, ayrıca `OnayTipi: "A"` denendi, sonuç değişmedi. `POST` yanıtı, `GET` ve `Details` yine `2` gösterdi; onay durumu tablodan okunmalı. REST'te onay ucu bulunamadı. COM tarafında da ayrı metot gözlenmedi; bkz. [Sipariş onayı](/netopenx/belge-donusumleri/#siparis-onayi).

## Fatura

**Satış faturası.** `Seri` yanlışsa kayıt e-belge numarası alma adımında düşer: `Seri 3 karakter olmalıdır. EFatura Numara Alma işleminde hata oluştu`. `FatUst.EfaturaCarisiMi` `true` ise `TBLEFATPRM.BIRIMKOD`, değilse `TBLEARSIVPRM.BIRIMKOD` verilir; e-arşiv yolu denenmedi. Doğru seriyle `GIB_FATIRS_NO` kendiliğinden doldu. Kayıt e-belge oluşturmadı: `TBLEFATMAS` ve `TBLEARSIV` değişmedi.

Stok kartında muhasebe detay kodu yoksa kayıt muhasebeleştirmede düşer: `Stok detay kodu bulunamadı … Muhasebeleştirmede hata var … Operation aborted`.

**Alış faturası.** `Seri` ile numara üretimi `Bu yöntem sadece satış faturası belgelerinde çalıştırılmalıdır` hatası verdi. Elle numara verince kayıt ilerledi:

- Kalemde `MuhasebeKodu` gerekti (`TBLSTMUHDETAY.ALIS_HESABI`), yoksa: `Stok kodu için muhasebe kodu veya referans kodu tanımlanmamış`.
- Hizmet kartıyla girilen satırda `MUH_KODU` ilgili mamulün stok kodunu da taşıyabilir ([Hizmet kartları](/veritabani/temel-tablolar/#hizmet-kartlari)). Alış siparişinde (`ftASip`) kalemin `MuhasebeKodu` alanına mamul stok kodu, `Ekalanneden` `1` ve `Ekalan` açıklama gönderildiğinde `TBLSIPATRA.MUH_KODU`, `EKALAN_NEDEN` ve `EKALAN` aynen yazıldı; siparişin faturaya dönüşümünde değerin taşınması denenmedi.
- `GIB_FATIRS_NO` gerekti, yoksa: `Resmi Evrak Numarası Girilmelidir!`.

## Belge dönüşümleri

`SiparisToIrsFat` ve `IrsToFat` onaylı siparişle çalıştı: siparişten irsaliye, irsaliyeden fatura ve siparişten fatura. Gövde: [Siparişten fatura](/rest/json-ornekleri/#siparisten-fatura).

- `ItemSlip.FatUst.FATIRS_NO` zorunlu, yoksa `Hedef nesne için belge numarası tanımlanmalı`. Fatura hedefinde `GIB_FATIRS_NO` da verildi.
- Onaysız siparişte `Sipariş onaysız işlem yapılamaz` döner. Kalemde `STra_SIPNUM` ile doğrudan irsaliye yazmak da aynı hatayı verir.
- `ItemSlip.FatUst.EKACK1` yeni belgeye yazılmadı.
- Fatura kesilen irsaliyenin `FTIRSIP` değeri `3`'ten `A`'ya döner; fatura silinince `3`'e geri döner.
- Fatura ve irsaliye silmek stok ve cari hareketlerini geri aldı.

## KDV istisna kodu

Satış faturasının KDV istisna kodu `FatUst.EFatOzelKod` alanıyla yazıldı (tam sayı; kodlar: [E-belge kod listeleri](/logo-araclari/e-belge-kodlari/#kdv-istisna-kodlari)).

- **Yeni fatura.** `POST api/v2/ItemSlips` (`ftSFat`) gövdesindeki kod faturanın **bütün stok kalemlerine** yazılır: `TBLKALEMDETAY.I_YEDEK1`, kalem başına bir satır ([tablo](/veritabani/temel-tablolar/#fatura-irsaliye-siparis)). Netsis ekranında da kod fatura başına seçilir ve kalemlere işlenir.
- **Boş kod.** Alan gönderilmezse ya da `0` giderse kalem detayı satırı yine açılır, `I_YEDEK1` `NULL` kalır.
- **İrsaliyeden fatura.** `IrsToFat` gövdesinde `ItemSlip.FatUst.EFatOzelKod` yeni faturanın kalemlerine aynı biçimde yazılır; alan yoksa `NULL`. Kaynak irsaliyenin kalemlerinde kod yoktur. `SiparisToIrsFat` aynı gövdeyi alır; siparişten faturada kodun yazıldığı doğrulanmadı.
- **`Calculate`** alanı kabul eder, hesabı değiştirmez; yanıtın `FatUst.EFatOzelKod` alanı gönderilen değeri taşır.
- **Okuma.** `GET api/v2/ItemSlips/{id}` kodu döndürmez: kodlu faturada da `FatUst.EFatOzelKod` 0 gelir. Kodu SQL ile `TBLKALEMDETAY` tablosundan okuyun.
- **Denetim.** Servis gövdedeki kodun `TBLEFATOZELKOD` listesinde olup olmadığına bakmaz; denetimi entegrasyon yapmalıdır.

Yazılan değerler her denemede tablodan okunarak doğrulandı; deneme belgeleri silindi.

## Numara

- `POST` yanıtındaki `FATIRS_NO` esas alınmalı; `Seri` her belge tipinde uygulanmadı.
- `KayitliNumaraOtomatikGuncellensin: true` iken kayıtlı numara verilirse sonraki boş numaraya geçer. `false` iken `Hata Kodu : 402 … Daha önceden kaydedilmiş` döner.
- `NewNumber` sayacı artırmıyor, `TBLFATUNO + 1` döndürüyor.
- Risk hatasıyla düşen `POST` numara yaktı. Silinen belgeler sayaçları geri almıyor.
- `RiskKontrol` gönderilmezse risk kontrolü açık sayılıyor. Limit `TBLCARISK.RISKLIMITI` içindedir (`TBLCASABIT.RISK_SINIRI` test şirketinde hep 0 idi); limiti aşan belge `MÜŞTERİ RİSKLİ` hatasıyla reddedilir. Hesap: [Cari risk](/veritabani/cari-risk/).
- Bir `POST`'u yeniden kurup göndermeden önce [numara sayacının](/rest/siparis-islemleri/#numara-sayaci-tblfatuno) hangi durumda ilerlediğine bakın.

## Stok ve ambar

- Ambar fişinde `FatUst.CariKod` çıkış yeridir, `AMBHARTUR` ve `CikisYeri` verilir.
- `ftAmbarG` (8) `FTIRSIP = 9`, `ftAmbarC` (9) `FTIRSIP = 8` yazar. `ftLokalDepo` (5) de `8` ve `9` kullanır. Ambar ile depolar arası `STHAR_HTUR` ile ayrılır (`D` ambar, `B` depolar arası).
- `ftLokalDepo` tek kalemde iki `TBLSTHAR` satırı üretir; cari hareketi oluşmaz.
- `ftDepo` (4) ile kayıt zaman aşımına düştü, kullanmayın.
- `TBLSTOKPH` stok hareketi eklenince güncelleniyor. Silmenin toplamları geri alıp almadığı doğrulanmadı.

## Cari

**DLL uyumsuzluğu.** 9.0.71 ile `POST ARPs` şu hatayı verdi: `Kolon uyuşmazlığı: Tabloda tanımlı olan EBELUNVAN sahası, NetOpenX arabiriminde tanımlı değil`. Çözüm servisin kullandığı `NetOpenX50.dll` dosyasını veritabanıyla uyumlu sürüme getirmek oldu. Bu uyumsuzlukta kayıt yarım kalır: `TBLCASABIT` yazılır, `TBLCASABITEK` yazılmaz. Yarım satır `GET ARPs` listesinde görünür, ama `GET {id}` ve `DELETE` onu bulamaz; DLL güncellendikten sonra da REST ile silinemedi.

- `GET ARPs` listesi `fields` verilse de `CariEkBilgi`'yi döndürür; içinde `TcKimlikNo` olabilir. Liste için `ARPs/PrimInfo` kullanın.
- `ARPTransactions` eklerken `SonKayitNoAl: true` verin; `false` ise `Inc_Key_Number` 0 döner ve kaydı silemezsiniz.
- Cari hareket silmek `CM_BORCT` ve `CM_ALACT` özetini düşürdü, eklemek artırmadı. Bakiyeyi `TBLCAHAR` toplamından hesaplayın.

### Cari kartı özellikleri

9.0.72.5 ile `POST ARPs` gövdesinde yazan özellik adları:

- `CariTemelBilgi`: `CARI_KOD`, `CARI_ISIM`, `CARI_TIP`, `Grup_Kodu`, `RAPOR_KODU1`, `Rapor_Kodu2`, `CARI_ADRES`, `CARI_IL`, `CARI_ILCE`, `POSTAKODU`, `CARI_TEL`, `FAX`, `EMAIL`, `VERGI_DAIRESI`, `VERGI_NUMARASI`, `M_KOD`, `KOSULKODU`, `FIYATGRUBU`, `Plasiyer_Kodu`, `VADE_GUNU`, `RISK_SINIRI`, `ULKE_KODU`, `TeslimCariBagliMi` (`E`), `BagliCariKod`, `DuzeltmeYapanKul`.
- `CariEkBilgi`: `CARI_KOD`, `TcKimlikNo`, `CariRisk` (`E` / `H`).

Davranışlar:

- `KayitYapanKul` yok sayılır, Netsis `NetOpenX` yazar; `DuzeltmeYapanKul` verildiği gibi saklanır ([Kayıt kullanıcısı](/veritabani/kayit-kullanicisi/)).
- Servis aşırı uzun değerleri (isim, adres, telefon, e-posta) **sessizce keser**.
- Servis kodları ilgili tabloyla **denetlemez**: tanımsız `KOSULKODU`, `Grup_Kodu`, `RAPOR_KODU1`, `M_KOD`, `BagliCariKod` olduğu gibi saklandı. Göndermeden önce kendiniz doğrulayın.
- Türkçe harfler doğru saklandı. 15 karakterlik kod çalıştı. `DELETE ARPs/{kod}` kartı siler; var olan kodla `POST ARPs` reddedilir.
- `TBLCASABIT.ULKE_KODU` (`varchar(4)`) ISO alfa-2 kodu taşır; şirket veritabanında ülke tablosu yoktur.

## Kasa, çek, tahsilat

- **Kasa.** Bir `POST` kasa satırı, cari hareket ve iki satırlık muhasebe fişi üretti; `DELETE` üçünü de geri aldı. `Proje_Kodu` ve `Plasiyer_Kodu` bu şirkette zorunluydu. `SafeDeposits/LastBalance?id=` istenen kasanın değil başka bir kasanın toplamlarını döndürdü (tek örnek).
- **Çek.** `Tip` ve `CekSenEvrakKaydetmeTip` sayıyla çalıştı. Gövdedeki `BordroNo` ve `SC_NO` yok sayıldı, numarayı sunucu verdi. `DELETE` ve `POST .../Delete` `Nesne başvurusu bir nesnenin örneğine ayarlanmadı` döndü, kayıt silinemedi. `?docType=` listesi `Data: [null]` döndü. Aynı hata 9.0.72.5'te de sürdü.
- **Hızlı tahsilat.** `SozKodu` `TBLKRTSOZMAS`'taki bir tanıma bağlı görünüyor; tablo boş olduğu için kayıt yapılamadı.

## İkinci tur (9.0.72.5)

Kasa, cari hareket, kart güncelleme ve çek girişi bir uygulamanın yazma katmanıyla yeniden sınandı; kayıtlar aynı REST ile silindi (çek dışında). Desen: [Okuma SQL, yazma REST](/entegrasyon-deseni/).

### Kimlikler

- **Kasa.** `SafeDeposits` kaydının kimliği `TBLKASA.SIRA`'dır: `GET`/`DELETE SafeDeposits/{SIRA}`. Fiş numarasıyla (`SafeDeposits/{Fisno}`) istek SQL hatası verir. `POST` yanıtındaki `Sira` bu değerdir.
- **Cari hareket.** `GET ARPTransactions/{Inc_Key_Number}` çalışır; yanıtta `SilmeIcinGerekliSahalar` `INC_KEY_NUMBER` döner.
- **Cari kartı.** `GET ARPs/{CARI_KOD}` çalışır.
- **Liste sorgusu.** `GET SafeDeposits?limit=50&sort=Tarih desc&q=KsMas_Kod='01'` çalışır; `q` içinde kolon adı olarak REST alan adı (`KsMas_Kod`) kullanıldı.

### Kasa

- `POST SafeDeposits` tahsilat (`IO: "G"`) ve ödeme (`IO: "C"`) için çalıştı. Gövde: `Tip: "C"`, `Cari_Muh: "C"`, `Kod` = cari kodu, `Plasiyer_Kodu` = carinin plasiyeri, `Proje_Kodu` dolu. [Örnek](/rest/json-ornekleri/#kasa).
- Netsis aynı anda `TBLCAHAR`'a cari hareket yazar: `HAREKET_TURU = 'D'`, `ACIKLAMA` "NAKİT TAHSİLAT(00)", tahsilatta `ALACAK`, ödemede `BORC`. `DELETE SafeDeposits/{Sira}` kasa satırını ve bu cari hareketi birlikte siler.
- Plasiyeri olmayan cari için kayıt `Hata 203` ile düşer; uygulama plasiyeri seçtirmeli.

### Cari hareket ve kartlar

- `POST ARPTransactions` (`Hka: "A"`, `SonKayitNoAl: true`, `Hareket_Turu: "D"`, `Borc` dolu) çalıştı; `DELETE ARPTransactions/{Inc_Key_Number}` sildi.
- `POST ARPs` cari kartı açtı; `CARI_TIP`, `CARI_IL`, `Plasiyer_Kodu` tabloya yazıldı. **`PUT ARPs/{kod}` kısmi gövde kabul eder:** yalnız gönderilen alanlar değişti, gönderilmeyen `EMAIL` korundu. `DELETE ARPs/{kod}` sildi.
- `POST Items` ve `PUT Items/{kod}` kısmi güncelleme çalıştı; `StokTemelBilgi.Muh_DetayKodu` `TBLSTSABIT.MUH_DETAYKODU` kolonuna yazıldı (faturada muhasebeleştirme için gerekir). `DELETE Items/{kod}` sildi.
- **Stok kartında ölçü, ağırlık ve kullanıcı tanımlı sahalar (2026-12-16 denemesi; servis sürümü kaydedilmedi).** Bir deneme kartı `POST Items` ile açıldı, iki kez `PUT Items/{kod}` ile güncellendi ve `DELETE Items/{kod}` ile silindi; her adımdan sonra tablo SQL ile okundu. `StokTemelBilgi.En`, `Boy`, `Genislik`, `Birim_Agirlik` sırasıyla `TBLSTSABIT.EN`, `BOY`, `GENISLIK`, `BIRIM_AGIRLIK` kolonlarına; `StokEkBilgi.Kull1S`, `Kull3S`, `Kull1N`, `Kull2N`, `Kull3N` `TBLSTSABITEK.KULL1S`, `KULL3S`, `KULL1N`, `KULL2N`, `KULL3N` kolonlarına hem açılışta hem güncellemede yazıldı. Özellik adları büyük/küçük harfe duyarsız bağlanır: `GET Items/{kod}` aynı değerleri `EN`, `BOY`, `GENISLIK`, `Birim_Agirlik` ve `Kull1N..Kull8N`, `Kull1S`… adlarıyla döndürür. `StokTemelBilgi.Grup_Kodu`, `Kod_1`, `Kod_2`, `Kod_5`, `Barkod1`, `Barkod2` ve `Stok_Adi` güncellemede de değişti. Yalnız `StokEkBilgi.Kull1N` taşıyan kısmi `PUT` yalnız o kolonu değiştirdi; öteki kullanıcı sahaları ve temel bilgiler korundu. `DELETE` hem `TBLSTSABIT` hem `TBLSTSABITEK` satırını kaldırdı. Denenmedi: `Kull4S..Kull8S`, `Kull4N..Kull8N` yazımı (aynı desen olması beklenir, doğrulanmadı).

### Çek

- `POST CheckAndPNotesMain` enum adlarıyla çalıştı: `Tip: "csMCEK"`, `CekSenEvrakKaydetmeTip: "ektCekSenAlma"` (ilk turda sayı kullanılmıştı). Gövde: [Çek / senet](/rest/json-ornekleri/#cek-senet).
- `Plasiyer_Kodu` zorunlu: boşsa `Hata 203 Plasiyer Kodu boş geçilemez`. Üst düzeyde ve evrakta verildi.
- Gövdedeki `SC_NO` yok sayıldı; Netsis kendi çek numarasını ve bordro numarasını verdi. `SC_SONDUR` gövdede `P` verilse de tabloya `B` yazıldı.
- `TBLCAHAR`'a `HAREKET_TURU = 'G'`, `ALACAK` = tutar, `BELGE_NO` = çek numarası cari hareket yazıldı.
- REST ile silme yine çalışmadı; deneme çeki test şirketinde kaldı. Bir uygulamada çek girişini "geri alınamaz" diye işaretleyin.
- `GET CheckAndPNotesMain?docType=…` listesi `[null]` döner, `?limit=1` tek başına null-reference hatası verir. Çek/senet listesini tablodan okuyun: [Çek ve senet listesi](/veritabani/sql-ornekleri/#cek-ve-senet-listesi).

### Şema uçları

- `GET services/SafeDeposits` geçersiz JSON döndürdü (sondaki fazla virgül); şemayı okuyan kod buna dayanmalı.
- `GET helpinfo?apiId=SafeDeposits` `API not found` döndü; alan listesi için `definitions/SafeDeposits` kullanıldı.

## Yanıt alanları

`POST`, `GET` ve `Details` yanıtındaki `EPostaGonderilsin`, `RiskKontrol`, `KosulluHesapla` bayrakları gönderilen değeri yansıtmıyor, kernel varsayılanını gösteriyor. `TIPI` ve `ISLETME_KODU` da tablodan farklı dönebiliyor. Kayıttan sonra doğrulama tablodan yapılmalı.

## Servis kesintisi

Denemelerde servis birkaç kez kesildi:

- `FaturaTip: 4` gövdesi dakikalarca asılı kaldı, aynı sırada `ReadAndSave` zaman aşımına düştü. Servis `HealthCheck`'e yanıt vermedi, sonra bağlantı reddetti ve kendiliğinden geri geldi. Bu sırada `public/Ping` yanıt veriyordu.
- Muhasebeleştirmesi düşen bir faturadan sonra servis kısa süre bağlantı reddetti.
- Reçetesi REST ile okunamayan bir mamule `POST api/v2/ProductionOrder` gönderildiğinde bağlantı koptu ve servis 45 saniye ile 3 dakika arasında yanıt vermedi; üç denemede üç kez ([Üretim işlemleri](/rest/uretim-islemleri/#recetesiz-mamul)).

İlk iki kesintinin nedeni doğrulanmadı. İlk kesintide birkaç istemci aynı anda çalışıyordu. Sonuçlar:

- Sağlık kontrolünü `HealthCheck` ile yapın, `public/Ping` yeterli değil.
- Yazma çağrılarını sıraya alın, aynı anda göndermeyin.
- Zaman aşımından sonra önce okuyun; [Çift kayıt riski](/rest/transaction-ve-hatalar/#cift-kayit-riski).

## Test şirketi

- Test şirketini yedekten geri yükleyin. Tablo kopyalama yöntemleri varsayılanları, yabancı anahtarları ve tetikleyicileri düşürebilir; böyle bir kopyada `Cannot insert the value NULL into column` hataları çıkar.
- Kopya gerçek e-belge ve e-posta ayarlarını taşır. Denemede e-belge gönderme uçlarını çağırmayın, `EPostaGonderilsin: false` gönderin.
- Şirkete özel tetikleyiciler REST yazmalarında da çalışır; hata veren biri çağrıyı `700` ve kendi SQL hata metniyle düşürür ([Şirkete özel tetikleyiciler](/rest/siparis-islemleri/#sirkete-ozel-tetikleyiciler)).
- Kopyadaki tetikleyiciler başka veritabanlarına yazıyor olabilir. Yazmadan önce `sys.sql_modules` içinde canlı veritabanı adını arayın.
- Her deneme kaydını tanınır bir etiketle işaretleyin (`EKACK1`), silin ve canlıda iz kalmadığını kontrol edin.
