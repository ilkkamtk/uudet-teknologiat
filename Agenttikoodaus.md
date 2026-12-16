# Agenttikoodaus: hyvät käytännöt

**Kerro tarkasti, mitä haluat. Todenna, että sait sen.**

---

## Tämän luennon jälkeen osaat

1. **Antaa agentille oikean kontekstin.** Kirjoitat lyhyen ohjetiedoston ja asetat rajat.
2. **Kirjoittaa suoritettavan speksin.** Kerrot testinä, mitä järjestelmän pitää tehdä.
3. **Edetä pienin, todennetuin askelin.** Yksi skenaario kerrallaan: punainen, vihreä, commit.

---

## Koodin tuottaminen ei ole enää pullonkaula

- **Koodia syntyy enemmän, valmista työtä ei juuri.** Agenttien kanssa koodia tulee 44 % enemmän. Valmiita tehtäviä tulee vain noin 14 % enemmän.
- **Katselmointi on uusi pullonkaula.** PR odottaa ja on katselmoinnissa 56 % pidempään.
- **Puolivalmis ei kelpaa.** 80 % valmis palkanlaskenta on käytännössä 0 % palkanlaskennasta.

**Uusi kysymys: kuinka nopeasti tiedät, että koodi toimii oikein?**

---

## Kolme vaikeaa ongelmaa pysyy

| Ongelma | Tavoite | Miksi AI tekee siitä vaikeamman |
|---|---|---|
| **1. Määrittele** | Kerro tarkasti, mitä haluat. | Prompti on epätarkempi kuin koodi. Agentti voi tulkita sen väärin. |
| **2. Todenna** | Tarkista, että sait sen. | Agentti voi muuttaa enemmän kuin pyysit. Vanha toiminta voi rikkoutua. |
| **3. Etene pienin askelin** | Huomaa virhe ajoissa. | Iso muutos piilottaa tärkeät muutokset kohinaan. |

**AI nopeuttaa koodin kirjoittamista. Työ siirtyy kirjoittamisesta todentamiseen. Nämä kolme ongelmaa jäävät sinulle.**

---

## Hyvä speksi agentille

- **Speksi on agentin konteksti.** Pidä se lyhyenä ja jäsenneltynä.
- **Speksin pitää olla suoritettava.** Speksi, jota ei ajeta, erkaantuu koodista.
- **Ihminen omistaa hyväksymistestit.** Ne ovat totuuden lähde.
- **Aseta selvät rajat.**
- **Yksi tehtävä, yksi skenaario kerrallaan.**

---

# Osa 1: Konteksti

**Mitä agentin tarvitsee tietää projektista?**

---

## Kirjoita agentille ohjetiedosto

Esimerkiksi `AGENTS.md` tai `CLAUDE.md` projektin juuressa. Kuusi aluetta:

| Alue | Sisältö |
|---|---|
| **Komennot** | Miten asennat, ajat, buildaat ja lintaat. |
| **Testaus** | Miten ajat testit, lintterit ja tyyppitarkistuksen. Mitä testataan. |
| **Rakenne** | Missä mikin koodi on. |
| **Koodityyli** | Nimeäminen, muotoilu, kirjastojen tarkat versiot. |
| **Git** | Haarat, commit-viestit, PR:t. |
| **Rajat** | Mitä agentti ei saa tehdä. |

---

## Aseta rajat kolmella tasolla

| ✅ Aina | ❓ Kysy ensin | ❌ Ei koskaan |
|---|---|---|
| Aja testit ennen committia. | Lisää uusi riippuvuus. | Committaa salaisuuksia tai avaimia. |
| Noudata projektin koodityyliä. | Aja tietokantamigraatio. | Muokkaa hyväksymistestejä. |
| Kaikki, minkä `git revert` korjaa. | Julkaise tuotantoon. | Poista dataa. `git push --force`. Lähetä viestejä. |

**Yksisuuntainen vai kaksisuuntainen ovi?** Jos `git revert` ei peru tekoa, agentti kysyy ensin.

Yleisin hyödyllinen raja: älä koskaan committaa salaisuuksia.

---

## Pidä konteksti pienenä ja rajattuna

- **Anna yksi tehtävä kerrallaan.** Monta vaatimusta yhtä aikaa heikentää noudattamista.
- **Anna vain tarvittava osa speksistä.** Iso speksi kuormittaa mallin huomiota.
- **Suunnittele ennen koodia.** Käytä lukutilaa, esimerkiksi Plan Mode. Tarkista suunnitelma. Pyydä pitkä suunnitelma HTML-sivuna, niin luet sen oikeasti.
- **Aloita uusi istunto isolle featurelle.** Vanha keskustelu sotkee uutta tehtävää.

---

# Osa 2: Speksi

**Miten kerrot, mitä haluat, niin että kone voi tarkistaa sen?**

---

## Speksi, jota ei voi ajaa, ei riitä

