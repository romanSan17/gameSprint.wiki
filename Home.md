Welcome to the gameSprint wiki!

# Projekti "Sundöö"
## Sprint 1 – Põhistruktuuri ja algandmete loomine
Eesmärk: Luua mängu põhifunktsionaalsus, kus kasutaja saab jälgida oma seisundit ja taastuda.
Ülesanded:

 ### Luua klass Player, millel on järgmised atribuudid:
health = 100,
energy = 100,
food = 3,
day = 1

 ### Luua meetod show_state(), mis kuvab konsoolis:
tervise (health),
energia (energy),
toidu koguse (food),
praeguse päeva (day),

### Luua meetod rest(), mis:
vähendab food väärtust 1 võrra,

suurendab health väärtust 10 võrra,
suurendab energy väärtust 10 võrra

 ### Rakendada põhiline mängutsükkel (game_loop), kus:
kutsutakse välja show_state(),
küsitakse mängijalt valik (nt: "rest" või "wait"),
pärast iga käiku suurendatakse day väärtust 1 võrra

## Sprint 2 – Ohtude ja valikute lisamine
Eesmärk: Lisada mängule lõkse, juhuslikke sündmusi ja uste valik.
Ülesanded:

 ### Luua funktsioon trap(), mis:
vähendab health väärtust 20 võrra,
vähendab energy väärtust 10 võrra,

 ### Luua funktsioon event(), mis:
50% tõenäosusega käivitab trap(),
50% tõenäosusega suurendab food väärtust 1 võrra

 ### Luua funktsioon door(), mis:
kuvab kolm uksevalikut (1, 2, 3),
genereerib ühe suvalise turvalise ukse numbri (1–3),
vale ukse valimisel käivitab trap(),
õige ukse valimisel suurendab day väärtust 1 võrra

 ### Täiendada game_loop funktsiooni, et mängija saaks valida tegevuse:
rest,
door,
event

Vastava tegevuse korral kutsutakse välja sobiv funktsioon.
## Sprint 3: Ellujäämismängu Pikendamine ja Valikute Täiustamine
Eesmärk: lisada mängule süsteem, mille abil kasutaja saab mängu võita või kaotada.
peamised funktsioonid:
Dead() - kasutaja sureb, kui kõik elud on kadunud ja mäng algab uuesti
Time() - taseme läbimise aeg on piiratud.
