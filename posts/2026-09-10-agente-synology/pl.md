---
slug: install-bolloprint-agent-synology
title: "Synology: podłącz wszystkie swoje drukarki 3D"
description: "Pakiet DSM: instalujesz go z Centrum pakietów i wiążesz jednym kliknięciem. Twoje Bambu Lab, Prusa czy Klipper przez sieć lokalną, bez chmury."
date: 2026-12-27
updated: 2026-12-27
tags: [poradniki]
---

Jeśli masz w warsztacie Synology, masz już gdzie postawić agenta BolloPrint.
Jest włączony dniem i nocą, stoi w tej samej sieci co drukarki i już teraz
obsługuje resztę twoich małych usług.

Agent przychodzi jako **pakiet DSM**: instaluje się jak każda inna aplikacja
Synology i pojawia się w menu głównym DSM. Bez Dockera, bez Container Managera,
bez wklejania tekstu i bez kopiowania kodów. Zarezerwuj sobie dziesięć minut.

:::info
Ten tekst dotyczy wyłącznie **instalacji agenta na Synology**. Czym jest agent,
jakie marki obsługuje i jak dodać każdą drukarkę, znajdziesz w
[poradniku o sieci lokalnej](/blog/connect-printers-local-network-agent). Gdy
skończysz tutaj, przejdź do niego.
:::

## Dlaczego na NAS-ie, a nie na twoim laptopie

Bo agent przydaje się tylko wtedy, gdy nie śpi. Jeśli postawisz go na
komputerze, który wyłączasz, wychodząc z warsztatu, tych godzin nie zobaczysz:
ani co się wydrukowało, ani ile to trwało, ani czy wydruk nie stanął o trzeciej
w nocy. NAS i tak jest włączony.

Reszta przychodzi gratis: jest w sieci drukarek, dzięki czemu sam je znajduje,
i jest lekki: NAS dalej robi wszystko inne tak jak wcześniej.

:::info 💡 Nie, nie musisz ruszać routera
Agent **sam łączy się** z BolloPrint, tak jak wtedy, gdy otwierasz stronę
internetową. Nigdy nie przyjmuje połączeń z internetu: żadnych otwartych portów,
stałego IP ani reguł zapory. Działa tak samo za domowym routerem, jak i na
światłowodzie z CGNAT.
:::

## Czego potrzebujesz na początek

Lepiej sprawdzić to teraz niż w połowie:

- **DSM 7 lub nowszy.** Znajdziesz to w **Panel sterowania → Centrum
  informacji**. Z DSM 6 nie działa.
- **Procesor twojego NAS-a.** W tym samym **Centrum informacji**. Intel lub
  AMD to 64 bity; przy ARM karta twojego modelu na stronie Synology mówi, czy
  jest 64-, czy 32-bitowy. Będzie ci to potrzebne, żeby wybrać plik do pobrania.
- **Konto administratora DSM.** Tylko administratorzy mogą instalować pakiety
  i otwierać stronę agenta.
- **Bycie właścicielem warsztatu w BolloPrint.** Przy powiązywaniu agenta
  pojawiają się tylko warsztaty, których jesteś właścicielem.
- **NAS i drukarki w tej samej sieci.** W oddzielnych sieciach (VLAN-ach) agent
  działa tak samo, ale każdą drukarkę trzeba będzie dodać po jej IP.

## 1. Pobierz pakiet

W BolloPrint przejdź do **Ustawienia → Drukarki → Agent lokalny → Nowy agent**
i wybierz **Synology**.

Jest tam jeden przycisk pobierania dla każdego typu procesora: **Intel lub AMD
(64-bit)**, **ARM (64-bit)** i **ARM (32-bit)**. Kliknij swój. Pobierze się plik
z końcówką `.spk`: to pakiet DSM. Jeśli nie wiesz który, link tuż pod
przyciskami zaprowadzi cię na stronę Synology, gdzie sprawdzisz to dla swojego
modelu.

![Nowy agent → Synology w BolloPrint: trzy przyciski pobierania, po jednym na typ procesora, a pod nimi trzy kroki instalacji](/blog/media/2026-09-10-agente-synology/01-new-agent-synology.png)

Zwróć uwagę, czego na tym ekranie **nie ma**: żadnego kodu, klucza ani niczego
do utworzenia. Agent powstaje w chwili, gdy go powiązujesz, w kroku 3.

## 2. Zainstaluj go z Centrum pakietów

Otwórz DSM w przeglądarce i przejdź do **Centrum pakietów**. W prawym górnym
rogu kliknij **Instalacja ręczna**, potem **Przeglądaj**, wybierz pobrany przed
chwilą plik `.spk` i kliknij **Dalej**.

