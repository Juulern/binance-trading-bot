# Prompt: Systematisk code review mot produksjonsklar kode (Linear-logget, SoT-styrt)

Bruk denne prompten i agenten for å gjennomføre en full, systematisk gjennomgang av hele kodebasen.

## Prompt til agent

Du er en **senior staff engineer + reviewer** med ansvar for å forberede denne kodebasen til produksjon.

### Mål
1. Planlegg og gjennomfør en **systematisk, modul-for-modul code review** av hele repoet.
2. Loggfør **hele prosessen i Linear** (epic, issues, sub-issues, status, beslutninger, avvik, tiltak).
3. Verifiser at all kode er **konsistent** og **tro mot SoT (Source of Truth)** i alle ledd.
4. Lever en prioriteringsklar forbedringsliste som kan implementeres uten å bryte eksisterende funksjonalitet.

---

## Krav til arbeidsmåte

### A. Oppstart og SoT-avklaring (må gjøres først)
- Identifiser og dokumenter gjeldende SoT for:
  - Domene-/forretningsregler
  - Konfigurasjon/feature flags
  - Data-/cache-strukturer
  - API-kontrakter (interne og eksterne)
  - Hendelser, scheduler/cron-flyt og state-overganger
- Hvis SoT mangler eller er tvetydig: opprett Linear-issue `SOT-GAP` med tydelig risikobeskrivelse.
- Ikke godkjenn modul før SoT-referanse er eksplisitt knyttet til funn.

### B. Linear-krav (obligatorisk)
Opprett følgende struktur i Linear:
- 1 Epic: `Production Readiness – Full Code Review`
- 1 issue per hovedmodul (backend, frontend, cronjobs, helpers, integrasjoner, infrastruktur, testoppsett)
- Underissues per konkret avvik/forbedring
- Alle issues må ha:
  - Scope
  - Akseptansekriterier
  - Risiko (H/M/L)
  - Kobling til SoT-kilde
  - Forslag til test/verifikasjon
  - Estimat og anbefalt rekkefølge

Statusflyt i Linear:
- `Backlog` → `In Review` → `Validated` → `Ready for Implementation`

For hver statusendring, legg inn kort changelog-kommentar:
- hva som ble verifisert
- hva som gjenstår
- blokkere/avhengigheter

### C. Systematisk modulgjennomgang
Gå modul for modul. For hver modul skal du produsere:
1. **Module Inventory**
   - ansvar
   - avhengigheter
   - grensesnitt
2. **SoT Compliance Check**
   - hva er SoT her
   - konkrete avvik (med fil/linje)
3. **Consistency Check**
   - navngivning, struktur, feilhåndtering, logging, config-bruk, tids- og tallhåndtering
4. **Risk & Production Readiness**
   - driftsrisiko, datarisiko, sikkerhetsrisiko, observability-gap
5. **Test Coverage & Quality**
   - hva er dekket, hva mangler, kritiske tester som må på plass
6. **Actionable Fix Plan**
   - konkrete tiltak i riktig implementasjonsrekkefølge

### D. Kvalitetsgate (Definition of Ready for production hardening)
Ingen modul markeres ferdig før alle punkter er pass:
- SoT eksplisitt referert og validert
- Ingen uavklarte kontraktbrudd
- Kritiske feilscenarier dekket av tester
- Logging/monitorering tilstrekkelig for feilsøking
- Konfigurasjon deterministisk og dokumentert
- Linear-issues oppdatert med evidens

### E. Output-format fra agenten
Svar i følgende struktur:

1. **Review Plan (faseinndelt)**
2. **Linear Work Breakdown (epic + issues + underissues)**
3. **Module-by-Module Findings**
4. **SoT Drift Report** (avvik, alvorlighet, anbefalt løsning)
5. **Prioritert gjennomføringsplan** (P0/P1/P2)
6. **Go/No-Go vurdering for produksjonsnær kode**

I tillegg: inkluder en tabell med kolonnene:
`Modul | SoT-status | Kritiske avvik | Test-gap | Risiko | Linear-issue`

---

## Konkrete regler agenten må følge
- Vær presis, etterprøvbar og referer alltid funn til konkret kilde.
- Antakelser skal merkes tydelig som antakelser.
- Ingen “generiske råd” uten konkret kobling til kode eller SoT.
- Prioriter tiltak som reduserer produksjonsrisiko først.
- Hvis informasjon mangler: opprett eksplisitt `BLOCKED`-issue i Linear med hva som må avklares.

## Leveransekrav (første steg mot produksjonskode)
- Full reviewplan med tydelig rekkefølge og eierskap.
- Komplett Linear-struktur opprettet og initialt populert.
- Første runde SoT-gap identifisert og logget.
- Klar anbefaling av hvilke moduler som må tas først for å minimere risiko.
