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

## Sprint 3 – Mängu lõpetamine ja ajasurve lisamine
Eesmärk: Lisada mängule võidu ja kaotuse tingimused ning piiratud ajaga tasemete läbimine.
Ülesanded:

 ### Luua funktsioon dead(), mis:
kontrollib, kas health <= 0 või energy <= 0,
kuvab sõnumi mängija surmast,
lõpetab mängu

 ### Luua funktsioon win(), mis:
käivitub, kui day == 7,
kuvab võidusõnumi,
lõpetab mängu

 ### Lisada muutuja turns_remaining = 3 iga päeva kohta
vähendada väärtust 1 võrra iga käigu järel,
kui turns_remaining == 0, käivitada trap(),
kui päev muutub, taastada turns_remaining = 3

 ### Lisada game_loop tsüklisse dead() ja win() funktsioonide väljakutsed iga tegevuse järel
