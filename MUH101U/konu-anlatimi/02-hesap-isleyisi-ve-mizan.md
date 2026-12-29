---
title: "Konu 02 — Hesap İşleyişi, Yevmiye Kaydı ve Mizan"
ders: MUH101U
tip: konu
dil: tr
format: tr
kaynak: "MUH101U Genel Muhasebe ders kitabı çerçevesi + 2021-2026 yaz okulu çıkmış soruları"
created: 2026-12-04
tags: [ders/muh101u, muhasebe, konu-anlatimi, hesap-isleyisi, mizan]
---

# Konu 02 — Hesap İşleyişi, Yevmiye Kaydı ve Mizan

> [!source] AÖF **MUH101U Genel Muhasebe** — ders kitabı çerçevesi + 2021-2026 Yaz Okulu çıkmış soruları; konu anlatımı notu; kapsam, 2021-2022 / 2022-2023 / 2023-2024 / 2025-2026 Yaz Okulu çıkmış sorularının taradığı konularla sınırlıdır. Kaynak belgelerde sayfa numarası yok; sayfalar belge sırasına göre numaralandırılmıştır.

> [!info] Bu not neyi çözüyor
> Hesabın neden iki tarafı olduğunu, bir işlemin nasıl kayda dönüştüğünü ve kaydın doğruluğunun nasıl kontrol edildiğini anlatır. Çıkmış sorularda **her dönem en az 3 soru** buradan geliyor: hesap işleyişi, madde türü, mizan türü, yevmiye okuma.

## 1. Hesap nedir

Hesap, aynı nitelikteki işlemlerin artış ve azalışlarının izlendiği **iki taraflı bir tablodur**. Sol taraf **borç**, sağ taraf **alacak**.

|  | HESAP ADI |  |
|---|---|---|
| **Borç (sol)** |  | **Alacak (sağ)** |
| Artış / azalış (hesabın türüne göre) |  | Azalış / artış |

İki kelime burada yanıltıcıdır: **"borç" ve "alacak" birer taraftır, "iyi/kötü" değildir.** Bir varlık hesabının borç tarafı onun *arttığını*, bir borç hesabının borç tarafı onun *azaldığını* gösterir. Sınavda en sık yapılan hata, "borç = kötü" sezgisiyle taraf seçmek.

![Hesabın borç ve alacak tarafı](../gorseller/hesap-borc-alacak.svg)

## 2. Hangi hesap hangi tarafla doğar

| Hesap türü | Artış | Azalış | İlk kayıt | Normal kalan |
|---|---|---|---|---|
| **Varlık** | Borç | Alacak | **Borç** | Borç |
| **Borç (kaynak)** | Alacak | Borç | **Alacak** | Alacak |
| **Öz kaynak** | Alacak | Borç | **Alacak** | Alacak |
| **Gelir** | Alacak | Borç | **Alacak** | Alacak |
| **Gider** | Borç | Alacak | **Borç** | Borç |

Tek cümlelik ezber: **varlık ve gider borçla doğar; borç, öz kaynak ve gelir alacakla doğar.**

Bu tablo 2022-23, 2023-24 ve 2025-26'da ayrı ayrı soruldu ve her seferinde cevap aynıydı: *varlık hesaplarının ilk açılışı borç tarafından, gelir hesaplarının ilk açılışı alacak tarafından olur.*

### Düzenleyici hesapların istisnası

Düzenleyici hesap, asıl hesabın **ters tarafında** çalışır:

| Düzenleyici | Düşürdüğü hesap | Kalan |
|---|---|---|
| 257 Birikmiş Amortismanlar | 252/253/254/255 | Borç (aktifi azaltır) |
| 129 Şüpheli Alacak Karşılığı | 120 Alıcılar | Borç |
| 122 Alacak Senetleri Reeskontu | 121 Alacak Senetleri | Borç |
| 158 Stok Değer Düşüklüğü Karşılığı | 15 Stoklar | Borç |
| 501 Ödenmemiş Sermaye | 500 Sermaye | **Borç** (pasifi azaltır) |
| 322 Borç Senetleri Reeskontu | 321 Borç Senetleri | **Borç** (pasifi azaltır) |

