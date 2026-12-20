---
slug: install-bolloprint-agent-windows
title: "Windows: podłącz wszystkie swoje drukarki 3D"
description: "Komputer w warsztacie, który się nie wyłącza? Zainstaluj agenta, powiąż go i podłącz Bambu Lab, Prusę czy Klippera przez sieć lokalną, bez chmury."
date: 2026-12-20
updated: 2026-12-20
tags: [poradniki]
---

Prawie każdy warsztat ma taki komputer: ten w kącie, na którym działa slicer,
drukują się etykiety wysyłkowe i który tak naprawdę nigdy się nie wyłącza.
Ten komputer to wszystko, czego potrzebuje **agent lokalny**.

Agent to mały program, który rozmawia z drukarkami przez twoją własną sieć
i przekazuje BolloPrint to, co widzi. W Windows instaluje się jak każdy inny
program, działa po cichu w tle i wiąże się z twoim warsztatem jednym
kliknięciem.

- **Żadnych kodów ani kluczy do kopiowania**: wiążesz go z jego strony i potwierdzasz w BolloPrint.
- **Bez Dockera**: to zwykły instalator dla Windows.
- **Nie ruszasz routera**: żadnych otwartych portów ani stałego IP.
- **Aktualizuje się sam**: gdy wychodzi nowa wersja, sam ją instaluje.

## Czego potrzebujesz

- **Komputera z 64-bitowym Windows 10 lub 11**, z procesorem Intel lub AMD.
- Żeby ten komputer był **zawsze włączony** i **w tej samej sieci co drukarki**.
  Jeśli przejdzie w uśpienie, BolloPrint przestaje widzieć drukarki, dopóki nie wróci.
- Możliwości **instalowania programów** na tym komputerze: Windows poprosi
  o uprawnienia administratora.
- Bycia **właścicielem** warsztatu w BolloPrint: tylko właściciel może dodać
  agenta.

Nie trzeba niczego wcześniej tworzyć w BolloPrint. Agent dołącza do twojego
warsztatu w chwili powiązania.

## 1. Pobierz instalator z BolloPrint

W BolloPrint przejdź do **Ustawienia → Drukarki**, otwórz zakładkę **Agent
lokalny** i kliknij **Nowy agent**. W sekcji **Z pakietem lub instalatorem**
wybierz **Windows** i kliknij **Pobierz dla Windows**.

