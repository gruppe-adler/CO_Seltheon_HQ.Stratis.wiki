Die missionsübergreifende Persistenz wird von [grad-persistence](https://github.com/gruppe-adler/grad-persistence) sicher gestellt.

## Spieler
Spieler werden beim Einloggen automatisch geladen und beim Ausloggen automatisch und bei Missionsende **manuell** vom Missionsadmin gespeichert.

Gespeichert wird:
* Equipment
* Geld
* [Fortifications](https://github.com/gruppe-adler/grad-fortifications) im virtuellen Inventar

Nicht gespeichert wird:
* Position
* Gesundheitszustand

## Mission
Missionsobjekte werden bei Missionstart automatisch geladen und bei Missionsende **manuell** gespeichert.

Gespeichert wird:
* statische Objekte, inklusive Schaden
* Fahrzeuge, inklusive Schaden und Inventar
* Container, inklusive Inventar

Nicht gespeichert wird:
* KI Einheiten
