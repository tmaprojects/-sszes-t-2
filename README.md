# Munkakövető

Magyar nyelvű, iPhone-ra optimalizált offline webapp. Az adatokat a készülék böngészőjében tárolja; nincs felhasználói fiók és nincs szerveroldali adatbázis.

## GitHub Pages telepítése

1. Töltsd fel a projekt fájljait egy GitHub-repozitóriumba.
2. A GitHubon a **Settings → Pages** résznél válaszd a **Deploy from a branch** lehetőséget, majd a `main` ágat és a gyökérmappát.
3. Nyisd meg a GitHub Pages által adott webcímet iPhone-on, majd a Safari **Megosztás → Főképernyőhöz adás** menüponttal telepítsd.
4. Az első megnyitás után a felület internet nélkül is elérhető. A biztonsági mentést időnként töltsd le a lefelé nyíl gombbal, és őrizd meg a Fájlok között vagy iCloud Drive-ban.

## Adatok és hónapzárás

- Az üzletek, munkák, óradíj és hónapzárások az eszközön maradnak a böngésző helyi tárhelyén.
- Minden munka eltárolja a rögzítéskor érvényes óradíjat, így a későbbi óradíjváltozás nem írja át a korábbi munkák díját.
- Hónapot kézzel lehet lezárni; a lezárt hónap megőrzi az összesített pillanatképet, és visszanyitható további rögzítéshez.
- A JSON biztonsági mentés az alkalmazás Beállítások részében visszaállítható.

Az alkalmazás iPhone-on történő használatához GitHub Pages-es, HTTPS-en elérhető webcím szükséges. Az adatok nem szinkronizálódnak automatikusan más eszközökre.
