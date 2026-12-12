# Mițu Magicianul 🧙‍♂️🐱

Un joc de platforme retro, în stil pixel art, făcut doar cu **HTML, CSS și JavaScript** — fără biblioteci, fără imagini externe. Personajele, fontul pixel și muzica chiptune sunt generate din cod.

Mițu, o pisicuță magician cu pălărie și mantie, trece prin pădure, pe lângă lacuri și pe zidurile castelului, învinge broaște rele și la final se luptă cu un dragon.

## Cum joc

Deschide `index.html` în orice browser (dublu-click) sau joacă online pe GitHub Pages.

| Tastă | Acțiune |
|---|---|
| ← → sau A D | mers |
| Spațiu / ↑ / W | săritură (ține apăsat ca să sari mai sus) |
| X / J | magie (stele) |
| P / Esc | pauză |
| M | sunet pornit/oprit |

Pe telefon apar butoane pe ecran.

## Niveluri

1. Pădurea fermecată
2. Lacul de cristal
3. Zidurile castelului
4. Turnul dragonului (boss)

## Cum modific nivelurile

În `index.html`, la începutul scriptului, găsești `const LEVELS = [...]`. Fiecare nivel e o hartă din caractere (11 rânduri):

| Caracter | Ce este |
|---|---|
| `#` | pământ cu iarbă |
| `C` | piatră de castel |
| `B` | cărămidă |
| `=` | pod |
| `w` | apă |
| `L` | nufăr (se poate sta pe el) |
| `^` | țepi |
| `c` | monedă |
| `h` | inimă |
| `g` | broască rea |
| `D` | dragon |
| `P` | start Mițu |
| `F` | steag (final de nivel) |
| `t` `f` `b` `K` | decor: copac, floare, tufiș, castel |

Toate rândurile unui nivel trebuie să aibă aceeași lungime.

Pentru testare, poți sări direct la un nivel: `index.html?nivel=4`.
