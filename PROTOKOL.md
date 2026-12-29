# Ders Notu Protokolü — her ders, her oturum

> [!important] Bu dosya bağlayıcı
> Yeni sohbette, yeni dersin notlarını çıkarmak istediğinde **önce bu dosyayı oku**,
> sonra `📚 900-Dersler/<DERS>/<DERS>.md` indeks dosyasını oku.

## Yeni sohbette ne yazman lazım

Tek satır yeter. Örnek:

```
📚 900-Dersler/PROTOKOL.md oku. ADE489 kağıt s. 35-37.
```

veya yeni bir ders için:

```
📚 900-Dersler/PROTOKOL.md oku. Ders: ADEXXX, kaynak: <dosya.pdf>, kağıt s. 1-10.
```

**Bundan sonrası benim işim.** Araç aramam gerekmez, kural bu dosyada.

## Sekiz kural

1. **"Sayfa" = kağıttaki basılı sayfa.** PDF görüntüleyici sayfası DEĞİL.
   Kayma hesaplanır ve notun frontmatter'ına `pdf_viewer:` olarak yazılır.
   *Kanıt:* `ADE489`'de PDF = kağıt + 12.

2. **Sözlük ayrı dosyada.** `📚 900-Dersler/<DERS>/sozluk/<sayfa-arası>-sozluk.md`
   Her sözlük dosyasının başında **hangi sayfalara ait olduğu** yazılı
   (`sayfa:` alanı + başlıkta aralık) ve hangi sayfa notlarına ait olduğu listelenir.

3. **Almanca üstte, Türkçe altta. Cümle yapısı B1 — kelime ve kavram serbest.**
   Kural **tüm kaynaklar** için geçerli: Almanca kaynak, Türkçe kaynak (Almanca blok B1
   cümleli çeviri/özet olur) ve İngilizce kaynak dahil. **Başlıklar iki dilli** yazılır:
   `## Themen oder Methoden? — Konular mı, Yöntemler mi?`

   **İkinci üniversite istisnası (2026-12-03):** yalnız Türkçe yürütülen AÖF/ikinci
   üniversite derslerinde not **tek dilli Türkçe** yazılır (`format: tr` + `dil: tr`);
   Almanca blok ve `sprachniveau` aranmaz. Terim yine ilk geçtiği yerde açıklanır.

 ```
 Die Komparatistik fragt, wie zwei Texte zusammenkommen. Man kann ein Thema
 vergleichen oder eine Methode.

 Karşılaştırmalı edebiyat, iki metnin nasıl bir araya geldiğini sorar. Bir konuyu da
 bir yöntemi de karşılaştırabilirsiniz.
 ```

 **B1 = cümle ölçütü (Satzbau), kelime listesi değil.** Almanca metin ana metindir; cümleleri
 B1 düzeyinde kalır, kavramlar sadeleştirilmez:

 - kısa cümle (~15–20 kelime); **en fazla bir yan cümle** (`weil / dass / wenn / obwohl / aber / denn`)
 - etken çatı; Nominalstil zinciri ve Partizipialattribut yok
 - zaman: Präsens / Perfekt / Präteritum; Konjunktiv II yalnız kibar kalıpta
 - **terim B1'e çevrilmez:** `das Tertium comparationis`, `die Rezeptionsästhetik`,
   `die erlebte Rede` olduğu gibi kalır. Anlamı Türkçe paragrafta bir kez açıklanır ve
   sözlüğe girer. Kelime kelime parantez içi çeviri yine yasaktır.
 - kaynaktaki uzun/çetrefil cümle **bölünür**: kısa ana cümle + tek yan cümle.
   (Tek cümlede iki yan cümle varsa bölünmüş sayılmaz.)
 - **istisna — alıntı:** kaynaktan doğrudan alınan cümle (Zitat) olduğu gibi kalır;
   altındaki açıklama B1'dir.
 - **Çeviri kapsamı:** ana Almanca paragrafların Türkçesi zorunlu; madde işaretleri ve
   basit Almanca cümleler Türkçesiz olabilir. Notta en az bir Türkçe paragraf bulunur.
 - frontmatter'a `sprachniveau: B1` ve `format: de-tr` yazılır.