![Karta Windows w oknie Nowy agent w BolloPrint: przycisk Pobierz dla Windows i trzy kroki Jak go zainstalować](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

Karta streszcza w trzech krokach to, co cię teraz czeka. Nie ma tam nic do
tworzenia ani wypełniania: agent sam pojawi się na tej liście, gdy tylko go
powiążesz.

Zawsze pobieraj go stamtąd: tam jest właściwa wersja. Jeśli przeglądarka
ostrzeże cię, że ten plik nie jest często pobierany, wybierz **Zachowaj**.

## 2. Przejdź przez ostrzeżenie Windows

Nasz instalator nie ma jeszcze podpisu cyfrowego, więc Windows traktuje go
jak nieznany program. Po otwarciu zobaczysz niebieski ekran: **System Windows
ochronił ten komputer**. Tak ma być:

1. Kliknij **Więcej informacji**.

![Ostrzeżenie SmartScreen w Windows z zaznaczonym Więcej informacji](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Kliknij **Uruchom mimo to**.

![Windows SmartScreen po kliknięciu Więcej informacji, z przyciskiem Uruchom mimo to](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Potem Windows zapyta, czy zezwalasz tej aplikacji na wprowadzanie zmian na
urządzeniu. Kliknij **Tak**: agent potrzebuje tego, żeby zainstalować się jako
usługa i móc znaleźć twoje drukarki w sieci.

:::warning Nie pojawia się „Uruchom mimo to”?
W takim razie twój komputer ma włączoną funkcję **Inteligentna kontrola aplikacji**
(*Smart App Control*). Blokuje ona programy bez podpisu i nie pozwala robić
wyjątków. Nie zalecamy jej wyłączania. Lepiej umieść agenta na **innym zawsze
włączonym urządzeniu w tej samej sieci** (NAS, Raspberry Pi, inny komputer):
wszystkie znajdziesz w
[poradniku o sieci lokalnej](/blog/connect-printers-local-network-agent).
:::

## 3. Przejdź przez kreatora

To krótka sprawa:

1. Wybierz język i zostaw proponowany folder.
2. W kroku **Strona agenta** zostaw port **8257**. Zmieniasz go tylko wtedy,
   gdy inny program na komputerze już go używa; w takim przypadku spróbuj **8364**.
3. Kliknij **Instaluj**.

![Krok kreatora ze stroną agenta i portem 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Na koniec zostaw zaznaczone pole **Otwórz stronę agenta, aby go powiązać**
i kliknij **Zakończ**.

![Ostatni krok kreatora z zaznaczonym polem Otwórz stronę agenta, aby go powiązać](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

W tym momencie agent działa już jako usługa systemu Windows: uruchamia się
razem z komputerem, pracuje dalej, nawet gdy nikt nie jest zalogowany, i ma małą
**ikonę BolloPrint** obok zegara.

## 4. Powiąż go ze swoim warsztatem

W przeglądarce otwiera się strona agenta. Widnieje na niej, że agent nie należy
jeszcze do żadnego warsztatu, i krótki **kod**. Zwróć na niego uwagę i kliknij
**Powiąż z BolloPrint**.

![Strona agenta z kodem i przyciskiem Powiąż z BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

Otwiera się BolloPrint. Zaloguj się kontem właściciela, jeśli sesja nie była
otwarta. Jeśli jesteś właścicielem kilku warsztatów, padnie pytanie **Do którego
warsztatu go dodajesz?**

![Wybór warsztatu, do którego dodajesz agenta](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Potem zobaczysz potwierdzenie: nazwę twojego komputera i **kod**. Sprawdź, czy
to ten sam kod co na stronie agenta, nadaj agentowi nazwę, którą rozpoznasz
(lepiej od miejsca, w którym stoi, np. „Biuro”, niż „Agent 1”) i kliknij **Dodaj
do warsztatu**.

![Potwierdzenie w BolloPrint: komputer, zgodny kod i nazwa agenta](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Tylko jeśli to ty kliknąłeś przycisk
Potwierdzaj tylko wtedy, gdy przed chwilą kliknąłeś **Powiąż z BolloPrint** na
swoim własnym komputerze. Jeśli ktoś przysłał ci link, żeby „dodać agenta”,
zamknij go.
:::

## 5. Sprawdź, czy działa

Trafiasz do **Ustawienia → Drukarki → Agent lokalny**, gdzie na liście jest twój
nowy agent, **Online**, z logo Windows. Strona agenta na twoim komputerze
pokazuje teraz **Powiązany z** i nazwę twojego warsztatu.

![Agent Windows Online w BolloPrint, z logo Windows i swoją wersją](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

W ciągu kilku minut drukarki, które znajdzie w twojej sieci, zaczną się
pojawiać w **Drukarki w sieci lokalnej** (kliknij **Szukaj teraz**, jeśli
właśnie którąś włączyłeś). Dodaj te, które chcesz:
[poradnik o sieci lokalnej](/blog/connect-printers-local-network-agent) prowadzi
cię marka po marce.

## Ikona obok zegara

Ikona BolloPrint to twój skrót do agenta. Jednym kliknięciem otwierasz stronę
agenta; pod prawym przyciskiem sprawdzisz, czy agent działa, możesz go
odinstalować albo ukryć ikonę. Jeśli nie widzisz jej obok zegara, jest pod
strzałką **^** z ukrytymi ikonami.

![Menu ikony BolloPrint na pasku zadań Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Ukrycie ikony niczego nie zatrzymuje: agent działa dalej, a ikona wróci przy
następnym logowaniu. W menu Start masz też **Agent BolloPrint**.

## Aktualizacja

Nie musisz nic robić. Gdy wychodzi nowa wersja, agent ją pobiera, sprawdza, czy
naprawdę pochodzi od nas, i uruchamia się z nią ponownie. Twoje drukarki, ich
historia i powiązanie z warsztatem zostają bez zmian.

Jeśli kiedyś zechcesz zaktualizować go sam, pobierz instalator ponownie z tego
samego miejsca i zainstaluj go **na** tym, który masz. Kreator pamięta twój
folder i port, więc wystarczy klikać **Dalej** do końca, a agent pozostaje tym
samym agentem w tym samym warsztacie. Nie trzeba go wcześniej odinstalowywać
ani ponownie wiązać.

## Przeniesienie lub usunięcie

Ponowna instalacja na **tym samym komputerze** niczego nie zmienia: agent
pamięta, kim jest, i wraca powiązany.

Przeniesienie na **inny komputer** oznacza postawienie nowego agenta: zainstaluj
go tam, powiąż i dodaj do niego swoje drukarki. Przechodzą do niego z całą
historią. Potem usuń starego agenta w BolloPrint (**⋮** → **Usuń** w jego
wierszu) i odinstaluj go ze starego komputera.

Żeby usunąć go z warsztatu, usuń go w BolloPrint (**⋮** → **Usuń** w jego
wierszu). Agent zauważy to w ciągu kilku sekund, a jego strona znów zaproponuje
**Powiąż z BolloPrint**; jeśli powiążesz go ponownie, wejdzie jako nowy agent.

Żeby go odinstalować, kliknij prawym przyciskiem ikonę BolloPrint → **Odinstaluj…**
albo przejdź do **Ustawienia systemu Windows → Aplikacje → Zainstalowane aplikacje**,
znajdź **BolloPrint Agent** i odinstaluj go stamtąd. Znikają program, usługa,
ikona i jego uprawnienie w zaporze. Jeśli nie będziesz go już używać, usuń go
też w BolloPrint.

## Coś nie działa?

- **Strona agenta się nie otwiera**: kliknij prawym przyciskiem ikonę BolloPrint.
  Jeśli pokazuje, że agent nie odpowiada, uruchom komputer ponownie. Jeśli to nie
  pomoże, możliwe, że inny program używa portu: uruchom instalator jeszcze raz
  i wybierz **8364**.
- **„Link wygasł lub został już użyty”**: potwierdzenie jest ważne tylko przez
  kilka minut. Kliknij ponownie **Powiąż z BolloPrint**.
- **Przy powiązaniu nie widać twojego warsztatu**: tylko właściciel warsztatu
  może powiązać agenta.
- **Nie znajduje drukarek**: komputer i drukarki nie są w tej samej sieci (VPN,
  sieć dla gości albo osobne wi-fi to uniemożliwiają). Dodaj je przez IP,
  a będą działać tak samo.
- **Co noc się rozłącza**: komputer przechodzi w uśpienie. W **Ustawienia
  systemu Windows → System → Zasilanie** ustaw, żeby po podłączeniu do zasilania
  nigdy nie przechodził w uśpienie.

Wszystko inne, krok po kroku, znajdziesz w przewodniku
[**Agent na Windows**](/help/agente-en-windows).

Ciesz się drukarkami zawsze na oku, a komputer w warsztacie niech służy za most.

![Bollo, maskotka BolloPrint, obok logo Windows](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
