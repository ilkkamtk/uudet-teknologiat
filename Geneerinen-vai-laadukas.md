# Geneerinen vai laadukas: mitä agentti osaa ja mitä ei

**Agentti tuottaa tavanomaisen ratkaisun. Jos tarvitset muuta, sano se ja mittaa se.**

---

## Tämän luennon jälkeen osaat

1. **Selittää, miksi agentin koodi on tavanomaista.** Tiedät, miten koodausmalli oppii.
2. **Tunnistaa, missä agentti on heikko.** Tiedät, milloin valvontaa tarvitaan enemmän.
3. **Nostaa agentin tuottaman koodin laatua.** Annat kontekstin, esimerkit ja mitattavat vaatimukset.

---

## Miten koodausmalli oppii

| Vaihe | Mitä tapahtuu | Seuraus |
|---|---|---|
| **Esikoulutus** | Malli lukee valtavan määrän koodia ja tekstiä internetistä. | Se oppii, millaista tavallinen koodi on. |
| **Jälkikoulutus** | Mallia palkitaan ratkaisuista, jotka läpäisevät tarkistuksen, esimerkiksi testit. | Se oppii tuottamaan toimivaa koodia. |

**Tulos ei ole internetin keskiarvo.** Se on pätevää ja tavanomaista koodia.

Mallien tarkkoja koulutustietoja ei julkaista. Periaate on silti sama useimmissa koodausmalleissa.

---

## Malli hakeutuu tyypilliseen

- **Ilman ohjausta agentti valitsee yleisimmän ratkaisun.** Sitä se on nähnyt eniten.
- **Todisteita on helppo löytää:**
  - Anthropic julkaisi frontend-design-skillin, koska agentin oletusulkoasu näyttää mallipohjalta.
  - Chrome julkaisi Modern Web Guidancen, koska agentit käyttävät vanhoja web-ratkaisuja uusien sijaan.
- **Tavanomainen ei ole sama kuin huono.** Useimmiten tavanomainen on oikea valinta. Seuraava ihminen ymmärtää sen ja osaa ylläpitää sitä.

**Ongelma syntyy, kun tehtävä vaatii muuta kuin tavanomaista, eikä kukaan kerro sitä agentille.**

---

## Missä agentti on vahva, missä heikko

| Vahva | Heikko |
|---|---|
| Tavalliset CRUD-toiminnot | Suorituskykykriittinen koodi |
| Testien kirjoittaminen | Rinnakkaisuus ja ajoitusongelmat |
| Refaktorointi | Tietoturva |
| Tunnetut kirjastot ja kehykset | Harvinaiset alustat ja kirjastot |
| Toistuva rutiinikoodi | Uudet rajapinnat, jotka julkaistiin mallin koulutuksen jälkeen |
| Virheilmoitusten selittäminen | Projektin oma, epätavallinen arkkitehtuuri |

**Heikoista alueista on vähän koulutusdataa. Virhe näyttää silti oikealta.**

---

## Heikolla alueella virhe näyttää oikealta

- **Koodi kääntyy ja testit menevät läpi.** Testit eivät mittaa nopeutta, rinnakkaisuutta tai tietoturvaa, ellei niitä ole kirjoitettu mittaamaan.
- **Agentti sanoo, että työ on valmis.** Se ei tiedä, mitä se ei tiedä.
- **Ratkaisu on tuttu.** Se on yleisin ratkaisu, joten se näyttää järkevältä myös sinusta.

**Työ on valmis vasta, kun se on todistettu. Agentin sana ei riitä.**

---

## Tunne ei ole mittaus

**METR:n koe (2025):** 16 kokenutta avoimen lähdekoodin kehittäjää, 246 oikeaa tehtävää omissa, laajoissa projekteissaan.

| Kehittäjien ennuste | Kehittäjien tunne jälkeenpäin | Mitattu tulos |
|---|---|---|
| 24 % nopeampi | 20 % nopeampi | **19 % hitaampi** |

- Työkaluina olivat vuoden 2025 alun työkalut, pääosin Cursor ja Claude 3.5/3.7 Sonnet.
- **Tulos on vanhentunut.** METR:n mukaan työkalut ovat parantuneet, mutta uudempi data ei luotettavasti kerro, kuinka paljon.

**Mikä pätee yhä:** kehittäjät arvioivat oman hyötynsä väärin. Mittaa, älä arvaa.

---

## Miten laatua nostetaan

