Zadanie 1:
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend pytest -v
==================================== test session starts ====================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                           

tests/test_check.py::test_leaked_hash_is_found PASSED                                 [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                            [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                   [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                       [ 50%]
tests/test_check.py::test_uppercase_hash_found PASSED                                 [ 62%]
tests/test_check.py::test_hash_too_short PASSED                                       [ 75%]
tests/test_check.py::test_non_hex PASSED                                              [ 87%]
tests/test_check.py::test_non_json PASSED                                             [100%]

===================================== 8 passed in 0.03s =====================================
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 

Po usunieciu lower()
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend pytest
====================== test session starts =======================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                

tests/test_check.py ....F...                               [100%]

============================ FAILURES ============================
___________________ test_uppercase_hash_found ____________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:25: AssertionError
==================== short test summary info =====================
FAILED tests/test_check.py::test_uppercase_hash_found - assert 400 == 200
================== 1 failed, 7 passed in 0.05s ===================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"

Wyjasnienie:
Testy z zajęć wysyłają skróty zapisane wyłącznie małymi literami, wiec z nim i bez niego wynik jest ten sam. Dopiero test ze skrótem wielkimi literami (LEAKED.upper()) sprawdza przypadek, w którym normalizacja jest potrzebna: bez .lower() skrót nie pasuje do wyrażenia i backend go odrzuca.


Zadanie 2
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose stop db
[+] stop 1/1
 ✔ Container breach-checker-db-1 Stopped                                                                            0.1s
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % curl -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
HTTP 500
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose logs --tail 20 backend
backend-1  |     conn = connect()
backend-1  |            ^^^^^^^^^
backend-1  |   File "/app/app.py", line 11, in connect
backend-1  |     return psycopg2.connect(
backend-1  |            ^^^^^^^^^^^^^^^^^
backend-1  |   File "/usr/local/lib/python3.12/site-packages/psycopg2/__init__.py", line 122, in connect
backend-1  |     conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
backend-1  |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
backend-1  | psycopg2.OperationalError: could not translate host name "db" to address: Name or service not known
backend-1  | 
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:30] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:35] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:41] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:46] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:51] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:38:56] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:39:01] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:39:06] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:39:11] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [27/Nov/2026 13:39:16] "GET /health HTTP/1.1" 200 -
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose restart backend
[+] restart 0/1
 ⠙ Container breach-checker-backend-1 Restarting 

 maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose ps -a 
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                          PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    5 hours ago      Exited (1) 31 seconds ago       
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         5 hours ago      Exited (0) About a minute ago   
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   49 minutes ago   Up 45 minutes                   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 

maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 


blad.html zawierał stronę debuggera: nazwę wyjątku, pełny ślad stosu, ścieżki plików w kontenerze i fragmenty kodu źródłowego backendu. Na serwerze produkcyjnym byłby to wyciek informacji: atakujący poznałby strukturę aplikacji, użyte biblioteki z wersjami, nazwę hosta bazy i kod, w którym może szukać podatności. Dodatkowo debugger w trybie debug pozwala wykonywać kod Pythona na serwerze, dlatego tryb debug nigdy nie może działać na produkcji.


Zadanie3

Przed poprawka
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % curl http://localhost:8080/nginx.conf
server {
    listen 80;

    
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }


    location /api/ {
        proxy_pass http://backend:5000/;
    }
}

Po poprawce
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % curl -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.10
Date: Fri, 27 Nov 2026 12:53:45 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive


Dlaczego obraz produkcyjny frontendu nie ma tego problemu i dlaczego montowanie caego katalogu projektu do katalogu serwowanego przez serwer WWW jest ryzykowne?

 Obraz produkcyjny frontendu nie ma tego problemu, bo frontend/Dockerfile kopiuje do katalogu strony tylko trzy wymienione z nazwy pliki index.html style.css script.js, a nginx.conf trafia osobno poza katalog serwowany przez nginx. Montowanie całego katalogu projektu do katalogu serwowanego przez serwer WWW jest ryzykowne, bo każdy plik, który się w nim znajdzie a przy nieuwadze nawet .env z hasłami czy katalog .git, staje się publicznie dostępny pod adresem strony.