# Repo-oversikt for `geospy`

Hei! Her er en varm og strukturert gjennomgang av repoet slik det står nå. Målet er å gjøre det lett å se hva som allerede fungerer, hva som fortsatt er mer konseptuelt, og hvilke ting som bør fikses eller oppdateres før prosjektet føles mer robust og vedlikeholdbart.

## Kort oppsummert

`geospy` / `geospyer` er et lite Python-prosjekt som sender et bilde til en ekstern AI-basert geolokasjonstjeneste og forsøker å returnere hvor bildet ble tatt. Prosjektet kan brukes både som kommandolinjeverktøy og som Python-bibliotek.

Kjernen i prosjektet er enkel og forståelig: les bildefil, bygg en `multipart/form-data`-request, send den til en ekstern endpoint, parse tekstsvaret, og eksponer noen helper-metoder for land, by, forklaring, koordinater og Google Maps-lenke.

## Hva som fungerer i dag

### 1. Grunnleggende pakkeoppsett

Prosjektet har et enkelt `setup.py`-oppsett med pakkenavnet `geospyer`, `requests` som dependency, og en console script entry point for CLI-bruk.

Dette gjør at brukeren i prinsippet kan installere pakken og kjøre:

```bash
geospyer --image path/to/image.jpg
```

### 2. CLI-flyt

CLI-en gjør følgende:

- Leser inn `--image` fra argumentene.
- Viser en banner/disclaimer.
- Sender bildet til ekstern geolokasjonstjeneste.
- Printer svaret og en Google Maps-lenke dersom responsen er vellykket.

Dette er en fin og enkel brukerflyt for et lite verktøy.

### 3. Bibliotek-API

`GeoSpy`-klassen gir et API for å hente ut:

- `country(image_path)`
- `city(image_path)`
- `explanation(image_path)`
- `coordinates(image_path)`
- `maps(image_path)`
- `locate(image_path)`

Det gjør prosjektet mer nyttig enn bare et CLI-verktøy, fordi andre Python-prosjekter kan importere og bruke funksjonaliteten direkte.

### 4. Google Maps-lenke

Prosjektet har logikk for å gjøre koordinater om til en Google Maps-query. Det støtter både enkle lat/lon-verdier og noen graderetningsformater som `N`, `S`, `E` og `W`.

## Hva som virker konseptuelt eller uferdig

### 1. Avhengighet til uoffisiell ekstern tjeneste

Prosjektet er sterkt koblet til én hardkodet endpoint:

```text
locate-image-7cs5mab6na-uc.a.run.app
```

Dette gjør at prosjektet fungerer mer som en wrapper rundt en ekstern og sannsynligvis uoffisiell tjeneste enn som en stabil SDK. Hvis endpointen endres, rate-limites, blokkeres eller går ned, vil hele prosjektet slutte å fungere.

### 2. Parsing av svar er skjør

Metodene antar at svaret alltid kommer som tekstlinjer i en bestemt rekkefølge:

1. Country
2. City
3. Explanation
4. Coordinates

Hvis API-et endrer format, hvis et felt mangler, eller hvis forklaringen inneholder ekstra kolon/linjeskift, kan parsing bli feil.

### 3. `locate()` gjør flere nettverkskall

`locate()` henter først ett svar fra serveren, men kaller deretter `country()`, `city()`, `explanation()`, `coordinates()` og `maps()`. Hver av disse metodene sender bildet på nytt. Det betyr at én `locate()` kan føre til mange identiske nettverkskall for samme bilde.

Dette er både tregere, mer sårbart og potensielt belastende for tjenesten.

### 4. README og pakkenavn matcher ikke helt

README viser import slik:

```python
from geospy import GeoSpy
```

Men den faktiske pakken i repoet heter `geospyer`, og `GeoSpy` eksponeres fra `geospyer.__init__`. Riktig import ser derfor ut til å være:

```python
from geospyer import GeoSpy
```

Dette bør oppdateres for å unngå forvirring for nye brukere.

### 5. Lite testdekning

