# Agenttikoodausharjoitus: äänestyssovellus eleillä ja kasvontunnistuksella

Tee Taurilla työpöytäsovellus, jolla äänestetään kameran edessä:

- **Peukku ylös** on positiivinen ääni.
- **Peukku alas** on negatiivinen ääni.
- **Etusormi ylös** tallentaa äänen.
- **Kasvontunnistus** varmistaa, että sama henkilö voi äänestää vain kerran.

Tee sovellus agentin kanssa ja noudata [Agenttikoodaus](Agenttikoodaus.md)-luennon työnkulkua. Harjoituksessa arvioidaan, miten ohjasit ja todensit agentin työtä, eikä pelkästään valmista sovellusta.

---

## Tavoite

Harjoituksen jälkeen osaat:

1. Kirjoittaa ohjetiedoston ja käyttäjätarinat oikeaan projektiin.
2. Viedä tarinan agentin kanssa testeistä toteutukseen ja todistaa, että se toimii.
3. Erottaa koodin, jota voi testata automaattisesti, koodista, joka pitää todentaa käsin.

---

## Sovelluksen kulku

```text
Etusivu  →  Kasvontunnistus  →  Äänestys eleellä  →  Vahvistus  →  takaisin kasvontunnistukseen
```

1. **Etusivu** näyttää tulokset sekä painikkeet "Aloita äänestys" ja "Nollaa".
2. **Kasvontunnistus** tunnistaa kamerakuvasta kasvot. Uudet kasvot pääsevät äänestämään. Tutut kasvot eivät pääse.
3. **Äänestys eleellä:** peukku ylös tai alas valitsee äänen, ja etusormi ylös tallentaa sen.
4. **Vahvistus** näyttää tallennetun äänen hetken. Sen jälkeen sovellus palaa odottamaan seuraavaa äänestäjää.

---

## Tekniikka

Kirjoita nämä ohjetiedoston (`AGENTS.md`) Tekniikka-kohtaan. Ne ovat pysyvät MITEN-päätökset.

