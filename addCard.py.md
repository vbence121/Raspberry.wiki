Ez a fájl csupán csak a kártya beolvasásáért és annak az adatbázisba történő illesztésével foglalkozik, projekt működéséhez azonban elengedhetetlen, ezért később az itt definiált függvényeket fel fogjuk később használni (_lásd `main.py` fájl leírása_).

A kód elég egyszerűen kezdődik, az első pár sorban szimplán beimportáljuk a szükséges könyvtárakat, előkészítjük a Raspberry GPIO portjait használatra és készítünk egy RFID típusú objektumot.

```python
from pirc522 import RFID
import RPi.GPIO as GPIO
import mysql.connector

#letrehozunk egy RFID objektumot
rdr = RFID()

GPIO.setwarnings(False)
```

Ezt követően definiáljuk a funkciót amely beolvassa számunkra az olvasóhoz érintett kártya UID kódját, ellenőrzi a hibamentes működést majd az így kapott UID kódot vissza adja a hívó számára.
```python
def getUID():
    toReturn = [0 for x in range(5)]
    while True:
        rdr.wait_for_tag()
        (error, tag_type) = rdr.request()
        if not error:
            (error, uid) = rdr.anticoll()
            if not error:
                return uid;
    rdr.cleanup()
    return toReturn
```
Majd a fájl `main` funkciója következik. Itt a kód létrehozza a kapcsolatot a _mysql_ adatbázissal, beolvassa az előzőleg definiált `getUID` függvény segítségével a kártyát, leellenőrzi hogy a kártya esetleg nincs-e már a parkolt autók között és végül hozzá adja az adatbázishoz.
```python
def main():
    mydb = mysql.connector.connect(host="localhost", user="bence", passwd="benc1e", database="db")
    cursor = mydb.cursor()
    c = getUID()
    sql = "SELECT cardnumber FROM parking WHERE cardnumber = %s"
    sql2 = "INSERT INTO parking (cardnumber) VALUES (%s) "
    val = (str(c[0])+","+str(c[1])+","+str(c[2])+","+str(c[3])+","+str(c[4]))
    print(val)
    cursor.execute(sql,(val,))
    if cursor.fetchone():
        print("Ez a kartya mar a rendszerben van.")
    else:
        print("Kartya hozzaadva.")
        cursor.execute(sql2,(val,))
    mydb.commit()
    cursor.close()
    mydb.close()


if __name__=="__main__":
    main()
```