Det finnes ingen synlige tester i repoet akkurat nå. Siden prosjektet har nettverkskall og parsing av eksterne svar, hadde tester vært spesielt nyttige her.

## Ting som bør fikses først

### Prioritet 1: Stabiliser API-et internt

Lag én intern metode som:

1. Sender bildet én gang.
2. Parser responsen én gang.
3. Returnerer en strukturert dictionary/dataclass.

Da kan `country()`, `city()`, `coordinates()` osv. lese fra samme strukturerte resultat i stedet for å sende nye requests.

### Prioritet 2: Fiks README-importen

Oppdater README fra:

```python
from geospy import GeoSpy
```

til:

```python
from geospyer import GeoSpy
```

Dette er en liten endring, men veldig viktig for førsteinntrykket.

### Prioritet 3: Legg til robust feilhåndtering

Prosjektet bør håndtere:

- Manglende bildefil.
- Ugyldig filtype.
- Tom eller ugyldig JSON-respons.
- Serverfeil.
- Timeout.
- Endret responsformat.
- Koordinater som ikke kan parses.

CLI-en bør også returnere en tydelig exit code ved feil.

### Prioritet 4: Fjern eller bruk riktig dependency

`setup.py` lister `requests`, men koden bruker `http.client`. Enten bør prosjektet faktisk bruke `requests` for enklere og renere HTTP-kode, eller så bør dependency-en fjernes hvis den ikke trengs.

### Prioritet 5: Legg til tester

Forslag til første testpakke:

- Test parsing av normal respons.
- Test parsing når felt mangler.
- Test Maps-link for decimal-koordinater.
- Test Maps-link for graderetningsformat.
- Test at `locate()` ikke gjør unødvendige gjentatte requests etter refaktorering.

## Ting som bør oppdateres senere

### Dokumentasjon

README kan med fordel utvides med:

- Riktig import-eksempel.
- Eksempeloutput.
- Feilsøkingsseksjon.
- Mer tydelig forklaring av at tjenesten er ekstern og kan endre seg.
- Et lite “API reference”-avsnitt for `GeoSpy`-metodene.

### Pakking og metadata

Prosjektet bruker fortsatt et veldig enkelt `setup.py`. Det kan være fint å migrere til `pyproject.toml` på sikt, med moderne metadata og build-konfigurasjon.

### Typing og formattering

Legg gjerne til:

- Type hints.
- Formatter/linter, for eksempel Ruff.
- Konsistent kodeformat.
- Eventuelt `pre-commit` for lokale sjekker.

### Konfigurerbar endpoint

Endpointen bør kunne settes via:

- Constructor-argument.
- Environment variable.
- CLI flagg.

Det gjør prosjektet lettere å teste og mer fleksibelt hvis tjenesten flytter.

## Foreslått roadmap

### Fase 1: Rydding og quick wins

- Fiks README-importen.
- Legg til grunnleggende tester.
- Gjør HTTP-feil og parsing-feil tydeligere.
- Sørg for at `locate()` bare sender én request.

### Fase 2: Robust bibliotek

- Innfør en strukturert responsmodell.
- Skill nettverkskall fra parsinglogikk.
- Gjør endpoint konfigurerbar.
- Legg til timeouts og bedre exceptions.

### Fase 3: Moderne prosjektkvalitet

- Migrer til `pyproject.toml`.
- Legg til CI.
- Legg til Ruff/typing.
- Utvid dokumentasjonen med tydelige eksempler.

## Varm vurdering

Dette repoet har en god og enkel idé, og det er lett å forstå hva prosjektet prøver å gjøre. Det beste med koden er at den er liten, direkte og ikke overkomplisert. Samtidig er den nå i en fase hvor litt struktur og robusthet vil gi veldig mye verdi.

Den viktigste forbedringen er å gjøre prosjektet mindre skjørt: færre gjentatte nettverkskall, bedre parsing, tydeligere feil, og dokumentasjon som matcher faktisk pakkenavn. Når dette er på plass, vil `geospyer` føles mye mer trygt å bruke både som CLI og som bibliotek.
