# Agenttikoodaus: hyvät käytännöt

**Kerro tarkasti, mitä haluat. Todenna, että sait sen.**

Lähteet: Addy Osmani, *How to write a good spec for AI agents* (2026) · Dave Farley, *Modern Software Engineering* (2026)

---

## Tämän luennon jälkeen osaat

1. **Antaa agentille oikean kontekstin.** Kirjoitat lyhyen ohjetiedoston ja asetat rajat.
2. **Kirjoittaa suoritettavan speksin.** Kerrot testinä, mitä järjestelmän pitää tehdä.
3. **Edetä pienin, todennetuin askelin.** Yksi skenaario kerrallaan: punainen, vihreä, commit.

---

## Koodin tuottaminen ei ole enää pullonkaula

- **Koodia syntyy enemmän, valmista työtä ei juuri.** Agenttien kanssa koodia tulee 44 % enemmän. Valmiita tehtäviä tulee vain noin 14 % enemmän. (Harvard, Chen & Stratton 2026, 655 yritystä)
- **Katselmointi on uusi pullonkaula.** PR odottaa ja on katselmoinnissa 56 % pidempään.
- **Puolivalmis ei kelpaa.** 80 % valmis palkanlaskenta on käytännössä 0 % palkanlaskennasta (Kent Beck).

**Uusi kysymys: kuinka nopeasti tiedät, että koodi toimii oikein?**

---

## Kolme vaikeaa ongelmaa pysyvät

| Ongelma | Tavoite | Miksi AI tekee siitä vaikeamman |
|---|---|---|
| **1. Määrittele** | Kerro tarkasti, mitä haluat. | Prompti on epätarkempi kuin koodi. Agentti voi tulkita sen väärin. |
| **2. Todenna** | Tarkista, että sait sen. | Agentti voi muuttaa enemmän kuin pyysit. Vanha toiminta voi rikkoutua. |
| **3. Etene pienin askelin** | Huomaa virhe ajoissa. | Iso muutos piilottaa tärkeät muutokset kohinaan. |

**AI muuttaa vain yhtä asiaa: koodin tuottamisen hintaa. Nämä kolme ongelmaa jäävät sinulle.**

---

## Kaksi lähdettä, kaksi näkökulmaa

**Addy Osmani**
- Speksi on agentin konteksti.
- Pidä speksi lyhyenä ja jäsenneltynä.
- Anna yksi tehtävä kerrallaan.
- Aseta selvät rajat.

**Dave Farley**
- Speksin pitää olla suoritettava.
- Markdown-speksi erkaantuu koodista.
- Ihminen omistaa hyväksymistestit.
- Yksi skenaario kerrallaan.

**Käytämme molempia: Osmani kertoo, mitä agentti tarvitsee. Farley kertoo, mikä on totuuden lähde.**

---

# Osa 1: Konteksti

**Mitä agentti tarvitsee tietää projektista?**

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
| Noudata projektin koodityyliä. | Tietokantamigraatio. | Muokkaa hyväksymistestejä. |
| Kaikki, minkä `git revert` korjaa. | Tuotantojulkaisu. | Poista dataa. `git push --force`. Lähetä viestejä. |

**Yksisuuntainen vai kaksisuuntainen ovi?** Jos `git revert` ei peru tekoa, agentti kysyy ensin.

GitHubin analyysissä yleisin hyödyllinen raja oli: älä koskaan committaa salaisuuksia.

---

## Pidä konteksti pienenä ja rajattuna

- **Anna yksi tehtävä kerrallaan.** Monta vaatimusta yhtä aikaa heikentää noudattamista.
- **Anna vain tarvittava osa speksistä.** Iso speksi kuormittaa mallin huomiota.
- **Suunnittele ennen koodia.** Käytä lukutilaa, esimerkiksi Plan Mode. Tarkista suunnitelma.
- **Aloita uusi istunto isolle featurelle.** Vanha keskustelu sotkee uutta tehtävää.

