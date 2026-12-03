# Wyniki skanów Trivy 0.76.0 - 2026-12-03

## frontend:prod

| Wymiar | Ilość podatności | ...z dostępnymi poprawkami |
|--------|------------------|--------------------------------|
| HIGH | 13 | 13 |
| CRITICAL | 0 | 0 |

## frontend:przed

| Wymiar | Ilość podatności | ...z dostępnymi poprawkami |
|--------|------------------|--------------------------------|
| HIGH | 13 | 13 |
| CRITICAL | 0 | 0 |

## backend:dev

| Wymiar | Ilość podatności | ...z dostępnymi poprawkami |
|--------|------------------|--------------------------------|
| HIGH | 1 | 1 |
| CRITICAL | 0 | 0 |

## backend:prod

| Wymiar | Ilość podatności | ...z dostępnymi poprawkami |
|--------|------------------|--------------------------------|
| HIGH | 1 | 1 |
| CRITICAL | 0 | 0 |

## Podsumowanie

* Zrobiono multi-stage build, dzięki czemu narzędzia używane jedynie np. do weryfikacji jakości nie trafiają do finalnego obrazu. Finalne obrazy są dzięki temu mniejsze, a co za tym idzie - mają mniejszą powierzchnię ataku.
* Przed sprawdzeniem za pomocą Trivy, zbudowano ponownie obrazy z flagą `--pull` - pobrano w ten sposób najnowsze wersje bazowych kontenerów.
* Wszystkie aktualnie widoczne podatności są do naprawienia. Aby je naprawić, musielibyśmy dodać krok do naszych Dockerfile - `apt upgrade` dla obrazów opartych na Debianie (python), `apk upgrade` dla obrazów opartych na Alpine (nginx).
* Skan zostanie powtórzony jutro.
