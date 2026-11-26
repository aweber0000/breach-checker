# Zadanie 06

## Własne testy

Wynik testów:

```
docker compose exec backend pytest -v======================== test session starts =========================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                    

tests/test_check.py::test_leaked_hash_is_found PASSED          [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED     [ 25%]
tests/test_check.py::test_missing_hash_field PASSED            [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED [ 50%]
tests/test_check.py::test_uppercase_hash_is_recognized PASSED  [ 62%]
tests/test_check.py::test_short_hash_is_denied PASSED          [ 75%]
tests/test_check.py::test_nonhex_characters_are_denied PASSED  [ 87%]
tests/test_check.py::test_non_json_request_is_denied PASSED    [100%]

========================= 8 passed in 0.07s ==========================
```

(4 ostatnie są nowo dodane)

Wyniki bez `.lower()` w kodzie backendu:

```
docker compose exec backend pytest -v
======================== test session starts =========================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                    

tests/test_check.py::test_leaked_hash_is_found PASSED          [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED     [ 25%]
tests/test_check.py::test_missing_hash_field PASSED            [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED [ 50%]
tests/test_check.py::test_uppercase_hash_is_recognized FAILED  [ 62%]
tests/test_check.py::test_short_hash_is_denied PASSED          [ 75%]
tests/test_check.py::test_nonhex_characters_are_denied PASSED  [ 87%]
tests/test_check.py::test_non_json_request_is_denied PASSED    [100%]

============================== FAILURES ==============================
_________________ test_uppercase_hash_is_recognized __________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_recognized(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:27: AssertionError
====================== short test summary info =======================
FAILED tests/test_check.py::test_uppercase_hash_is_recognized - assert 400 == 200
==================== 1 failed, 7 passed in 0.11s =====================
```

Nie działa test `test_uppercase_hash_is_recognized`, który sprawdza, czy hash pisany dużymi literami jest rozpoznawany.

Wielkość znaków w heksadecymalnym hashu nie ma znaczenia (znaki reprezentują cyfry szestnastkowe - 0xA to to samo co 0xa, 0xB = 0xb, itp.); .lower() w backendzie sprawia, że wszystkie hashe są sprowadzone do małych liter. Testy z zajęć nie wykryly usunięcia .lower(), bo używają hashy, które już mają jedynie małe litery.

## Awaria a blokada

`curl` z błędem:

```
curl -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
HTTP 500
```

```
docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                      PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    22 minutes ago   Exited (1) 9 seconds ago    
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         30 minutes ago   Exited (0) 23 seconds ago   
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   30 minutes ago   Up 30 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

| Element  | Krok 4 | Zadanie 2 |
|----------|-----------|
| Status w `docker compose ps` | wszystko `Healthy` | db `Exited`, backend `Healthy`; po restarcie samego backendu - również `Exited` (nie uruchamia się) |
| CPU w `docker stats` | Niskie | Niskie |
| Ostatnie linie logów | `check=...` i cisza, bez `POST` | traceback, `psycopg2.OperationalError: could not translate host name "db" to address: Name or service not known` |
| Co dostał klient | Gateway timeout (502) | Błąd 500 |
| Po jakim czasie | Po ~60s | Natychmiastowo |


Plik `blad.html` zawierał błąd z Flaska - pokazuje dokładny błąd, który zwraca serwer, oraz umozliwia uruchomienie konsoli po podaniu PINu debugowania. Dzieje się tak, ponieważ jest włączony tryb debugowania - na serwerze produkcyjnym byłaby to luka bezpieczeństwa, ponieważ ktoś mógłby zobaczyć fragmenty naszego kodu w tracebacku, lub zdobyć dostęp do konsoli testowej bruteforce'ując kod PIN.

## Frontend w trybie deweloperskim

Przed poprawką:

```
curl http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
```

Po poprawce:

```
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.31.10</center>
</body>
</html>
```

Obraz produkcyjny nie ma tego problemu, ponieważ robi w Dockerfile'u COPY, który ignoruje to, co jest w pliku .dockerignore; montowanie folderu jako wolumen nie czyta zawartości tego pliku, tylko montuje cały folder - więc oprócz nginx.conf byłby tam jeszcze Dockerfile i sam .dockerignore. Montowanie całego katalogu projektu jest więc ryzykowne, ponieważ jest duże prawdopodobieństwo, że udostępnimy jakiś plik, który nie powinien być publiczny - np. .env lub inny plik konfiguracyjny.

## Zadanie dodatkowe