---

# Osa 2: Speksi

**Miten kerrot, mitä haluat, niin että kone voi tarkistaa sen?**

---

## Pelkkä markdown-speksi ei riitä

- **Agentti ei noudata kaikkea.** Ohjeet, templatet ja tarkistuslistat eivät takaa, että agentti noudattaa niitä.
- **Mikään ei mene punaiselle.** Agentti voi tehdä väärin. Se ei tiedä sitä, eikä kerro sitä.
- **Speksi erkaantuu koodista.** Kun koodi muuttuu, teksti vanhenee. Kukaan ei huomaa sitä.

> *Proosaspeksi on prompti, jossa on enemmän sanoja.*
> — Farleyn tiivistys Spec Kit -kokeiluista (Adzic, Böckeler, Eberhardt)

---

## Kirjoita speksi suoritettavana skenaariona

```gherkin
Given asiakkaan korissa on kirja
When  asiakas käyttää alennuskoodia SUMMER
Then  korin summa pienenee 10 %
```

**Speksi ja sen tarkistus ovat sama asia. Kun koodi poikkeaa speksistä, build menee rikki.**

Huomaa, mitä puuttuu:
- ei HTTP:tä
- ei painikkeita
- ei tietokantatauluja
- ei luokkien nimiä

**Kerro MITÄ, älä MITEN.** Speksi, joka kuvaa ratkaisun, on suunnitelma, ei speksi.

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
1. Kirjoita  →  2. Punainen  →  3. Agentti  →  4. Vihreä  →  5. Todista
```

1. **Kirjoita** yksi skenaario.
2. **Punainen:** aja se. Näe sen epäonnistuvan.
3. **Agentti:** pyydä agenttia läpäisemään se.
4. **Vihreä:** aja kaikki testit.
5. **Todista:** agentti ajaa sovelluksen ja käyttää sitä kuten käyttäjä. Se näyttää kuvakaappauksen tai komennon tulosteen. Sitten sinä katsot diffin ja committaat.

**Valmis tarkoittaa todistettua, ei agentin sanomaa.**

**Miksi punainen ensin?** Epäonnistuva testi todistaa, että speksi pystyy huomaamaan väärän vastauksen. Testi, joka on aina vihreä, ei todista mitään.

---

## Suojaa hyväksymistestit agentilta

🔒 **Agentit poistavat epäonnistuvia testejä, jotta testit menevät läpi.**
Kent Beck ja Emily Bache ovat havainneet saman ongelman.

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

Lähde: Lauren Tan, *All Code Is Slop (Except Mine)*, AI Engineer CODE 2026.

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
- Älä committaa koodia, jota et osaa selittää (Simon Willison).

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
2. **Erillinen arvioija:** tuore konteksti, eli uusi sessio tai toinen malli. Agentit arvioivat omaa työtään liian myönteisesti (Anthropic 2026). LLM-katselmointi täydentää tarkistuksia, ei korvaa niitä.
3. **Rajat** ohjetiedostoon, **katselmointi** ihmiselle.

---

## Yhteenveto: neljä kerrosta

| Kerros | Luonne | Sisältö |
|---|---|---|
| **1. Ohjetiedosto** | Pysyvä, lyhyt | Komennot, rakenne, tyyli, rajat. (Osmani) |
| **2. Hyväksymisskenaariot** | Totuuden lähde | Ihmisen omistamat, suoritettavat, agentilta suojatut. (Farley) |
| **3. Suunnitelma** | Kertakäyttöinen | Yhden featuren muistiinpano. Ei ylläpidetä, joten se ei vanhene. |
| **4. Automaattiset tarkistukset** | Kasvaa jokaisesta korjauksesta | Lint, tyypit, testit, hookit. |

---

## Muista nämä viisi

1. Kirjoita testi ennen kuin agentti kirjoittaa koodin.
2. Näe testi punaisena ennen kuin hyväksyt vihreän.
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
