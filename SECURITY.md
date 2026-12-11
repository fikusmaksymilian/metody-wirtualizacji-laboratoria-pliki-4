Data skanu: 2026-12-04

| Obraz | Rozmiar | HIGH/CRITICAL (wszystkie) | HIGH/CRITICAL (z poprawką) |
| breach-checker-backend:dev | 254 MB | 54 (HIGH 54, CRITICAL 0) | 7 |
| breach-checker-backend:prod | 238 MB | 54 (HIGH 54, CRITICAL 0) | 7 |
| breach-checker-frontend:przed | 229 MB | 13 (HIGH 13, CRITICAL 0) + pakiety Node.js (htmlhint) | 13 |
| breach-checker-frontend:prod | 102 MB | 13 (HIGH 13, CRITICAL 0) | 13 |

Frontend budujemy w dwóch etapach (multi-stage): Node.js, npm i htmlhint zostają w etapie lint, więc obraz końcowy jest ponad dwa razy mniejsz. Obrazy produkcyjne przebudowano z --pull, a backend działa jako użytkownik, bez trybu debug. Wszystkie wykryte podatności pochodzą z obrazów bazowych, nie z kodu aplikacji: 47 podatności w backendzie nie ma jeszcze poprawki i czeka na aktualizację dystrybucji, a poprawki dla pozostałych są już wydane, ale nie trafiły jeszcze do oficjalnych obrazów bazowych. Skan powtarzamy co tydzień oraz po każdej zmianie obrazu bazowego lub zależności, a obrazy przebudowujemy z --pull, gdy pojawi się nowa wersja bazy.