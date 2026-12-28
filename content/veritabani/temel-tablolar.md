---
title: Temel tablolar
description: Cari, stok, fatura, irsaliye, sipariş, kasa ve muhasebe tabloları ve aralarındaki bağlar.
---

# Temel tablolar ve ilişkiler

Netsis'te en çok kullanılan tablolar ve bunları birleştirmek için gereken kolonlar. Şema dokümanı yabancı anahtarların hedefini vermediği için bu eşlemeler Netsis'in kendi indekslerinden ve gerçek sorgulardan çıkarılmıştır.

## Haritası

```text
TBLCASABIT (cari kart) ──1:1── TBLCASABITEK (cari ek bilgi)
   │ CARI_KOD
   ├──< TBLCAHAR (cari hareket)                       CARI_KOD
   ├──< TBLFATUIRS (fatura/irsaliye başlığı)          CARI_KODU
   └──< TBLSIPAMAS (sipariş başlığı)                  CARI_KODU

TBLFATUIRS ──< TBLSTHAR (fatura/irsaliye kalemleri)
   FTIRSIP = STHAR_FTIRSIP, FATIRS_NO = FISNO, CARI_KODU = STHAR_ACIKLAMA
TBLFATUIRS ──1:1── TBLFATUEK (fatura ek bilgi)
   FTIRSIP = FKOD, FATIRS_NO = FATIRSNO, CARI_KODU = CKOD, SUBE_KODU = SUBE_KODU

TBLSIPAMAS ──< TBLSIPATRA (sipariş kalemleri)
   FTIRSIP = STHAR_FTIRSIP, FATIRS_NO = FISNO, CARI_KODU = STHAR_ACIKLAMA

TBLSTSABIT (stok kart) ──1:1── TBLSTSABITEK (stok ek bilgi)
   │ STOK_KODU
   ├──< TBLSTHAR      STOK_KODU
   ├──< TBLSIPATRA    STOK_KODU
   └──< TBLSTOKPH     STOK_KODU (depo bazında bakiye özeti; `DEPO_KODU = 0` satırı bütün depoların toplamı)

TBLSTOKDP (depo tanımları)    DEPO_KODU ──< TBLSTHAR.DEPO_KODU
TBLMUPLAN (hesap planı)       HESAP_KODU ──< TBLMUHFIS.HES_KOD, TBLCASABIT.M_KOD
TBLKASA (kasa hareketleri)    KOD → cari kodu ya da muhasebe kodu (CARI_MUH'a göre)
```

## Cari

| Tablo | İçerik | Anahtar |
|-------|--------|---------|
| `TBLCASABIT` | Cari kart: kod, isim, tip, adres, vergi no, muhasebe kodu (`M_KOD`), plasiyer, risk | `CARI_KOD` |
| `TBLCASABITEK` | Cari ek bilgiler: kullanıcı tanımlı sahalar `KULL1S..8S`, `KULL1N..8N`, TC kimlik vb. | `CARI_KOD` |
| `TBLCAHAR` | Cari hareketleri: borç/alacak, belge no, vade | `INC_KEY_NUMBER` |

- Cari bakiye `TBLCAHAR` üzerinden hesaplanır: `SUM(BORC) - SUM(ALACAK)`. Kart üzerindeki toplam alanlar (`CM_BORCT`, `CM_ALACT`) Netsis tarafından tutulur ama raporlama için hareketten hesaplamak daha güvenlidir. Netsis'in kendi cari listeleri (`CARIANA`, `CARISABITOTR`), risk hesabı (`BORCRISKO` 0, negatif ya da boşken) ve yaşlandırma (dövizsiz modda) bakiyeyi bu kart sütunlarından okur; bu yüzden Netsis ekranıyla aynı rakamı görmek için `CM_BORCT − CM_ALACT` kullanılır, hareketten bağımsız bir doğruluk kontrolü için `TBLCAHAR` toplamıyla karşılaştırılır.
- REST'te cari hareketin kimliği `INC_KEY_NUMBER` değeridir (`api/v2/ARPTransactions/{id}`).
- Risk limiti `TBLCASABIT.RISK_SINIRI` değil `TBLCARISK.RISKLIMITI` içindedir; kartın risk anahtarı `TBLCASABITEK.CARIRISK` (`E` / `H`). Hesap: [Cari risk](/veritabani/cari-risk/).
- Carinin fiyat koşulu `TBLCASABIT.KOSULKODU`'dur: [Fiyat koşulları](/veritabani/fiyat-kosullari/).
- `TBLCASABIT.ULKE_KODU` (`varchar(4)`) ISO alfa-2 kodu tutar; şirket veritabanında ülke tablosu yoktur.

