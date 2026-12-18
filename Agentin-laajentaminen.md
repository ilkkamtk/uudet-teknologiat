# Agentin laajentaminen

**Jokaiselle tiedolle oma paikka. Jokaiselle säännölle oikea vahvuus.**

---

## Tämän luennon jälkeen osaat

1. **Tunnistaa viisi tapaa laajentaa agenttia.** Ohjetiedosto, skill, MCP, hook ja aliagentti.
2. **Valita oikean tavan.** Tiedät, mihin mikin tieto tai sääntö kuuluu.
3. **Erottaa ohjeen ja pakotteen.** Tiedät, minkä agentti voi ohittaa ja minkä ei.

---

## Agentti ei tiedä kaikkea itsestään

- **Se ei tunne projektiasi.** Komennot, rakenne ja tiimin tavat puuttuvat.
- **Se ei tunne uusinta tietoa.** Malli tietää vain sen, mitä sen koulutusdatassa oli.
- **Se ei tavoita muita järjestelmiä.** Tietokanta, tikettijärjestelmä ja selain ovat sen ulottumattomissa.
- **Se ei pysy rajoissa itsestään.** Ohjeen voi lukea ja ohittaa.

**Jokaiseen puutteeseen on oma mekanisminsa.**

---

## Viisi mekanismia

| Mekanismi | Mitä agentti saa | Milloin ladataan |
|---|---|---|
| **Ohjetiedosto** (`AGENTS.md`) | Projektin pysyvät faktat. | Aina. |
| **Skill** | Menettelyn tai erikoistiedon. | Kun tehtävä sitä tarvitsee. |
| **MCP** | Yhteyden ulkoiseen järjestelmään: työkalut ja data. | Kun agentti kutsuu työkalua. |
| **Hook** | Ei mitään. Hook ajaa koodia agentin puolesta. | Tietyssä tapahtumassa, esim. tiedoston muokkauksen jälkeen. |
| **Aliagentti** | Erillisen kontekstin rajattuun tehtävään. | Kun pääagentti antaa sille tehtävän. |

---

## Ohje vai pakote

| ✍️ Ohje: agentti voi ohittaa | 🔒 Pakote: agentti ei voi ohittaa |
|---|---|
| Ohjetiedosto | Hook |
| Skill | Lint, tyypit, testit |
| Prompti | CI-tarkistus |

**Kysy jokaisesta säännöstä: mitä tapahtuu, jos agentti ohittaa sen?** Jos vastaus on "jotain menee rikki", sääntö kuuluu oikealle.

---

## Mihin tämä kuuluu?

1. **Pitääkö agentin tietää tämä joka kerta?** → Ohjetiedosto.
2. **Tarvitaanko tätä vain tietyssä tehtävässä?** → Skill.
3. **Pitääkö agentin lukea tai muuttaa jotain projektin ulkopuolella?** → MCP.
4. **Pitääkö tämän tapahtua aina, ilman poikkeuksia?** → Hook, lint, testi tai CI.
5. **Täyttääkö tehtävä pääagentin kontekstin tai tarvitseeko se puolueettoman katseen?** → Aliagentti.

---

## Ohjetiedosto: aina mukana, siksi lyhyt

- Komennot, tekniikka, rakenne, tyyli, Git, rajat.
- **Joka rivi maksaa joka istunnossa.** Pitkä ohjetiedosto syö kontekstia ja heikentää noudattamista.
- **Pitkä tarkoittaa yli 200:aa riviä.** Claude Coden dokumentaatio suosittaa alle 200 riviä per ohjetiedosto. Pienessä projektissa riittää usein 30–60 riviä.
- **Testi jokaiselle riville:** tarvitseeko agentti tätä jokaisessa tehtävässä? Jos ei, rivi kuuluu skilliin tai tarkistukseen.
- Siirrä pitkät menettelyt skilleiksi ja pakolliset säännöt tarkistuksiksi.

Katso tarkemmin: [Agenttikoodaus: hyvät käytännöt](Agenttikoodaus.md).

---

## Skill: ladataan vain tarvittaessa

```text
.github/skills/tarinasta-testeiksi/
└── SKILL.md      ← nimi, kuvaus ja ohjeet
```

- **Agentti näkee aluksi vain nimen ja kuvauksen.** Koko ohje ladataan, kun tehtävä vastaa kuvausta.
- **Kuvaus ratkaisee.** Jos kuvaus on epämääräinen, agentti ei löydä skilliä oikealla hetkellä.
- **Valmis vai oma?** Valmis skill tuo tietoa, esimerkiksi [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance). Oma skill tuo projektin menettelyn, esimerkiksi [tarinasta-testeiksi](skills/tarinasta-testeiksi/SKILL.md).

