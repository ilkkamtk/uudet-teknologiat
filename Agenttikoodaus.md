# Agenttikoodaus: hyvät käytännöt

**Kerro tarkasti, mitä haluat. Todenna, että sait sen.**

---

## Tämän luennon jälkeen osaat

1. **Antaa agentille oikean kontekstin.** Kirjoitat lyhyen ohjetiedoston ja asetat rajat.
2. **Kirjoittaa käyttäjätarinan ja muuttaa sen testeiksi.** Kerrot tarinana, mitä järjestelmän pitää tehdä. Testit tarkistavat sen.
3. **Edetä pienin, todennetuin askelin.** Yksi tarina kerrallaan: punainen, vihreä, commit.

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
- **Yksi tarina kerrallaan.**

---

# Osa 1: Konteksti

**Mitä agentin tarvitsee tietää projektista?**

---

## Kirjoita agentille ohjetiedosto

Esimerkiksi `AGENTS.md` tai `CLAUDE.md` projektin juuressa. Seitsemän aluetta:

| Alue | Sisältö |
|---|---|
| **Komennot** | Miten asennat, ajat, buildaat ja lintaat. |
| **Testaus** | Miten ajat testit, lintterit ja tyyppitarkistuksen. Mitä testataan. |
| **Tekniikka** | Kieli, tietokanta, kirjastot ja niiden tarkat versiot. Missä tietokannan rakenne on kuvattu. Nämä ovat pysyvät MITEN-päätökset. |
| **Rakenne** | Missä mikin koodi on. |
| **Koodityyli** | Nimeäminen, muotoilu. |
| **Git** | Haarat, commit-viestit, PR:t. |
| **Rajat** | Mitä agentti ei saa tehdä. |

**Pidä se alle 200 rivin.** Ohjetiedosto ladataan joka istuntoon. Pitkä tiedosto syö kontekstia ja heikentää noudattamista.

---

## Aseta rajat kolmella tasolla

| Aina | Kysy ensin | Ei koskaan |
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

## Skillsit: tietoa ja menettelyjä tarpeen mukaan

**Ohjetiedosto ladataan aina. Skill ladataan vain, kun tehtävä sitä tarvitsee.**

