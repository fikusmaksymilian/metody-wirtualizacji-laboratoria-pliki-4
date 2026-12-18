# Zadnanie 1

Dzialajacy run:
https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4/actions/runs/48784194732

Niedzialajacy run, jak wywalilem </h1>:
https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4/actions/runs/48784380113

htmlhint:
0.161                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)


W zielonym uruchomieniu job verify pobiera z rejestru oba obrazy z tagiem tego commita i uruchamia z nich projekt w konfigu produkcyjnym, więc test sprawdza dokładnie te obrazy, które trafią na produkcję. We wcześniejszej wersji pipeline z rejestru pochodził tylko backend, a frontend był budowany na runnerze z ./frontend, więc weryfikowany frontend nie był tym samym obrazem co publikowany


# Zadanie 2
Latest nadaje dopiero po weryfikacji (na zielono 5 jobow):
https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4/actions/runs/48786925795


Ustawienie backendu na 127.0.0.1 i pominiecie promote:
https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4/actions/runs/48787500163

Przywrocenie nasluchu na 0.0.0.0:
https://github.com/fikusmaksymilian/metody-wirtualizacji-laboratoria-pliki-4/actions/runs/48787977997

Po nieudanym uruchomieniu latest backendu nadal wskazywał na ostatni obraz, który przeszedł weryfikację, bo promote został pominięty – zepsuty obraz dostał tylko tag ze skrótem commita. Przed zmianą, latest wskazywał na zepsuty obraz, bo był publikowany razem z każdym obrazem jeszcze przed weryfikacją. i to ważne dla tego kto pobiera obraz bez tagu docker pull domyślnie bierze latest: dostałby obraz, który nie działa, choć przeszedł testy.

# Zadanie 3

# maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker pull --platform linux/amd64 ghcr.io/fikusmaksymilian/breach-checker-backend:latest
latest: Pulling from fikusmaksymilian/breach-checker-backend
83a14706aa6d: Pull complete 
8e57cd803efd: Pull complete 
30cf67d7101c: Pull complete 
e3e428093f5e: Pull complete 
286d8c291daa: Pull complete 
ba7782a85c05: Pull complete 
0fbe53f0f7f8: Pull complete 
a394d620d7de: Pull complete 
89b0f0f195b8: Pull complete 
Digest: sha256:9d3976be4f5d36ebc0af4e629f8895678714f9821ebe08925f5bf5ef733a895a
Status: Downloaded newer image for ghcr.io/fikusmaksymilian/breach-checker-backend:latest
ghcr.io/fikusmaksymilian/breach-checker-backend:latest
maksymilianfikus@MacBook-Air-Maksymilian breach-checker % 

# maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker pull --platform linux/amd64 ghcr.io/fikusmaksymilian/breach-checker-backend:$(git log -1 --format=%H)
c75f1f507b3bdaec1a0a1640c2ca298ee6cabd51: Pulling from fikusmaksymilian/breach-checker-backend
Digest: sha256:9d3976be4f5d36ebc0af4e629f8895678714f9821ebe08925f5bf5ef733a895a
Status: Downloaded newer image for ghcr.io/fikusmaksymilian/breach-checker-backend:c75f1f507b3bdaec1a0a1640c2ca298ee6cabd51
ghcr.io/fikusmaksymilian/breach-checker-backend:c75f1f507b3bdaec1a0a1640c2ca298ee6cabd51

# maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker images --digests ghcr.io/fikusmaksymilian/breach-checker-backend
REPOSITORY                                        TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
ghcr.io/fikusmaksymilian/breach-checker-backend   c75f1f507b3bdaec1a0a1640c2ca298ee6cabd51   sha256:9d3976be4f5d36ebc0af4e629f8895678714f9821ebe08925f5bf5ef733a895a   9d3976be4f5d   2 minutes ago   212MB
ghcr.io/fikusmaksymilian/breach-checker-backend   latest                                     sha256:9d3976be4f5d36ebc0af4e629f8895678714f9821ebe08925f5bf5ef733a895a   9d3976be4f5d   2 minutes ago   212MB

# maksymilianfikus@MacBook-Air-Maksymilian breach-checker % docker push ghcr.io/fikusmaksymilian/breach-checker-backend:proba-bez-logowania
The push refers to repository [ghcr.io/fikusmaksymilian/breach-checker-backend]
286d8c291daa: Layer already exists 
30cf67d7101c: Layer already exists 
83a14706aa6d: Layer already exists 
e3e428093f5e: Layer already exists 
a394d620d7de: Layer already exists 
ba7782a85c05: Layer already exists 
89b0f0f195b8: Layer already exists 
0fbe53f0f7f8: Layer already exists 
8e57cd803efd: Layer already exists 
error from registry: unauthenticated: User cannot be authenticated with the token provided.

Oba tagi mają ten sam digest sha256:9d3976be, czyli wskazują na dokładnie tę samą zawartość, latest to tylko druga etykieta na obrazie, który promote oznaczył po udanej weryfikacji. Pull zadziałał bez logowania, bo pakiet jest publiczny. Push nowego tagu się nie udał, bo zapis zawsze wymaga uwierzytelnienia tokenem z prawem zapisu - token z zakresem write:packages z kroku 1 dawał właśnie to prawo

Push istniejącego latest po wylogowaniu nie zgłosił błędu, bo identyczny manifest i warstwy już były w rejestrze - Docker niczego nie wysłał, więc nie było zapisu. Na Macu z Apple Silicon potrzebne było --platform linux/amd64, bo pipeline buduje obraz tylko dla amd64.