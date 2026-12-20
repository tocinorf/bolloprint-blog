---
slug: install-bolloprint-agent-windows
title: "Windows: liga todas as tuas impressoras 3D"
description: "Um PC na oficina que nunca se desliga? Instala o agente com o assistente, liga-o e junta as tuas Bambu Lab, Prusa ou Klipper pela rede local, sem a nuvem."
date: 2026-12-20
updated: 2026-12-20
tags: [tutoriais]
---

Quase todas as oficinas têm um: o PC do canto que corre o fatiador, imprime as
etiquetas de envio e que, na verdade, nunca se desliga. Esse PC é tudo o que o
**agente local** precisa.

O agente é o pequeno programa que fala com as tuas impressoras pela tua própria
rede e conta ao BolloPrint o que vê. No Windows instala-se como qualquer outro
programa, fica a funcionar em segundo plano sem incomodar e liga-se à tua
oficina com um botão.

- **Sem códigos nem chaves para copiar**: ligas-o a partir da sua página e confirmas no BolloPrint.
- **Sem Docker**: é um instalador de Windows dos de sempre.
- **Não mexes no router**: nada de portas abertas nem IP fixo.
- **Atualiza-se sozinho**: quando sai uma versão nova, é ele que a instala.

## O que precisas

- Um **PC com Windows 10 ou 11 de 64 bits**, com processador Intel ou AMD.
- Que esse PC esteja **sempre ligado** e **na mesma rede que as tuas impressoras**.
  Se entrar em suspensão, o BolloPrint deixa de ver as tuas impressoras até ele voltar.
- Poder **instalar programas** nele: o Windows vai pedir-te permissão de
  administrador.
- Ser o **proprietário** da oficina no BolloPrint: só o proprietário pode
  adicionar um agente.

Não é preciso criar nada antes no BolloPrint. O agente junta-se à tua oficina
quando o ligas.

## 1. Descarrega o instalador a partir do BolloPrint

No BolloPrint, vai a **Definições → Impressoras**, abre o separador **Agente
local** e carrega em **Novo agente**. Em **Com um pacote ou um instalador**,
escolhe **Windows** e carrega em **Transferir para Windows**.