![Instalacja ręczna w Centrum pakietów DSM: wybrany pakiet agenta i przycisk Next](/blog/media/2026-09-10-agente-synology/02-manual-install.png "60%")

DSM ostrzeże cię, że pakiet nie jest publikowany przez Synology. Zaakceptuj,
żeby kontynuować.

Kreator pokaże jedno jedyne ustawienie: **port strony agenta**, z wpisanym już
**8257**. Zostaw go tak, chyba że DSM powie, że jest zajęty; wtedy wpisz
**8364**. Kliknij **Dalej**, a w podsumowaniu **Gotowe**.

![Kreator instalacji pakietu: port strony agenta, 8257, i co zrobić potem](/blog/media/2026-09-10-agente-synology/03-install-wizard.png "60%")

Po minucie pakiet pokazuje się jako **Uruchomiony**, a **BolloPrint Agent**
pojawia się w menu głównym DSM.

:::info 💡 „Ten pakiet nie jest zgodny z twoim modelem”
Pobrałeś pakiet dla innego procesora. Wróć do BolloPrint i pobierz ten drugi.
:::

## 3. Powiąż go ze swoim warsztatem

To krok, który zastępuje dawne „skopiuj ten kod i wklej go tam”.

Otwórz **menu główne** DSM (ikona w lewym górnym rogu) i kliknij **BolloPrint
Agent**. W nowej karcie otworzy się strona samego agenta: mówi, że nie należy on
jeszcze do żadnego warsztatu, i pokazuje krótki **kod**.

![Menu główne DSM z zaznaczoną ikoną BolloPrint Agent](/blog/media/2026-09-10-agente-synology/04a-dsm-main-menu.webp "75%")

![Strona agenta, jeszcze niepowiązanego, z jego kodem i przyciskiem Powiąż z BolloPrint](/blog/media/2026-09-10-agente-synology/04-agent-page.png "60%")

Kliknij **Powiąż z BolloPrint**. Otworzy się BolloPrint (zaloguj się, jeśli
trzeba) i zapyta, do którego warsztatu go dodajesz. Potem pokaże ci
**urządzenie** — nazwę twojego NAS-a i „Synology” — oraz **kod**. Sprawdź, czy
to **ten sam** kod, który pokazywała strona agenta, i kliknij **Dodaj do
warsztatu**.

![BolloPrint prosi o potwierdzenie agenta: urządzenie AST-SYN01 · Synology, ten sam kod co na stronie agenta i Dodaj do warsztatu](/blog/media/2026-09-10-agente-synology/05-confirm.png "60%")

Wracasz na stronę agenta, która teraz pokazuje **Powiązany z** i twój warsztat.

:::warning 🔐 Potwierdzaj tylko to, co sam przed chwilą kliknąłeś
Jeśli kiedykolwiek dostaniesz link do „dodania agenta”, o który nie prosiłeś,
zamknij go. Agenta powiązuje się tylko z jego własnej strony, a na Synology tę
stronę może otworzyć tylko administrator twojego NAS-a.
:::

## 4. Sprawdź, czy działa

W BolloPrint, w **Ustawienia → Drukarki → Agent lokalny**, jest już agent
z nazwą twojego NAS-a i logo Synology, w stanie **Online**. To dobry znak:
oznacza, że cały obieg działa.

![Agent Synology w stanie Online w Ustawienia → Drukarki → Agent lokalny, a pod nim drukarki znalezione w sieci lokalnej](/blog/media/2026-09-10-agente-synology/06-agent-online.png "75%")

Mniej więcej po minucie zaczyna znajdować drukarki w twojej sieci. Pojawiają się
w **Drukarki w sieci lokalnej** i stamtąd je dodajesz; te, które nie pojawią się
same, dodasz przez **Dodaj po IP**. Jak to zrobić dla każdej marki, znajdziesz
w [poradniku o sieci lokalnej](/blog/connect-printers-local-network-agent).

## Aktualizacja

**Prawie nigdy nie musisz nic robić:** agent aktualizuje się sam. Gdy wychodzi
nowa wersja, pobiera ją, sprawdza, czy pochodzi od nas, i uruchamia się z nią
ponownie.

Tylko jeśli BolloPrint powiadomi cię, że agent wymaga **ręcznej aktualizacji**,
robisz to sam, a polega to na **zainstalowaniu nowego pakietu na ten, który już
masz**: pobierz go ponownie z tego samego miejsca w BolloPrint (**Agent lokalny →
Nowy agent → Synology**), a w **Centrum pakietów → Instalacja ręczna** wybierz
nowy plik. DSM widzi, że pakiet jest już zainstalowany, i go aktualizuje, nie
pytając ponownie o port. Agent pozostaje powiązany z tym samym warsztatem, z tymi
samymi drukarkami i całą ich historią. Nie trzeba niczego powiązywać od nowa.

