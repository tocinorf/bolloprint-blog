---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: podłącz wszystkie drukarki 3D"
description: "Agent jako aplikacja Home Assistant OS: dodaj go jednym przyciskiem, powiąż i podłącz Bambu Lab, Prusę czy Klippera przez sieć lokalną, bez chmury."
date: 2027-01-02
updated: 2027-01-02
tags: [poradniki]
---

Jeśli w twoim warsztacie dzień i noc działa Home Assistant, masz już za sobą
najtrudniejszą część stawiania **agenta lokalnego**: znalezienie komputera,
który jest zawsze włączony i stoi w tej samej sieci co twoje drukarki.

Agent to mały program, który rozmawia z drukarkami przez twoją własną sieć
i przekazuje BolloPrint to, co widzi. W Home Assistant instaluje się jako
**aplikacja**, z własnego sklepu z aplikacjami Home Assistant, a z twoim
warsztatem wiążesz go jednym przyciskiem.

- **Żadnych kodów ani kluczy do kopiowania**: wiążesz go z jego strony
  i potwierdzasz w BolloPrint.
- **Nie ruszasz routera**: żadnych otwartych portów ani stałego IP.
- **Dba o siebie sam**: agent aktualizuje się sam, a aplikacja wtedy, gdy Home
  Assistant ci to zaproponuje.

## Czego potrzebujesz

- **Home Assistant OS**, czyli instalacji, która ma sklep z aplikacjami. Jeśli
  twój Home Assistant działa w Dockerze („Container”), nie ma aplikacji:
  zainstaluj agenta przez Dockera, jak opisuje
  [artykuł o Dockerze](/blog/install-bolloprint-agent-docker).
- **Urządzenia 64-bitowego**: mini-PC albo komputera z procesorem Intel lub AMD,
  Raspberry Pi 4 lub 5 albo Home Assistant Green lub Yellow. Raspberry Pi 3 ani
  żaden system 32-bitowy się nie nadaje.
- Żeby Home Assistant był **w tej samej sieci co twoje drukarki**. Jeśli działa
  na maszynie wirtualnej, jej sieć musi być w trybie **mostu** (bridge), a nie NAT.
- Bycia **właścicielem** warsztatu w BolloPrint: agenta można powiązać tylko
  z twoim warsztatem.

## 1. Dodaj BolloPrint do swojego Home Assistant

Można go dodać na dwa sposoby. Oba prowadzą do tego samego miejsca.

### Opcja A: przyciskiem (automatycznie)

Na komputerze albo telefonie podłączonym do sieci warsztatu otwórz BolloPrint
i przejdź do **Ustawienia → Drukarki → Agent lokalny → Nowy agent**. W sekcji
**Z pakietem lub instalatorem** wybierz **Home Assistant** i kliknij **Dodaj
do Home Assistant**.

