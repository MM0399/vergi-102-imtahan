# İmtahan sualı nümunələri

Maddə nömrəsi **heç yerdə** görünməməlidir.

## Asan — nəzəri

```json
{
  "diff": "asan",
  "q": "Gəlirdən çıxılan xərclər necə rəsmiləşdirilməlidir?",
  "options": [
    "Şifahi razılaşma kifayətdir",
    "Qanunla müəyyən edilmiş qaydada rəsmiləşdirilməlidir",
    "Yalnız elektron poçtla təsdiq kifayətdir",
    "Rəsmiləşdirmə tələb olunmur"
  ],
  "answer": 1,
  "explain": "Gəlirdən çıxılan xərclər qanunla müəyyən edilmiş qaydada rəsmiləşdirilməlidir; əks halda çıxılmasına yol verilmir."
}
```

## Orta — praktiki

```json
{
  "diff": "orta",
  "q": "Ezamiyyədə mehmanxana xərci barədə təsdiqedici sənəd təqdim edilməyib. Gəlirdən çıxılmaya nə aid edilir?",
  "options": [
    "Tam mehmanxana norması",
    "Heç nə çıxılmır",
    "Ezamiyyə xərclərinin 1 günlük normasının mehmanxana hissəsinin 50 faizi",
    "Yalnız gündəlik xərc"
  ],
  "answer": 2,
  "explain": "Mehmanxana sənədi olmadıqda 1 günlük normasının mehmanxana üçün müəyyən edilmiş hissəsinin 50 faizi gəlirdən çıxılır."
}
```

## Çətin — praktiki + istisna

```json
{
  "diff": "cetin",
  "q": "Şirkət vergi orqanında uçotda olmayan fiziki şəxsdən alış aktı ilə mal alıb. Bu alış üzrə gəlirdən çıxılan xərc həddi necə müəyyən olunur?",
  "options": [
    "Limitsiz çıxılır",
    "Hər il üçün gəlirlərin və xərclərin ən yüksəyinin 2 faizi həddində; həddən yuxarı çıxılmır",
    "Yalnız 500 manatadək",
    "Həmişə tam qadağandır"
  ],
  "answer": 1,
  "explain": "Belə alışlarda (müəyyən istisna mallar çıxmaqla) çıxılan xərc hər il üçün gəlir və xərclərin ən yüksəyinin 2%-i ilə məhdudlaşır; artıq hissə çıxılmır."
}
```

## Pis nümunə (etmə)

- Sualda: “Maddə 108.4-ə görə…” ❌
- İzahda: “108.1-ci bəndə əsasən…” ❌
- Eyni faktın iki eyni sualı ❌
- Yalnız “bəli/xeyr” və düşündürməyən variantlar ❌
