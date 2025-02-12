Pythonis saab sõnede ja järjestuste (nt listide) puhul kasutada mitmeid funktsioone, et neid manipuleerida. Siin on mõned tähtsamad sõnade ja järjestuste funktsioonid:

Sõnade funktsioonid:

1.  len()
    Tagastab sõna pikkuse (tähtede arv).

sõna = "Tere"
print(len(sõna))  # 4

2. upper()
Muudab kõik tähed suurteks.

sõna = "tere"
print(sõna.upper())  # TERE

3. lower()
Muudab kõik tähed väikesteks.

4. replace()
Asendab sõnes teatud alamtähed teistega.

tekst = "Tere maailm"
print(tekst.replace("maailm", "Python"))  # Väljund: Tere Python

5. split()
Jagab sõne loendiks, kasutades sisestatud eraldajat.

tekst = "Tere, kuidas läheb?"
print(tekst.split(", "))  # Väljund: ['Tere', 'kuidas läheb?']

6. find()
Otsib esimesena esineva alamtähe positsiooni sõnes.

tekst = "Tere maailm"
print(tekst.find("maailm"))  # Väljund: 5

Loendite (järjestuste) funktsioonid:

1. append()
    Lisab uue elemendi loendi lõppu.

loend = [1, 2, 3]
loend.append(4)
print(loend)  # Väljund: [1, 2, 3, 4]

2. extend()
Lisab kõik elemendid teisest loendist olemasolevasse loendisse.

loend1 = [1, 2]
loend2 = [3, 4]
loend1.extend(loend2)
print(loend1)  # Väljund: [1, 2, 3, 4]

3. insert()
Lisab elemendi kindlasse kohta loendis.

loend = [1, 2, 4]
loend.insert(2, 3)  # Lisab 3 positsioonile 2
print(loend)  # Väljund: [1, 2, 3, 4]

4. remove()
Eemaldab esimesena leitud elemendi loendist.

loend = [1, 2, 3, 4]
loend.remove(3)
print(loend)  # Väljund: [1, 2, 4]

5. pop()
Eemaldab ja tagastab loendi viimase elemendi või määratud indeksi elemendi.

loend = [1, 2, 3]
viimane = loend.pop()
print(viimane)  # Väljund: 3
print(loend)    # Väljund: [1, 2]

6. sort()
Sorteerib loendi kohapeal.

loend = [3, 1, 4, 2]
loend.sort()
print(loend)  # Väljund: [1, 2, 3, 4]



