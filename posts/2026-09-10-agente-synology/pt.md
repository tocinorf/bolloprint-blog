---
slug: install-bolloprint-agent-synology
title: "Synology: liga todas as tuas impressoras 3D"
description: "Um pacote do DSM: instalas a partir do Centro de pacotes e ligas com um clique. As tuas Bambu Lab, Prusa ou Klipper, pela rede local e sem a nuvem."
date: 2026-12-27
updated: 2026-12-27
tags: [tutoriais]
---

Se tens uma Synology na oficina, já tens onde pôr o agente do BolloPrint. Está
ligada dia e noite, está na mesma rede que as impressoras e já faz funcionar o
resto dos teus pequenos serviços.

O agente vem como **pacote do DSM**: instala-se como qualquer outra aplicação da
Synology e aparece no menu principal do DSM. Sem Docker, sem Container Manager,
sem textos para colar e sem códigos para copiar. Conta com dez minutos.

:::info
Isto é só sobre **instalar o agente numa Synology**. O que é o agente, que
marcas suporta e como registas cada impressora está no
[tutorial de rede local](/blog/connect-printers-local-network-agent). Quando
terminares aqui, continua por lá.
:::

## Porquê no NAS e não no teu portátil

Porque o agente só serve se estiver acordado. Se o puseres no computador que
desligas quando sais, essas horas não as vês: nem o que imprimiu, nem quanto
demorou, nem se parou às três da manhã. O NAS já está ligado de qualquer forma.

O resto vem de oferta: está na rede das impressoras, que é o que lhe permite
encontrá-las sozinho, e é leve: o NAS continua com tudo o resto como sempre.

:::info 💡 Não, não vais ter de mexer no router
O agente **liga para fora**, para o BolloPrint, tal como quando abres uma página
web. Nunca recebe ligações da internet: nada de abrir portas, nem IP fixo, nem
regras de firewall. Funciona igual atrás de um router doméstico ou de uma
fibra com CGNAT.
:::

## O que precisas antes de começar

Mais vale ver isto agora do que a meio:

- **DSM 7 ou posterior.** Vês isso em **Painel de controlo → Centro de
  informações**. Com o DSM 6 não funciona.
- **O processador do teu NAS.** No mesmo **Centro de informações**. Intel ou
  AMD são de 64 bits; se for ARM, a ficha do teu modelo no site da Synology
  diz se é de 64 ou de 32 bits. Precisas disso para escolher a descarga.
- **Um utilizador administrador do DSM.** Só os administradores podem instalar
  pacotes e abrir a página do agente.
- **Ser dono da oficina no BolloPrint.** Ao ligar o agente só aparecem as
  oficinas de que és dono.
- **O NAS e as impressoras na mesma rede.** Em redes separadas (VLANs) o
  agente funciona na mesma, mas terás de adicionar cada impressora pelo seu IP.

## 1. Descarrega o pacote

No BolloPrint, vai a **Definições → Impressoras → Agente local → Novo agente**
e escolhe **Synology**.

Há um botão de descarga por tipo de processador: **Intel ou AMD (64 bits)**,
**ARM (64 bits)** e **ARM (32 bits)**. Carrega no teu. É descarregado um ficheiro
que termina em `.spk`: é um pacote do DSM. Se não sabes qual é, a ligação logo
abaixo dos botões leva-te ao site da Synology para o veres no teu modelo.

![Novo agente → Synology no BolloPrint: três botões de descarga, um por tipo de processador, e por baixo os três passos de instalação](/blog/media/2026-09-10-agente-synology/01-new-agent-synology.png)

Repara no que **não** há nesse ecrã: nem código, nem chave, nada para criar. O
agente nasce quando o ligas, no passo 3.

## 2. Instala-o a partir do Centro de pacotes

Abre o DSM no navegador e entra no **Centro de pacotes**. Em cima, à direita,
carrega em **Instalação manual**, depois em **Procurar**, escolhe o `.spk` que
acabaste de descarregar e carrega em **Seguinte**.