⚠️ **Valmis skill on vieraan kirjoittama ohje agentille.** Asenna vain tunnetuilta julkaisijoilta. Lue `SKILL.md` ennen käyttöä.

---

## MCP: yhteys ulkoisiin järjestelmiin

- **MCP-palvelin antaa agentille työkaluja.** Esimerkiksi tietokantakysely, tiketin luonti tai selaimen ohjaus.
- **Käytä, kun agentin pitää toimia projektin ulkopuolella.** Ohje ei auta, jos agentilla ei ole pääsyä.
- **Jokainen työkalu on oikeus.** Anna vain ne työkalut, joita tehtävä tarvitsee. Lukuoikeus ensin, kirjoitusoikeus harkiten.
- **Ulkoinen data voi sisältää ohjeita agentille.** Tiketti tai verkkosivu voi yrittää ohjata agenttia. Tätä kutsutaan prompt injectioniksi.

Katso tarkemmin: [MCP-luento](mcp.md).

---

## Hook: koodi, joka ajetaan aina

```text
Agentti yrittää muokata tiedostoa  →  hook tarkistaa  →  sallii tai estää
```

- **Hook ei ole pyyntö.** Se on skripti, jonka työkalu ajaa tietyssä tapahtumassa.
- **Tapahtumia ovat esimerkiksi** "ennen työkalun käyttöä" ja "työkalun käytön jälkeen".
- **Hook voi estää toiminnon.** Agentti saa syyn ja joutuu muuttamaan suuntaa.
- **Hook on tiedosto projektissa.** Se tallennetaan repoon, joten se koskee koko tiimiä.

**Tarvitsetko hookin?** Useimmiten et. Lint, testit ja CI riittävät useimpiin projekteihin. Hook kannattaa, kun:
- agentti toistaa saman virheen, vaikka ohjetiedosto kieltää sen
- haluat palautteen heti agentin työn aikana etkä vasta CI:ssä
- virhettä on vaikea perua, esimerkiksi hyväksyttyjen testien muokkaus tai `git push --force`.

---

## Hook VS Codessa: estä hyväksyttyjen testien muokkaus

**1. Rekisteröi hook:** `.github/hooks/suojaa-testit.json`

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      { "type": "command", "command": "node .github/hooks/suojaa-testit.cjs", "timeoutSec": 10 }
    ]
  }
}
```

**2. Kirjoita skripti:** `.github/hooks/suojaa-testit.cjs`

```js
const fs = require('fs');
const input = JSON.parse(fs.readFileSync(0, 'utf8'));   // VS Code antaa tapahtuman stdinissä

const muokkaus = /edit|write|create|replace/i.test(input.toolName ?? '');
const testeihin = /tests[\\/]/.test(JSON.stringify(input.toolArgs ?? {}));

if (muokkaus && testeihin) {
  console.log(JSON.stringify({
    permissionDecision: 'deny',
    permissionDecisionReason: 'Hyväksyttyjä testejä ei saa muokata. Pyydä ihmistä.',
  }));
} else {
  console.log('{}');   // ei päätöstä: normaali käsittely
}
```

**3. Kokeile:** pyydä agenttia muuttamaan testiä. Agentin pitää saada kielto.

Agent hooks on VS Codessa esikatseluvaiheessa. Työtilan pitää olla luotettu (trusted).

---

## Hook Claude Codessa: aja lint jokaisen muokkauksen jälkeen

`.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "npx eslint . 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

- **`matcher`** valitsee työkalut: hook ajetaan vain tiedoston muokkauksen jälkeen.
- **`1>&2 || exit 2`**: jos lint löytää virheitä, ne menevät agentille, ja agentti korjaa ne heti.
- **Kokeile:** pyydä agenttia lisäämään `any`-tyyppi. Agentin pitää saada lint-virhe.

Työkalujen hook-muodot eroavat toisistaan. Hook ei siirry suoraan VS Codesta Claude Codeen tai toisin päin.

---

## Aliagentti: erillinen konteksti

| Käyttötapa | Miksi |
|---|---|
| **Tutkija** | Lukee paljon tiedostoja ja palauttaa vain tiivistelmän. Pääagentin konteksti pysyy puhtaana. |
| **Arvioija** | Katselmoi koodin tuoreella kontekstilla. Ei puolustele omaa työtään. |
| **Rinnakkaiset tehtävät** | Itsenäiset osatehtävät etenevät yhtä aikaa. |

**Helpoin tapa: pyydä promptissa.** Tiedostoa ei tarvita.

> Käytä aliagenttia selvittämään, miten kirjautuminen toimii tässä projektissa. Älä muokkaa tiedostoja. Palauta tiedostopolut ja lyhyt selitys.

