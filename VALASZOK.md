# 1. Mi a különbség a User és a Customer tábla között?
A User tábla a boltot kezelő dolgozókat/adminokat tárolja, akiknek van jelszavuk ('password') és jogosultságuk ('role'). A Customer tábla a vásárlók elérhetőségeit és szállítási adatait tárolja, nekik nincs jelszavuk.

# 2. Miért kell a User modellnek defaultScope, és miért nem kell a Customernek?
A User táblában van érzékeny jelszó ('password'), amit a 'defaultScope' elrejt a lekérdezésekből (csak belépéskor kérjük le a 'withPassword' scope-pal). A Customer táblában nincs jelszó, így ott nincs rá szükség.

# 3. Mi történik, ha kitörlöd a MYSQL_HOST sort a .env-ből? Próbáld ki!
Kipróbáltam: hibátlanul lefut a program, mert a 'src/config/index.js' fájlban megadott 'localhost' alapértelmezett értéket használja helyette.

# 4. Miért nem duplikál a seed, ha kétszer futtatod?
Mert a 'findOrCreate' metódus beszúrás előtt ellenőrzi, hogy létezik-e már az adott rekord ('email' vagy 'name' alapján), és ha igen, nem hoz létre újat.