![Karta Home Assistant w BolloPrint, z przyciskiem Dodaj do Home Assistant i trzema krokami instalacji](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

Przycisk otwiera **My Home Assistant**, stronę Home Assistant, która przenosi cię
do twojego własnego Home Assistant. Nie wie, gdzie jest twój, więc **za pierwszym
razem poprosi o jego adres**: ten sam, który wpisujesz w przeglądarce, żeby wejść
do Home Assistant, na przykład `http://homeassistant.local:8123` albo
`http://192.168.1.50:8123`. Zapisuje się tylko w tej przeglądarce.

![My Home Assistant prosi o adres twojego Home Assistant, z informacją, że zapisuje się tylko w twojej przeglądarce](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Od tej pory pokazuje **Your instance URL** z tym adresem (ołówek pozwala go
zmienić) i wystarczy kliknąć **Open link**.

![My Home Assistant gotowy do otwarcia linku w twoim Home Assistant, z zapisanym adresem poniżej](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Twój Home Assistant zapyta, czy chcesz dodać repozytorium aplikacji BolloPrint
(`github.com/bolloprint/agent-home-assistant`). Kliknij **Dodaj**.

![Home Assistant prosi o dodanie repozytorium aplikacji BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Opcja B: ręcznie

Jeśli przycisk nie przenosi cię do twojego Home Assistant (inna przeglądarka,
inny adres), dodaj repozytorium sam:

1. W Home Assistant przejdź do **Ustawienia → Aplikacje → Sklep
   z aplikacjami**.
2. Otwórz menu **⋮** w prawym górnym rogu i wejdź w **Repozytoria**.

![Menu ⋮ sklepu z aplikacjami z pozycją Repozytoria](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Kliknij **Dodaj**, wklej `https://github.com/bolloprint/agent-home-assistant`
   i kliknij **Dodaj**.

![Okno dodawania repozytorium z adresem repozytorium BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

BolloPrint ma wtedy własną sekcję w sklepie.

## 2. Zainstaluj i uruchom aplikację

**BolloPrint Agent** pojawia się już w sklepie z aplikacjami, we własnej sekcji
BolloPrint: to ta z psem BolloPrint. Otwórz ją i kliknij **Zainstaluj**. Home
Assistant sam przygotuje aplikację; trwa to minutę lub dwie.

![Aplikacja BolloPrint Agent w Home Assistant, gotowa do instalacji](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Potem kliknij **Uruchom** i zostaw włączoną opcję **Uruchamianie przy starcie**,
żeby agent wracał sam za każdym razem, gdy Home Assistant się zrestartuje.

![Działająca aplikacja z włączoną opcją Uruchamianie przy starcie i przyciskiem Otwórz interfejs użytkownika](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Powiąż go ze swoim warsztatem

Kliknij **Otwórz interfejs użytkownika** na stronie aplikacji. Strona agenta
otworzy się w nowej karcie: widnieje na niej, że agent nie należy jeszcze do
żadnego warsztatu, i krótki kod.

![Strona agenta z kodem i przyciskiem Powiąż z BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Kliknij **Powiąż z BolloPrint**. Przeniesie cię do BolloPrint (zaloguj się na
swoje konto, jeśli o to poprosi):

1. Wybierz warsztat.
2. Sprawdź, czy kod jest **taki sam** jak na stronie agenta.
3. Przejrzyj nazwę proponowaną dla agenta, zmień ją, jeśli chcesz, i potwierdź.

![Potwierdzanie powiązania w BolloPrint: warsztat, kod i nazwa agenta](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Wracasz na stronę agenta, która pokazuje już, że jest powiązany z twoim
warsztatem. W BolloPrint, w **Ustawienia → Drukarki → Agent lokalny**, agent
w niecałą minutę pojawi się jako **Online**, z logo Home Assistant, i zacznie
szukać twoich drukarek.

![Agent Home Assistant na liście agentów lokalnych w BolloPrint: Online, z logo Home Assistant i swoją wersją](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Zrób to z sieci warsztatu
Strona agenta otwiera się tylko w twojej sieci lokalnej. Jeśli wchodzisz do Home
Assistant z zewnątrz (przez zdalny dostęp albo VPN), **Otwórz interfejs
użytkownika** się nie załaduje. Powiąż agenta z komputera albo telefonu
podłączonego do sieci warsztatu.
:::

W BolloPrint nie trzeba niczego tworzyć: to potwierdzenie powiązania dodaje
agenta do listy.

## Jeśli port 8257 jest już zajęty

Strona agenta używa portu **8257** na urządzeniu z Home Assistant. Jeśli coś
innego już go używa, aplikacja zatrzymuje się zaraz po starcie, a jej zakładka
**Log** pokazuje `address already in use`. Otwórz zakładkę **Konfiguracja**
aplikacji, w sekcji **Sieć** wpisz inny numer (na przykład 8364), kliknij
**Zapisz** i zgódź się, gdy Home Assistant zapyta, czy zrestartować aplikację.
**Otwórz interfejs użytkownika** prowadzi już do nowego portu, a agent pozostaje
powiązany.

## Aktualizacje

Aktualizują się tu dwie rzeczy i prawie nigdy nie musisz nic robić:

- **Agent**, czyli to, co rozmawia z twoimi drukarkami, aktualizuje się sam za
  każdym razem, gdy BolloPrint opublikuje nową wersję.
- **Aplikacja**, czyli to, co uruchamia agenta w Home Assistant, aktualizuje się,
  gdy Home Assistant powiadomi cię o nowej wersji **BolloPrint Agent**: kliknij
  **Aktualizuj** na jej stronie albo włącz **Automatyczna aktualizacja**
  i zapomnij o sprawie.

Aktualizacja nigdy nie zrywa powiązania agenta. Jego tożsamość jest zapisana
w danych aplikacji, które trafiają też do kopii zapasowych Home Assistant.

## Przeniesienie lub usunięcie

Jeśli zainstalujesz aplikację ponownie albo postawisz ją na **innym Home
Assistant**, powiąż ją jeszcze raz: będzie to **nowy agent**. Dodaj z nim swoje
drukarki, a przejdą ze swoim numerem i całą historią. Potem usuń starego agenta,
który zostanie bez drukarek.

Żeby usunąć go całkowicie, najpierw usuń agenta w BolloPrint (**⋮** → **Usuń**
w jego wierszu). Po kilku sekundach jego strona znów zaproponuje **Powiąż
z BolloPrint**. Potem odinstaluj aplikację w Home Assistant i, jeśli nie jest ci
już potrzebne, usuń repozytorium w **Repozytoria**.

Jeśli odinstalujesz aplikację, nie usuwając wcześniej agenta, w BolloPrint
zostanie jako **Rozłączony**: usuń go z jego menu **⋮**.

## Coś nie działa?

Najpierw zajrzyj do zakładki **Log** aplikacji w Home Assistant: widać tam, co
robi agent, a jeśli się zatrzyma, dlaczego. Najczęstsze potknięcia:

- **Aplikacja nie pojawia się w sklepie**: w sklepie z aplikacjami **⋮** →
  **Sprawdź aktualizacje** i odśwież stronę.
- **Nie da się jej zainstalować**: urządzenie jest 32-bitowe. Aplikacja wymaga
  64 bitów.
- **Nie znajduje żadnej drukarki**: Home Assistant i drukarki nie są w tej samej
  sieci albo maszyna wirtualna używa NAT. Dodaj je przez IP, a będą działać tak
  samo.
- **Przy powiązaniu nie widać twojego warsztatu**: tylko właściciel warsztatu
  może powiązać agenta.

Żeby dodać swoje drukarki marka po marce, skorzystaj z
[poradnika o sieci lokalnej](/blog/connect-printers-local-network-agent). Wszystko inne, krok po kroku, znajdziesz w przewodniku
[**Agent w Home Assistant**](/help/agente-en-home-assistant).

Miłego śledzenia drukarek, z Home Assistant w roli mostu.

![Bollo, maskotka BolloPrint, obok logo Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
