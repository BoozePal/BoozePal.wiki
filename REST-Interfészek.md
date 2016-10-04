# REST szolgáltatások elérhetősége és funkciója

## Regisztráció
Elérhetőség: POST /rest/user/registration
Felhasználó megadja az adatait.
Bejövő adatok:felhasználónév, jelszó, email.
Válasz: OK / NEM OK

## Bejelentkezés
Elérhetőség: POST /rest/user/login
Felhasználó megadja az adatiat.
Bejövő adatok: felhasználónév, jelszó
Válasz: Sikeres authentikáció után a felhasználó entitása, sikertelennél üres felhasználó.

## Adat módosítás
Elérhetőség: POST /rest/user/modify
Felhasználó megadja a módosított adatokat.
Bejövő adatok: felhasználó adatai
Válasz: OK / NEM OK

## Cimbora keresés
Elérhetőség: POST /rest/user/pal
Felhasználó a megnyitja a "Cimbora lapot" és ott megnyom egy gombot amire megjelenítődik a közeleben lévő cimborák.
Bejövő adatok: Felhasználó id, GPS koordináták.
Válasz: Közelben lévő felhasználók listája.
