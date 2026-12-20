# Securitate Cibernetică Tactică — Protocolul C.A.L.

> Protocolul C.A.L. (Logică Absolută), în arhitectura Cristian Popescu.

**Autor:** Cristian Popescu — Logos Dual  
**Devpost:** https://devpost.com/cristianpopescu1  
**GitHub:** https://github.com/cronosrescris-ui/Securitate-cibernetic-tactic-  
**Susținere:** https://github.com/sponsors/cronosrescris-ui

## Descriere completă

Depozitul conține aplicația web `index.html` — **Protocolul C.A.L. (Logică Absolută)**, demonstrarea Coerenței Fundamentale prin lanțul Operatorilor Cheie, în limba română. Fluxul de lucru:

1. utilizatorul introduce un număr pentru testul de coerență (câmpul „parola”);
2. butonul **„1. Rulează Protocolul (Verificare C.A.L.)”** parcurge operatorii cheie — între ei operatorul 01 (Valoare Nucleu, cu Constanta Fundamentală √0,1 + 1 + √5), operatorul 07 (Filtrare Stabilitate) și operatorul 03 (Oglindire Simetrică) — afișând fiecare pas în „Fluxul de Lucru al Operatorilor Cheie”, starea de coerență sau decalaj (prag de coerență 0,005) și valoarea decalajului;
3. la coerență, butonul **„2. Afișează Hash Ψ_C (Poarta 0_22)”** devine vizibil și afișează hash-ul rezultat.

Aplicația este un singur fișier HTML autonom (stiluri și logică incluse). Nimic din conținutul original nu a fost șters; legătura Devpost este păstrată mai sus.

## Rulare

Deschide `index.html` într-un browser modern sau servește depozitul cu orice server static.

## Verificare

Fluxul GitHub Actions **Verify** (`.github/workflows/verify.yml`) verifică la fiecare push: prezentarea și legătura Devpost, sintaxa Python, HTML și JSON, precum și sintaxa JavaScript, inclusiv scripturile incluse în paginile HTML.
