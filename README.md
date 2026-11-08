---
title: Ders Çalışma Sistemi
created: 2026-09-28
modified: 2026-09-28
type: system
status: active
tags: [ders, pdf, not, atomik-not, obsidian, n8n]
---

# 📚 900-Dersler — kitap/PDF'ten kalıcı nota

Katman 0–3 tasarımı ve kararlar: `🏰 300-Projects/Ders-Calis-Sistemi.md`.

## Katman 0 — kaynak dosyaları nerede

Orijinal PDF/kitap dosyaları **Nextcloud'da** (sunucu, `100.89.246.67`), bu klasörde değil.
Gerekçe: 300 sayfa ≈ 40 MB; git'e sığmaz, LiveSync telefonu yorar. Senkronlanması gereken
~50 KB'lık notlar.

Nextcloud yolu: `/opt/data/...` içindeki Nextcloud data dizini → `ders-kaynaklar/`.
Telefondan Nextcloud uygulamasıyla PDF açılır; bu klasör not üretmez.

## Katman 1 — bu klasörün yapısı

```
📚 900-Dersler/
  <DERS KODU>/                 örn. ADE395, TDE203
    DERS.md                    kapak notu: ad, AKTS, hoca, kaynak PDF yolu, durum
    konu-adi.md                ATOMİK NOT (kavram/teori başına 1 dosya)
    bolum-03 Sinir Sistemi.md  bölüm özeti (yol haritası, bağlantı merkezi)
    kartlar/                   Spaced Repetition soru kartları
    ham/                       çıkarılmış metin — .gitignore
    kaynak/                    yer tutucu; PDF'ler buraya DEĞİL (Nextcloud)
```

Yazma sahipliği: **not üretimi tek yazıcı = sunucudaki pipeline.** Masaüstü, laptop ve
telefon bu klasörü okur, serbest ek not alır. `Last-Session.md` çatışması bu kuralla bitmiştir.

## Katman 2 — çalışma yüzeyi

`ders-calis` skill'i. Kural: **not dosyası yoksa konuşulmaz.** Cevap notta yoksa kaynak
chunk'ına gidilir ve cevap sayfa numarasıyla verilir. Belleğe güvenilmez; dosya tek gerçek kaynaktır.

## Katman 3 — 4 cihaz

| Cihaz | Not görüntüleme | LLM |
|---|---|---|
| Sunucu | doğrudan (vault `/opt/data/vault/HraiiELOS`) | Hermes + OmniRoute (yetkili) |
| Masaüstü | git | kendi Hermes'ı |
| Laptop | git | kendi Hermes'ı |
| Telefon | Obsidian LiveSync (`https://server.tail2f826e.ts.net:8443`) | sunucudaki Hermes, Telegram bot |

LLM **tek yer**: sunucu. Dört ayrı model belleği yoktur; hepsi aynı dosyaları okur.

## Atomik not şablonu

```markdown
---
title: <Kavram Adı>
ders: <DERS KODU>
tip: atomik
tags: [ders/<ders-kodu>, konu/<konu>]
kaynak: "Kitap Adı, s. 142-149"
---

# <Kavram Adı>

**Tanım:** tek cümle.

**Ayrıntı:** 2-4 cümle. Kendi cümlelerle — kopyalanan metin değil.

**Bağlantılar:** [[İlgili Kavram]] · [[İlgili Kavram 2]]

**Sınav notu:** sınavda çıkabilecek formül/tuşak.

> [!source] Kaynak
> Kitap Adı, s. 145. Orijinal metin: "..."
```

Kural: `**Ayrıntı**` LLM'in kendi cümlesidir. Kopyalanan metin yalnızca `> [!source]`
blokunda, sayfa numarasıyla. Kaynak cümle uzunsa atlanır.

## Kart şablonu (Obsidian Spaced Repetition)

```markdown
---
id: <ders>-<konu>-<n>
tags: [ders/<ders-kodu>]
deck: <ders>, <konu>
due: 2026-09-28
---
? <soru>
? <cevap>
```

## Sınav takvimi (ortak)

`Sinav-Takvimi.md` — **tüm derslerin** vize/final/bütünleme tarihlerinin tek ortak dosyası.
Yeni sınav bilgisi (hoca duyurusu, Bilsis) geldiğinde ÖNCE bu dosyaya eklenir; ders notlarına
kopya tarih yazılmaz, oradan işaret edilir. Kaynak etiketi şart (`[KULLANICI BEYANI]` /
`[BILSIS]` / `[RESMÎ TAKVİM]`), doğrulanmamışsa `[DOĞRULA]`.

## Devamsızlık takibi (ortak)

`Devamsizlik-Takip.md` — devamsızlıkların tek ortak dosyası. Bir derse gidilmeyen gün ÖNCE
buraya yazılır (`[KULLANICI BEYANI]`). Tekrar dersleri (M.22/3 — devam koşulu önceki dönemde
tamamlandı) listede yoktur: devamsızlık sayılmaz. Vize salonu kuralı da bu dosyada.
