# Zadanie 09

## 1. Metryki usługi log

```
docker compose exec prometheus wget -qO- http://log:5001/metrics
# HELP python_gc_objects_collected_total Objects collected during gc
# TYPE python_gc_objects_collected_total counter
python_gc_objects_collected_total{generation="0"} 607.0
python_gc_objects_collected_total{generation="1"} 256.0
python_gc_objects_collected_total{generation="2"} 0.0
# HELP python_gc_objects_uncollectable_total Uncollectable objects found during GC
# TYPE python_gc_objects_uncollectable_total counter
python_gc_objects_uncollectable_total{generation="0"} 0.0
python_gc_objects_uncollectable_total{generation="1"} 0.0
python_gc_objects_uncollectable_total{generation="2"} 0.0
# HELP python_gc_collections_total Number of times this generation was collected
# TYPE python_gc_collections_total counter
python_gc_collections_total{generation="0"} 74.0
python_gc_collections_total{generation="1"} 6.0
python_gc_collections_total{generation="2"} 0.0
# HELP python_info Python platform information
# TYPE python_info gauge
python_info{implementation="CPython",major="3",minor="12",patchlevel="16",version="3.12.16"} 1.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.5637632e+07
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 3.403776e+07
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.79751997353e+09
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 0.12
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 9.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 1.048576e+06
# HELP log_attempts_total Ilość logów
# TYPE log_attempts_total counter
[main] breach-checker >> docker compose exec prometheus wget -qO- http://log:5001/metrics
# HELP python_gc_objects_collected_total Objects collected during gc
# TYPE python_gc_objects_collected_total counter
python_gc_objects_collected_total{generation="0"} 607.0
python_gc_objects_collected_total{generation="1"} 256.0
python_gc_objects_collected_total{generation="2"} 0.0
# HELP python_gc_objects_uncollectable_total Uncollectable objects found during GC
# TYPE python_gc_objects_uncollectable_total counter
python_gc_objects_uncollectable_total{generation="0"} 0.0
python_gc_objects_uncollectable_total{generation="1"} 0.0
python_gc_objects_uncollectable_total{generation="2"} 0.0
# HELP python_gc_collections_total Number of times this generation was collected
# TYPE python_gc_collections_total counter
python_gc_collections_total{generation="0"} 74.0
python_gc_collections_total{generation="1"} 6.0
python_gc_collections_total{generation="2"} 0.0
# HELP python_info Python platform information
# TYPE python_info gauge
python_info{implementation="CPython",major="3",minor="12",patchlevel="16",version="3.12.16"} 1.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.5637632e+07
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 3.4430976e+07
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.79751997353e+09
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 0.14
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 9.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 1.048576e+06
# HELP log_attempts_total Ilość logów
# TYPE log_attempts_total counter
log_attempts_total{found="False"} 1.0
log_attempts_total{found="True"} 1.0
# HELP log_attempts_created Ilość logów
# TYPE log_attempts_created gauge
log_attempts_created{found="False"} 1.7975200131656475e+09
log_attempts_created{found="True"} 1.7975200176537502e+09
```

2026-12-17 16:07:30 | 1
2026-12-17 16:08:00 | 1
2026-12-17 16:08:30 | 1
2026-12-17 16:09:00 | 1

Etykietą licznika jest tylko found, bo tylko takie dane podajemy w metryce (zlicza ona tylko logi, nie zawiera listy hashy).

Licznik po restarcie usługi `log` zresetuje się, bo nie jest nigdzie przechowywany na starcie.

## 2. Usługa `log` w pipeline

https://github.com/aweber0000/breach-checker/actions/runs/50086672755/job/154422329205

```
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-17T15:20:42Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-17T15:20:42+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Test dymny sprawdza usługę log, aby upewnić się, że nie zepsuła się - niepoprawne działanie tej usługi nie zepsuje głównego programu, ale może spowolnić jego działanie (będzie czekał na zapytanie i dostawał timeouty).

## 3. Cache

> Cache - szybko, ale nieaktualnie: sprawdź (curl z sekcji 4) skrót hasła Kot-w-Kapeluszu-2026, którego nie ma w próbce: bc45408273d7e1914b741c3407b0b559764f7876 - wynik "found": false. Następnie dodaj ten skrót do bazy i od razu sprawdź go ponownie:

```
$ curl -X POST http://localhost:8080/api/check --json '{"hash": "'$(echo Kot-w-Kapeluszu-2026 | sha1sum | cut -d" " -f1)'"}'
{
  "found": false
}
$ docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
$ curl -X POST http://localhost:8080/api/check --json '{"hash": "'$(echo Kot-w-Kapeluszu-2026 | sha1sum | cut -d" " -f1)'"}'
{
  "found": false
}

[main] breach-checker >> dc exec redis redis-cli GET 5934b701ce3aac406afdd1cea3c2982da77f1c30
"0"
[main] breach-checker >> dc exec redis redis-cli TTL 5934b701ce3aac406afdd1cea3c2982da77f1c30
(integer) 232
$ dc exec redis redis-cli DEL 5934b701ce3aac406afdd1cea3c2982da77f1c30

$ curl -X POST http://localhost:8080/api/check --json '{"hash": "'$(echo Kot-w-Kapeluszu-2026 | sha1sum | cut -d" " -f1)'"}'
{
  "found": true
}

backend-1   | check: hash=5934b... cache=miss
backend-1   | 172.18.0.6 - - [17/Dec/2026 15:28:25] "POST /check HTTP/1.1" 200 -
backend-1   | 127.0.0.1 - - [17/Dec/2026 15:28:27] "GET /health HTTP/1.1" 200 -
backend-1   | check: hash=5934b... cache=hit
backend-1   | 172.18.0.6 - - [17/Dec/2026 15:28:28] "POST /check HTTP/1.1" 200 -
backend-1   | check: hash=5934b... cache=hit
backend-1   | 172.18.0.6 - - [17/Dec/2026 15:28:28] "P

dc stop redis

backend-1   | check: hash=5934b... cache=niedostępny
backend-1   | 172.18.0.6 - - [17/Dec/2026 15:29:58] "POST /check HTTP/1.1" 200 -
backend-1   | check: hash=5934b... cache=niedostępny
```

Backend odpowiadał `false` choć skrót był w bazie, bo czytał przestarzałą wartość z cache'a, który pamiętał poprzednią wartość.

Jak to naprawić:

- Skrócić TTL elementów w cache'u;
- Stworzyć osobny skrypt lub API do dodawania haseł które przy okazji usuwa klucz z cache'u.

Gdyby w find_cached nie było `except redis.RedisError`, to brak połączenia z cache'em zakończyłby program - mimo, że cache nie jest wymagany do działania, bo rezultat można zczytać z bazy.
