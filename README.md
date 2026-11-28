# sp-vilkarsproving

Vurderer vilkårene for sykepenger og tar vare på vurderingene. Foreløpig vurderer appen opptjening etter folketrygdloven § 8-2.

## Hva appen gjør

Når Spleis trenger en opptjeningsvurdering, slår appen opp rettighetskategorien til personen og vurderer opptjeningen. For arbeidstakere trenger appen arbeidsforholdene først, og ber om dem på rapiden. Appen svarer Spleis med en ID for vurderingen, og med ID-en kan Spleis spørre om vurderingen er oppfylt.

Saksbehandleren kan vurdere opptjeningen manuelt i Speil, eller be appen om å vurdere den automatisk på nytt. Da forteller appen Spleis at vurderingen er endret, og forteller Spesialist hva saksbehandleren har gjort. Speil viser også vilkårsvurderingene og historikken for opptjeningen til en person. Kallene krever at saksbehandleren har tilgang til personen.

Opptjeningsvurderinger som Spleis har gjort før, henter appen fra Spleis når Spleis avstemmer en person.

## Integrasjoner

- **Mottar** behovene `Opptjeningsvurdering` og `OpptjeningsvurderingResultat` fra Spleis på rapiden.
- **Mottar** `person_avstemming` fra Spleis på rapiden.
- **Henter** rettighetskategorien fra sp-rettighetskategori og tidligere opptjeningsvurderinger fra Spleis (`spleis-api`).
- **Henter** arbeidsforhold med behovet `ArbeidsforholdV2` på rapiden, som sparkel-aareg svarer på.
- **Henter** tilgangen til personen fra tilgangsmaskinen.
- **Svarer** med løsningene på rapiden.
- **Sender** `endret_opptjeningsvurdering` til Spleis og `saksbehandlerhandling` til Spesialist på rapiden.
- **Svarer** Speil på REST-kall.

[docs/opptjening-8-2-kodeverk.md](docs/opptjening-8-2-kodeverk.md) beskriver vilkårskodene for opptjening.

## Vurderinger hentet fra Spleis

`vurdertTidspunkt` på vurderinger som er hentet fra Spleis, er tidspunktet da den tidligste versjonen av vilkårsgrunnlaget med denne opptjeningsvurderingen ble opprettet i Spleis. Det er en beste gjetning og ikke nødvendigvis det faktiske tidspunktet for vurderingen.

## Moduler

- `sp-vilkarsproving`: selve appen.
- `migreringer`: Flyway-migreringer for databasen.
- `opprydding-dev`: sletter persondata i dev når det kommer `slett_person` på rapiden, og svarer med `person_slettet`.

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte

Interne henvendelser kan sendes via Slack i
kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).

## Kode generert av GitHub Copilot

Dette repoet bruker GitHub Copilot til å generere kode.