## Stok

| Tablo | İçerik | Anahtar |
|-------|--------|---------|
| `TBLSTSABIT` | Stok kartı: kod, ad, ölçü birimleri, KDV, fiyatlar, barkod 1-3, grup ve rapor kodları | `STOK_KODU` |
| `TBLSTSABITEK` | Stok ek bilgi: İngilizce isim (`INGISIM`), kullanıcı tanımlı sahalar | `STOK_KODU` |
| `TBLSTGRUP` | Stok grup kodlarının tanımı (`TBLSTSABIT.GRUP_KODU`); aynı kod şube başına ayrı satırda durabilir, ad listesi için kodla gruplanır | `GRUP_KOD` → `GRUP_ISIM` |
| `TBLSTOKKOD1` … `TBLSTOKKOD5` | Stok rapor kodlarının tanımı (`TBLSTSABIT.KOD_1` … `KOD_5`); kodların ne anlama geldiğini kurulum belirler. Aynı kod şube başına ayrı satırda durabilir; ad listesi için kodla gruplanır (`GROUP BY GRUP_KOD`, `MAX(GRUP_ISIM)`) | `GRUP_KOD` → `GRUP_ISIM` |
| `TBLSTOKBAR` | Stokun ek barkodları (`TBLSTSABIT` üzerinde `BARKOD1`–`3` dışında) |
| `TBLSTHAR` | Tüm stok hareketleri: fatura ve irsaliye kalemleri, depo transferleri, ambar fişleri, üretim | `INCKEYNO` |
| `TBLSTOKDP` | Depo tanımları: `DEPO_KODU`, `DEPO_ISMI`, `SUBE_KODU`. Tabloda `CARI_KODU` kolonu da vardır: şema açıklamasına göre bir carinin (müşteri, fasoncu) deposunu lokal depo olarak izlemek içindir; dolu kullanımı **doğrulanmadı** | `DEPO_KODU` |
| `TBLSTOKPH` | Stok bakiye özeti (depo ve yapılandırma kodu bazında; `DEPO_KODU = 0` satırı bütün depoların toplamıdır) | `STOK_KODU` |

Önemli `TBLSTHAR` kolonları:

