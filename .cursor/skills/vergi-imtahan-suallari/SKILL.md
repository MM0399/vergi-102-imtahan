---
name: vergi-imtahan-suallari
description: >-
  Vergi Məcəlləsi üzrə imtahan sualları hazırlayır: VERGI-MECELLESI.md-dən
  maddə/bənd/detal əhatəsi, nəzəri və praktiki ssenarilər, asan/orta/çətin,
  maddə nömrəsiz test formatı. Use when the user asks for imtahan sualları,
  test sualları, sual bankı, Fəsil X sualları, və ya Maddə 107–113 (və digər
  maddələr) üzrə imtahan hazırlamağı.
---

# Vergi imtahan sualları

## İstifadə qaydası

Bu skill **yalnız** Vergi Məcəlləsi imtahan sualları hazırlananda oxunur və tətbiq edilir.

## İstifadəçinin məcburi şərtləri

1. `VERGI-MECELLESI.md` göstərilən maddələri **diqqətlə oxu**.
2. Suallar **imtahan sualları** olsun.
3. **Maddə nömrələrindən istifadə etmə** (sual mətnində, variantlarda və izahda maddə/bənd nömrəsi yazma).
4. **Asan, orta, çətin** statuslu suallar olsun.
5. Suallar **təkrarlanmayan** olsun.
6. **Bütün maddə və bəndlər və xırda detallara** görə suallar olsun.
7. **Buraxdığın maddə və ya bənd və ya cümlə olmamalıdır.**
8. Suallar **məntiqli** olmalı və **düşündürməlidir**.
9. Həm **nəzəri**, həm **praktiki** suallar olsun.

## İş axını

```
Task Progress:
- [ ] 1. Mənbəni oxu
- [ ] 2. Əhatə xəritəsi çıxar
- [ ] 3. Sual sayını təsdiqlə
- [ ] 4. Sualları yaz
- [ ] 5. Keyfiyyət yoxlaması
- [ ] 6. Layihəyə yerləşdir
```

### 1. Mənbəni oxu

- Əsas mənbə: `VERGI-MECELLESI.md`
- Yalnız istifadəçinin göstərdiyi maddə/fəsil aralığını oxu.
- Hər bəndi, alt-bəndi, istisnanı, faiz/hədd/müddəti, “istisna olmaqla” ifadələrini qeyd et.

### 2. Əhatə xəritəsi çıxar

Hər məntiqi vahid üçün ən azı **1 sual** planla:

| Vahid tipi | Nümunə |
|------------|--------|
| Əsas qayda | gəlirdən çıxılır / çıxılmır |
| Şərt | sənəd, norma, müddət |
| İstisna | “istisna olmaqla…” |
| Hədd/faiz | 50%, 125%, 2% və s. |
| Praktiki ssenari | konkret şirkət/hadisə |

Əhatə xəritəsində boş qalan cümlə/bənd qalmamalıdır.

### 3. Sual sayını təsdiqlə

Əvvəlcə istifadəçiyə qısa cavab ver:

- Neçə sual hazırlanacaq
- Asan / orta / çətin bölgüsü
- Nəzəri / praktiki bölgüsü

Sonra hazırlamağa keç (və ya istifadəçi təsdiqləsin).

**Tövsiyə olunan balans (təxminən 80 sual üçün):**

| Tip | Pay |
|-----|-----|
| Asan | ~30% |
| Orta | ~40% |
| Çətin | ~30% |
| Nəzəri | ~45% |
| Praktiki | ~55% |

### 4. Sualları yaz

#### Format (layihə `imtahan.html` / QUESTIONS massivi)

```json
{
  "id": 1,
  "diff": "asan",
  "q": "Sual mətni?",
  "options": ["A variant", "B variant", "C variant", "D variant"],
  "answer": 0,
  "explain": "Qısa izah — maddə nömrəsi olmadan."
}
```

- `diff`: yalnız `asan` | `orta` | `cetin` (lazım gələrsə `daha-cetin`)
- `answer`: düzgün variantın **0-based** indeksi
- Hər sualda **4 variant**
- Yalnız **1** düzgün cavab

#### Yazı qaydaları

- Sualda / variantda / izahda: `Maddə 108`, `108.4`, `bu Məcəllənin …` **yazma**.
- Praktiki sualda konkret vəziyyət ver (şirkət, ezamiyyə, borc, alış və s.).
- Çətin sualda 2+ şərti birləşdir və ya istisnanı yoxla.
- Distraktorlar inandırıcı olsun (yaxın hədd, əks qayda, natamam şərt).
- Eyni fakta 2 fərqli sual yazma; bucağı dəyiş (qayda ↔ ssenari ↔ istisna).

#### Aydınlıq (məcburi)

- Sual **qısa teleqraf** olmasın; oxuyan nəyi soruşulduğunu bir dəfəyə başa düşsün.
- “Bu fəsil”, “bu qayda”, “bu hal” kimi **kontekstsiz** işarələrdən qaç.
- Praktiki sualda: kim + nə etdi + sual (məs. ““X” MMC … Bu xərci gəlirdən çıxa bilərmi?”).
- Variantlar **tam cümlə** olsun; tək sözlük qaranlıq cavablardan qaç (`Bəli` / `Xeyr` təkbaşına yetərli deyil — nəticəni yaz).
- İzah 1–2 aydın cümlə olsun; nəticəni izah etsin.

Nümunələr üçün: [examples.md](examples.md)

### 5. Keyfiyyət yoxlaması

Yekunlaşdırmadan əvvəl yoxla:

- [ ] Hər bənd/cümlə ən azı bir sualla örtülüb
- [ ] Heç bir sualda maddə/bənd nömrəsi yoxdur
- [ ] Təkrar sual yoxdur
- [ ] Asan/orta/çətin və nəzəri/praktiki balans var
- [ ] Hər `answer` həqiqətən düzgün varianta işarə edir
- [ ] `explain` qısa və nömrəsizdir

### 6. Layihəyə yerləşdir

İstifadəçi fayla yazmağı istəyəndə:

1. Mövcud imtahan səhifəsi varsa (`imtahan.html` və ya fəsilə aid səhifə) — `QUESTIONS` massivinə əlavə et / əvəz et.
2. Yeni fəsil imtahanıdırsa — mövcud `imtahan.html` strukturunu kopyalayıb yeni səhifə yarat və `index.html`-ə link əlavə et.
3. Hero mətnini həmin fəsil/mövzuya uyğunlaşdır.
4. İstifadəçi commit/push istəməyibsə, etmə.

## Sual sayı prinsipi

- Keyfiyyətli tam əhatə → adətən **60–90** sual (mətn sıxlığından asılı).
- 100+-ə çıxanda təkrar riskini xüsusi yoxla.
- Qısa maddələr (məs. tətbiq sahəsi) üçün 2–3 sual kifayətdir; sıx bəndlər üçün daha çox.
