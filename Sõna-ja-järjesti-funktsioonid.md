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