| Kolon | Anlam |
|-------|-------|
| `STHAR_GCKOD` | `G` giriş, `C` çıkış |
| `STHAR_GCMIK` | Miktar (ana birimde) |
| `STHAR_NF` / `STHAR_BF` | Net / brüt birim fiyat. Net fiyat satır iskontoları düşülmüş, KDV hariç değerdir ve kartın birinci ölçü birimi (`TBLSTSABIT.OLCU_BR1`) başınadır; belge altı genel iskonto içinde değildir ([Belge toplamları](#belge-toplamlari)) |
| `STHAR_FTIRSIP` | Belge tipi (bkz. [FTIRSIP](/genel-bakis/#belge-tipi-alani-ftirsip)) |
| `STHAR_HTUR` | Hareket türü: `A` devir (belgesiz A satırları yıl açılışı ya da sayım düzeltme kaydı olabilir; tarihine bakın; ambar fişinde «Devir» hareket türü de A yazar), `J` fatura, `H` faturalanmamış irsaliye kalemi, `B` depolar arası, `N` faturalanmış irsaliye kalemi (bir kurulumda miktarı 0 görüldü, miktarı fatura kalemi taşıyordu), `L` iade, `C` üretim, `D` muhtelif, `I` kapalı fatura, `K` muhtelif müşteri faturası, `M` zayi iade, `E` maliyet kalemi (Netsis'in standart görünümleri bu kalemde tutarı miktarla çarpmadan `STHAR_NF`'in kendisi olarak okur; gözlenen veride `E` kalemi yoktu, **doğrulanmadı**) … Bu değerler `TBLSTHAR` içindir; sipariş kaleminde (`TBLSIPATRA`) aynı sütunun anlamı başkadır: `H` açık, `K` kapalı, `E` revize edilmiş kalem |
| `STHAR_BGTIP` | Kaynak: `F` faturadan, `I` irsaliyeden, `U`/`V` üretim girişi/çıkışı |
| `STHAR_ACIKLAMA` | **Fatura ve irsaliye kalemlerinde cari kodunu tutar.** Adı yanıltıcıdır. |
| `FISNO` | Bağlı belge numarası (`TBLFATUIRS.FATIRS_NO`) |
| `STHAR_SIPNUM` | Bağlı sipariş numarası |
| `IRSALIYE_NO` | Fatura kaleminde (`STHAR_FTIRSIP` 1 / 2) faturalanan irsaliyenin numarası; faturalanmış irsaliyenin kendi kaleminde (`STHAR_FTIRSIP` A / B) faturanın numarası. Siparişten doğrudan kesilen faturada boştur. Bkz. [Faturalanmış irsaliyenin kalemleri](#faturalanmis-irsaliyenin-kalemleri) |
| `DEPO_KODU` | Depo |
| `MUH_KODU` | Kalemin muhasebe kodu. Hizmet (fason) kartıyla girilen alış faturası satırında hesap kodu yerine **ilgili mamulün stok kodunu** taşıyabilir; bir kurulumda bütün fason satırları böyleydi ([Hizmet kartları](#hizmet-kartlari)) |
| `EKALAN`, `EKALAN_NEDEN` | `EKALAN_NEDEN = 1` iken `EKALAN` kalemin açıklamasıdır (hizmet satırında kart adı yerine basılır) |
| `S_YEDEK1` | Kalemin muhasebe referans kodu (REST `ReferansKodu`) |

### Hizmet kartları {#hizmet-kartlari}

Hizmet ve fason gider kartları ayrı bir tabloda değil, `TBLSTSABIT` içinde sıradan stok kartı olarak durur; ölçü birimi ve grup kodu boş olabilir. Karta özel olan, muhasebe bağıdır:

| Tablo / kolon | İçerik |
|---------------|--------|
| `TBLSTSABIT.MUH_DETAYKODU` | Kartın muhasebe detay kodu |
| `TBLSTMUHDETAY` | Detay kodunun hesapları: `MUH_DETAYKOD`, `ALIS_HESABI`, `SATIS_HESABI`, `SATISTAN_IADE`, `ALISTAN_IADE`, `SATIS_DIGER_1` … (şube ve işletme başına) |

Örnek düzen: her fason gider türü için ayrı bir kart ve ayrı bir detay kodu açılır; detay kodunun `ALIS_HESABI` ilgili gider hesabıdır (örneğin 730 altında «baskı giderleri», «selefon gideri»). Kitap gibi mamul kartları ise tek bir detay kodunu paylaşır (alış 152, satış 600).

Alış faturasında hizmet satırı mamule şöyle bağlanır (bir kurulumda görüldü, canlı veride doğrulandı):

- Satırın stok kodu hizmet kartıdır, miktar üretilen adet, birim fiyat birim başı hizmet bedelidir.
- `MUH_KODU` ilgili mamulün stok kodunu taşır; bu değerle satır `TBLSTSABIT`'e ve o mamulün üretim sonu kayıtlarına (`TBLSTOKURS.URETSON_MAMUL`) bağlanabilir.
- `EKALAN` satır açıklamasıdır (`EKALAN_NEDEN = 1`), `DEPO_KODU` hizmeti veren fasoncunun deposudur.
- Bu faturalar siparişsiz girilmişti; satırda sipariş ya da iş emri numarası yoktu.

`TBLHIZMETMALIYET…` ve `TBLMASRAF…` tabloları aynı kurulumda boştu; hizmet maliyeti dağıtım modülü kullanılmadan da bu bağ kurulabiliyor.

### Hammadde kartının özellikleri

Hammadde (örneğin kağıt) kartı da `TBLSTSABIT` içinde sıradan bir stok kartıdır; malzemenin ölçüleri ve sınıfı kartın standart kolonlarından okunur. Bir kurulumda kağıt kartları şöyle okundu:

| Kolon | İçerik |
|-------|--------|
| `GRUP_KODU` | Hammadde kartlarını ayıran grup kodu (`TBLSTGRUP`); hangi grupların hammadde olduğu kurulumun kararıdır |
| `EN`, `BOY` | Malzemenin eni ve boyu. Rulo (bobin) kartında `BOY` boştur |
| `BIRIM_AGIRLIK` | Sayısal serbest alan; birimini kurulum belirler. Aynı kurulumda mamul kartlarında kilogram cinsinden birim ağırlık, kağıt kartlarında gramaj (g/m²) tutuluyordu. Okumadan önce kart grubuna göre birimi doğrulayın |
| `KOD_1` … `KOD_5` | Rapor kodları (`TBLSTOKKOD1` … `TBLSTOKKOD5`); anlamını kurulum verir. Örnek düzen: `KOD_1` malzemenin biçimi (tabaka / bobin), `KOD_2` cinsi |
| `OLCU_BR1`, `OLCU_BR2` | Birinci ve ikinci ölçü birimi. Stok hareketinin miktarı ve fiyatı birinci birim üzerindendir |
| `PAY_1`, `PAYDA_1` | İki birim arasındaki çevrim oranı (`PAY_1 / PAYDA_1`). Oranın yönü (hangi birimin hangisine çevrildiği) **doğrulanmadı**; bilinen bir kartla sınayın. Payda 0 ya da boşsa oran yok sayılır |
| `KDV_ORANI` | KDV oranı, yüzde olarak (10 → %10) |

- Girilmemiş ölçü `NULL` değil **0** olarak durur; 0 değerini «girilmemiş» sayın.
- Rapor kodları şirketin kendi kod değerleridir: kodu kendi sınıflandırmanıza çevirirken yalnız birebir tanıdığınız değeri eşleyin, tanınmayanı öneri olarak gösterin.
- Toplam bakiye `TBLSTOKPH`'ın `DEPO_KODU = 0` satırındadır.
- Birim fiyatı ağırlık üzerinden (TL/kg) okuyacaksanız kartın `OLCU_BR1` değerine bakın: birimi adet ya da boş olan kartın hareket fiyatı kilogram fiyatı değildir. Sorgu: [Hammadde kartları](/veritabani/sql-ornekleri/#hammadde-kartlari), [Tarihli son alış fiyatı](/veritabani/sql-ornekleri/#tarihli-son-alis-fiyati).

## Üretim tabloları

| Tablo | İçerik | Anahtar |
|-------|--------|---------|
| `TBLSTOKURM` | Reçete (ürün ağacı) satırları: `MAMUL_KODU`, `HAM_KODU`, `MIKTAR`, `OPR_BIL` (`B` bileşen, `O` operasyon), `OPNO`, `OPMIK`, `OPKODU`, `STOK_MALIYET` | `INCKEYNO` |
| `TBLESNSTMAS` | Stokun üretimdeki rolü, stok kodu başına bir satır ([aşağıda](#tblesnstmas)) | `STOKKODU` (+ `YAPKOD`) |
| `TBLISEMRI` | Üretim iş emri: `ISEMRINO`, `STOK_KODU`, `MIKTAR`, `DEPO_KODU`, `CIKIS_DEPO_KODU`, `KAPALI`, `USK_STATUS` | `ISEMRINO` |
| `TBLISEMRIREC` | İş emrine kopyalanmış reçete («reçete saklansın» ile yazılan iş emrinde) | `ISEMRINO` |
| `TBLSTOKURS` | Üretim sonu kaydı: `URETSON_FISNO`, `URETSON_MAMUL`, `URETSON_MIKTAR`, `URETSON_DEPO`, `URETSON_SIPNO` (iş emri), `BELGE_TIPI` ([değerleri](#uretim-sonu-kaydinin-turu-belge-tipi)) | `INCKEYNO` |
| `TBLOPERATIONS_KATALOG` | Operasyon tanımları (`OPKODU`); reçetede `OPR_BIL = 'O'` satırının kodu | `OPKODU` |

Üretim sonu hareketleri `TBLSTHAR`'da `STHAR_HTUR = 'C'` ile durur: mamul girişi `STHAR_GCKOD` `G`, `STHAR_BGTIP` `U`; hammadde tüketimi `C`, `V`; ikisinde `STHAR_SIPNUM` iş emri numarasıdır.

### Üretim sonu kaydının türü (BELGE_TIPI)

`TBLSTOKURS.BELGE_TIPI` değerleri (bir kurulumda gözlendi):

| Değer | Anlam |
|-------|-------|
| `B` | Olağan üretim sonu kaydı |
| `G` | Takım bozma. Satırların açıklaması «TAKIM BOZMA» idi; stok hareketleri depo çıkış / giriş fişi (`STHAR_FTIRSIP` 8 / 9) olarak yazılmıştı |
| `D` | NetOpenX REST ile yazılan üretim sonu kaydı ([Üretim işlemleri](/rest/uretim-islemleri/)) |

Aynı kurulumun üretim listesi görünümü `G` ve `H` değerlerini dışarıda bırakıyordu; `H` değerinin anlamı **doğrulanmadı**. Bir iş emrinin üretilen miktarını toplarken `BELGE_TIPI` dağılımına kendi verinizde bakın (`SELECT BELGE_TIPI, COUNT(*) FROM TBLSTOKURS GROUP BY BELGE_TIPI`): yalnız `B` süzen bir sorgu REST ile yazılan `D` kayıtlarını saymaz.

Tüketim hareketinin (`STHAR_HTUR = 'C'`, `STHAR_BGTIP = 'V'`, `STHAR_GCKOD = 'C'`) `STHAR_NF` değeri üretim sonu kaydının hammaddeye biçtiği birim değerdir, alış fiyatı değildir. Alış fiyatı ararken önce alış faturası satırına bakın; tüketim fiyatını yalnız yedek ve öneri olarak kullanın ([Son tüketim fiyatı](/veritabani/sql-ornekleri/#son-tuketim-fiyati-yedek)).

### TBLESNSTMAS {#tblesnstmas}

| Kolon | Anlam |
|-------|-------|
| `STOKKODU`, `YAPKOD` | Stok kodu ve (kullanılıyorsa) yapılandırma kodu |
| `MAMULMU` | `E`: stokun kendi reçetesi var |
| `BILESENMI` | `E`: stok başka bir reçetede bileşen |
| `ESKIBILESENMI`, `OTOREC` | Eski bileşen, otomatik reçete; tipik değer `H` |
| `XFORMUL_TOPLAMI`, `XURET_OLCU_BR` | Reçete toplamı ve üretim ölçü birimi; tipik değer 1 |
| `ONAYTIPI`, `ONAYNUM`, `FIREORANI` | Onay ve fire oranı |
| `KAYITYAPANKUL`, `KAYITTARIHI` | Kayıt damgası (eski satırlarda boş) |

- Satır stok kartı açılırken oluşmaz; **stok ilk kez bir reçeteye girdiğinde** (mamul ya da bileşen olarak) Netsis'in reçete ekranı tarafından açılır. Bir kurulumda damgalı satırların hepsinde satırın tarihi stokun ilk reçete satırıyla aynı gündü ve reçetede geçmeyip satırı olan yeni kart yoktu.
- Tabloya yazan tetikleyici ya da saklı yordam yoktur; satırı uygulama yazar.
- Bayraklar reçetelerle örtüşür; reçetesi silinen mamulde satır kalır, `MAMULMU` `H` olur.
- REST reçete ucu bu satırı açmaz; sonuçları için [Üretim işlemleri](/rest/uretim-islemleri/#yeni-recete).

## Fatura, irsaliye, sipariş

| Tablo | İçerik |
|-------|--------|
| `TBLFATUIRS` | Fatura ve irsaliye başlıkları (`FTIRSIP` 1, 2, 3, 4, 8, 9, A, B…). Toplamlar (`BRUTTUTAR`, `KDV`, `GENELTOPLAM`), vade, plasiyer, proje, `GIB_FATIRS_NO`. |
| `TBLFATUEK` | Fatura ek bilgileri: `ACIK1..16` ek açıklamalar (NetOpenX'te `EKACK1..16`), teslim bilgileri. Anahtar: `FKOD`, `FATIRSNO`, `CKOD`, `SUBE_KODU`. Netsis'in bir kısım görünümleri (`FATURAOTR`, `SIPHAROTR` …) dört sütunla bağlar; diğerleri oturum şubesine süzülen `FATUEK` görünümü üzerinden üç sütunla bağlar. Oturum dışı okumada `SUBE_KODU` eşitliği eklenmelidir; tek şubeli kurulumda sonucu değiştirmez. Alanların ekrandaki adları şirkete göre verilir: satış belgelerinde `TBLSFATUPRM.ACIKLAR1..16`, alış belgelerinde `TBLAFATUPRM.ACIKLAR1..16`. |
| `TBLKALEMDETAY` | Belge kaleminin ek bilgisi; kalem başına bir satır. `TABLOTIPI = 1` stok hareketidir ve bağ `REFINCKEYNO = TBLSTHAR.INCKEYNO` üzerindendir (`INCKEYNO` tablonun kendi anahtarıdır). `I_YEDEK1` faturanın **KDV istisna kodudur**: fatura başına seçilir, bütün kalemlere aynı değer yazılır, kodsuz belgede `NULL`. `KALEMISTISNA` sütunu gözlenen kurulumda boştu. Dizin: `TABLOTIPI, REFINCKEYNO` |
| `TBLEFATOZELKOD` | E-belge özel kod listesi: `TIP`, `KOD`, `ACIKLAMA`. `TIP = 2` KDV istisna kodları, `TIP = 4` tevkifat kodları (gözlenen değerler). Fatura ekranındaki istisna kodu seçimi bu listeden gelir |
| `TBLSIPAMAS` | Sipariş başlıkları (`FTIRSIP` 6 müşteri, 7 satıcı). `TIPI`: `2` yurt içi, `6` yurt dışı, `1` kapalı, `3` onaylanmamış. |
| `TBLSIPATRA` | Sipariş kalemleri. Yapısı `TBLSTHAR` ile aynıdır (`STHAR_` önekli kolonlar); `STHAR_HTUR` burada kalemin durumudur (`H` açık, `K` kapalı, `E` revize edilmiş). |

`KOD1` ve `KOD2` değerleri `TBLOZELKOD1` ve `TBLOZELKOD2` tablolarındadır (`OZELKOD`, `ACIKLAMA`). Ekrandaki etiketleri («Satış Kodu» gibi) ne şirket veritabanında ne de ortak `NETSIS` veritabanında saklanır. Sipariş başlığı ve kalemindeki koşul alanları: [Fiyat koşulları](/veritabani/fiyat-kosullari/). Numara sayacı `TBLFATUNO`: [Sipariş hesaplama ve değiştirme](/rest/siparis-islemleri/#numara-sayaci-tblfatuno). Kayıt damgaları: [Kayıt kullanıcısı](/veritabani/kayit-kullanicisi/).

Bir faturanın KDV istisna kodunu okumak (REST `GET` döndürmez, [ayrıntı](/rest/canli-denemeler/#kdv-istisna-kodu)):

```sql
SELECT TOP 1 k.I_YEDEK1
FROM TBLSTHAR h WITH (NOLOCK)
JOIN TBLKALEMDETAY k WITH (NOLOCK) ON k.TABLOTIPI = 1 AND k.REFINCKEYNO = h.INCKEYNO
WHERE h.STHAR_FTIRSIP = '1' AND h.FISNO = 'ABC2026000000001' AND h.STHAR_ACIKLAMA = '120-01-001'
  AND k.I_YEDEK1 > 0;
```

### Belge toplamları

Sipariş (`TBLSIPAMAS`) ve fatura / irsaliye (`TBLFATUIRS`) başlığı toplamları aynı adlarla tutar:

| Kolon | Anlam |
|-------|-------|
| `BRUTTUTAR` | Brüt tutar (iskontolardan önce, KDV hariç) |
| `SAT_ISKT` | Satır iskontolarının toplamı |
| `MFAZ_ISKT` | Mal fazlası iskontosu |
| `GEN_ISK1T` … `GEN_ISK3T` | Genel (belge altı) iskonto tutarları; oranları `GEN_ISK1O` … `GEN_ISK3O` (yüzde) |
| `FAT_ALTM1`, `FAT_ALTM2` | Belge altı masraflar |
| `KDV` | KDV toplamı |
| `YUVARLAMA` | Yuvarlama farkı |
| `GENELTOPLAM` | Genel toplam |
| `KDV_DAHILMI` | `E` / `H`: fiyatlar KDV dahil mi |

Ara toplam = `BRUTTUTAR − SAT_ISKT − MFAZ_ISKT − GEN_ISK1T − GEN_ISK2T − GEN_ISK3T`; belge altı masraf varsa eklenir. Genel toplam = ara toplam + `KDV` + `YUVARLAMA`. Bir test kurulumunda iskontolu ve KDV'li belgelerde bu eşitlik tuttu. Genel iskonto kalem satırına yazılmaz: kalemin KDV'sini kalemden hesaplarken kalem netini genel iskontonun payı kadar düşürün (`1 − (GEN_ISK1T + GEN_ISK2T + GEN_ISK3T) / (BRUTTUTAR − SAT_ISKT − MFAZ_ISKT)`), yoksa kalem KDV'lerinin toplamı başlıktaki `KDV`'yi geçer. `KDV_DAHILMI = 'E'` belgede kalem tutarlarının nasıl okunacağı **doğrulanmadı** (gözlenen verideki bütün belgeler `H` idi); belge çıktısında toplamları kalemlerden yeniden hesaplamak yerine başlıktan alın.

### Faturalanmış irsaliyenin kalemleri

İrsaliye faturalanınca başlığı `FTIRSIP` 3 → `A` (satış) ya da 4 → `B` (alış) olur; kendi kalemleri `STHAR_HTUR = 'N'` olur ve bir test kurulumunda hepsinin miktarı (`STHAR_GCMIK`) 0'dı. Miktar ve tutar faturanın kalemlerindedir. Faturalanmış irsaliyeyi kalemleriyle göstermek için faturanın kalemlerini okuyun: `IRSALIYE_NO` irsaliyenin numarasıdır, `STHAR_ACIKLAMA` caridir, `STHAR_FTIRSIP` satış irsaliyesi (`A`) için `1`, alış irsaliyesi (`B`) için `2`'dir.

```sql
-- Faturalanmış satış irsaliyesinin (FTIRSIP 'A') kalemleri: faturanın satırlarından
SELECT h.STOK_KODU, h.STHAR_GCMIK, h.STHAR_BF, h.STHAR_NF, h.STHAR_KDV, h.FISNO AS FATURA_NO
FROM TBLSTHAR h WITH (NOLOCK)
WHERE h.STHAR_FTIRSIP  = '1'                  -- alış irsaliyesi ('B') için '2'
  AND h.IRSALIYE_NO    = 'ABC2026000000001'   -- irsaliyenin numarası
  AND h.STHAR_ACIKLAMA = '120-01-001'         -- cari kodu
ORDER BY h.SIRA, h.INCKEYNO;
```

Bir test kurulumunda örneklenen faturalanmış irsaliyelerin hepsinde kalemler bu yolla bulundu. Fatura sonradan değiştirildiyse kalemlerin toplamı irsaliye başlığındaki toplamla birebir tutmayabilir; toplamı irsaliyenin kendi başlığından okuyun. Sorgu satır döndürmezse irsaliyenin kendi kalemlerine (`STHAR_FTIRSIP` A / B, `FISNO` = irsaliye no) dönün. Fatura silinince irsaliye `FTIRSIP` 3 / 4'e geri döner.

`TBLFATUIRS.TIPI` değerleri: `1` kapalı, `2` açık, `3` muhtelif, `4` iade, `5` zayi iade, `6` ithalat/ihracat. NetOpenX'teki `TFaturaTipi` enum'u (`ft_Kapali`, `ft_Acik`, `ft_Muhtelif`, `ft_Iade`, `ft_ZIade`, `ft_Ihracat`…) bu alana yazar.

## E-belge parametreleri

| Tablo | İçerik |
|-------|--------|
| `TBLEFATPRM` | E-fatura parametreleri; `BIRIMKOD` e-fatura numara serisi (ör. `ABC`). Sertifika ve entegratör ayarları da burada; entegrasyon yalnız `BIRIMKOD` seçmeli |
| `TBLEARSIVPRM` | E-arşiv parametreleri; `BIRIMKOD` e-arşiv serisi. Sertifika ve entegratör ayarları da burada; yalnız `BIRIMKOD` seçilmeli |
| `TBLEIRSSERI` | E-irsaliye serileri (`SERI`); `C_YEDEK1` NULL olanlar kullanılabilir |
| `TBLDIZAYNSABIT` | Belge dizaynları. `DIZAYNTIPI`: `99` e-fatura, `100` e-arşiv, `104` e-irsaliye (gözlenen değerler) |

Üç seri tablosunda da seriler `SUBE_KODU` ile ayrılır. Hangi serinin kullanılacağı ve sorgular: [E-belge > Seri bilgileri](/netopenx/e-belge/#seri-bilgileri).

## Kasa, muhasebe, diğer

| Tablo | İçerik |
|-------|--------|
| `TBLKASAMAS`, `TBLKASA` | Kasa tanımı (`KSMAS_KOD`) ve kasa hareketleri (anahtar `SIRA`). `IO`: `G` gelir, `C` gider. `TIP`: `B` banka, `C` cari, `E` çek, `F` fatura, `M` muhasebe, `S` senet, `T` transfer, `K` kredi kartı. `CARI_MUH` yalnız `TIP` = `F` ve `M` satırlarında karşı tarafı seçer: `C` ise cari, değilse muhasebe hesabı. Diğer türlerde karşı taraf `TIP`'ten gelir. Ayrıntı: [Finans tabloları](/veritabani/finans-tablolari/) |
| `TBLBNKSABIT`, `TBLBNKHESSABIT`, `TBLBNKHESTRA` | Banka, banka hesabı (`NETHESKODU`) ve hesap hareketleri (`NETHESKODU` + `INCKEYNO`) |
| `TBLDEKOMAS`, `TBLDEKOTRA` | Dekont başlığı ve satırları; bağ `SERI_NO` + `DEKONT_NO` (`INCKEYNO` değil) |
| `TBLMUPLAN` | Muhasebe hesap planı (`HESAP_KODU`) |
| `TBLMUHFIS` | Yevmiye fiş satırları (`AY_KODU`, `FISNO`, `HES_KOD`, `BA`) |
| `TBLMUHAGEC` | Muhasebe entegrasyonuna bekleyen kayıtlar |
| `TBLMCEK`, `TBLMSEN` | Müşteri çekleri / senetleri; cari `SC_VERENK` |
| `TBLCARISK`, `TBLBNKTEMSABIT` | Cari risk limiti ve yüzdeleri; banka teminatları. [Cari risk](/veritabani/cari-risk/) |
| `TBLBCEK`, `TBLBSEN` | Borç çekleri / senetleri; cari `SC_VERILENK` |
| `TBLPROJE` | Proje kodları (`PROJE_KODU`, `PROJE_ACIKLAMA`, `TUR`). `PROJE_KODU` sipariş ve fatura başlıklarında ve satırlarında, çek / senet tablolarında, cari hareketlerde, muhasebe satırlarında, stok hareketlerinde ve üretim tablolarında bulunur; banka teminat tablosunda adı `PROJEKODU`'dur |
| `TBLMASRAF` | Masraf merkezleri (`MKOD`) |
| `TBLISLETMELER`, `TBLSUBELER` | İşletme ve şube tanımları. `TBLSUBELER` şube başına bir satırdır (`SUBE_KODU`, `ISLETME_KODU`, `MERKEZMI`) ve şubenin belge başlığı bilgilerini tutar: `UNVAN`, `ADRES`, `ILCE`, `VDAIRE`, `VNO`, `TEL`, `EMAIL`, `WEBADRESI`. Kendi belge çıktınızda firma başlığını belgenin `SUBE_KODU` satırından okuyabilirsiniz |

## Şirket listesi (ana veritabanı)

Şirket veritabanlarının listesi `NETSIS` adlı ana veritabanındadır:

```sql
SELECT DISTINCT SIRKET, SIRKETYILI
FROM NETSIS.dbo.SIRKETLER30;
```

### Yıl zinciri

Yıl devri yapılan kurulumda her mali yıl ayrı bir veritabanıdır; `SIRKETLER30` bu veritabanlarını birbirine bağlar (bir kurulumda gözlendi):

| Kolon | İçerik |
|-------|--------|
| `SIRKET` | Veritabanının adı |
| `SIRKETYILI` | Veritabanının tuttuğu yıl; eski ve yardımcı veritabanlarında boş olabilir |
| `DEVSIRKET` | Bu veritabanının **devredildiği**, yani sonraki yılın veritabanı |
| `DEVYIL` | Devredilen yıl |
| `SADECEOKU` | Salt okunur işareti |

Bir veritabanının önceki yılı, `DEVSIRKET` değeri o veritabanı olan satırdır. Örnek (uydurma adlar): `ACME2024` → `ACME2025` → `ACME2026` zincirinde `ACME2024` satırının `DEVSIRKET` değeri `ACME2025`'tir.

```sql
-- Bir veritabanının önceki yılı ve okuma girişinin onu açıp açamadığı
SELECT SIRKET, SIRKETYILI, HAS_DBACCESS(SIRKET) AS ERISIM
FROM NETSIS.dbo.SIRKETLER30
WHERE DEVSIRKET = @Veritabani;
```

- Tarihe göre «son» kaydı arayan okumalar (son alış fiyatı, son hareket) yıl başında içinde bulunulan veritabanında satır bulamayabilir; aynı sorgu zincirde en yeniden eskiye tekrarlanır ve satırın bulunduğu ilk yıl alınır.
- Okuma girişinin açamadığı yıl (`HAS_DBACCESS` 0) atlanır. Zincirin kaç yıl geriye izleneceğini uygulama sınırlar.
- Devir sırasında açılan devir hareketlerinin (`STHAR_HTUR = 'A'`) önceki yılın alış fiyatını taşıyıp taşımadığı **doğrulanmadı**; son alış fiyatı için devir satırına değil önceki yılın alış faturası satırına bakın.
- Yıl devri yapmayan (bütün yılları tek veritabanında tutan) kurulumda bu tablonun nasıl dolduğu **doğrulanmadı**.
