# Fejélesztői dokumentáció
A projekt célja egy "okos parkólo rendszer fejlesztése volt, melyet a _Mikroelektromechanikai rendszerek_ (GKNB_INTM020) órára készítettünk. Az elsődleges cél egy egyszerű, könyen menedzselhető és távolról ellenőrizhető parkoló rendszer fejlesztése volt, mely felhasználható lenne akár üzleti, egyetemi vagy lakossági körökben is.

A dokumentáció következő soraiban végigmegyünk a mellékelt fájlok főbb részein és megpróbálunk fényt deríteni a kód belső működésére, algoritmusaira. Továbbá kitérünk az általunk definiált pin kiosztásra is (mely sok esetben akár változtatható a kód módosításával).

### Mindenek előtt a projekt a létrehozásához a következő python library-k használtuk fel, ezek hiányában a kód (módosítások nélkül) nem biztosít sikeres működést:
- [pirc522](https://github.com/ondyraso/pi-rc522): egy python library a Raspberry és a rc522 rfid olvasó közötti kommunikációhoz
- [tweepy](https://github.com/tweep/tweepy): python library a Twitter szerverekhez való autentikációhoz és a tweet-ek küldéséhez
- MySqlConnector: az adatbázissal való kommunikációra szolgál

A különböző fájlok magyarázatáért, leírásáért kattintson az oldalsó sávon a fájl nevére vagy keresse ki a következő listából:
* [main.py](https://github.com/vbence121/Raspberry/wiki/main.py)
* [addCard.py](https://github.com/vbence121/Raspberry/wiki/addCard.py)
* [removeCard.py](https://github.com/vbence121/Raspberry/wiki/removeCard.py)
* [/html](https://github.com/vbence121/Raspberry/wiki/html) (mappa mely tartalmazza az összes távoli menedzseléshez szükséges fájlt)
* [pinout](https://github.com/vbence121/Raspberry/wiki/_Sidebar/pinout)
