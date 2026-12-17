# Analyse: de DDAS-API voorbereiden op quantumcomputers (vroegsignalering)

Stand: 17 december 2026. Dit is een toelichting met voorstellen en geen onderdeel van de koppelvlakspecificatie.

De cryptografie van het koppelvlak vroegsignalering is gelijk aan die van schuldhulpverlening. Daarom is er één volledige analyse, in de repository van schuldhulpverlening:

**[Volledige analyse in VNG-Realisatie/ddas](https://github.com/VNG-Realisatie/ddas/blob/main/analyses/pqc-analyse.md)**

De conclusie in het kort:

- Het dringendste risico is dat verkeer van nu later wordt ontsleuteld. TLS 1.3 met hybride sleuteluitwisseling beperkt dat sterk.
- De nieuwe ondertekening is grotendeels uitgewerkt in [PR 6](https://github.com/VNG-Realisatie/ddas-vroegsignalering/pull/6). Het verplichte tijdstip van ondertekenen ontbreekt nog.
- Eind 2027 is een redelijke streefdatum voor die ondertekening, als de tekst eerder wordt vastgesteld.
- Quantumveilige handtekeningen en certificaten wachten op landelijke standaarden.

## Wat is anders bij vroegsignalering?

Dit is vergeleken op `main` van 27 augustus 2026 (`6abe3c5`).

| Onderwerp | Vroegsignalering |
| --- | --- |
| API-beschrijving | `v1.2/DDAS-VS.yaml`. De cryptografische delen en de regelnummers zijn gelijk aan `v1.0/DDAS-SHV.yaml` van schuldhulpverlening. Dat geldt ook voor v1.0, v1.1-draft en v1.2-draft. |
| Gegevens in de berichten | Onder meer BSN, betalingsachterstanden en contactpogingen, volgens de [model-DPIA vroegsignalering](https://www.divosa.nl/sites/default/files/2026-12/DDAS-Vroegsignalering-model-DPIA-V2-dec2026.docx). De bewaartermijnen bij CBS zijn daarin gelijk aan die voor schuldhulpverlening. |
| Grootste bericht (test P6) | 50.000 records, tegen 25.000 bij schuldhulpverlening |
| Nieuwe ondertekening | PR 6. De tekst in `signing-encryptie` is gelijk aan [PR 30](https://github.com/VNG-Realisatie/ddas/pull/30) van schuldhulpverlening. |
| Certificaten in acceptatie | Hersteld in [PR 5](https://github.com/VNG-Realisatie/ddas-vroegsignalering/pull/5) en ook in PR 6 |

## Wat moet hier apart gebeuren?

1. **PR 5 en PR 6 bijwerken.** Beide botsen met `main`, dat inmiddels zelf een map `v1.2` heeft. Werk eerst PR 5 bij (de splitsing van de twee specificaties). Neem daarna alleen de ondertekening uit PR 6 over, op basis van het huidige v1.2-model. Anders kunnen latere wijzigingen in dat model verloren gaan.
2. **De nieuwe ondertekening in een eigen versiemap zetten.** PR 6 wijzigt `v1.2/DDAS-VS.yaml`. De downloadlink wijst naar `main`, dus na het samenvoegen krijgt iedereen onder v1.2 meteen de nieuwe beschrijving. Werk in de nieuwe map ook de verwijzing naar het schema en het `$id` daarvan bij; in PR 6 wijst het `$id` nog naar `v1.2-draft`.
3. **Besluiten over `v1.2/DDAS-SHV.yaml`.** PR 6 past dat bestand niet aan, waardoor de oude ondertekening daarin blijft staan. Haal de verwijzing weg, en het bestand pas als bestaande links zijn opgevangen.
4. **De aanvullingen uit voorstel D van de volledige analyse overnemen,** tegelijk met PR 30. Beide koppelvlakken moeten dezelfde ondertekening houden.
