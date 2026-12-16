# Docker Compose i Electric Blue Updates

Na własnym Debianie uruchamiam i utrzymuję usługi przez Docker Compose. Oddzielam konfigurację od danych trwałych, podłączam udziały SMB z TrueNAS i sprawdzam logi, gdy usługa nie działa.

Napisałem też Electric Blue Updates, panel do podglądu kontenerów i wersji obrazów na dwóch hostach. Mogę wybrać kontenery do automatycznej aktualizacji, sprawdzić historię wersji i wykonań lub pobrać ją w CSV. Kod sprawdza start nowego kontenera i podejmuje próbę przywrócenia poprzedniego, jeśli aktualizacja się nie powiedzie.

![Electric Blue Updates: kontenery i harmonogram na danych demonstracyjnych](assets/electric-blue-updates-demo.png)

## Zarządzanie usługami w Portainerze

Do bieżącego podglądu kontenerów i usług używam również Portainera. Poniżej dwa środowiska Docker w jednym widoku: środowisko lokalne oraz Debian podłączony przez agenta. Portainer to gotowe narzędzie, które skonfigurowałem; Electric Blue Updates to osobny panel, który napisałem.

![Portainer: dwa środowiska Docker, adresy i szczegóły infrastruktury zasłonięte](assets/portainer-dwa-srodowiska.png)

**Narzędzia:** Debian, Docker Compose, Portainer, TrueNAS, SMB, Python, Flask, SQLite, HTML, CSS, JavaScript.

Zrzut przedstawia widok demonstracyjny z przykładowymi danymi. Nie udostępniam dostępu do działającego panelu.

[Wróć do portfolio](README.md)
