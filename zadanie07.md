# Zadanie 07

## 1. Raport podatności

Patrz `SECURITY.md`.

Total:

```
breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)
```

```
breach-checker-frontend:przed (alpine 3.24.4)
=============================================
Total: 13 (HIGH: 13, CRITICAL: 0)
```

```
breach-checker-backend:dev (debian 13.8)
========================================
Total: 1 (HIGH: 1, CRITICAL: 0)
```

```
breach-checker-backend:prod (debian 13.8)
=========================================
Total: 1 (HIGH: 1, CRITICAL: 0)
```

W tym przypadku --pull nie zmienił wyników - bazowe obrazy dalej mają taką samą wersję, jak ostatnio. Tak czy siak, większa zmiana byłaby w kontenerze `backend`, który jest oparty o większy obraz bazowy i ma więcej pakietów, oraz więcej podatności.

## 2. Utwardzenie kontenera w działaniu

Błąd:

```
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

```
[main] breach-checker >> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
[main] breach-checker >> docker compose exec backend touch /tmp/test
[main] breach-checker >> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
```

Testy w deweloperce:

```
[main] breach-checker >> docker compose exec backend pytest
======================== test session starts =========================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                    

tests/test_check.py ........                                   [100%]

========================= 8 passed in 0.05s ==========================
```

Ustawienia:

* `read_only` sprawia, że system plików kontenera (nie wolumeny) staje się tylko do odczytu
* `cap_drop` `ALL` odbiera wszystkie uprawnienia jądra/capabilities
* `no-new-privileges:true` - proces nie może uzyskać nowych uprawnień np. setuid

`read_only` sprawia, że cały system plików nie może być zmieniony, niezależnie od użytkownika lub uprawnień na plikach (chown itp); USER appuser sprawia tylko, że aplikacjja jest wykonywana jako użytkownik, który może nie mieć uprawnień do nadpisywania plików, ale nie musi.

## 3. Sekret w usuniętym pliku

Historia obrazu:

```
lab07-sekret >> docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
940f3d1c2030   9 seconds ago    RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     0B        buildkit.dockerfile.v0
<missing>      9 seconds ago    RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   0B        buildkit.dockerfile.v0
<missing>      10 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        24B       buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.3MB     buildkit.dockerfile.v0
```

Odzyskana zawartość pliku:

```
lab07-sekret >> for f in obraz/blobs/sha256/*; do tar -tf "$f" 2>/dev/null | grep -qx 'tmp/klucz.txt' && tar -xOf "$f" tmp/klucz.txt; done
tajny-klucz-artur-weber
```

`RUN rm` usuwa jedynie plik z finalnego obrazu, jednak zostaje on w poprzednich warstwach. Poprawnie przekazuje się go poprzez `--secret id=nazwa_klucza,src=sciezka_klucza.txt` - wtedy nie ma COPY, i klucz nie zostaje nigdzie w obrazie.