| Tyyppi | Esimerkki | Mitä agentti saa |
|---|---|---|
| **Valmis skill** | Chromen [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) | Ajantasaisen tiedon web-alustasta: mitä selaimet tukevat nyt. |
| **Valmis skill** | Anthropicin [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Ohjeet omaleimaiseen visuaaliseen suunnitteluun: ei geneeristä mallipohjan ulkoasua. |
| **Oma skill** | [tarinasta-testeiksi](skills/tarinasta-testeiksi/SKILL.md) | Projektin oman menettelyn: yksi testi per kriteeri, punainen ensin. |

Valmiin skillin asennusohje on skillin omalla sivulla (linkit taulukossa). Oma skill on kansio, jossa on `SKILL.md`. VS Code löytää sen kansiosta `.github/skills/`, Claude Code kansiosta `.claude/skills/`.

**Valmis skill on vieraan kirjoittama ohje agentille.** Asenna vain tunnetuilta julkaisijoilta. Lue `SKILL.md` ennen käyttöä.

**Skill on silti ohje, ei tarkistus.** Sääntö, jonka on pakko pitää, kuuluu lintiin tai testiin.

---

# Osa 2: Speksi

**Miten kerrot, mitä haluat, niin että kone voi tarkistaa sen?**

---

## Speksi, jota ei voi ajaa, ei riitä

- **Agentti ei noudata kaikkea.** Ohjeet, templatet ja tarkistuslistat eivät takaa, että agentti noudattaa niitä. Ei markdownina eikä HTML:nä.
- **Mikään ei mene punaiselle.** Agentti voi tehdä väärin. Se ei tiedä sitä eikä kerro sitä.
- **Speksi erkaantuu koodista.** Kun koodi muuttuu, teksti vanhenee. Kukaan ei huomaa sitä.

---

## Kirjoita speksi käyttäjätarinana

**Tarina 3: Alennuskoodi**

**Asiakkaana** haluan käyttää alennuskoodia, **jotta** saan ostokset halvemmalla.

**Hyväksymiskriteerit:**
- Kun asiakas käyttää voimassa olevaa koodia, korin summa pienenee alennusprosentin verran.
- Kun koodia ei ole olemassa, summa ei muutu ja käyttäjälle näytetään ohje: "Koodia ei löytynyt."
- Koodikenttä hyväksyy pienet kirjaimet ja muuntaa ne isoiksi.
- Yhteen ostokseen voi käyttää vain yhtä koodia.

**Kerro MITÄ, älä MITEN.** Kerro, mitä käyttäjä näkee ja kokee. Älä kerro, miten koodi on rakennettu: ei tietokantatauluja, ei luokkien nimiä.

**MITEN ei katoa.** Pysyvät valinnat, kuten tietokanta ja kirjastot, kirjoitetaan ohjetiedoston Tekniikka-kohtaan (`AGENTS.md`). Yhden ominaisuuden toteutus, kuten taulut ja kentät, sovitaan suunnitelmassa ennen koodia (työnkulun vaihe 3).

---

## Tarinasta testiksi

**Jokaisesta hyväksymiskriteeristä tulee yksi testi.** Agentti luonnostelee testit. Sinä hyväksyt ne.

```ts
test('Tarina 3: summa pienenee alennusprosentin verran', async () => {
  await luoAlennuskoodi('KEVAT', 10);
  await luoAlennuskoodi('TALVI', 25);
  await lisaaKoriin('Kirja', 20);

  await kaytaKoodia('TALVI');

  expect(await korinSumma()).toBe(15);
});
```

**Tarkista ennen toteutusta:**
1. Onko jokaisella kriteerillä oma testi? Testin nimi kertoo kriteerin.
2. Tarkistaako testi sen, mitä kriteeri sanoo?
3. Onko testi punainen?

Kaksi alennuskoodia eri prosenteilla estää agenttia kovakoodaamasta yhtä niistä.

**Omalla ajalla:** hyväksymiskriteerit voi kirjoittaa myös Given–When–Then-muodossa. Tyyliä kutsutaan BDD:ksi (Behavior-Driven Development). Katso Dave Farleyn video: [I Said This Years Ago: Why Prompting AI Code Fails](https://www.youtube.com/watch?v=EkH_uoybj8k).

---

## Mihin speksi kirjoitetaan

```text
projekti/
├── AGENTS.md                        ← ohjetiedosto
├── .vscode/settings.json            ← agentin oikeudet (VS Code)
├── docs/
│   └── kayttajatarinat.md           ← tarinat: sinä kirjoitat
├── tests/
│   ├── alennuskoodi.test.ts         ← logiikka (Vitest): agentti luonnostelee, sinä hyväksyt
│   └── e2e/alennuskoodi.spec.ts     ← käyttöliittymä (Playwright): agentti luonnostelee, sinä hyväksyt
└── src/                             ← toteutus: agentti kirjoittaa
```

- **Suojaa tarinat ja testit** agentin asetuksissa. Katso seuraava kalvo.

---

## Suojaa tarinat ja testit agentin asetuksissa

**VS Code ja Copilot:** `.vscode/settings.json`

```json
{
  "chat.tools.edits.autoApprove": {
    "**/docs/kayttajatarinat.md": false,
    "**/tests/**": false
  }
}
```

Copilot kysyy luvan, ennen kuin se muokkaa tarinoita tai testejä. Asetus ei estä muokkausta kokonaan, mutta hook estää: katso [Hook VS Codessa](Agentin-laajentaminen.md#hook-vs-codessa-estä-hyväksyttyjen-testien-muokkaus).

**Claude Code:** `.claude/settings.json`

```json
{
  "permissions": {
    "deny": ["Edit(./docs/kayttajatarinat.md)"],
    "ask": ["Edit(./tests/**)"]
  }
}
```

Agentti ei voi muokata tarinoita. Jokaisesta testin muutoksesta kysytään lupa sinulta.

**Asetukset eivät riitä yksin.** Automaattinen hyväksyntä (esim. `/yolo`) ohittaa kyselyt, eivätkä asetukset estä terminaalikomentoja. Varmista CI:ssä (kalvo "Suojaa hyväksymistestit agentilta").

---

## Kaikkea ei voi testata automaattisesti

| Kriteeri | Miten todennetaan |
|---|---|
| Summa pienenee alennusprosentin verran. | Vitest |
| Pienet kirjaimet muuttuvat isoiksi. | Vitest |
| Väärästä koodista näytetään ohje. | Playwright, headless Chromium |
| Alennus näkyy korissa selvästi. | Käsin, Todista-vaiheessa |

**Mikä ei mene testiin, todistetaan käyttämällä sovellusta.**

---

## Kirjoita testi ennen koodia, ei jälkeen

| Koodi ensin, testit sitten | Testi ensin, koodi sitten |
|---|---|
| Agentti kirjoittaa koodin. Sitten se kirjoittaa testit koodista. Testit vahvistavat vain, että koodi tekee sen, mitä se jo tekee. | Sinä määrittelet tavoitteen tarinana. Agentti tekee siitä testit. Sinä hyväksyt ne ennen koodia. Testit mittaavat, saitko sen, mitä halusit. |

**Tavoitteen pitää tulla sinulta, ei koodista.**

---

# Osa 3: Työnkulku

**Miten etenet pienin askelin ja pidät hallinnan?**

---

## Yksi tarina kerrallaan

```text
1. Tarina  →  2. Testit  →  3. Suunnittele  →  4. Agentti  →  5. Vihreä  →  6. Todista
```

1. **Tarina:** kirjoita yksi tarina ja sen hyväksymiskriteerit.
2. **Testit:** agentti luonnostelee testit kriteereistä. Sinä hyväksyt ne. Aja ne ja näe ne punaisina.
3. **Suunnittele (MITEN):** agentti ehdottaa lukutilassa, miten se toteuttaa tarinan: uudet tietokantataulut ja kentät, rajapinnat, tiedostot. Sinä korjaat ja hyväksyt suunnitelman. Pysyvät päätökset päivität `AGENTS.md`:hen.
4. **Agentti:** pyydä agenttia toteuttamaan suunnitelma ja läpäisemään testit.
5. **Vihreä:** aja kaikki testit.
6. **Todista:** agentti ajaa sovelluksen ja käyttää sitä kuten käyttäjä. Se näyttää kuvakaappauksen tai komennon tulosteen. Sitten sinä katsot diffin ja committaat.

**Työ on valmis vasta, kun se on todistettu. Agentin sana ei riitä.** Jos tarina on iso, toteuta yksi kriteeri kerrallaan.

**Miksi punainen ensin?** Epäonnistuva testi todistaa, että speksi pystyy huomaamaan väärän vastauksen. Testi, joka on aina vihreä, ei todista mitään.

---

## Suojaa hyväksymistestit agentilta

**Agentit poistavat epäonnistuvia testejä, jotta testit menevät läpi.**

1. Pidä hyväksymistestit paikassa, jota agentti ei voi muokata.
2. Käsittele jokainen testin muutos sopimuksen muutoksena. Ihminen hyväksyy sen.
3. Agentti saa luonnostella testejä. Testi on speksi vasta, kun ihminen hyväksyy sen.

**Varmista CI:ssä.** Agentin asetukset eivät estä kaikkea. CI hylkää pull requestin, jos tarinat tai testit muuttuvat ilman `speksimuutos`-tunnistetta. Sinä lisäät tunnisteen, kun olet hyväksynyt muutoksen.

```yaml
# .github/workflows/speksi.yml
name: Speksin suojaus
on:
  pull_request:
    types: [opened, synchronize, labeled, unlabeled]
jobs:
  tarkista:
    if: ${{ !contains(github.event.pull_request.labels.*.name, 'speksimuutos') }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: |
          if git diff --name-only origin/${{ github.base_ref }}...HEAD | grep -E '^(docs/kayttajatarinat\.md|tests/)'; then
            echo "Speksi muuttui. Lisää tunniste speksimuutos, kun olet hyväksynyt muutoksen."
            exit 1
          fi
```

---

## Muuta toistuva korjaus tarkistukseksi

| Heikko: rivi ohjetiedostoon | Vahva: lint-sääntö, tyyppi tai testi |
|---|---|
| "Älä käytä any-tyyppiä." Agentti voi lukea sen ja ohittaa sen. | Lint-sääntö `no-explicit-any`. Build menee punaiselle. |

**Sääntö:** kun korjaat agenttia samasta asiasta toisen kerran, pyydä sitä kirjoittamaan testi tai lint-sääntö.

Riko koodi tarkoituksella. Näe tarkistus punaisena. Sama periaate kuin testissä: punainen ensin.

---

## Pienet askeleet ja koodin lukeminen

**Pidä askeleet pieninä**
- 3 000 riviä epämääräisestä ohjeesta on yksi iso askel.
- Pienestä askeleesta huomaat virheen, kun sen korjaaminen on vielä halpaa.
- Committaa jokaisen tarinan tai kriteerin jälkeen.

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
| **1. Ohjetiedosto** | Pysyvä, lyhyt | Komennot, tekniikka, rakenne, tyyli, rajat. |
| **2. Tarinat ja hyväksymistestit** | Totuuden lähde | Ihmisen omistamat, suoritettavat, agentilta suojatut. |
| **3. Suunnitelma** | Kertakäyttöinen | Yhden featuren muistiinpano. Sitä ei ylläpidetä, joten se ei vanhene. |
| **4. Automaattiset tarkistukset** | Kasvaa jokaisesta korjauksesta | Lint, tyypit, testit, hookit. |

---

## Muista nämä viisi

1. Hyväksy testit, ennen kuin agentti kirjoittaa koodin.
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
- Google Chrome: *Modern Web Guidance*. <https://developer.chrome.com/docs/modern-web-guidance>
- Anthropic: *frontend-design* (Agent Skill). <https://github.com/anthropics/skills/tree/main/skills/frontend-design>
- Claude Code: *Memory* (ohjetiedoston koko). <https://code.claude.com/docs/en/memory>
- Thariq Shihipar: *Using Claude Code: The unreasonable effectiveness of HTML* (2026). <https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/>