4. **Sen verirsin, ben çıkarım.** Kaynak + aralık senin belirlediğin kadar.
   Tüm kaynakları birden okumam. Yeni kaynak verirsen **mevcut notlara eklerim**,
   baştan yazmam.

5. **Sözlük genişliği korunur.** A1 kelimeler (`das Buch`, `die Schule`) girmez.
   Sözlük yine ayrı dosyada tutulur ve A2+ kelimeler bağlamlarıyla eklenir.
   **B1 üstü kalan terimler** (kural 3 gereği sadeleştirilmediği için) sözlükte mutlaka
   **açıklamasıyla** yer alır; `seviye` sütunu (A2/B1/B2/C1) tercihe bağlıdır.

6. **Her notun sonunda boşluk raporu:** hangi sayfalar işlenmedi.

7. **Notlar kaynak kaynağa ayrılır (2026-10-06 kuralı).** Her kaynağın
   (yazar/makale/kitap) notu **kendi klasöründe** durur; tüm notlar ders klasörünün
   altına düz dizilmez.
   - Klasör adı = kaynak/yazar adı (küçük harf, boşluksuz): `linke/`, `nicklas/`
   - Yapı: `<DERS>/<kaynak>/sayfa-XX-YY-<konu>.md` +
     `<DERS>/<kaynak>/sozluk/sayfa-XX-YY-sozluk.md`
   - Kaynağın `sozluk/` klasörü kendine aittir; ders düzeyinde ortak sözlük klasörü YOK.
   - İndeks (`<DERS>.md`) her kaynağı ayrı tablo altında listeler.
   - **Not çıkarırken internet/mcp araştırması kullanılır:** yazar, makale adı, yayın
     yeri ve sayfa aralığı web'den doğrulanır; notun `> [!source]` bloğuna gerçek
     künye (dergi/kitap adı, editör, yıl, sayfa) yazılır.
   - Frontmatter'da ayrıca `kaynak:` alanı tutmak opsiyoneldir; künye `> [!source]`
     bloğunda yeterlidir.

8. **Terim açıklaması ve okuyucu düzeyi (2026-11-13 kuralı).** Okuyucu **üniversite 1.
   sınıf öğrencisi** kabul edilir: alan bilgisi sıfır.
   - Her teknik terim **ilk geçtiği yerde** açıklanır. Almanca paragrafta terim
     sadeleştirilmez (kural 3); açıklaması Türkçe paragrafta **kalın terim** +
     *günlük dilde:* karşılığı olarak verilir.
   - Şeffaf/A2 bileşikler (`die Kommunikation`, `die Kultur`, `die Wissenschaft`,
     `die Sprache`, `die Gesellschaft`) açıklanmaz. Kişi ve kurum adları ilk geçtiğinde
     tek cümleyle tanıtılır (kim, hangi yıl, hangi iş); sayfa boyunca tekrar tanıtılmaz.
   - Metinde olmayan isim, tarih, sayı, künye ve örnek **uydurulmaz**. Kaynakta
     karşılığı yoksa cümle kurulmaz; yorum gerekiyorsa `Yorum:` diye ayrılır.
   - Her notta **sınav için üç cümle** bölümü önerilir (zorunlu değildir): sınav
     kâğıdına olduğu gibi yazılabilecek, kaynağa bağlı 3–5 cümle.
   - Bir kavram başka bir kaynağa aitse (ör. Brubaker → Gruppismus) kaynağı adıyla verilir;
     alıntı uydurulmaz, en fazla birinci yazar + yıl yazılır.

   **Sınav özeti istisnası (2026-11-16):** birden çok kaynağı kapsayan sınav özeti
   `<DERS>/vize-*.md` / `<DERS>/final-*.md` olarak **ders kökünde** durur (kaynak klasörüne
   konmaz, çünkü tek kaynağa ait değildir). Kural 3 (iki dilli: Almanca B1 üstte, Türkçe
   altta), kural 6 (boşluk raporu), kural 7 (`> [!source]` gerçek künye) ve
   `sprachniveau: B1` + `format: de-tr` frontmatter alanları burada da zorunludur.
   `muhtemel sorular` bölümü önerilir; zorunlu değildir.

