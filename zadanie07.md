Zadanie 1

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 7 (HIGH: 7, CRITICAL: 0)

maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker images 'breach-checker-*'

IMAGE                            ID             DISK USAGE   CONTENT SIZE   EXTRA
breach-checker-backend:dev       0e4e9631d8fb        254MB         55.7MB        
breach-checker-backend:latest    e8082d410ac8        257MB         56.3MB    U   
breach-checker-backend:prod      5494b922b71d        238MB         52.2MB        
breach-checker-backend:v1        301f8ca0d81b        223MB         48.6MB        
breach-checker-frontend:latest   5bad8a31bbbe        102MB         29.1MB    U   
breach-checker-frontend:prod     dc4d531add92        102MB         29.1MB        
breach-checker-frontend:przed    a4b8a9e8e7ac        229MB         60.4MB        
breach-checker-frontend:v4       a082897fbfda        221MB         57.6MB        
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 

breach-checker-frontend:przed (alpine 3.24.4)
=============================================
Total: 13 (HIGH: 13, CRITICAL: 0)

breach-checker-backend:dev (debian 13.8)
========================================
Total: 7 (HIGH: 7, CRITICAL: 0)

#Zadanie 2

docker compose -f docker-compose.yml up -d --build
[+] up 5/5
 ✔ Image breach-checker-backend        Built                                                                                           7.2s
 ✔ Image breach-checker-frontend       Built                                                                                           7.2s
 ✔ Container breach-checker-db-1       Healthy                                                                                         1.0s
 ✘ Container breach-checker-backend-1  Error dependency backend failed to start                                                        1.6s
 ✔ Container breach-checker-frontend-1 Recreated                                                                                       0.3s
dependency failed to start: container breach-checker-backend-1 exited (255)

docker compose logs backend
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

Gunicorn tworzy pliki tymczasowe dla workerów, a cały system plików jest tylko do odczytu.

Po zmianie tmpfs w docker-compose.yml
[+] up 5/5
 ✔ Image breach-checker-frontend       Built                                                                                           1.3s
 ✔ Image breach-checker-backend        Built                                                                                           1.3s
 ✔ Container breach-checker-db-1       Healthy                                                                                         0.6s
 ✔ Container breach-checker-backend-1  Healthy                                                                                         6.2s
 ✔ Container breach-checker-frontend-1 Started 

maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend touch /tmp/test                                                          
maksymilianfikus@MacBook-Air-Maksymilian breach-checker %  

brak wyniku (tmp jest zapisywalny)

maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend grep CapEff /proc/1/status                                               
CapEff: 0000000000000000

(zero uprawnień jądra)

Wynik testu w trybie deweloperskim:
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker compose exec backend pytest
======================================================================== test session starts =========================================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                                                                    

tests/test_check.py ........                                                                                                                                   [100%]

========================================================================= 8 passed in 0.02s ==========================================================================
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 


read_only: true chroni przed zmianą plików w kontenerze - atakujący nie zapisze skryptu, nie podmieni plików systemowych ani nie doinstaluje narzędzi, a zapisywać można tylko w /tmp (tmpfs w pamięci, znika po restarcie). cap_drop: ALL odbiera procesowi wszystkie uprawnienia jądra, a no-new-privileges blokuje zdobycie wyższych uprawnień przez programy setuid np. `su`. USER appuser zmienia tylko to, jako kto działa proces - root w kontenerze nadal mógłby zmienić każdy plik - a read_only blokuje zapis dla wszystkich użytkowników, także roota, i działa przy uruchomieniu, niezależnie od obrazu.

Zadanie 3

maksymilianfikus@MacBook-Air-Maksymilian lab07-sekret % docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
518fae1d84f8   9 seconds ago    RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      10 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      10 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      4 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      4 weeks ago      ADD alpine-minirootfs-3.22.8-aarch64.tar.gz …   9.2MB     buildkit.dockerfile.v0

maksymilianfikus@MacBook-Air-Maksymilian lab07-sekret % docker save -o obraz.tar sekret-demo:plik
maksymilianfikus@MacBook-Air-Maksymilian lab07-sekret % mkdir obraz && tar -xf obraz.tar -C obraz
maksymilianfikus@MacBook-Air-Maksymilian lab07-sekret % for f in obraz/blobs/sha256/*; do tar -tf "$f" 2>/dev/null | grep -qx 'tmp/klucz.txt' && tar -xOf "$f" tmp/klucz.txt; done
tajny-klucz-maksymilian
maksymilianfikus@MacBook-Air-Maksymilian lab07-sekret % 

RUN rm tworzy nową warstwę, która tylko oznacza plik jako usunięty; oryginalny plik nadal leży w warstwie utworzonej przez COPY klucz.txt, a obraz przechowuje wszystkie warstwy, więc każdy, kto ma obraz, odzyska klucz przez docker save. Klucz należało przekazać przez docker build --secret id=api_key,src=klucz.txt i RUN --mount=type=secret,id=api_key ... – wtedy jest dostępny jako plik tylko podczas tej jednej instrukcji i nie trafia ani do warstwy, ani do historii obrazu.