- **Aliagentti tietää vain sen, mitä sille kerrotaan.** Kerro tavoite, tiedostot, saako se muokata ja mitä sen pitää palauttaa.
- **Jokainen aliagentti maksaa.** Käytä, kun hyöty on selvä.

---

## Oma aliagentti: arvioija

**VS Code:** `.github/agents/arvioija.agent.md`

```markdown
---
name: Arvioija
description: Katselmoi muutokset tuoreella kontekstilla. Etsii virheitä ja puuttuvia testejä. Ei muokkaa tiedostoja.
tools: ['read', 'search']
---
Katselmoi sinulle annetut muutokset. Etsi virheellinen toiminta, käsittelemättömät virheet ja puuttuvat testit.
Raportoi vain korjattavat löydökset: tiedosto, rivi ja syy. Älä muokkaa tiedostoja.
```

Käyttö: *"Käytä Arvioija-aliagenttia ja katselmoi tämän tarinan muutokset."*

**Claude Code:** `.claude/agents/arvioija.md`, sama sisältö. Erot frontmatterissa:

```yaml
name: arvioija
tools: Read, Grep, Glob
```

Käyttö: *"Käytä arvioija-aliagenttia …"* tai `@agent-arvioija`.

- **`description` ratkaisee,** milloin pääagentti valitsee aliagentin.
- **`tools` rajaa oikeudet.** Pelkkä ohje "älä muokkaa" ei estä muokkaamista. Työkalulista estää.

---

## Sama sääntö, eri vahvuudet

**Sääntö: "Älä käytä any-tyyppiä."**

| Taso | Toteutus | Vahvuus |
|---|---|---|
| Ohjetiedosto | Rivi `AGENTS.md`:ssä. | Agentti voi ohittaa. |
| Lint | `no-explicit-any`. | Build menee punaiselle. |
| Hook | Aja lint jokaisen muokkauksen jälkeen. | Agentti näkee virheen heti. |
| CI | Lint pull requestissa. | Rikkinäinen koodi ei pääse päähaaraan. |

**Aloita kevyimmästä. Kiristä, kun sama virhe toistuu.**

---

## Mikä vanhenee, mikä pysyy

| Vanhenee nopeasti | Pysyy |
|---|---|
| Kansiopolut ja tiedostonimet | Aina ladattu vs. tarpeen mukaan ladattu |
| Asennuskomennot | Ohje vs. pakote |
| Työkalujen asetusten nimet | Pienin tarvittava oikeus |
| Yksittäiset valmiit skillit | Erillinen konteksti arvioinnille |

**Opettele jaottelu. Tarkista yksityiskohdat oman työkalusi dokumentaatiosta.**

---

## Harjoitus: paketoi toistuvat korjaukset

1. **Kerää** kolme asiaa, joista korjaat agenttia toistuvasti omassa projektissasi.
2. **Päätä** jokaiselle mekanismi. Perustele valinta kysymyksillä "Mihin tämä kuuluu?".
3. **Toteuta** ne: rivi ohjetiedostoon, skill, lint-sääntö tai hook.
4. **Todista**, että ne toimivat. Riko sääntö tarkoituksella ja näe, että agentti tai tarkistus huomaa sen.

---

## Muista nämä

1. Ohjetiedosto on aina mukana, joten pidä se lyhyenä.
2. Skill ladataan tarvittaessa. Kuvaus ratkaisee, löytyykö se.
3. MCP antaa pääsyn. Anna vain tarvittavat oikeudet.
4. Pakollinen sääntö kuuluu hookiin, lintiin, testiin tai CI:hin.
5. Aliagentti saa vain sen kontekstin, jonka sille annat.

---

## Lisätietoja

- VS Code: *Use Agent Skills in VS Code*. <https://code.visualstudio.com/docs/agent-customization/agent-skills>
- VS Code: *Hooks*. <https://code.visualstudio.com/docs/agent-customization/hooks>
- VS Code: *MCP servers*. <https://code.visualstudio.com/docs/agent-customization/mcp-servers>
- VS Code: *Subagents*. <https://code.visualstudio.com/docs/agents/subagents>
- Agent Skills -standardi. <https://agentskills.io>
- Model Context Protocol. <https://modelcontextprotocol.io>
- Claude Code: *Memory* (ohjetiedoston koko). <https://code.claude.com/docs/en/memory>
- Claude Code: *Skills*. <https://code.claude.com/docs/en/skills>
- Claude Code: *Hooks*. <https://code.claude.com/docs/en/hooks>
- Claude Code: *Subagents*. <https://code.claude.com/docs/en/sub-agents>
- Claude Code: *MCP*. <https://code.claude.com/docs/en/mcp>
- Google Chrome: *Modern Web Guidance*. <https://developer.chrome.com/docs/modern-web-guidance>
