---
slug: install-bolloprint-agent-docker
title: "Docker: podłącz wszystkie swoje drukarki 3D"
description: "NAS, mini-PC lub Raspberry Pi z Dockerem: wklej docker-compose z BolloPrint i podłącz Bambu Lab, Prusę czy Klippera przez sieć lokalną."
date: 2026-12-29
updated: 2026-12-29
tags: [poradniki]
---

**Agent lokalny** to mały program, który rozmawia z drukarkami przez twoją
własną sieć i przekazuje BolloPrint to, co widzi. Jeśli w warsztacie jest już
komputer z **Dockerem**, ten komputer to wszystko, czego potrzebuje agent.

- **Dowolny komputer z Dockerem**: NAS, mini-PC, komputer w warsztacie,
  Raspberry Pi albo serwer, który już masz. Także z **Portainerem**.
- **Jeden plik, już wypełniony**: BolloPrint daje ci manifest z kluczami twojego
  agenta w środku. Nie ma nic do edytowania.
- **Nie ruszasz routera**: żadnych otwartych portów, stałego IP ani reguł
  zapory.
- **Aktualizuje się sam**: gdy wychodzi nowa wersja, sam ją instaluje.

:::info 💡 Twój komputer to Synology, QNAP, TrueNAS, PC z Windows albo Home Assistant?
W takim razie najpierw zajrzyj do jego pakietu: instaluje się jak każda inna
aplikacja i wiąże jednym kliknięciem, bez żadnego manifestu. Wszystkie znajdziesz w
[poradniku o sieci lokalnej](/blog/connect-printers-local-network-agent). Docker jest na całą resztę.
:::

## Czego potrzebujesz

- Komputera w warsztacie, który jest **zawsze włączony**.
- **Dockera** z **Docker Compose** albo **Portainera**.
- Najlepiej, żeby komputer był **w tej samej sieci co drukarki**, wtedy agent
  znajdzie je sam.

Agent jest lekki: nie potrzebuje mocnego komputera, manifest ogranicza go do
512 MB pamięci, a obraz działa tak samo na Intel/AMD, jak i na ARM.

:::info 💡 Docker Desktop na Windows lub Macu
Tam Docker działa wewnątrz maszyny wirtualnej, która nie widzi twojej sieci, więc
drukarki nie są wykrywane automatycznie. Agent działa dokładnie tak samo; po prostu
dodajesz każdą drukarkę po jej IP. W Windows
[instalator dla Windows](/blog/install-bolloprint-agent-windows) nie ma tego ograniczenia.
:::

## 1. Utwórz agenta w BolloPrint

W BolloPrint przejdź do **Ustawienia → Drukarki**, otwórz zakładkę **Agent
lokalny** i kliknij **Nowy agent**. Padnie pytanie **Gdzie go zainstalujesz?**:
wybierz **Docker**, w sekcji **W kontenerze**.

