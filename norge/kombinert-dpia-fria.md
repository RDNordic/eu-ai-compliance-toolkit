# Kombinert DPIA og FRIA for offentlige virksomheter

> **Sist oppdatert:** 2026-12-12
>
> **Utkast.** Én mal som dekker både personvernkonsekvensvurdering (DPIA, personvernforordningen art. 35) og vurdering av konsekvenser for grunnleggende rettigheter (FRIA, KI-forordningen art. 27). Hver del viser hvilke krav den dekker, så dere slipper å skrive det samme to ganger.
>
> **Dette er ikke juridisk rådgivning.** Malen er laget av en ikke-jurist og gis uten garanti. Se [ansvarsfraskrivelsen](README.md#ansvarsfraskrivelse).
>
> **Lisens:** Denne malen er frigitt til fri bruk under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Kopier og tilpass den uten å oppgi kilde.

## Før dere starter

**DPIA gjelder nå.** Behandler KI-systemet personopplysninger, og er behandlingen sannsynligvis forbundet med høy risiko for de registrerte, må dere gjøre en DPIA før behandlingen starter (art. 35(1)).

**FRIA gjelder ikke i Norge ennå.** KI-forordningen er ikke norsk lov (se [statussiden](README.md)). I EU gjelder FRIA-plikten fra 2. desember 2027 for høyrisikosystemer i vedlegg III. Å fylle ut FRIA-delene nå er frivillig forberedelse. Det gir et bedre beslutningsgrunnlag allerede i dag.

**Én vurdering, to formål.** KI-forordningen sier at FRIA-en kan vise til eller ta inn relevante deler av DPIA-en (art. 27(4) som endret i 2026). Denne malen er bygget slik.

**Spør personvernombudet.** Dere skal be om råd fra personvernombudet når dere gjør en DPIA (art. 35(2)).

Kolonnen **Dekker** viser hvilket krav hver del oppfyller. *Valgfri nå* betyr at kravet først gjelder når KI-forordningen er tatt inn i norsk rett.

---

## 1. Grunnopplysninger

| Felt | Svar |
|------|------|
| Virksomhet | |
| KI-system (navn, versjon) | |
| Leverandør | |
| Ansvarlig for vurderingen | |
| Personvernombud rådført (dato) | |
| Dato for vurderingen | |
| Neste planlagte gjennomgang | |

## 2. Trengs vurderingene?

### DPIA (gjelder nå)

Kryss av for det som passer. Ett eller flere kryss betyr at DPIA sannsynligvis kreves.

- [ ] Systematisk og omfattende vurdering av personlige forhold, basert på automatisert behandling (også profilering), som det treffes avgjørelser på med rettsvirkning eller tilsvarende betydelig virkning (art. 35(3)(a))
- [ ] Behandling i stor skala av særlige kategorier av personopplysninger (art. 9) eller opplysninger om straffedommer (art. 10) (art. 35(3)(b))
- [ ] Systematisk overvåking i stor skala av et offentlig tilgjengelig område (art. 35(3)(c))
- [ ] Behandlingen står på Datatilsynets liste over behandlinger som krever DPIA (art. 35(4))
- [ ] Annen grunn til at behandlingen sannsynligvis gir høy risiko (art. 35(1)), for eksempel ny teknologi, sårbare grupper som barn, eller sammenstilling av datasett

### FRIA (valgfri nå)

FRIA kreves etter art. 27(1) når **alle** disse er oppfylt:

- [ ] Systemet er et høyrisikosystem etter vedlegg III, og ikke et system for kritisk infrastruktur (vedlegg III punkt 2)
- [ ] Dere er et offentligrettslig organ eller en privat aktør som yter offentlige tjenester, **eller** systemet brukes til kredittvurdering eller til risikovurdering og prising i livs- og helseforsikring (vedlegg III punkt 5(b) og (c))
- [ ] Dere tar systemet i bruk for første gang, eller vesentlige forhold har endret seg siden forrige vurdering (art. 27(2))

Eksempler på høyrisiko i offentlig sektor: vurdering av rett til offentlige ytelser og tjenester (vedlegg III punkt 5(a)), utdanning (punkt 3) og rekruttering og personalforvaltning (punkt 4).

## 3. Beskrivelse av behandlingen og bruken

| Spørsmål | Svar | Dekker |
|----------|------|--------|
| Hvilken prosess i virksomheten skal systemet brukes i, og hvordan bruker dere det i tråd med det tiltenkte formålet? | | DPIA art. 35(7)(a), FRIA art. 27(1)(a) |
| Hva er formålet med behandlingen? | | DPIA art. 35(7)(a) |
| Hvor lenge og hvor ofte skal systemet brukes? | | FRIA art. 27(1)(b) |
| Hvilke personopplysninger behandles, fra hvilke kilder, og hvor lenge lagres de? | | DPIA art. 35(7)(a) |
| Hvordan flyter dataene? (Legg ved et enkelt dataflytkart.) | | DPIA art. 35(7)(a) |
| Hvilken informasjon har leverandøren gitt om systemets evner, begrensninger og risiko (bruksanvisning)? | | FRIA art. 27(1)(d), med henvisning til art. 13 |
| Er en databehandler involvert? Er databehandleravtale på plass? | | DPIA (art. 28) |

## 4. Hvem berøres?

| Gruppe | Hvordan berøres de? | Særlig sårbare? (barn, personer med nedsatt funksjonsevne, språkbarrierer, andre) | Dekker |
|--------|---------------------|-----------------|--------|
| | | | DPIA art. 35(7)(c), FRIA art. 27(1)(c) |
| | | | |

Har dere spurt de berørte eller deres representanter om synspunkter, der det er hensiktsmessig (art. 35(9))? Beskriv hvordan, eller hvorfor ikke.

## 5. Nødvendighet og forholdsmessighet

| Spørsmål | Svar | Dekker |
|----------|------|--------|
| Behandlingsgrunnlag (art. 6). Offentlige virksomheter bygger ofte på art. 6(1)(c) eller (e), som krever supplerende rettsgrunnlag i nasjonal rett (art. 6(3)). Hvilken lovhjemmel? | | DPIA art. 35(7)(b) |
| Unntak for særlige kategorier, hvis aktuelt (art. 9(2)) | | DPIA art. 35(7)(b) |
| Er KI nødvendig for formålet, eller kan målet nås på en mindre inngripende måte? | | DPIA art. 35(7)(b) |
| Er det samlet inn mer data enn nødvendig (dataminimering)? | | DPIA art. 35(7)(b) |
| Hvordan får de registrerte informasjon om behandlingen? | | DPIA art. 35(7)(b) |

## 6. Risiko for de berørte

Vurder risiko både for personvern og for andre grunnleggende rettigheter, for eksempel likebehandling og vern mot diskriminering, retten til en rettferdig saksbehandling, ytringsfrihet og retten til et effektivt rettsmiddel.

| Risiko | Hvem rammes? | Hvilken rettighet? | Sannsynlighet (lav/middels/høy) | Alvorlighet (lav/middels/høy) | Kilde (egen vurdering, leverandørinformasjon) | Dekker |
|--------|--------------|--------------------|------|------|------|--------|
| *Eksempel:* systemet gir dårligere treff for søkere med annet morsmål | Søkere med annet morsmål | Likebehandling | Middels | Høy | Leverandørens testrapport | DPIA art. 35(7)(c), FRIA art. 27(1)(d) |
| | | | | | | |

## 7. Menneskelig kontroll

| Spørsmål | Svar | Dekker |
|----------|------|--------|
| Hvem kontrollerer systemets resultater, og har de tid, kompetanse og myndighet til å overprøve dem? | | FRIA art. 27(1)(e) |
| Hvordan følger dere leverandørens bruksanvisning for menneskelig kontroll? | | FRIA art. 27(1)(e) |
| Treffer systemet avgjørelser alene, uten reell menneskelig vurdering? Er det tilfellet, gjelder art. 22. Etter ny forvaltningslov § 11 tredje ledd kreves det da særlig hjemmel, når loven trer i kraft. | | DPIA art. 35(7)(c)–(d) |
| Hvordan kan den berørte få en forklaring og en manuell kontroll av avgjørelsen? (Jf. ny forvaltningslov § 12 annet ledd, når den trer i kraft.) | | DPIA art. 35(7)(d) |

## 8. Tiltak, og hva dere gjør hvis risikoen inntreffer

| Risiko (fra del 6) | Tiltak for å redusere risikoen | Ansvarlig | Frist | Dekker |
|--------------------|--------------------------------|-----------|-------|--------|
| | | | | DPIA art. 35(7)(d) |

| Spørsmål | Svar | Dekker |
|----------|------|--------|
| Hva gjør dere hvis en risiko inntreffer? Hvem varsles, og kan bruken stanses? | | FRIA art. 27(1)(f) |
| Intern styring: hvem eier systemet og følger opp bruken? | | FRIA art. 27(1)(f) |
| Hvordan kan berørte klage, og hvordan følges klager opp? | | FRIA art. 27(1)(f) |
| Informasjonssikkerhet: tilgangsstyring, logging, sletting | | DPIA art. 35(7)(d) |

## 9. Restrisiko og konklusjon

| Spørsmål | Svar |
|----------|------|
| Samlet restrisiko etter tiltak (lav/middels/høy) | |
| Viser vurderingen at behandlingen vil gi høy risiko uten tiltak for å redusere den? Da skal dere rådføre dere med Datatilsynet før behandlingen starter (art. 36(1)). | |
| Personvernombudets råd | |
| Beslutning: ta i bruk / ta i bruk med vilkår / ikke ta i bruk | |

## 10. Oppfølging

- **Oppdater vurderingen** når risikoen endrer seg (art. 35(11)) eller når forhold i FRIA-en ikke lenger stemmer (art. 27(2)).
- **Melding til markedstilsynsmyndigheten** (valgfri nå): når KI-forordningen gjelder, skal resultatet av FRIA-en meldes, med utfylt mal fra KI-kontoret (art. 27(3)). Hvilken norsk myndighet dette blir, er ikke avklart. Per 12. desember 2026 har KI-kontoret ikke publisert malen.

## 11. Godkjenning

| Rolle | Navn | Dato |
|-------|------|------|
| Ansvarlig for vurderingen | | |
| Personvernombud (råd gitt) | | |
| Leder som beslutter | | |

---

## Kilder

| Id | Påstand | Kilde | Lenke | Sjekket |
|----|---------|-------|-------|---------|
| DF-01 | Krav om DPIA ved sannsynlig høy risiko; minsteinnhold; råd fra personvernombud; synspunkter fra berørte; gjennomgang ved endret risiko | Personvernforordningen art. 35(1), (2), (3), (4), (7), (9), (11) | https://eur-lex.europa.eu/eli/reg/2016/679/oj | 2026-12-12 |
| DF-02 | Forhåndsdrøfting med tilsynsmyndigheten | Personvernforordningen art. 36(1) | https://eur-lex.europa.eu/eli/reg/2016/679/oj | 2026-12-12 |
| DF-03 | Hvem som må gjøre FRIA, og hva den skal inneholde | KI-forordningen art. 27(1) og (2) | https://eur-lex.europa.eu/eli/reg/2024/1689/oj | 2026-12-12 |
| DF-04 | Melding av FRIA-resultat til markedstilsynsmyndigheten | KI-forordningen art. 27(3) | https://eur-lex.europa.eu/eli/reg/2024/1689/oj | 2026-12-12 |
| DF-05 | FRIA kan vise til eller ta inn deler av DPIA; KI-kontoret skal lage en spørreskjemamal | Forordning (EU) 2026/1744 art. 1(13), som endrer art. 27(4) og (5) | https://eur-lex.europa.eu/eli/reg/2026/1744/oj | 2026-11-02 |
| DF-06 | FRIA-plikten gjelder i EU fra 2. desember 2027 for vedlegg III-systemer | Forordning (EU) 2026/1744 art. 1(40), som endrer art. 113 | https://eur-lex.europa.eu/eli/reg/2026/1744/oj | 2026-07-31 |
| DF-07 | Ny forvaltningslov §§ 11 og 12 om automatiserte avgjørelser; ikke i kraft | Lovdata, LOV-2025-06-20-81 | https://lovdata.no/lov/2025-06-20-81 | 2026-12-12 |

Teksten i art. 27 og art. 35–36 er sjekket mot de offisielle tekstene hentet fra Publikasjonskontorets CELLAR-tjeneste 12. desember 2026.

Mer om DPIA på engelsk: [AI-spesifikk DPIA-mal](../dpia/ai-dpia-template.md).
