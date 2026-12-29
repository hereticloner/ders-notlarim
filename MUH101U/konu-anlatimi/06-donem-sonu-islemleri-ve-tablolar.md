---
title: "Konu 06 — Dönem Sonu İşlemleri, Maliyet Hesapları ve Tablolar"
ders: MUH101U
tip: konu
dil: tr
format: tr
kaynak: "MUH101U Genel Muhasebe ders kitabı çerçevesi + 2021-2026 yaz okulu çıkmış soruları"
created: 2026-12-04
tags: [ders/muh101u, muhasebe, konu-anlatimi, donem-sonu, tablolar]
---

# Konu 06 — Dönem Sonu İşlemleri, Maliyet Hesapları ve Tablolar

> [!source] AÖF **MUH101U Genel Muhasebe** — ders kitabı çerçevesi + 2021-2026 Yaz Okulu çıkmış soruları; konu anlatımı notu; kapsam, 2021-2022 / 2022-2023 / 2023-2024 / 2025-2026 Yaz Okulu çıkmış sorularının taradığı konularla sınırlıdır. Kaynak belgelerde sayfa numarası yok; sayfalar belge sırasına göre numaralandırılmıştır.

> [!info] Bu not neyi çözüyor
> Yılın kapanış sırası: envanter → değerleme → ayarlama kayıtları → kesin mizan → tablolar → kapanış. 7/A–7/B ayrımı, 690 kapanış kaydı, mali/ticari kâr ve finansal tablolar bu notta.

## 1. Dönem sonu işlemleri — sıra

| Adım | Ne yapılır | Kayıt |
|---|---|---|
| 1 | Genel geçici mizan | — |
| 2 | **Muhasebe dışı envanter** (sayım) | — |
| 3 | **Muhasebe içi envanter** (değerleme) | Ayarlama kayıtları |
| 4 | **Kesin mizan** | — |
| 5 | Bilanço ve gelir tablosu | — |
| 6 | Gelir/gider → 690 | Kapanış |
| 7 | 690 → 692 → 5xx | Devir |

**Kritik:** geçici mizan **1. adımdadır** ve **dönem sonu işlemi sayılmaz**. 2023-24'te "hangisi dönem sonu işlemi değildir" sorusunun cevabı buydu.

![Dönem sonu işlem sırası](../gorseller/donem-sonu-sirasi.svg)

## 2. Ayarlama kayıtlarının beşi

### (a) Tahakkuklar — hak doğdu, para yok

| Durum | Kayıt |
|---|---|
| Gelir hak edildi, tahsil edilmedi | `181 Gelir Tahakkukları borç / 642 (veya ilgili gelir) alacak` |
| Gider doğdu, ödenmedi | `7xx gider borç / 381 Gider Tahakkukları alacak` |

### (b) Gelecek dönemlere ait — para var, hak yok

| Durum | Kayıt |
|---|---|
| Gider peşin ödendi | `180 Gelecek Aylara Ait Giderler borç / 102 Bankalar alacak` |
| Gelir peşin tahsil edildi | `102 Bankalar borç / 380 Gelecek Aylara Ait Gelirler alacak` |

**Dört hesabın tek tablosu:**

|  | **Para ödendi/alındı** | **Hak doğmadı** |
|---|---|---|
| Gider | **180** Gelecek Aylara Ait Giderler (aktif) | — |
| Gelir | **380** Gelecek Aylara Ait Gelirler (pasif) | — |
|  | **Hak doğdu** | **Para yok** |
| Gider | **381** Gider Tahakkukları (pasif) | — |
| Gelir | **181** Gelir Tahakkukları (aktif) | — |

Okuma kuralı: **180/181 aktif**, **380/381 pasif**. "Gelecek" = para önce, "Tahakkuk" = hak önce.

![Tahakkuk ve gelecek aylar](../gorseller/tahakkuk-gelecek-aylar.svg)

*(2021-22: peşin ödenmiş gelecek dönem gideri → **180**. 2021-22 ve 2023-24: faiz tahakkuku → **181 borç / 642 alacak**.)*

### (c) Reeskont

