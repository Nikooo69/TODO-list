# TODO Aplikácia (Java)

Konzolová aplikácia v jazyku Java na správu úloh a poznámok (TODO zoznamov). Umožňuje vytvárať viacero samostatných zoznamov úloh, pridávať do nich položky s voliteľným termínom splnenia (deadline), označovať ich ako splnené a prehľadne ich triediť.

---

## Funkcionality programu

- **Správa TODO zoznamov:**
    - Vytvorenie nového TODO zoznamu
    - Vymazanie existujúceho TODO zoznamu
    - Výpis názvov všetkých vytvorených TODO zoznamov
- **Správa položiek v zozname:**
    - Pridanie novej položky (názov, popis, voliteľný deadline vo formáte `RRRR-MM-DD`)
    - Vymazanie položky zo zoznamu
    - Označenie položky ako splnenej
- **Analytika a triedenie:**
    - Výpis všetkých položiek vo vybranom TODO zozname
    - Zoradenie položiek podľa názvu (abecedne) s tým, že splnené položky sú vždy na konci
    - Zoradenie položiek podľa termínu splnenia (deadline) s tým, že položky bez termínu a splnené položky sú na konci

---