| Mitä tarvitset | Keino |
|---|---|
| Projektin oma tyyli | Esimerkkikoodi ja ohjetiedosto |
| Ajantasainen web-alusta | Skill, esim. Modern Web Guidance |
| Nopeus | Suorituskykytesti, jossa on raja-arvo |
| Tietoturva | Lint-säännöt ja erillinen arvioija |
| Oma arkkitehtuuri | Suunnitelma, jonka hyväksyt ennen koodia |

**Kaikki keinot tekevät saman asian: ne siirtävät agentin pois oletusratkaisusta.**

---

## Anna esimerkki, älä kuvausta

- **Kuvaus (huono):** "Tee rajapinta projektin tyyliin."
  - Agentti arvaa, mitä "projektin tyyli" tarkoittaa.
- **Esimerkki (hyvä):** "Tee tuotteiden rajapinta samalla tavalla kuin `src/api/asiakkaat.ts`."
  - Agentti näkee virheenkäsittelyn, nimeämisen ja rakenteen.

**Yksi hyvä esimerkki projektista ohjaa enemmän kuin sivu ohjeita.**

---

## Tee laatuvaatimuksesta mitattava

"Koodin pitää olla nopeaa" on toive. Testi on vaatimus.

```ts
test('haku 100 000 tuotteesta kestää alle 50 ms', () => {
  const tuotteet = luoTuotteita(100_000);

  const alku = performance.now();
  hae(tuotteet, 'kirja');
  const kesto = performance.now() - alku;

  expect(kesto).toBeLessThan(50);
});
```

- **Nyt agentti ei voi palauttaa hidasta ratkaisua vihreänä.**
- **Aikamittaukset heiluvat.** Jätä raja-arvoon reilu marginaali ja aja testi aina samassa ympäristössä.

---

## Valvo riskin ja harvinaisuuden mukaan

| | Tavanomainen tehtävä | Harvinainen tai vaativa tehtävä |
|---|---|---|
| **Pieni riski** | Testit ja nopea diffin silmäily. | Testit ja koodin lukeminen. |
| **Suuri riski** | Testit ja tarkka koodin lukeminen. | Mitattavat vaatimukset, erillinen arvioija ja tarkka lukeminen. Harkitse, kirjoitatko kriittisen osan itse. |

Suuri riski tarkoittaa esimerkiksi rahaa, henkilötietoja, tietoturvaa tai toimia, joita ei voi perua.

---

## Milloin koodaat itse

1. **Et osaa kuvata tavoitetta.** Jos et osaa kirjoittaa speksiä, agentti ei voi osua siihen.
2. **Et pysty tarkistamaan tulosta.** Jos et ymmärrä koodia, et voi hyväksyä sitä.
3. **Opit uutta tai pidät taitoa yllä.** Jokainen kehittäjä tarvitsee taidon arvioida agentin koodia. Taito syntyy ja pysyy vain kirjoittamalla koodia itse.

**Älä committaa koodia, jota et osaa selittää.**

---

## Harjoitus: sama tehtävä kahdesti

1. **Ilman ohjausta:** pyydä agenttia tekemään tuotehaku 100 000 tuotteelle. Älä anna muita ohjeita.
2. **Ohjauksen kanssa:** tee sama uudessa istunnossa. Anna nyt:
   - esimerkkitiedosto projektista
   - hyväksymiskriteerit
   - suorituskykytesti, jossa on raja-arvo
3. **Vertaa:** kumpi on nopeampi? Kumpi noudattaa projektin tyyliä? Kummassa on enemmän virheitä?
4. **Kirjaa:** mikä ohje muutti tulosta eniten?

---

## Muista nämä

1. Agentti tuottaa tavanomaisen ratkaisun. Useimmiten se on hyvä asia.
2. Heikolla alueella virhe näyttää oikealta. Valvo silloin tarkemmin.
3. Anna esimerkki projektista, älä pelkkää kuvausta.
4. Tee laatuvaatimuksesta testi.
5. Mittaa hyöty, älä arvaa sitä.

---

## Lisätietoja

- METR: *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity* (2025). <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>
- Becker, Rush, Barnes, Rein: tutkimusartikkeli (arXiv). <https://arxiv.org/abs/2507.09089>
- METR: *We are Changing our Developer Productivity Experiment Design* (2026). <https://metr.org/blog/2026-02-24-uplift-update/>
- Anthropic: *frontend-design* (Agent Skill). <https://github.com/anthropics/skills/tree/main/skills/frontend-design>
- Google Chrome: *Modern Web Guidance*. <https://developer.chrome.com/docs/modern-web-guidance>
- [Agenttikoodaus: hyvät käytännöt](Agenttikoodaus.md)
- [Agentin laajentaminen](Agentin-laajentaminen.md)
