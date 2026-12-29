---
title: "Konu 03 — Dönen Varlıklar, Çek-Senet ve Stok"
ders: MUH101U
tip: konu
dil: tr
format: tr
kaynak: "MUH101U Genel Muhasebe ders kitabı çerçevesi + 2021-2026 yaz okulu çıkmış soruları"
created: 2026-12-04
tags: [ders/muh101u, muhasebe, konu-anlatimi, donen-varliklar, stok]
---

# Konu 03 — Dönen Varlıklar, Çek-Senet ve Stok

> [!source] AÖF **MUH101U Genel Muhasebe** — ders kitabı çerçevesi + 2021-2026 Yaz Okulu çıkmış soruları; konu anlatımı notu; kapsam, 2021-2022 / 2022-2023 / 2023-2024 / 2025-2026 Yaz Okulu çıkmış sorularının taradığı konularla sınırlıdır. Kaynak belgelerde sayfa numarası yok; sayfalar belge sırasına göre numaralandırılmıştır.

> [!info] Bu not neyi çözüyor
> 10–19 grubunun tamamı: hazır değerler, menkul kıymetler, alacaklar, stoklar, peşin ödenen giderler. Çıkmış sorularda **153 Ticari Mallar** dört dönemin dördünde de çıktı; bu notun ağırlığı orada.

## 1. Dönen varlık nedir

**Bir yıl içinde** nakde dönüşmesi, satılması veya tüketilmesi beklenen varlıklardır. 10–19 arası tüm gruplar dönen varlıktır.

| Grup | Adı | Tipik hesaplar |
|---|---|---|
| 10 | Hazır değerler | 100 Kasa, 101 Alınan Çekler, 102 Bankalar, 103 Verilen Çekler (−), 108 Diğer Hazır Değerler |
| 11 | Menkul kıymetler | 110 Hisse Senetleri, 111 Özel Kesim Tahvil Senet ve Bonoları, 112 Kamu Kesimi Tahvil Senet ve Bonoları |
| 12 | Ticari alacaklar | 120 Alıcılar, 121 Alacak Senetleri, 122 Alacak Senetleri Reeskontu (−), 126 Verilen Depozito ve Teminatlar, 127 Diğer Ticari Alacaklar, 128 Şüpheli Ticari Alacaklar, 129 Şüpheli Ticari Alacaklar Karşılığı (−) |
| 13 | Diğer alacaklar | 131 Ortaklardan Alacaklar, 135 Personelden Alacaklar, 136 Diğer Çeşitli Alacaklar |
| 15 | Stoklar | 150 İlk Madde ve Malzeme, 151 Yarı Mamul, 152 Mamuller, 153 Ticari Mallar, 157 Diğer Stoklar, 158 Stok Değer Düşüklüğü Karşılığı (−) |
| 17 | Gelecek aylara ait giderler ve gelir tahakkukları | 180 Gelecek Aylara Ait Giderler, 181 Gelir Tahakkukları |
| 19 | Diğer dönen varlıklar | 190 Devreden KDV, 191 İndirilecek KDV, 193 Peşin Ödenen KDV, 195 Peşin Ödenen Vergi ve Fonlar, 196 Personel Avansları |