Dikkat: 501 ve 322 **pasif** düzenleyicidir ama **borç kalanı** verir; çünkü pasifteki bir hesabı azaltıyorlar. Bu yüzden "düzenleyici hesap borç kalanı verir" cümlesi tek başına doğrudur, ama "aktif düzenleyici" ile karıştırılmamalıdır:

- **Aktif düzenleyici** → bilançonun **aktif** tarafını azaltır: 122, 129, 158, 257.
- **Pasif düzenleyici** → bilançonun **pasif** tarafını azaltır: 308, 322, 501.

*(2022-23 ve 2023-24'te "hangileri aktif düzenleyicidir" sorusu birebir aynı: cevap 122 ve 129.)*

## 3. Çift taraflı kayıt ve yevmiye maddesi

Her işlem en az iki hesabı etkiler ve **borç toplamı = alacak toplamı** olur. Bu eşitlik bozulursa kayıt hatalıdır; mizan da dengeyi tutmaz.

### Madde türleri

| Tür | Yapı | Örnek |
|---|---|---|
| **Basit** | 1 borç – 1 alacak | `100 Kasa borç / 600 Satışlar alacak` |
| **Bileşik** | 1 borç – çok alacak (veya tersi) | `100 Kasa + 120 Alıcılar borç / 600 Satışlar alacak` |
| **Karma** | Çok borç – çok alacak | `100 + 120 borç / 600 + 391 alacak` |

*(2021-22'de "bir hesap borç, birden fazla hesap alacak" → **bileşik madde**.)*

### Yevmiye kaydı nasıl okunur

Sınavda görsel olarak verilen kayıtlar şu biçimde geliyor:

| Hesap | Borç | Alacak |
|---|---|---|
| 320 SATICILAR HS. | 41.900 |  |
| 121 ALACAK SENETLERİ HS. |  | 41.900 |

Okuma kuralı:
1. **Önce borç tarafına bak** → hangi hesap artıyor/azalıyor?
2. **Sonra alacak tarafına bak** → karşı kaynak ne?
3. Hesap adlarındaki **grubu** kontrol et: 1-2 aktif, 3-4-5 pasif, 6 gelir/gider.

Yukarıdaki kayıt: satıcıya olan borç (320) kapanıyor, karşılığında elindeki alacak senedi (121) devrediliyor → **alacak senedinin cirosu**. (Aynı kayıt 2023-24 ve 2025-26'da soruldu.)

### En sık sorulan beş kayıt

| İşlem | Kayıt |
|---|---|
| Kredili mal satışı | `120 Alıcılar borç / 600 Yurt İçi Satışlar + 391 Hesaplanan KDV alacak` |
| Kredili mal alımı | `153 Ticari Mallar + 191 İndirilecek KDV borç / 320 Satıcılar alacak` |
| Sipariş avansı yatırılması | `102 Bankalar borç / 340 Alınan Sipariş Avansları alacak` |
| Alacak senedinin cirosu | `320 Satıcılar borç / 121 Alacak Senetleri alacak` |
| Sermaye taahhüdü | `501 Ödenmemiş Sermaye borç / 500 Sermaye alacak` |

## 4. Büyük defter ve kalan

Büyük defter, yevmiye kayıtlarının **hesap bazında** toplandığı yerdir. Bir hesabın kalanı:

$$\text{Kalan} = |\text{Borç toplamı} - \text{Alacak toplamı}|$$

Büyük olan taraf, kalanın yönünü belirler.

**Örnek (2023-24 ve 2025-26'da birebir aynı):**

| SATICILAR | Borç | Alacak |
|---|---|---|
|  | 21.400 | 45.100 |
|  |  | 6.800 |
|  |  | 11.400 |
| **Toplam** | **21.400** | **63.300** |

Kalan: 63.300 − 21.400 = **41.900 TL alacak**. Satıcılar bir borç hesabı olduğu için alacak kalanı = **tedarikçiye borç**.

## 5. Mizan: üç tür, tek amaç

Mizan, hesapların borç/alacak toplamlarını ve kalanlarını gösteren çizelgedir. Amacı **aktarmanın doğruluğunu** kanıtlamaktır.

| Tür | Ne zaman | Ne işe yarar |
|---|---|---|
| **Genel geçici mizan** | Dönem içinde (aylık) | Kayıtların matematiksel kontrolü |
| **Kesin mizan** | Ayarlama kayıtlarından **sonra** | Bilanço ve gelir tablosunun kaynağı |
| **Aylık mizan** | Ay sonunda | Ara kontrol |

Kritik ayrım: **geçici mizan dönem sonu işlemi değildir.** 2023-24'te "hangisi dönem sonu işlemleri kapsamında yapılmaz" sorusunun cevabı buydu; 2025-26'da ise tersi soruldu: "ayarlama kayıtlarından sonra düzenlenen mizan" → **kesin mizan**.

### Mizanın sınırı

Mizan **matematiksel** doğruluğu kanıtlar, **içerik** doğruluğunu kanıtlamaz:

| Hata | Mizan yakalar mı |
|---|---|
| Bir tutarın borcu fazla, alacağı eksik yazılması | **Evet** |
| Tutarın yanlış hesaba yazılması (borç-alacak dengeli) | **Hayır** |
| Kaydın hiç yapılmaması | **Hayır** |
| Aynı kaydın iki kez yazılması | **Hayır** |
| Tutarın 10 katı yazılması | **Hayır** (iki taraf da 10 katı) |

## 6. Kayıt zinciri — bir yılın akışı

1. **Açılış maddesi**: önceki dönem bilançosunun kalemleri yevmiyeye yazılır (aktif borç, pasif alacak).
2. **Günlük kayıtlar**: belgeye dayalı işlemler.
3. **Genel geçici mizan**: dönem içi kontrol.
4. **Envanter**: sayım ve değerleme (muhasebe dışı).
5. **Ayarlama kayıtları**: tahakkuk, reeskont, karşılık, amortisman.
6. **Kesin mizan**.
7. **Bilanço ve gelir tablosu**.
8. **Kapanış maddesi**: gelir/gider → 690 → 692 → bilanço hesaplarına devir.

*(2021-22'de "bilançodan hemen sonra ne yapılır" → **açılış maddesi**. Bu, zincirin 1. adımıdır ve her dönemin ilk kaydıdır.)*

## 7. Sınavda nasıl çıkar

| Soru kalıbı | Cevap yolu |
|---|---|
| "Hangi hesabın ilk kaydı borç/alacak?" | Varlık ve gider borç; borç, öz kaynak, gelir alacak |
| "Bir borç çok alacak → hangi madde?" | Bileşik |
| Görsel yevmiye kaydı | Borç tarafını oku, karşı hesabı eşleştir |
| Görsel T hesabı | Büyük toplam − küçük toplam, yön büyük taraf |
| "Aktarma kontrolü hangi çizelge?" | Mizan |
| "Ayarlamalardan sonraki mizan?" | Kesin mizan |
| "Hangisi dönem sonu işlemi değil?" | Geçici mizan |

## Boşluk raporu

- **Büyük defter örneği sınavdan:** 41.900 TL'lik Satıcılar T hesabı 2023-2024 ve 2025-2026 kitapçıklarından birebir alındı; kitabın kendi örneği değil.
- **Yevmiye maddesi türlerinde "karma madde":** çıkmış soruda yalnız "bileşik madde" soruldu; karma madde tanım düzeyinde bırakıldı.
- **Mizan türleri:** "düzeltici mizan" gibi AÖF literatüründe geçmeyen adlar bilinçli olarak eklenmedi.
- **Sayfa numarası yok:** kaynak PDF'lerde basılı sayfa numarası bulunmuyor.

## İlgili

- [[01-temel-kavramlar-ve-muhasebe-esitligi]]
- [[03-donen-varliklar-ve-stok]]
- [[06-donem-sonu-islemleri-ve-tablolar]]
- [[../MUH101U]]