![Instalação manual no Centro de pacotes do DSM: o pacote do agente escolhido e o botão Next](/blog/media/2026-09-10-agente-synology/02-manual-install.png "60%")

O DSM avisa-te de que o pacote não é publicado pela Synology. Aceita para
continuar.

O assistente mostra-te uma só definição: a **porta da página do agente**, já
com **8257**. Deixa-a assim, a não ser que o DSM te diga que está ocupada;
nesse caso, põe **8364**. Carrega em **Seguinte** e, no resumo, em **Concluído**.

![O assistente de instalação do pacote: a porta da página do agente, 8257, e o que fazer a seguir](/blog/media/2026-09-10-agente-synology/03-install-wizard.png "60%")

Num minuto o pacote aparece **Em execução** e o **BolloPrint Agent** aparece no
menu principal do DSM.

:::info 💡 «Este pacote não é compatível com o teu modelo»
Descarregaste o pacote de outro processador. Volta ao BolloPrint e descarrega o
outro.
:::

## 3. Liga-o à tua oficina

Este é o passo que substitui o antigo «copia este código e cola-o ali».

Abre o **menu principal** do DSM (o ícone em cima, à esquerda) e carrega em
**BolloPrint Agent**. Abre-se num separador novo a página do próprio agente:
diz que ainda não pertence a nenhuma oficina e mostra um **código** curto.

![O menu principal do DSM com o ícone do BolloPrint Agent assinalado](/blog/media/2026-09-10-agente-synology/04a-dsm-main-menu.webp "75%")

![A página do agente, ainda por ligar, com o seu código e o botão Ligar ao BolloPrint](/blog/media/2026-09-10-agente-synology/04-agent-page.png "60%")

Carrega em **Ligar ao BolloPrint**. Abre-se o BolloPrint (inicia sessão se for
preciso) e pergunta-te a que oficina vai. Depois mostra-te o **equipamento** —o
nome do teu NAS e «Synology»— e o **código**. Confirma que é **o mesmo** que
aparecia na página do agente e carrega em **Adicionar à oficina**.

![O BolloPrint pede para confirmar o agente: o equipamento, AST-SYN01 · Synology, o mesmo código da página do agente e Adicionar à oficina](/blog/media/2026-09-10-agente-synology/05-confirm.png "60%")

Voltas à página do agente, que agora diz **Ligado a** e o nome da tua oficina.

:::warning 🔐 Confirma só o que acabaste de carregar tu
Se alguma vez te chegar uma ligação para «adicionar um agente» que não pediste,
fecha-a. Um agente só se liga a partir da sua própria página, e numa Synology
essa página só um administrador do teu NAS a abre.
:::

## 4. Confirma que funciona

No BolloPrint, **Definições → Impressoras → Agente local**: lá está o agente,
com o nome do teu NAS e o logótipo da Synology, **Online**. Esse é o sinal
certo: significa que o circuito inteiro funciona.

![O agente da Synology Online em Definições → Impressoras → Agente local, com as impressoras que encontrou na rede local por baixo](/blog/media/2026-09-10-agente-synology/06-agent-online.png "75%")

Mais ou menos num minuto começa a encontrar impressoras na tua rede. Aparecem em
**Impressoras na rede local** e registas-as a partir daí; as que não aparecerem
sozinhas, com **Adicionar por IP**. Marca a marca, está tudo no
[tutorial de rede local](/blog/connect-printers-local-network-agent).

## Atualizá-lo

**Quase nunca tens de fazer nada:** o agente atualiza-se sozinho. Quando sai
uma versão nova, descarrega-a, confirma que é nossa e reinicia-se com ela.

Só se o BolloPrint te disser que o agente precisa de uma **atualização manual**
é que a fazes tu, e é **instalar o pacote novo por cima do que tens**: volta a
descarregá-lo a partir do mesmo sítio no BolloPrint (**Agente local → Novo agente →
Synology**) e, em **Centro de pacotes → Instalação manual**, escolhe o
ficheiro novo. O DSM vê que já está instalado e atualiza-o, sem voltar a
perguntar a porta. O agente continua ligado à mesma oficina, com as mesmas
impressoras e todo o seu histórico. Não é preciso voltar a ligar nada.