İki uyarı:
- **103 Verilen Çekler ve Ödeme Emirleri** bir hazır değer değil, hazır değerlerin **içindeki düzenleyici** hesaptır (negatif). Yine de 10 grubunda durur.
- **195 Peşin Ödenen Vergi ve Fonlar** varlıktır; 36 Ödenecek Vergi ve Yükümlülükler grubuyla karıştırılmamalı. *(2021-22'de "36 grubunda yer almayan" sorusunun cevabı buydu.)*

## 2. Çekler

| Hesap | Kimin çeki | Borç/alacak mantığı |
|---|---|---|
| **101 Alınan Çekler** | Müşteriden gelen | Çek alındığında **borç**, tahsil/ciro edildiğinde **alacak** |
| **103 Verilen Çekler ve Ödeme Emirleri** | İşletmenin kendi çeki | Çek keşide edildiğinde **alacak** (banka borcu gibi), ödendiğinde **borç** |

### Çekin tahsile verilmesi

Çek cüzdandan çıkıp bankaya verildiğinde **101 Alınan Çekler** hesabının iki tarafı da bu süreçte çalışır: çek işletmeye girdiğinde borç, tahsil edilip bankaya geçtiğinde alacak. Tahsil tamamlandığında kesin kayıt:

```
102 Bankalar            XXX
    101 Alınan Çekler        XXX
```

**2025-26'da dört kitapçıkta da soruldu**, cevap: *Alınan Çekler hesabına hem borç hem alacak kaydı yapılır.*

### Çekin cirosu ve iskontosu

| İşlem | Kayıt |
|---|---|
| Çeki satıcıya ciro etmek | `320 Satıcılar borç / 101 Alınan Çekler alacak` |
| Çeki bankada iskonto ettirmek | `102 Bankalar borç + 780 Finansman Giderleri borç / 101 Alınan Çekler alacak` |
| Karşılıksız çıkması | `128 Şüpheli Ticari Alacaklar borç / 101 Alınan Çekler alacak` |

### KDV döngüsü

Alışta **191 İndirilecek KDV** (borç), satışta **391 Hesaplanan KDV** (alacak). Dönem sonunda mahsup edilir:

- 391 > 191 → fark **360 Ödenecek Vergi ve Fonlar** (borç).
- 191 > 391 → fark **190 Devreden KDV** (aktif).

![KDV döngüsü](../gorseller/kdv-dongusu.svg)

## 3. Alacaklar ve reeskont

| Hesap | Ne izler |
|---|---|
| 120 Alıcılar | Kredili satıştan doğan senetsiz alacak |
| 121 Alacak Senetleri | Alınan bono/senet |
| 122 Alacak Senetleri Reeskontu (−) | Senedin bugünkü değerine indirgeme farkı (aktif düzenleyici) |
| 126 Verilen Depozito ve Teminatlar | İhaleye/kiraya verilen teminat (alacak) |
| 128 Şüpheli Ticari Alacaklar | Tahsili şüpheli hâle gelen alacak |
| 129 Şüpheli Ticari Alacaklar Karşılığı (−) | 128'in karşılığı (aktif düzenleyici) |

### Şüpheli alacak kaydı

```
129 Şüpheli Ticari Alacaklar Karşılığı    XXX   (aktif düzenleyici azalır → borç)
    644 Konusu Kalmayan Karşılıklar            XXX
```
Karşılık ayrılırken tersi: `654 Karşılık Giderleri borç / 129 alacak`.

### Depozito iadesi

Teminat verilirken `126 borç / 102 alacak`. Teminat **geri gelirse** kayıt tersine döner: `102 Bankalar borç / 126 Verilen Depozito ve Teminatlar alacak`. *(2023-24'te bu soruldu.)*

**Verilen (126) = alacak**, **Alınan (226) = borç**. Karıştırma.

## 4. Stoklar — sınavın en çok sorulan konusu

| Hesap | Ne izler |
|---|---|
| 150 İlk Madde ve Malzeme | Üretimde kullanılacak hammadde |
| 151 Yarı Mamul | Üretimi tamamlanmamış |
| 152 Mamuller | Üretimi tamamlanmış, satılmamış |
| **153 Ticari Mallar** | Alınıp **satılan** mal (ticaret işletmesi) |
| 157 Diğer Stoklar | Ambalaj, yedek parça |
| 158 Stok Değer Düşüklüğü Karşılığı (−) | Değer kaybı |

### 153'ün iki tarafı — ezberlenmesi gereken tablo

| Borç tarafı (eklenen) | Alacak tarafı (düşülen) |
|---|---|
| Dönem başı stok | Satılan malın maliyeti (SMM) |
| Dönem içi alışlar | **Alış iadeleri** |
| Alış giderleri (navlun, sigorta) | **Alış iskontoları** |
|  | Dönem sonu stok (envanter kaydı) |

**2025-26'da dört kitapçıkta da** "alacak tarafında hangisi izlenir" diye soruldu; cevap **alış iskontoları**. Satış iskontosu 153'e girmez — o bir **gelir** kalemidir (610 Satıştan İadeler / 611 Satış İskontoları).

### İki envanter yöntemi

**Aralıklı (dönem sonu) envanter:**

$$\text{Bakiye} = \text{Dönem başı} + \text{Alışlar} - \text{Alış iadesi} - \text{Alış iskontosu}$$

Satılan malın maliyeti dönem sonunda **tek bir kayıtla** hesaplanır, satış anında yazılmaz.

**Devamlı (sürekli) envanter:**

$$\text{Bakiye} = \text{Dönem başı} + \text{Alışlar} - \text{İade} - \text{İskonto} - \text{SMM}$$

Her satışta maliyet düşülür: `621 Satılan Malın Maliyeti borç / 153 Ticari Mallar alacak`.

![Stok envanter yöntemleri](../gorseller/stok-envanter-yontemleri.svg)

### Dört dönemin stok soruları

| Dönem | Veriler | Yöntem | Cevap |
|---|---|---|---|
| 2021-22 | 40.000 + 120.000 − 4.000 − 6.000 | Aralıklı | **150.000** |
| 2022-23 | 30.000 + 74.000 − 4.000 − 80.000 | Devamlı | **20.000** |
| 2023-24 | 40.000 + 95.000 − 1.000 − 4.000 | Aralıklı | **130.000** |
| 2025-26 | "alacak tarafında hangisi" | Kavram | **Alış iskontoları** |

Dikkat: aynı tip soruda yöntem kelimesi değişiyor. **"Devamlı" yazıyorsa SMM düşülür, "aralıklı" yazıyorsa düşülmez.**

## 5. Menkul kıymetler

| Hesap | Ne izler | Grup |
|---|---|---|
| 110 Hisse Senetleri | Kısa vadeli yatırım amaçlı hisse | Dönen |
| 111/112 Tahvil, bono | Kısa vadeli tahvil | Dönen |
| 242 İştirakler | %10–50 ortaklık, uzun vadeli | Duran |
| 245 Bağlı Ortaklıklar | %50+ ortaklık, uzun vadeli | Duran |

Ayrım **elde tutma amacı**dır: kısa vadede satmak için → 11 (dönen); uzun vadeli ortaklık yönetimi için → 24 (duran).

**Satış kaydı:** `102 Bankalar borç` (satış bedeli) + `655 Menkul Kıymet Satış Zararları borç` (varsa) / `110 Hisse Senetleri alacak` (maliyet). Kâr varsa `645 Menkul Kıymet Satış Kârları alacak`.

*(2021-22: 110'a yazılan tutar **maliyet bedelidir**, satış bedeli değil. 2022-23: satılan senetler 110'da izleniyorsa **242 Bağlı Menkul Kıymetler** hesabı kullanılmaz.)*

## 6. Gelecek aylara ait giderler ve gelir tahakkukları

| Hesap | Durum | Örnek |
|---|---|---|
| **180 Gelecek Aylara Ait Giderler** | Para ödendi, gider doğmadı | 1 yıllık kira peşin ödendi |
| **181 Gelir Tahakkukları** | Gelir hak edildi, para gelmedi | Faiz işledi, tahsil edilmedi |

Karşıtları 380 ve 381'dir (Konu 06'da tam tablo).

*(2021-22: "gelecek dönemlere ait, ödemesi peşin yapılmış gider" → **180**.)*

## 7. Sınavda nasıl çıkar

| Soru kalıbı | Cevap yolu |
|---|---|
| "153'ün alacak tarafında hangisi var?" | SMM, alış iadesi, alış iskontosu, dönem sonu stok |
| Bakiye hesabı | Yöntem kelimesini bul: aralıklı mı devamlı mı |
| "Çek tahsil için bankaya verilirse?" | 101 Alınan Çekler (borç+alacak) |
| "Hangisi 36 grubunda yer almaz?" | Peşin ödenen vergi = varlık |
| "Menkul kıymet satışında 110'a ne yazılır?" | Maliyet bedeli |
| "Hangisi dönen varlık?" | 10–19 listesi |

## Boşluk raporu

- **Şüpheli alacak ve reeskont kayıtları:** çıkmış sorularda yalnız "aktif düzenleyici" olarak geçti; tam kayıt örnekleri ders kitabından derlenmedi.
- **Stok değerleme yöntemleri (FIFO, ortalama maliyet):** çıkmış sorularda hiç sorulmadı, bu yüzden yalnızca envanter yöntemleri (aralıklı/devamlı) işlendi.
- **Menkul kıymet değerlemesi:** 110/111/112 ayrımı tanım düzeyinde; değer düşüklüğü kaydı örneklenmedi.
- **Sayfa numarası yok:** kaynak PDF'lerde basılı sayfa numarası bulunmuyor.

## İlgili

- [[01-temel-kavramlar-ve-muhasebe-esitligi]]
- [[02-hesap-isleyisi-ve-mizan]]
- [[04-duran-varliklar-ve-amortisman]]
- [[06-donem-sonu-islemleri-ve-tablolar]]
- [[../MUH101U]]
