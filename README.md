# webshop-api

# Telepítés és indítás
1. Függőségek telepítése: `npm install`, csomagok: `npm i express dotenv sequelize mysql2 bcrypt`
2. Másold le a `.env.example` fájlt `.env` néven, és töltsd ki az adatbázis-kapcsolat adatait.
3. Hozd létre a `webshop_api` adatbázist phpMyAdminban (vagy futtasd le az `sql/create-db.sql` fájlt).
4. Táblák létrehozása: `npm run db:sync`
5. Adatok feltöltése: `npm run db:seed`
6. Szerver indítása fejlesztői módban: `npm run dev`
