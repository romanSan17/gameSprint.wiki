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
küsitakse mängijalt valik (nt: "rest" või "wait")

pärast iga käiku suurendatakse day väärtust 1 võrra
## Sprint 2: Ohtude ja Valikute Lisamine
Eesmärk: luua mängu jaoks takistusi lõksude kujul, mis takistavad kasutajat taset läbimast.
peamised funktsioonid:
Trap() - käivitab lõksu, mis võtab kasutajalt elu
Door() - loob uksed, mille abil saab kasutaja minna järgmisele tasemele.
## Sprint 3: Ellujäämismängu Pikendamine ja Valikute Täiustamine
Eesmärk: lisada mängule süsteem, mille abil kasutaja saab mängu võita või kaotada.
peamised funktsioonid:
Dead() - kasutaja sureb, kui kõik elud on kadunud ja mäng algab uuesti
Time() - taseme läbimise aeg on piiratud.
