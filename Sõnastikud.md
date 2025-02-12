Pythonis on sõnastikud (inglise keeles "dictionaries") andmestruktuurid, mis salvestavad andmeid paaridena, kus iga väärtus on seotud võtmega. Sõnastikud võimaldavad kiiret andmete otsimist, lisamist ja muutmist.

Sõnastiku määratlus

Sõnastiku loomiseks kasutatakse järgmisi süntakse:

sõnastik = {key1: value1, key2: value2, key3: value3}

  *  key1, key2 jne – sõnastiku võtmed. Need võivad olla stringid, numbrid või muud andmetüübid, kuid nad peavad olema hashitavad (näiteks ei saa nimeks kasutada loendit).
  *  value1, value2 jne – vastavad väärtused, mis võivad olla mis tahes andmetüübid.

Näiteid:

1. Sõnastiku loomine ja andmete kuvamine

#Sõnastik, kus võtmed on stringid ja väärtused on numbrid
isik = {"nimi": "John", "vanus": 25, "linn": "Tallinn"}

print(isik)  # Väljund: {'nimi': 'John', 'vanus': 25, 'linn': 'Tallinn'}

2. Väärtuse otsimine sõnastikust

Väärtusele pääseb juurde, kasutades võtmeid:

print(isik["nimi"])  # Väljund: John
print(isik["vanus"])  # Väljund: 25

Kui võtmekohal pole väärtust, tekib KeyError. Selle vältimiseks saab kasutada meetodit get(), mis tagastab None, kui võti puudub:

print(isik.get("linn"))  # Väljund: Tallinn
print(isik.get("riik"))  # Väljund: None

3. Väärtuste muutmine

Sõnastikus saab väärtusi muuta, määrates võtme kaudu uue väärtuse:

isik["vanus"] = 26  # Muudame vanuse väärtuse
print(isik)  # Väljund: {'nimi': 'John', 'vanus': 26, 'linn': 'Tallinn'}

Sõnastikud on väga võimsad andmestruktuurid, mis võimaldavad andmeid salvestada võtme ja väärtuse paaridena, pakkudes kiiret otsingut, lisamist ja eemaldamist. Need on kasulikud näiteks, kui soovid seostada mingit teavet (nt isiku nime ja vanuse).