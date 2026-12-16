---
name: tarinasta-testeiksi
description: Muuttaa käyttäjätarinan hyväksymiskriteerit testeiksi ennen toteutusta. Käytä, kun käyttäjä pyytää testejä tarinasta tai hyväksymiskriteereistä.
---

# Tarinasta testeiksi

Tehtäväsi on kirjoittaa testit yhdestä käyttäjätarinasta. Älä kirjoita toteutusta.

## Lähtötiedot

- Tarinat ovat tiedostossa `docs/kayttajatarinat.md`. Lue vain se tarina, jota käyttäjä pyytää.
- Älä muokkaa tarinoita. Jos kriteeri on epäselvä tai ristiriitainen, kysy käyttäjältä.

## Työvaiheet

1. **Listaa kriteerit.** Kirjoita jokainen hyväksymiskriteeri omalle rivilleen ja merkitse, miten se todennetaan:
   - **Vitest:** logiikka, laskenta, syötteen käsittely.
   - **Playwright:** mitä käyttäjä näkee ja tekee selaimessa.
   - **Käsin:** asiat, joita ei voi testata luotettavasti automaattisesti. Älä kirjoita näille testiä.
2. **Tee jokaisesta automaattisesta kriteeristä yksi testi.**
   - Nimeä testi tarinan numeron ja kriteerin mukaan, esimerkiksi `Tarina 3: summa pienenee alennusprosentin verran`.
   - Vitest-testit: `tests/<ominaisuus>.test.ts`. Playwright-testit: `tests/e2e/<ominaisuus>.spec.ts`.
3. **Estä kovakoodaus.** Käytä vähintään kahta eri esimerkkiä, kun kriteeri koskee vaihtuvaa dataa. Testi luo tarvitsemansa datan itse.
4. **Kuvaa käyttäytymistä, älä toteutusta.** Älä viittaa tietokantatauluihin, luokkien sisäisiin nimiin tai HTTP-yksityiskohtiin. Käytä apufunktioita, joiden nimet ovat tarinan kieltä, esimerkiksi `lisaaKoriin` tai `kaytaKoodia`.
5. **Aja testit ja näytä, että ne ovat punaisia.** Jokaisen testin pitää epäonnistua oikeasta syystä: puuttuvaan toiminnallisuuteen, ei syntaksivirheeseen tai puuttuvaan importiin.

## Lopuksi

Näytä käyttäjälle taulukko:

| Kriteeri | Testi | Tila |
|---|---|---|
| … | testin nimi tai "Käsin" | punainen / käsin |

Pyydä käyttäjää hyväksymään testit. Älä aloita toteutusta ennen hyväksyntää.