| Osa | Valinta |
|---|---|
| Sovelluskehys | [Tauri 2](tauri.md) |
| Käyttöliittymä | React, TypeScript, Vite |
| Eleiden tunnistus | MediaPipe Gesture Recognizer ([Local AI](mediapipe.md)) |
| Kasvontunnistus | face-api.js ([Local AI](mediapipe.md#face-detection-with-face-apijs)) |
| Tallennus | Paikallinen tietokanta, esimerkiksi LokiJS |
| Testit | Vitest |

**Sovelluksen pitää toimia ilman verkkoyhteyttä.** Mallitiedostot ja MediaPipen WASM-tiedostot ladataan projektin omasta `public/`-kansiosta, ei CDN:stä.

---

## Käyttäjätarinat

Kirjoita tarinat itse tiedostoon `docs/kayttajatarinat.md`. Tarinat ovat sinun, eikä agentti saa muokata niitä.

**Runko:**

```markdown
**Tarina [numero]: [ominaisuuden nimi]**

**[Rooli]na** haluan [tehdä jotain], **jotta** [saavutan hyödyn].

**Hyväksymiskriteerit:**
- Kun [tilanne], sovellus [tekee jotain].
- Kun [virhetilanne], sovellus [estää jotain] ja näyttää ohjeen: "[ohjeteksti]".
```

**Ohjeita:**

1. **Kirjoita vähintään neljä tarinaa.** Sovelluksen kulku yllä auttaa löytämään ne.
2. **Mieti, kuka käyttää sovellusta.** Sovelluksella on ainakin kaksi roolia: äänestäjä ja ylläpitäjä.
3. **Kirjoita jokaiseen tarinaan 2–4 kriteeriä.** Jokaisesta kriteeristä tulee yksi testi tai käsin tehtävä tarkistus.
4. **Kirjoita myös virhetilanteet.** Mitä tapahtuu, kun kasvot ovat jo tietokannassa? Entä kun käyttäjä yrittää tallentaa ennen kuin on valinnut äänen?
5. **Mieti peruuttamattomat toiminnot.** Jos jokin poistaa dataa, millainen kriteeri suojaa vahingolta?
6. **Kerro MITÄ, älä MITEN.** Kirjoita, mitä käyttäjä näkee ja kokee. Älä kirjoita komponenttien, funktioiden tai tietokantataulujen nimiä.

**Tarkista ennen kuin jatkat:**
- Voiko jokaisen kriteerin todentaa? Jos et keksi, miten sen tarkistaisi, kriteeri on liian epämääräinen.
- Onko jokaisessa tarinassa "jotta"-osa? Se kertoo, miksi ominaisuus on olemassa.

---

## Erota päätökset kamerasta

Kameraa ja tunnistusmalleja on vaikea testata automaattisesti. Sovelluksen päätökset eivät kuitenkaan tarvitse kameraa. **Pyydä agenttia kirjoittamaan päätökset puhtaina funktioina, joille annetaan syöte ja jotka palauttavat tuloksen.** Silloin ne voi testata Vitestillä.

| Päätös | Esimerkki funktiosta | Miten todennetaan |
|---|---|---|
| Ovatko kasvot uudet? | `onUudetKasvot(etaisyys, kynnys)` | Vitest |
| Mitä ele tekee nykyisessä tilassa? | `seuraavaTila(tila, ele)` | Vitest |
| Paljonko ääniä on? | `laskeTulokset(aanet)` | Vitest |
| Tunnistaako malli peukun ja etusormen? | (kamera ja malli) | Käsin, Todista-vaiheessa |
| Tunnistaako malli saman henkilön uudelleen? | (kamera ja malli) | Käsin, Todista-vaiheessa |

Funktioiden nimet ovat esimerkkejä. Päätä nimet itse suunnitteluvaiheessa.

---

## Työvaiheet

1. **Luo projekti:** `npm create tauri-app@latest` (React, TypeScript). Lisää Vitest.
2. **Kirjoita `AGENTS.md`:** komennot, testaus, tekniikka, rakenne, koodityyli, Git ja rajat. Pidä se alle 200 rivin.
3. **Kirjoita tarinat** tiedostoon `docs/kayttajatarinat.md`.
4. **Suojaa tarinat ja testit** agentin asetuksissa. Katso Agenttikoodaus-luennon kalvo "Suojaa tarinat ja testit agentin asetuksissa".
5. **Tee yksi tarina kerrallaan:**
   1. Agentti luonnostelee testit. Sinä hyväksyt ne ja näet ne punaisina.
   2. Agentti ehdottaa suunnitelman. Sinä hyväksyt sen.
   3. Agentti toteuttaa. Kaikki testit ovat vihreitä.
   4. **Todista:** käynnistä sovellus (`npm run tauri dev`) ja kokeile tarinaa kameran edessä. Katso diff ja committaa.
6. **Kun korjaat agenttia samasta asiasta toisen kerran,** tee korjauksesta testi tai lint-sääntö.

**Kamera on sinun vastuullasi.** Agentti ei näe kamerakuvaa eikä pysty kokeilemaan eleitä. Todista-vaihe on tässä harjoituksessa käsityötä.

---

## Huomioita

- **macOS:** sovellus tarvitsee kameran käyttöluvan. Lisää `src-tauri/Info.plist`-tiedostoon avain `NSCameraUsageDescription`.
- **Kynnysarvo:** face-api.js palauttaa kasvojen välisen etäisyyden. Mitä pienempi etäisyys, sitä todennäköisemmin kyse on samasta henkilöstä. Sopiva kynnys löytyy kokeilemalla. Kirjaa valitsemasi arvo ja perustelu `AGENTS.md`:hen.
- **Kasvotunnisteet ovat biometrisiä henkilötietoja.** Säilytä ne vain paikallisesti ja nollaa ne äänestyksen jälkeen. Älä committaa tietokantatiedostoa.

---

## Palautus

Palauta linkki Git-repoon. Repossa pitää olla:

1. `AGENTS.md`
2. `docs/kayttajatarinat.md`
3. Testit, jotka menevät läpi
4. Commit-historia, josta näkyy, että tarinat tehtiin yksi kerrallaan
5. `RAPORTTI.md`, enintään yksi sivu:
   - Missä agentti onnistui ilman korjauksia?
   - Missä jouduit korjaamaan sitä? Mikä korjaus muuttui testiksi tai lint-säännöksi?
   - Mitä et pystynyt testaamaan automaattisesti, ja miten todensit sen?

---

## Vertailukohta

Esimerkkiratkaisu: <https://github.com/ilkkamtk/tauri-labra-26>

Esimerkki on koodattu käsin, ei agentilla. Katso sitä vasta, kun oma versiosi toimii. Vertaa sitten:

- Miten agentin tekemä rakenne eroaa käsin tehdystä?
- Kumpi on helpompi testata?

Esimerkki ei ole täydellinen. Etsi siitä kohdat, joita omat kriteerisi kattavat mutta esimerkki ei.