Quando o pacote estiver no catálogo do Centro de pacotes da Synology, o
próprio Centro de pacotes te avisará e atualizar será um clique.

:::warning Não o desinstales para atualizar
Desinstalar apaga a identidade do agente: o que instalares depois é um agente
**novo** que tens de ligar outra vez. Para atualizar, instala sempre por
cima.
:::

## Mudá-lo de sítio ou começar do zero

Um agente não se «transfere», mas também não é preciso: o que muda de sítio são
as impressoras, e mudam com todo o seu histórico.

1. Instala o pacote no NAS novo e liga-o. Aparece como um segundo
   agente.
2. Abre cada impressora com **Editar** no seu menu **⋮** e muda-a para o agente
   novo.
3. Quando o antigo ficar sem impressoras, **elimina-o** a partir do menu **⋮**
   da sua linha.

Para retirar o agente de vez: no DSM, **Centro de pacotes → BolloPrint Agent
→ Ação → Desinstalar**, e depois **elimina** o agente a partir do seu menu **⋮** no
BolloPrint. Ao contrário também funciona: assim que o eliminas no BolloPrint, o
agente dá por isso, esquece a sua ligação e a sua página volta a oferecer **Ligar
ao BolloPrint**. Em nenhum caso se perde nada: se mais tarde voltares a adicionar
uma das suas impressoras, ela volta com o seu número e o seu histórico.

## Se alguma coisa não correr bem

| O que vês | O que costuma ser |
|---|---|
| O assistente diz que a porta 8257 está ocupada | Outra aplicação do NAS usa-a. Põe 8364 e continua. |
| «Não é compatível com o teu modelo» | O pacote de outro processador. Descarrega o certo. |
| Ao abrir o BolloPrint Agent pede para iniciar sessão no DSM | Abre-o a partir do menu principal do DSM, com a sessão de um administrador. |
| A página diz que o agente não responde | O pacote está parado ou a arrancar. No Centro de pacotes, **Ação → Executar**, e espera uns segundos. |
| Ao ligar não aparece a tua oficina | Só aparecem as oficinas de que és **dono**. Pede ao dono que seja ele a ligá-lo. |
| «Este pedido de ligação não é válido», ou expirou | Volta à página do agente e carrega outra vez em **Ligar ao BolloPrint**. |
| Depois de reiniciar o NAS demora a voltar | Dá-lhe uns minutos: arranca com o DSM e volta a tentar sozinho até o NAS ter internet. |
| Não encontra nenhuma impressora | Mesma rede? Se não, adiciona-as por IP. Se acabaste de ligar uma, carrega em **Procurar agora**. Se tens a firewall do DSM ativada, permite as portas do BolloPrint Agent (aparece na lista de aplicações ao criar uma regra). |

## Preferes Docker?

Se o teu NAS já usa o Container Manager e preferes ter tudo em contentores, o
agente também funciona como contentor. Os passos estão em
[Agente no Docker](/blog/install-bolloprint-agent-docker). Para a maioria das oficinas o
pacote é mais simples: é uma aplicação do DSM como qualquer outra e liga-se
com um clique.

Aproveita ter as tuas impressoras à vista, com a tua Synology a fazer de ponte.

![Bollo, a mascote do BolloPrint, junto ao logótipo da Synology](/blog/media/2026-09-10-agente-synology/10-bollo.webp "60%")

## Para continuar a ler

- [Agente no Synology](/help/agente-en-synology) — o guia completo: instalar, atualizar, mudar de sítio, desinstalar e o que fazer se alguma coisa falhar
- [O agente local](/help/el-agente-local) — o que faz, vários agentes e diagnóstico
- [Impressoras por rede local](/help/impresoras-por-red-local) — registar as máquinas
- [Impressoras compatíveis](/help/impresoras-compatibles) — procura aqui o teu modelo