- **Agentti ei noudata kaikkea.** Ohjeet, templatet ja tarkistuslistat eivät takaa, että agentti noudattaa niitä. Ei markdownina eikä HTML:nä.
- **Mikään ei mene punaiselle.** Agentti voi tehdä väärin. Se ei tiedä sitä eikä kerro sitä.
- **Speksi erkaantuu koodista.** Kun koodi muuttuu, teksti vanhenee. Kukaan ei huomaa sitä.

---

## Kirjoita speksi suoritettavana skenaariona

```gherkin
Given kaupassa on alennuskoodit KEVAT (10 %) ja TALVI (25 %)
And   asiakkaan korissa on 20 euron kirja
When  asiakas käyttää koodia TALVI
Then  korin summa on 15 euroa
```

Muoto on Given–When–Then: lähtötilanne, tapahtuma, odotettu tulos. Tyyliä kutsutaan BDD:ksi (Behavior-Driven Development). Lue lisää: [GivenWhenThen](https://martinfowler.com/bliki/GivenWhenThen.html).

**Speksi ja sen tarkistus ovat sama asia. Kun koodi poikkeaa speksistä, build menee rikki.**

Huomaa, mitä puuttuu:
- ei HTTP:tä
- ei painikkeita
- ei tietokantatauluja
- ei luokkien nimiä

**Kerro MITÄ, älä MITEN.** Speksi, joka kuvaa ratkaisun, on suunnitelma, ei speksi.

**MITEN ei katoa.** Pysyvät valinnat, kuten tietokanta ja kirjastot, kirjoitetaan ohjetiedostoon (`AGENTS.md`). Yhden ominaisuuden toteutus, kuten taulut ja kentät, sovitaan suunnitelmassa ennen koodia (työnkulun vaihe 3).

---

## Mihin speksi kirjoitetaan

```text
projekti/
├── AGENTS.md                        ← ohjetiedosto
├── features/
│   ├── alennuskoodi.feature         ← speksi: sinä kirjoitat
│   └── steps/
│       └── alennuskoodi.steps.ts    ← testikoodi: agentti kirjoittaa
└── src/                             ← toteutus: agentti kirjoittaa
```

- **Speksi** on `.feature`-tiedosto `features/`-kansiossa. Yksi tiedosto per ominaisuus.
- **Step-määrittelyt** kytkevät Given-, When- ja Then-rivit koodiin. Agentti kirjoittaa ne. Sinä luet ne diffistä.
- **Aja speksi** komennolla `npx cucumber-js`. Tulos on punainen tai vihreä.
- **Suojaa speksi.** Kirjoita `AGENTS.md`:hen: "Älä koskaan muokkaa `.feature`-tiedostoja."

---

## Kirjoita testi ennen koodia, ei jälkeen

| ❌ Koodi ensin, testit sitten | ✅ Testi ensin, koodi sitten |
|---|---|
| Agentti kirjoittaa koodin. Sitten se kirjoittaa testit koodista. Testit vahvistavat vain, että koodi tekee sen, mitä se jo tekee. | Sinä määrittelet tavoitteen testinä. Agentti kirjoittaa koodin, joka läpäisee testin. Testi mittaa, saitko sen, mitä halusit. |

**Tavoitteen pitää tulla sinulta, ei koodista.**

---

# Osa 3: Työnkulku

**Miten etenet pienin askelin ja pidät hallinnan?**

---

## Yksi skenaario kerrallaan

```text
1. Kirjoita  →  2. Punainen  →  3. Suunnittele  →  4. Agentti  →  5. Vihreä  →  6. Todista
```

1. **Kirjoita** yksi skenaario.
2. **Punainen:** aja se. Näe sen epäonnistuvan.
3. **Suunnittele:** agentti ehdottaa lukutilassa, miten se toteuttaa skenaarion: tietokannan rakenne, rajapinnat, tiedostot. Sinä korjaat ja hyväksyt suunnitelman.
4. **Agentti:** pyydä agenttia toteuttamaan suunnitelma ja läpäisemään skenaario.
5. **Vihreä:** aja kaikki testit.
6. **Todista:** agentti ajaa sovelluksen ja käyttää sitä kuten käyttäjä. Se näyttää kuvakaappauksen tai komennon tulosteen. Sitten sinä katsot diffin ja committaat.

**Valmis tarkoittaa todistettua, ei agentin sanomaa.**

**Miksi punainen ensin?** Epäonnistuva testi todistaa, että speksi pystyy huomaamaan väärän vastauksen. Testi, joka on aina vihreä, ei todista mitään.

---

## Suojaa hyväksymistestit agentilta

🔒 **Agentit poistavat epäonnistuvia testejä, jotta testit menevät läpi.**

1. Pidä hyväksymistestit paikassa, jota agentti ei voi muokata.
2. Käsittele jokainen testin muutos sopimuksen muutoksena. Ihminen hyväksyy sen.
3. Agentti saa luonnostella testejä. Testi on speksi vasta, kun ihminen hyväksyy sen.

---

## Muuta toistuva korjaus tarkistukseksi

| ❌ Rivi ohjetiedostoon | ✅ Lint-sääntö, tyyppi tai testi |
|---|---|
| "Älä käytä any-tyyppiä." Agentti voi lukea sen ja ohittaa sen. | Lint-sääntö `no-explicit-any`. Build menee punaiselle. |

**Sääntö:** kun korjaat agenttia samasta asiasta toisen kerran, pyydä sitä kirjoittamaan testi tai lint-sääntö.

Riko koodi tarkoituksella. Näe tarkistus punaisena. Sama periaate kuin testissä: punainen ensin.

---

## Pienet askeleet ja koodin lukeminen

**Pidä askeleet pieninä**
- 3 000 riviä epämääräisestä ohjeesta on yksi iso askel.
- Pienestä askeleesta huomaat virheen, kun sen korjaaminen on vielä halpaa.
- Committaa jokaisen skenaarion jälkeen.

**Lue koodia riskin mukaan**
- Suoritettava speksi tekee lukemisesta valinnan, ei pakkoa.
- Lue tarkemmin, kun riski on suuri.
- Lue tarkimmin se, mitä ei voi perua: migraatiot, poistot, julkaisut.
- Älä committaa koodia, jota et osaa selittää.

---

## Mitä hyväksymistestit eivät kata

| Alue | Kysymys |
|---|---|
| **Suorituskyky** | Toimiiko se nopeasti oikealla datalla? |
| **Tietoturva** | Vuotaako se dataa? Onko syötteet tarkistettu? |
| **Arkkitehtuuri** | Pysyykö rakenne selkeänä, kun koodi kasvaa? |
| **Ylläpidettävyys** | Ymmärtääkö joku tämän koodin vuoden päästä? |

**Täydennä**
1. **Deterministiset tarkistukset ensin:** lintterit, tyyppitarkistus, kääntäjä. Mutaatiotestaus löytää testien aukot.
2. **Erillinen arvioija:** tuore konteksti eli uusi sessio tai toinen malli. Agentit arvioivat omaa työtään liian myönteisesti. LLM-katselmointi täydentää tarkistuksia, ei korvaa niitä.
3. **Rajat** ohjetiedostoon, **katselmointi** ihmiselle.

---

## Yhteenveto: neljä kerrosta

| Kerros | Luonne | Sisältö |
|---|---|---|
| **1. Ohjetiedosto** | Pysyvä, lyhyt | Komennot, rakenne, tyyli, rajat. |
| **2. Hyväksymisskenaariot** | Totuuden lähde | Ihmisen omistamat, suoritettavat, agentilta suojatut. |
| **3. Suunnitelma** | Kertakäyttöinen | Yhden featuren muistiinpano. Ei ylläpidetä, joten se ei vanhene. |
| **4. Automaattiset tarkistukset** | Kasvaa jokaisesta korjauksesta | Lint, tyypit, testit, hookit. |

---

## Muista nämä viisi

1. Kirjoita testi, ennen kuin agentti kirjoittaa koodin.
2. Näe testi punaisena, ennen kuin hyväksyt vihreän.
3. Kun korjaat saman virheen toisen kerran, tee siitä testi.
4. Älä anna agentin muokata hyväksymistestejä.
5. Älä committaa koodia, jota et osaa selittää.

---

## Lähteet

- Addy Osmani: *How to write a good spec for AI agents* (2026). <https://addyosmani.com/blog/good-spec/>
- Dave Farley: *I Said This Years Ago: Why Prompting AI Code Fails (And What Works)*. Modern Software Engineering, YouTube, 2026. <https://www.youtube.com/watch?v=EkH_uoybj8k>
- Lauren Tan: *All Code Is Slop (Except Mine)*. AI Engineer CODE 2026 (puhe).
- Anthropic: *Harness design for long-running application development* (2026). <https://www.anthropic.com/engineering/harness-design-long-running-apps>
- Fiona Chen & James Stratton (Harvard): *Artificial Intelligence in the Firm: Bottlenecks in Software Production*. Työpaperi, versio 19.11.2026. <https://fion.ac/jellyfish.pdf>
- GitHub: *How to write a great agents.md: Lessons from over 2,500 repositories* (2025). <https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/>
- Simon Willison: *Not all AI-assisted programming is vibe coding (but vibe coding rocks)* (2025). <https://simonwillison.net/2025/Mar/19/vibe-coding/>
- Kent Beck: "80 % valmis palkanlaskenta on 0 % palkanlaskennasta"; havainnot agenteista, jotka poistavat testejä. Farleyn videon mukaan.
- Emily Bache: havainnot agenteista, jotka poistavat testejä. Farleyn videon mukaan.
- Martin Fowler: *GivenWhenThen*. <https://martinfowler.com/bliki/GivenWhenThen.html>
- Thariq Shihipar: *Using Claude Code: The unreasonable effectiveness of HTML* (2026). <https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/>