![Okno Nowy agent lokalny: pakiety dla Synology, QNAP, Windows, Home Assistant i TrueNAS oraz Docker i Kubernetes w sekcji W kontenerze](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Nadaj mu nazwę, która za pół roku nadal będzie ci coś mówić: **gdzie stoi, a nie
czym jest**. „Parter” czy „Hala 2” są w porządku; „Agent 1” już nie. Potem kliknij
**Utwórz agenta**.

![Krok 2 z 3: nazwa agenta, Parter, i przycisk Utwórz agenta](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Skopiuj manifest

Teraz BolloPrint pokazuje ci **manifest**: krótki plik `docker-compose.yml` z kodem
twojego agenta, jego tożsamością i właściwą wersją **już wpisanymi w środku**.
Zostaw wybraną zakładkę **Docker Compose**, kliknij **Kopiuj** i zapisz go
w bezpiecznym miejscu. Potem kliknij **Zapisz**.

![Manifest Docker Compose nowego agenta, z jego dwoma kluczami (tu rozmytymi) i przyciskiem Kopiuj](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Skopiuj go teraz: klucze są pokazywane tylko raz
Nie przechowujemy ich, więc nie możemy pokazać ci ich ponownie. Jeśli zgubisz
manifest, nic się nie stanie: otwórz agenta przyciskiem **Edytuj** (w jego menu
**⋮**), przejdź do **Wdrożenie** i kliknij **Wygeneruj klucze ponownie**. Jeśli
agent nigdy się nie połączył, nic nie zostanie odcięte.
:::

Są dwie linie, które warto rozumieć, nawet jeśli nie będziesz ich ruszać:

- `BP_AGENT_CODE` i `BP_AGENT_INSTANCE_ID` to **klucze agenta**: w którym
  warsztacie pracuje i kim jest. Traktuj je jak hasło.
- `network_mode: host` pozwala agentowi **widzieć twoją sieć**, żeby znaleźć
  drukarki. Nie otwiera żadnego portu.

## 3. Uruchom go na swoim komputerze

Wklej manifest **bez zmian**. Wybierz sposób, w jaki korzystasz z Dockera:

**Docker Compose.** Utwórz folder, na przykład `bolloprint-agent`, zapisz w nim
manifest jako `docker-compose.yml` i z tego folderu uruchom:

```
docker compose up -d
```

**Portainer.** Przejdź do **Stacks → Add stack**, nadaj mu nazwę `bolloprint-agent`,
wklej manifest do **Web editor** i kliknij **Deploy the stack**.

Wklejasz cały manifest, który wygląda mniej więcej tak. Twój ma twoje dwa klucze
tam, gdzie tutaj jest `<…>`: zawsze kopiuj ten z BolloPrint, nie ten.

```yaml
services:
  bolloprint-agent:
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
    container_name: bolloprint_agent
    restart: unless-stopped
    network_mode: host
    mem_limit: 512m
    pids_limit: 512
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    environment:
      BP_AGENT_CODE: <kod twojego agenta>
      BP_AGENT_INSTANCE_ID: <tożsamość twojego agenta>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**Menedżer kontenerów twojego NAS-a.** Jeśli twój NAS ma własny (na przykład
**Container Manager** w Synology), utwórz nowy **projekt** i wklej manifest jako
jego `docker-compose.yml`. To Docker Compose z interfejsem graficznym.

## 4. Sprawdź, czy jest online

Po powrocie do BolloPrint wiersz agenta pokazuje **Niezainstalowany**, dopóki nie
połączy się po raz pierwszy. To nie błąd: po prostu jeszcze go nie uruchomiłeś.
Jego przycisk **Zainstaluj** pokazuje skróconą wersję tych kroków, gdybyś jej
potrzebował.

![Nowy agent Docker, Niezainstalowany, z przyciskiem Zainstaluj, nad innym agentem, który jest Online](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

W niecałą minutę od uruchomienia kontenera zmienia stan na **Online**, z nazwą
komputera, na którym działa, i swoją wersją. Nie poprosi cię o autoryzację:
ta instalacja jest już autoryzowana.

![Agent Docker Online, z logo Dockera, nazwą komputera i swoją wersją](/blog/media/2026-11-03-docker-agent/06-online.png)

Jeśli nie pojawia się jako online, sprawdź, co mówi agent na tym komputerze:

```
docker logs bolloprint_agent --tail 50
```

Prawie zawsze chodzi o jedną z trzech rzeczy: manifest wklejono **tylko
w części**, komputer **nie ma internetu** albo **zapora** blokuje ruch wychodzący.

Od tej chwili twoje drukarki pojawiają się same w **Drukarki w sieci lokalnej**,
gotowe do kliknięcia **Dodaj**. Resztę drogi, marka po marce, znajdziesz
w poradniku
[podłącz drukarki przez własną sieć](/blog/connect-printers-local-network-agent).

## Aktualizacja

Od wersji **2026.1.1** agent **aktualizuje się sam**: pobiera nową wersję,
sprawdza, czy naprawdę pochodzi od nas, i uruchamia się z nią ponownie. Nigdy
nie robi tego, gdy któraś z jego drukarek drukuje. Nie ruszasz swojego pliku.

Coś musisz zrobić tylko wtedy, gdy BolloPrint poprosi cię o ręczną aktualizację
(agent zainstalowany dawno temu, sprzed automatycznych aktualizacji), i jest
tego niewiele: zmień **tylko wersję** na końcu linii `image:` i wdróż ponownie.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

Właściwa wersja to ta z linii `image:` w zakładce **Wdrożenie** agenta
(**⋮ → Edytuj**). Potem, z folderu twojego `docker-compose.yml`:

```
docker compose pull
docker compose up -d
```

W Portainerze otwórz stack, zmień wersję, włącz **Re-pull image and
redeploy** i kliknij **Update the stack**.

![Zakładka Wdrożenie agenta: manifest z CHANGE_ME zamiast kluczy i Wygeneruj klucze ponownie na dole](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Nie wklejaj manifestu z zakładki Wdrożenie w miejsce swojego pliku
W przypadku istniejącego agenta BolloPrint pokazuje **CHANGE_ME** tam, gdzie
powinny być klucze, bo ich nie przechowuje. Jeśli wkleisz go w miejsce swojego
pliku, agent straci klucze. Zmień tylko wersję.
:::

## Przeniesienie na inny komputer

Tożsamość agenta jest **w manifeście**, więc ten sam plik uruchomiony na innej
maszynie **to nadal ten sam agent**, ze wszystkimi swoimi drukarkami i bez
autoryzowania czegokolwiek.

1. Zatrzymaj go na starym komputerze: `docker compose down` w jego folderze albo
   usuń stack w Portainerze.
2. Skopiuj `docker-compose.yml` na nowy komputer i uruchom go tam poleceniem
   `docker compose up -d`.

Zatrzymaj stary **wcześniej**: dwa komputery z tymi samymi kluczami jednocześnie
w kółko wybijają się nawzajem z połączenia.

## Kiedy wygenerować klucze ponownie

**Wygeneruj klucze ponownie** (w zakładce **Wdrożenie** agenta) tworzy nowy kod
i nową tożsamość i pokazuje ci nowy manifest. Używaj tego tylko wtedy, gdy
**zgubiłeś manifest** albo podejrzewasz, że **ktoś jeszcze ma twoje klucze**.
Natychmiast odcina działającego agenta, dopóki nie wdrożysz nowego manifestu
w miejsce starego.

Do aktualizacji agenta nigdy nie jest to potrzebne.

## Najczęstsze pytania

### Czy potrzebuję jednego agenta na każdą drukarkę?

Nie. **Jeden agent obsługuje cały park maszyn.** Miej ich kilka tylko wtedy, gdy
masz oddzielne sieci albo różne lokale, po jednym na każde miejsce.

### Czy mogę użyć tego samego manifestu na dwóch komputerach?

Nie. Dla dwóch komputerów utwórz w BolloPrint dwa agenty, każdy z własnym manifestem.

### Co się stanie, jeśli wyłączę komputer?

Nic. Gdy wróci, agent sam połączy się ponownie. A jeśli padnie ci internet,
agent dalej odczytuje drukarki i wysyła wszystko, gdy połączenie wróci.

### Jak go usunąć?

Usuń go w BolloPrint (**⋮ → Usuń** w jego wierszu), a potem zatrzymaj i usuń
kontener na swoim komputerze (`docker compose down`). Jego drukarki zachowają
swój numer i historię, jeśli później dodasz je ponownie.

:::info 💡 Potrzebujesz pomocy?
Utwórz zgłoszenie do [wsparcia](/help/soporte) z menu **Pomoc** w BolloPrint.
Ostatnie linie
`docker logs bolloprint_agent` to pierwsze, o co cię poprosimy.
:::

## Powiązana dokumentacja

- [Agent w Dockerze](/help/agente-en-docker): wszystkie kroki i wszystkie szczegóły
- [Agent lokalny](/help/el-agente-local): która instalacja ci pasuje
- [Drukarki w sieci lokalnej](/help/impresoras-por-red-local): dodawanie drukarek
- [Kompatybilne drukarki](/help/impresoras-compatibles): znajdź swój model
