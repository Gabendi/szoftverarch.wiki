### Csapattagok:
Nagy Bence Damján

Németh Gábor

# SWARM Simulator - Szoftverarchitektúrák Házi Feladat Követelményspecifikáció
## Követelmények:

A megvalósítandó program képes lesz egy raj diszkrét idejű és diszkrét, véges terű szimulációjára. A raj nagyszámú élő, vagy élettelen dolgok csoportosulása, melyek szokás szerint mozgásban vannak. Azokat az egymástól csak térbeli pozíciójuk, és viselkedésük alapján megkülönböztethető dolgokat, amelyek a rajt alkotják, egyedeknek nevezzük. A tér a raj azon környezete, melyben a raj egyedei mozoghatnak. A program legfeljebb 1000 egyed szimulációjának elvégzésére lesz képes. A program továbbá képes lesz arra, hogy előre meghatározott viselkedést rendeljen a raj minden egyes egyedéhez, továbbá meg fogja engedni, és lehetővé fogja tenni azt, hogy ezt a viselkedést a felhasználó módosíthassa. Egy egyed viselkedése meghatározza azt, hogy az egyed a térben milyen algoritmus alapján, hova fog mozogni, az egyik diszkrét időpillanatból a másikra történő ugrás során. A program lehetővé fogja tenni, hogy a felhasználó meghatározza azt, hogy a raj hány egyedből álljon. A program továbbá lehetővé teszi majd, hogy a felhasználó a szimuláció futása közben tetszőleges időpillanatban megtekintse a szimuláció állapotát. A felhasználó a program indulása után a szimulációt tetszőleges időpontban indíthatja el.

A programot a jelenleg legmodernebb C++ szabvány, a C++20 szerint készítjük el, pontosabban a szabvány azon elemeivel, amelyeket megvalósít a Microsoft Visual C++ fordító (MSVC).

A program Use-Case diagramja:

![](https://github.com/Gabendi/szoftverarch/blob/main/docs/diagrams/SWARM_USE_CASE.svg)