Senedin nominal değeri ile bugünkü değeri arasındaki farktır; dönem sonunda faiz kısmı ayrılır.

| Senet | Kayıt |
|---|---|
| Alacak senedi | `657 Reeskont Faiz Giderleri borç / 122 Alacak Senetleri Reeskontu alacak` |
| Borç senedi | `322 Borç Senetleri Reeskontu borç / 647 Reeskont Faiz Gelirleri alacak` |

122 **aktif** düzenleyici, 322 **pasif** düzenleyici.

### (d) Karşılıklar

| Karşılık | Kayıt |
|---|---|
| Şüpheli alacak | `654 Karşılık Giderleri borç / 129 Şüpheli Ticari Alacaklar Karşılığı alacak` |
| Stok değer düşüklüğü | `654 borç / 158 Stok Değer Düşüklüğü Karşılığı alacak` |
| Kıdem tazminatı | `472 veya 770 borç / 472 Kıdem Tazminatı Karşılığı alacak` |

### (e) Amortisman

`770/760/730 borç / 257 Birikmiş Amortismanlar alacak` (Konu 04).

## 3. Maliyet hesapları — 7/A ve 7/B

Türkiye'de iki seçenek var; işletme **birini** seçer ve **tutarlılık** gereği değiştirmez.

| | **7/A — Fonksiyon** | **7/B — Gider çeşidi** |
|---|---|---|
| Mantık | Giderin **nerede** oluştuğu | Giderin **ne** olduğu |
| Hesaplar | 700–799 | 790–799 |
| Örnek | 710 Direkt İlk Madde, 720 Direkt İşçilik, 730 Genel Üretim, 760 Pazarlama, 770 Genel Yönetim, 780 Finansman | 790 İlk Madde, 791 İşçi Ücretleri, 792 Memur Ücretleri, 793 Dışarıdan Fayda, 794 Çeşitli, 795 Vergi-Resim-Harç, 796 Amortisman, 797 Finansman, 798 Yansıtma, 799 Üretim Maliyeti |
| Sonuç | 7xx → 6xx gider hesabı | 7xx → 798 → 799 → 6xx |

