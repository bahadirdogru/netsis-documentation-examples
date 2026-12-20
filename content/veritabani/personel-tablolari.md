---
title: Personel tabloları
description: Netsis personel ve bordro veritabanı; sicil, özlük, puantaj, beyan ve izin tabloları, anahtarları ve gün kalemlerini tutardan ayıran kural.
---

# Personel tabloları

Netsis personel ve bordro tablolarını şirket veritabanlarından **ayrı bir veritabanında** tutar. Aynı SQL Server üzerindedir; şirket veritabanına bağlı bir oturum, yetkisi varsa üç parçalı adla okur (`[PersonelVt].dbo.[TBLSICIL]`). Bu sayfa tek bir kurulumda, salt okunur girişle yapılan şema ve sayım sorgularından çıkar (SQL Server 2008 R2); kişi ya da işyeri verisi içermez. Ekranla teyit edilmeyen yerler «doğrulanmadı» diye işaretlidir.

> Bu veritabanı ücret, banka, kimlik ve adres bilgisi taşır. Şirket veritabanları için açılmış salt okunur bir giriş burayı da okuyabiliyor olabilir. Entegrasyon girişinin yetkisini [aşağıdaki sorguyla](#girişin-yetkisini-denetlemek) denetleyin ve yalnız gereken tablo ya da sütunlara izin verin.

## Tablolar ve anahtarlar

| Tablo | İçerik | Anahtar ve bağ |
|-------|--------|----------------|
| `TBLSICIL` | Sicil: kişinin bir işyerindeki kaydı (`GIRISTAR`, `CIKISTAR`) | PK `(ISYERI, SICILNO)`; `OZLUKID` özlük kaydına bağlar |
| `TBLOZLUK` | Özlük: ad ve soyad (`ADI`, `SOYADI`) | PK `OZLUKID` |
| `TBLKIMLIK` | Kimlik bilgileri (`MERNISNO` T.C. kimlik no) | PK `OZLUKID` |
| `TBLILETISIM` | İletişim bilgileri (`SAHSICEPTEL`, `ISCEPTEL`) | PK `OZLUKID` |
| `TBLSIRKET` | İşyerleri ve her birinin açık bordro dönemi (`SIMDIKIYIL`, `SIMDIKIAY`) | `ISYERI` |
| `TBLPUANTAJ` | Dönemin puantaj kalemleri; gün, saat ve tutar kalemleri aynı tablodadır (`DEGER`) | `(ISYERI, SICILNO, YIL, AY, AYICI, TIP, SIRA_NO)` |
| `TBLSICILAY` | Sicilin o dönemdeki kaydı ve bordro şablonu (`HESAPKODU`) | `(ISYERI, SICILNO, YIL, AY, AYICI)` |
| `TBLHESAPDET` | Bordro şablonunun kalemleri; kalemin neyle çarpıldığı (`CARPAN`) | `(ISYERI, YIL, AY, AYICI, HESAPKODU, TIP, SIRA_NO)` |
| `TBLKYKM_AD` | Puantaj kalemlerinin adları (`KYKM_ADI`) | `(TIP, SIRA_NO)` |
| `TBLMUHTASAR` | Aylık beyan satırı: gün (`GUN`), eksik gün (`EKSIKGUNSAYISI`) ve nedeni (`EKSIKGUNNEDENI`) | `(ISYERI, SICILNO, DONEMYIL, DONEMAY)`; birincil anahtar ve dizin tanımlı değildi |
| `TBLEKSIKKOD` | Eksik gün neden kodlarının tanımı (`GRUP_KOD`, `GRUP_ISIM`) | `GRUP_KOD` |
| `TBLPUAN` | Hesaplanmış bordro satırı | `(ISYERI, SICILNO, YIL, AY, AYICI)` |
| `TBLSICIZIN` | İzin defteri satırları (`NEDENKODU`, `BASTAR`, `BITTAR`, `ISGUNU`, `HAFTATATILI`) | `(ISYERI, SICILNO)`, `BASTAR` |

«PK» yazan satırlarda birincil anahtar şemada görüldü; öbür satırlardaki sütunlar birleştirme ve süzmede kullanılan sütunlardır.

## Sicil, kişi ve anahtar seçimi

- **Sicil işyeri başınadır.** İşyeri değişen kişiye yeni sicil açılır; bir kişinin birden çok sicili ve birden çok `OZLUKID` değeri olabilir. Aynı kişinin sicillerini birbirine bağlayan tek alan kimlik no'dur (`TBLKIMLIK.MERNISNO`).
- **`SICILNO` kişisel veri taşıyabilir.** `varchar(15)`'tir; incelenen kurulumda çoğu satırda T.C. kimlik no'nun kendisiydi. Dış sistemde anahtar olarak saklamadan önce buna bakın.
- **`OZLUKID` kişisel olmayan bir tam sayıdır** ve sicil satırıyla bire birdi. Şemada boş bırakılabilir ve üzerinde tekil dizin yoktur; dış sistemde anahtar olarak kullanılacaksa boş ve yinelenen değerler ayrıca sayılmalıdır.
- `TBLPUANTAJ`, `TBLMUHTASAR`, `TBLPUAN` ve `TBLSICIZIN` sicile `(ISYERI, SICILNO)` ile bağlanır.
- `GIRISTAR`, `CIKISTAR`, `BASTAR`, `BITTAR` `datetime`'dır, saat `00:00`. `CIKISTAR` boşsa sicil açıktır.

## Güncel kadro

Açık sicil tek başına «bugün çalışıyor» demek değildir: bordro dönemi eski kalmış bir işyerinde çıkışı işlenmemiş siciller kalabilir. Güvenli ölçü iki koşuldur: sicil açık (`CIKISTAR` boş ya da ileride) **ve** işyerinin bordro dönemi (`TBLSIRKET.SIMDIKIYIL`, `SIMDIKIAY`) güncel. `AKTIF` bayrağı ve `TBLSIRKETAY.HESAPLANDI` bu ölçüde kullanılmadı (ikincisi son dönemlerde hep 0'dı).

## Puantaj: gün mü, tutar mı

- `TBLPUANTAJ.TIP = 1` gün ve saat kalemleridir; adları `TBLKYKM_AD`'dedir. İncelenen kurulumda: 1 normal gün, 2 hafta tatili, 3 ücretli izin, 4 genel tatil, 5 mazeret izni, 6 hasta, 7 resmî tatil; 9-11 fazla mesai saat kalemleri. Adlar tablodan okunmalıdır.
- `DEGER` düz metindir (`varchar`) ve **aynı sütun bazı kalemlerde tutar taşır**. Kalemin birimini sicilin o dönemdeki bordro şablonu söyler: `TBLSICILAY.HESAPKODU` → `TBLHESAPDET.CARPAN`; `U` gün, `S` saat, `B` tutar. Yalnız gün okumak isteyen sorgu `CARPAN = 'U'` koşulunu taşımalıdır:

```sql
SELECT p.SIRA_NO, p.DEGER
FROM TBLPUANTAJ p
JOIN TBLSICILAY a
  ON a.ISYERI = p.ISYERI AND a.SICILNO = p.SICILNO AND a.YIL = p.YIL AND a.AY = p.AY AND a.AYICI = p.AYICI
JOIN TBLHESAPDET h
  ON h.ISYERI = p.ISYERI AND h.YIL = p.YIL AND h.AY = p.AY AND h.AYICI = p.AYICI
 AND h.HESAPKODU = a.HESAPKODU AND h.TIP = p.TIP AND h.SIRA_NO = p.SIRA_NO
WHERE p.YIL = @Yil AND p.AY = @Ay AND p.AYICI = 0 AND p.TIP = 1 AND h.CARPAN = 'U';
```

- İncelenen dönemlerde `AYICI` hep 0'dı.
- İncelenen kurulumda gün kalemlerinin toplamı beyan gününe (`TBLMUHTASAR.GUN`) çoğu satırda eşitti; kural olarak doğrulanmadı.

## Beyan ve eksik gün

- `TBLMUHTASAR` dönem sütunları `DONEMYIL` / `DONEMAY`'dır (`YIL` / `AY` değil). Ay içinde belge türü değişen kişinin aynı dönemde birden çok satırı olabilir; sicil başına toplanır.
- `EKSIKGUNNEDENI` neden kodudur. Tanım tablosunda (`TBLEKSIKKOD.GRUP_KOD`) kod iki haneli ve sıfır dolguludur («01»); beyanda dolgusuz gelebilir («1»). Tanım tablosunda adı boş satırlar da vardır.
- Hangi neden kodunun gerçek devamsızlık sayıldığı ve tanım tablosunda bulunmayan kodların anlamı doğrulanmadı.

## Dönemin durumu

İşyerinin açık dönemi `TBLSIRKET.SIMDIKIYIL` / `SIMDIKIAY` değeridir. Açık dönemde puantaj satırları varsayılan değerlerle hazır durur; izinler henüz girilmemiş olabilir; ay içinde okunan gün kalemleri son hâli olmayabilir. `TBLPUAN` satırı bordronun hesaplandığını, `TBLMUHTASAR` satırı beyanın üretildiğini gösterir; ikisi de açık dönemde bulunabilir ve dönemin kapandığını göstermez. Bu satırların hangi adımda yazıldığı ve dönemin hangi adımda ilerlediği doğrulanmadı.

## İzin defteri

`TBLSICIZIN.NEDENKODU` tek harfli bir koddur; `ISGUNU` ve `HAFTATATILI` ondalıktır ve `ISGUNU` bazı kod harflerinde negatif gelir. Kod harflerinin anlamı doğrulanmadı.

## Girişin yetkisini denetlemek

Bir girişin başka bir veritabanındaki yetkisi, o veritabanına bağlanmadan okunur:

```sql
SELECT HAS_PERMS_BY_NAME('PersonelVt', 'DATABASE', 'CONNECT')              AS baglanir,
       HAS_PERMS_BY_NAME('[PersonelVt].dbo.[TBLSICIL]', 'OBJECT', 'SELECT') AS okur,
       HAS_PERMS_BY_NAME('[PersonelVt].dbo.[TBLSICIL]', 'OBJECT', 'UPDATE') AS yazar;
```

`IS_MEMBER` bağlantının kendi veritabanında çalışır; başka veritabanındaki rol üyeliğini göstermez.

## Açık noktalar

- Ücret alanlarının şifrelenmesi açılırsa `DEGER` sütununun etkilenip etkilenmediği bilinmiyor.
- NetOpenX REST'te personel nesnesi olup olmadığı doğrulanmadı.