## Sürüm ve geçmiş

| Tarih | Değişiklik |
|---|---|
| **2026-12-03** | **İkinci üniversite istisnası:** yalnız Türkçe yürütülen AÖF derslerinde not `format: tr` + `dil: tr` ile tek dilli Türkçe; `not_dogrula.py` P1/P4 bu biçimi tanır (Almanca blok/sprachniveau aranmaz). |
| **2026-12-03** | **Çeviri kapsamı:** ana Almanca paragrafların Türkçesi zorunlu; madde ve basit cümleler Türkçesiz olabilir. `not_dogrula.py` P1–P6/S1–S2 kapıları, `tip` kümesi, dolu bölüm kontrolü ve testler güncellendi. **P5/P6 opsiyonel:** sınav bölümü ve frontmatter `kaynak` alanı yoksa not düşmez; varsa raporlanır. |
| 2026-10-01 | Biçim: Almanca + Türkçe alt alta ayrı paragraflar; kelime kelime parantez içi çeviri yok; sözlük ayrı dosya. |
| 2026-10-06 | Kural 7: her kaynak kendi klasöründe. |
| **2026-11-13** | **Kural 8:** terimler ilk geçtiği yerde günlük dille açıklanır, okuyucu üni 1 kabul edilir, "sınav için üç cümle" bölümü zorunlu, uydurma künye yasak. |
| **2026-11-16** | **Sınav özeti istisnası** (kural 8 altında): `vize-*.md` ders kökünde; kural 3/6/7 orada da zorunlu. **Linke künye düzeltmesi:** makale S. 24–50 (daha önce 24–37 yazılmıştı), yayıncı sayfasından doğrulandı. Vault `scripts/not_dogrula.py` ile protokol kapıları P1–P6 makine denetimine bağlandı. |
| **2026-11-10** | **Kural 3 revizyonu:** Almanca cümle yapısı **B1 maks** (kelime/kavram serbest, terim sadeleşmez); başlıklar iki dilli; kural **Türkçe kaynaklar dahil tüm kaynaklar** için. Kural 5'e B1 üstü terim açıklaması eklendi. |

> [!important] Geçmiş notlar
> **2026-11-10 öncesi yazılmış notlar eski biçimde kalır; yeniden yazılmaz.** Tek dilli
> (Almanca ağırlıklı) notlar, B1 sınırı olmadan yazılmış notlar ve "kural 3 uygulanmaz"
> kayıtlı Türkçe-kaynak notları geçerlidir. Yeni not, eski notun üzerine yazılmaz
> (kural 4); yeni kural yalnız **yeni açılan** notlarda geçerlidir.

## Dosya düzeni

```
📚 900-Dersler/
  PROTOKOL.md                    ← bu dosya
  README.md                      ← sistem genel tanıtım
  <DERS>/
    <DERS>.md                    ← künye, kaynak künyeleri, indeks, boşluk raporu
    vize-*.md / final-*.md       ← sınav özeti (ders kökünde; kural 8 istisnası)
    <kaynak-1>/                  ← kaynağa göre klasör (örn. linke/)
      sayfa-24-27-<konu>.md      ← sayfa notu (Almanca B1 paragraf + altında TR paragraf)
      konu-01-<konu>.md          ← sayfasız kaynak notu (sunum/slayt)
      sozluk/
        sayfa-24-27-sozluk.md    ← o sayfaların A2+ sözlüğü
    <kaynak-2>/                  ← her kaynak kendi klasöründe (örn. nicklas/)
      sayfa-35-42-<konu>.md
      sozluk/
        sayfa-35-37-sozluk.md
    kaynak/                      ← PDF (git'e girmez)
    kartlar/                     ← S10 aralıklı tekrar
```

## Erişim (4 cihaz)

Vault tek yazıcı tarafından üretilir, Git ile tüm cihazlara gider:
masaüstü, laptop, sunucu, telefon (Obsidian). Sunucudaki Hermes bu notları
doğrudan okuyabilir — RAG/embedding gerekmez.