**Sınav sorusu:** "Hangisi 7/B'de kullanılmaz?" → **760 Pazarlama Satış ve Dağıtım Giderleri** (7/A'da). *(2022-23)*

**Yansıtma kaydı:** maliyet hesaplarının sonuç hesaplarına aktarılması. *(2022-23'te "yansıtma kaydı" diye soruldu.)*

![Maliyet hesapları](../gorseller/maliyet-hesaplari.svg)

## 4. Kapanış kayıtları

**1. Gelir hesapları kapatılır:**
```
600 Yurt İçi Satışlar           XXX
    690 Dönem Kârı veya Zararı       XXX
```

**2. Gider hesapları kapatılır:**
```
690 Dönem Kârı veya Zararı      XXX
    621 Satılan Malın Maliyeti       XXX
    7xx / 6xx giderler               XXX
```

**3. Vergi:**
```
691 Dönem Kârı Vergi ve Diğer Yasal Yükümlülük Karşılıkları  XXX
    370 Dönem Kârı Vergi ve Diğer Yasal Yükümlülük Karşılıkları   XXX
```

**4. Net kâr:**
```
690 Dönem Kârı veya Zararı      XXX
    692 Dönem Net Kârı veya Zararı   XXX
```

**5. Bilançoya devir:**
```
692 Dönem Net Kârı veya Zararı  XXX
    590 Dönem Net Kârı               XXX
```

*(2025-26: "gider hesaplarının kapatılmasında hangi hesap yer alır" → **690 Dönem Kârı veya Zararı**.)*

## 5. Mali kâr ve ticari kâr

| | Ticari kâr | Mali kâr |
|---|---|---|
| Dayanak | Muhasebe ilkeleri (GKGMİ/TMS) | **Vergi kanunları (VUK)** |
| Amacı | Gerçek faaliyet sonucu | **Vergi matrahı** |
| Fark | — | Vergi düzeltmeleriyle kapatılır |

Örnek farklar: kanunen kabul edilmeyen giderler (KKEG), vergiden muaf gelirler, amortisman farkları.

*(2025-26: "vergi kanunlarına uyularak hesaplanan kâr" → **mali kâr**.)*

## 6. Finansal tablolar

| Tablo | Ne gösterir | Zaman |
|---|---|---|
| **Bilanço** | Varlık, borç, öz kaynak yapısı | **An** |
| **Gelir tablosu** | Gelir, gider, kâr/zarar ve **oluşumu** | **Dönem** |
| Nakit akım tablosu | Nakit giriş/çıkışı (işletme, yatırım, finansman) | Dönem |
| Öz kaynak değişim tablosu | Öz kaynak kalemlerindeki değişim | Dönem |
| Kâr dağıtım tablosu | Kârın dağıtımı | Dönem |
| Fon akım tablosu | Kaynak ve kullanımlar | Dönem |

**Finansal raporların dayanağı: GKGMİ.** VUK, TTK, SPK ve standartlar düzenleyici metinlerdir. *(2023-24)*

**Gelir tablosunun yapısı (özet):**

| Satır | İçerik |
|---|---|
| Brüt satış kârı | Net satışlar − SMM |
| Faaliyet kârı | Brüt kâr − faaliyet giderleri (76, 77, 78) |
| Olağan kâr | Faaliyet kârı + diğer faaliyetlerden gelirler − giderler |
| Dönem kârı | Olağan kâr + olağandışı gelirler − giderler |
| Dönem net kârı | Dönem kârı − vergi |

## 7. Sınavda nasıl çıkar

| Soru kalıbı | Cevap yolu |
|---|---|
| "Peşin ödenmiş gelecek dönem gideri" | 180 |
| "Gelir hak edildi, tahsil yok" | 181 borç / 642 alacak |
| "Hangisi 7/B'de yok?" | 760 Pazarlama |
| "Maliyet hesaplarının sonuç hesaplarına aktarılması" | Yansıtma kaydı |
| "Gider kapanışında hangi hesap?" | 690 |
| "Vergi kanunlarına göre kâr" | Mali kâr |
| "Raporların dayanağı" | GKGMİ |
| "Kâr veya zararı gösteren tablo" | Gelir tablosu |
| "Dönem sonu işlemi olmayan" | Geçici mizan |

## 8. Son tekrar — 12 satır

1. Geçici mizan dönem içi, kesin mizan ayarlamalardan sonra.
2. 180/181 aktif, 380/381 pasif.
3. Tahakkuk = hak önce; gelecek aylar = para önce.
4. Reeskont: 122 aktif, 322 pasif.
5. Amortisman: 257, fonksiyona göre 7xx.
6. 7/A fonksiyon, 7/B çeşit; pazarlama 7/A'da.
7. Yansıtma = maliyet → sonuç hesabı.
8. Kapanış: gelir ve gider → 690 → 692 → 590/591.
9. Mali kâr VUK, ticari kâr muhasebe ilkeleri.
10. Bilanço an, gelir tablosu dönem.
11. Raporların dayanağı GKGMİ.
12. Gelir tablosu "sonucu ve oluşumunu" gösterir.

## Boşluk raporu

- **7/A–7/B karşılaştırması:** çıkmış soruda yalnız "7/B'de hangisi yok" ve "yansıtma kaydı" soruldu; iki seçeneğin tam kayıt akışı ders kitabından örneklenmedi.
- **Nakit akım tablosu:** 2025-2026'da "kredi başvurusunda istenmez" şıkkı olarak geçti; tablonun kendi yapısı işlenmedi.
- **Ertelenmiş vergi:** kapsam dışı, çıkmış soruda yok.
- **Sayfa numarası yok:** kaynak PDF'lerde basılı sayfa numarası bulunmuyor.

## İlgili

- [[05-borclar-ve-oz-kaynaklar]]
- [[02-hesap-isleyisi-ve-mizan]]
- [[04-duran-varliklar-ve-amortisman]]
- [[../vize-2025-2026-yaz-okulu-sorularina-gore-ozet]]
- [[../MUH101U]]