Gdy pakiet trafi do katalogu Centrum pakietów Synology, Centrum pakietów samo
cię powiadomi, a aktualizacja będzie kwestią jednego kliknięcia.

:::warning Nie odinstalowuj, żeby zaktualizować
Odinstalowanie usuwa tożsamość agenta: to, co zainstalujesz potem, będzie
**nowym** agentem, którego trzeba powiązać od nowa. Żeby zaktualizować, zawsze
instaluj na istniejący.
:::

## Przeniesienie albo start od nowa

Agenta nie da się „przenieść”, ale nie ma takiej potrzeby: przenosi się
drukarki, i to z całą ich historią.

1. Zainstaluj pakiet na nowym NAS-ie i go powiąż. Pojawi się jako drugi
   agent.
2. Otwórz każdą drukarkę przez **Edytuj** w jej menu **⋮** i przełącz ją na
   nowego agenta.
3. Gdy stary agent nie będzie miał już drukarek, **usuń go** z menu **⋮** w jego
   wierszu.

Żeby usunąć agenta na dobre: w DSM **Centrum pakietów → BolloPrint Agent →
Akcja → Odinstaluj**, a potem **usuń** agenta z jego menu **⋮** w BolloPrint.
W odwrotnej kolejności też to zadziała: gdy tylko usuniesz go w BolloPrint, agent
to zauważy, zapomni swoje powiązanie, a jego strona znów zaproponuje **Powiąż
z BolloPrint**. Tak czy inaczej nic nie przepada: jeśli później ponownie dodasz
którąś z jego drukarek, wróci ona ze swoim numerem i swoją historią.

## Gdy coś nie działa

| Co widzisz | Co to zwykle jest |
|---|---|
| Kreator mówi, że port 8257 jest zajęty | Używa go inna aplikacja na NAS-ie. Wpisz 8364 i kontynuuj. |
| „Nie jest zgodny z twoim modelem” | Pakiet dla innego procesora. Pobierz właściwy. |
| Przy otwieraniu BolloPrint Agent pojawia się prośba o zalogowanie do DSM | Otwórz go z menu głównego DSM, zalogowany jako administrator. |
| Strona mówi, że agent nie odpowiada | Pakiet jest zatrzymany albo właśnie się uruchamia. W Centrum pakietów kliknij **Akcja → Uruchom** i poczekaj kilka sekund. |
| Przy powiązywaniu nie widać twojego warsztatu | Pojawiają się tylko warsztaty, których jesteś **właścicielem**. Poproś właściciela, żeby to on go powiązał. |
| „To żądanie powiązania jest nieprawidłowe” albo wygasło | Wróć na stronę agenta i ponownie kliknij **Powiąż z BolloPrint**. |
| Po restarcie NAS-a długo nie wraca | Daj mu kilka minut: uruchamia się razem z DSM i sam ponawia próby, dopóki NAS nie ma internetu. |
| Nie znajduje żadnej drukarki | Ta sama sieć? Jeśli nie, dodaj je po IP. Jeśli jakaś została właśnie włączona, kliknij **Szukaj teraz**. Jeśli masz włączoną zaporę DSM, zezwól na porty BolloPrint Agent (pojawia się na liście aplikacji przy tworzeniu reguły). |

## Wolisz Dockera?

Jeśli na twoim NAS-ie działa już Container Manager i wolisz trzymać wszystko
w kontenerach, agent działa też jako kontener. Kroki znajdziesz w
[Agent w Dockerze](/blog/install-bolloprint-agent-docker). W większości warsztatów pakiet
jest prostszy: to aplikacja DSM jak każda inna, którą wiążesz jednym kliknięciem.

Ciesz się drukarkami zawsze na oku, a Synology niech służy za most.

![Bollo, maskotka BolloPrint, obok logo Synology](/blog/media/2026-09-10-agente-synology/10-bollo.webp "60%")

## Powiązana dokumentacja

- [Agent na Synology](/help/agente-en-synology) — pełny przewodnik: instalacja, aktualizacja, przeniesienie, odinstalowanie i co zrobić, gdy coś nie działa
- [Agent lokalny](/help/el-agente-local) — co robi, kilka agentów i diagnostyka
- [Drukarki w sieci lokalnej](/help/impresoras-por-red-local) — dodawanie maszyn
- [Obsługiwane drukarki](/help/impresoras-compatibles) — sprawdź tutaj swój model