![O cartão do Windows na janela Novo agente do BolloPrint: o botão Transferir para Windows e os três passos de Como instalá-lo](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

O cartão resume-te em três passos o que vem a seguir. Ali não há nada para criar
nem para preencher: o agente aparece sozinho nessa lista assim que o ligas.

Descarrega-o sempre a partir daí: é onde está a versão certa. Se o navegador te
avisar de que o ficheiro não é transferido com frequência, escolhe **Manter**.

## 2. Passa o aviso do Windows

O nosso instalador ainda não tem assinatura digital, por isso o Windows trata-o
como um programa desconhecido. Ao abri-lo vais ver um ecrã azul: **O Windows
protegeu o seu PC**. É o esperado:

1. Carrega em **Mais informações**.

![O aviso do SmartScreen do Windows, com Mais informações assinalado](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Carrega em **Executar mesmo assim**.

![O SmartScreen do Windows depois de Mais informações, com o botão Executar mesmo assim](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Depois o Windows pergunta se permites que a aplicação faça alterações ao
dispositivo. Carrega em **Sim**: o agente precisa disso para se instalar como
serviço e para poder encontrar as tuas impressoras na rede.

:::warning Não aparece «Executar mesmo assim»?
Então o teu PC tem ativado o **Controlo Inteligente de Aplicações**
(*Smart App Control*). Bloqueia os programas sem assinatura e não deixa abrir
exceções. Não te recomendamos desativá-lo. Mais vale pôr o agente **noutro
equipamento sempre ligado da mesma rede** (um NAS, um Raspberry Pi, outro PC):
tens todos no
[tutorial de rede local](/blog/connect-printers-local-network-agent).
:::

## 3. Segue o assistente

É curtinho:

1. Escolhe o idioma e deixa a pasta que ele propõe.
2. Em **Página do agente**, deixa a porta em **8257**. Só tens de a mudar se
   outro programa do PC já a usar; nesse caso, experimenta **8364**.
3. Carrega em **Instalar**.

![O passo do assistente para a página do agente, com a porta em 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Quando terminar, deixa marcada a caixa **Abrir a página do agente para o
ligar** e carrega em **Concluir**.

![O último passo do assistente, com Abrir a página do agente para o ligar marcada](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

Nesta altura o agente já funciona como serviço do Windows: arranca com o PC,
continua a trabalhar mesmo que ninguém tenha iniciado sessão e tem um pequeno
**ícone do BolloPrint** junto ao relógio.

## 4. Liga-o à tua oficina

A página do agente abre-se no teu navegador. Diz que o agente ainda não
pertence a nenhuma oficina e mostra um **código** curto. Repara nele e carrega
em **Ligar ao BolloPrint**.

![A página do agente, com o seu código e o botão Ligar ao BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

Abre-se o BolloPrint. Inicia sessão com a conta do proprietário, se ainda não a
tinhas aberta. Se fores proprietário de mais de uma oficina, pergunta-te **A que
oficina o adicionas?**

![Escolher a que oficina se adiciona o agente](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Depois vês a confirmação: o nome do teu PC e um **código**. Confirma que é o
mesmo código da página do agente, dá ao agente um nome que reconheças (melhor
onde está, como «Escritório», do que «Agente 1») e carrega em **Adicionar à
oficina**.

![Confirmar no BolloPrint: o PC, o código que coincide e o nome do agente](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Só se foste tu a carregar no botão
Confirma apenas se acabaste de carregar em **Ligar ao BolloPrint** no teu
próprio PC. Se alguém te enviou um link para «adicionar um agente»,
fecha-o.
:::

## 5. Confirma que funciona

Chegas a **Definições → Impressoras → Agente local**, com o teu agente novo na
lista, **Online**, com o logótipo do Windows. A página do agente, no teu PC,
diz agora **Ligado a** e o nome da tua oficina.

![O agente do Windows Online no BolloPrint, com o logótipo do Windows e a sua versão](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

Em poucos minutos, as impressoras que encontra na tua rede começam a aparecer em
**Impressoras na rede local** (carrega em **Procurar agora** se acabaste de
ligar uma). Adiciona as que quiseres: o
[tutorial de rede local](/blog/connect-printers-local-network-agent) leva-te
marca a marca.

## O ícone junto ao relógio

O ícone do BolloPrint é o teu atalho para o agente. Com um clique abres a página
do agente; com o botão direito vês se o agente está a funcionar, podes
desinstalá-lo ou ocultar o ícone. Se não o vires junto ao relógio, está na
setinha **^** dos ícones ocultos.

![O menu do ícone do BolloPrint na barra de tarefas do Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Ocultar o ícone não para nada: o agente continua a funcionar e o ícone volta da
próxima vez que iniciares sessão. Também tens o **Agente BolloPrint** no menu
Iniciar.

## Mantê-lo atualizado

Não tens de fazer nada. Quando sai uma versão nova, o agente descarrega-a,
confirma que é mesmo nossa e reinicia-se com ela. As tuas impressoras, o seu
histórico e a ligação à tua oficina ficam como estão.

Se algum dia o quiseres atualizar tu, descarrega o instalador outra vez do
mesmo sítio e abre-o **por cima** do que tens. Lembra-se da tua pasta e da tua
porta, por isso é **Seguinte** até ao fim, e continua a ser o mesmo agente na
mesma oficina. Não é preciso desinstalar antes nem voltar a ligá-lo.

## Mudá-lo de sítio ou retirá-lo

Reinstalá-lo no **mesmo PC** não muda nada: o agente lembra-se de quem é e
volta ligado.

Levá-lo para **outro PC** é pôr um agente novo: instala-o lá, liga-o e
adiciona-lhe as tuas impressoras. Passam para ele com todo o seu histórico.
Depois elimina o agente antigo no BolloPrint (**⋮** → **Eliminar** na sua
linha) e desinstala-o do PC antigo.

Para o retirar da tua oficina, elimina-o no BolloPrint (**⋮** → **Eliminar** na
sua linha). O agente dá por isso em poucos segundos e a sua página volta a
oferecer **Ligar ao BolloPrint**; se o voltares a ligar, entra como um agente
novo.

Para o desinstalar, botão direito no ícone do BolloPrint → **Desinstalar…**,
ou vai a **Definições do Windows → Aplicações → Aplicações instaladas**,
procura **BolloPrint Agent** e desinstala-o a partir daí. São removidos o
programa, o serviço, o ícone e a sua permissão na firewall. Se não o vais usar
mais, elimina-o também no BolloPrint.

## Alguma coisa não funciona?

- **A página do agente não abre**: vê o ícone do BolloPrint com o botão
  direito. Se disser que o agente não responde, reinicia o PC. Se mesmo assim
  não se resolver, pode ser que outro programa use a porta: volta a passar o
  instalador e escolhe **8364**.
- **«O link expirou ou já foi usado»**: a confirmação dura só um par de
  minutos. Volta a carregar em **Ligar ao BolloPrint**.
- **A tua oficina não aparece ao ligar**: só o proprietário da oficina pode
  ligar um agente.
- **Não encontra impressoras**: o PC e as impressoras não estão na mesma rede
  (uma VPN, a rede de convidados ou um wifi à parte impedem-no). Adiciona-as por
  IP e funcionam na mesma.
- **Desliga-se todas as noites**: o PC entra em suspensão. Em **Definições do
  Windows → Sistema → Energia**, define que nunca entre em suspensão quando
  estiver ligado à corrente.

Tudo o resto, passo a passo, está no guia
[**Agente no Windows**](/help/agente-en-windows).

Aproveita ter as tuas impressoras à vista, com o PC da oficina a fazer de ponte.

![Bollo, a mascote do BolloPrint, junto ao logótipo do Windows](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
