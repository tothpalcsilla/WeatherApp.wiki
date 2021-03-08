# Időjárás jelentés

Egy adott hely aktuális időjárása az alábbi API-val kérdezhető le: https://www.weatherapi.com/
Az api hozzáféréshez egy API Key-re van szükség, ehhez egy ingyenes regisztrációt követően lehet hozzájutni.

### Feladat
Egy android alkalmazás elkészítése KOTLIN nyelven, amely ennek az API-nak a segítségével, lekérdezi és megjeleníti az aktuális hely pillanatnyi időjárását. (hőmérséklet, szél adatok, leírás, ikon)

### Funkciók
* A működéshez szükséges API keyt, az első indításkor kérdezze meg.
* Az API keyt tároljuk. Ha már van beállítva, akkor indításkor nem kell újra megkérdezni.
* Az API felé a helyet geo koordinátákkal adjuk át, amit a készülék GPS adataiból határozzunk meg.
* A készüléken beállított nyelvet adjuk át. (a rövid szöveges leírás ezen a nyelven fog érkezni)
* Jelezzük ki a hőmérsékletet, szélerősséget, szélirányt és a rövid leírást. Valamint az api által visszaadott hely (település, város) nevét.
* Az API tól kapunk időjárás piktogramot is, ezt is jelezzük ki a képernyőn.

### Menüpontok
* API key beállítása
* Frissítés (adatok újra lekérdezése)
* Kilépés
