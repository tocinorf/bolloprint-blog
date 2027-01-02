---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: liga todas as impressoras 3D"
description: "O agente como app do Home Assistant OS: adiciona-o com um botão, liga-o e junta as tuas Bambu Lab, Prusa ou Klipper pela rede local, sem a nuvem."
date: 2027-01-02
updated: 2027-01-02
tags: [tutoriais]
---

Se na tua oficina há um Home Assistant ligado dia e noite, já tens resolvida a
parte mais difícil de montar o **agente local**: encontrar um equipamento que
esteja sempre a funcionar e na mesma rede que as tuas impressoras.

O agente é o pequeno programa que fala com as tuas impressoras pela tua própria
rede e conta ao BolloPrint o que vê. No Home Assistant instala-se como **uma
app**, a partir da própria loja de apps do Home Assistant, e ligas-o à tua
oficina com um botão.

- **Sem códigos nem chaves para copiar**: ligas-o a partir da sua página e
  confirmas no BolloPrint.
- **Não mexes no router**: nada de portas abertas, nem IP fixo.
- **Cuida de si próprio**: o agente atualiza-se sozinho, e a app quando o Home
  Assistant to propõe.

## O que precisas

- **Home Assistant OS**, que é a instalação que traz loja de apps. Se o teu
  Home Assistant corre em Docker («Container»), não tem apps: instala o agente
  com Docker, como explica
  [o artigo do Docker](/blog/install-bolloprint-agent-docker).
- **Um equipamento de 64 bits**: um mini-PC ou um PC com Intel ou AMD, um
  Raspberry Pi 4 ou 5, ou um Home Assistant Green ou Yellow. Um Raspberry Pi 3
  ou qualquer sistema de 32 bits não serve.
- Que o Home Assistant esteja **na mesma rede que as tuas impressoras**. Se corre
  numa máquina virtual, a sua rede tem de estar em modo **ponte** (bridge), não em NAT.
- Seres **proprietário** da oficina no BolloPrint: o agente só se pode ligar a
  uma oficina tua.

## 1. Adiciona o BolloPrint ao teu Home Assistant

Há duas maneiras de o adicionar. As duas vão dar ao mesmo sítio.

### Opção A: com o botão (automática)

A partir de um computador ou de um telemóvel ligado à rede da oficina, abre o
BolloPrint e vai a **Definições → Impressoras → Agente local → Novo agente**. Em
**Com um pacote ou um instalador**, escolhe **Home Assistant** e carrega em
**Adicionar ao Home Assistant**.

![O cartão do Home Assistant no BolloPrint, com o botão Adicionar ao Home Assistant e os três passos de instalação](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

O botão abre o **My Home Assistant**, uma página do Home Assistant que te leva ao
teu próprio Home Assistant. Como não sabe onde está o teu, **da primeira vez
pede-te o seu endereço**: o mesmo que escreves no navegador para entrar no Home
Assistant, algo como `http://homeassistant.local:8123` ou
`http://192.168.1.50:8123`. Só fica guardado nesse navegador.

![O My Home Assistant a pedir o endereço do teu Home Assistant, com o aviso de que só fica guardado no teu navegador](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

A partir daí mostra-te **Your instance URL** com esse endereço (o lápis muda-o)
e só tens de carregar em **Open link**.

![O My Home Assistant pronto para abrir a ligação no teu Home Assistant, com o endereço guardado por baixo](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

O teu Home Assistant pergunta-te se queres adicionar o repositório de apps do
BolloPrint (`github.com/bolloprint/agent-home-assistant`). Carrega em **Adicionar**.

![O Home Assistant a pedir para adicionar o repositório de apps do BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Opção B: à mão

Se o botão não te levar ao teu Home Assistant (outro navegador, outro endereço),
adiciona tu o repositório:

1. No Home Assistant, vai a **Configuração → Apps → Loja de apps**.
2. Abre o menu **⋮** em cima à direita e entra em **Repositórios**.

![O menu ⋮ da loja de apps com Repositórios](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Carrega em **Adicionar**, cola `https://github.com/bolloprint/agent-home-assistant`
   e carrega em **Adicionar**.

![A janela para adicionar um repositório com o endereço do repositório do BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

O BolloPrint passa então a ter a sua própria secção na loja.

## 2. Instala e inicia a app

O **BolloPrint Agent** já aparece na loja de apps, na sua própria secção do
BolloPrint: é a do cão do BolloPrint. Abre-a e carrega em **Instalar**. O Home
Assistant prepara a app sozinho; demora um ou dois minutos.

![A app BolloPrint Agent no Home Assistant, pronta para instalar](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Depois carrega em **Iniciar** e deixa ativado **Iniciar no arranque**, para que o
agente volte sozinho sempre que o Home Assistant reiniciar.

![A app a funcionar, com Iniciar no arranque ativado e o botão Abrir a IU da Web](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Liga-o à tua oficina

Carrega em **Abrir a IU da Web** na ficha da app. Abre-se a página do agente num
separador novo: diz que ainda não pertence a nenhuma oficina e mostra um código
curto.

![A página do agente, com o seu código e o botão Ligar ao BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Carrega em **Ligar ao BolloPrint**. Leva-te ao BolloPrint (entra com a tua conta
se to pedir):

1. Escolhe a oficina.
2. Confirma que o código é **o mesmo** que mostra a página do agente.
3. Revê o nome que te propõe para o agente, muda-o se quiseres e confirma.

![A confirmar a ligação no BolloPrint: a oficina, o código e o nome do agente](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Voltas à página do agente, que agora diz que está ligado à tua oficina. No
BolloPrint, em **Definições → Impressoras → Agente local**, o agente aparece
**Online** em menos de um minuto, com o logótipo do Home Assistant, e começa a
procurar as tuas impressoras.

![O agente do Home Assistant na lista de agentes locais do BolloPrint: Online, com o logótipo do Home Assistant e a sua versão](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Fá-lo a partir da rede da oficina
A página do agente só abre dentro da tua rede local. Se entras no Home
Assistant a partir de fora (com o acesso remoto ou uma VPN), **Abrir a IU da Web**
não carrega. Liga-o a partir de um computador ou de um telemóvel ligado à rede da oficina.
:::

No BolloPrint não é preciso criar nada: confirmar a ligação é o que adiciona o
agente à lista.

## Se a porta 8257 já estiver ocupada

A página do agente usa a porta **8257** do equipamento do Home Assistant. Se outra
coisa já a estiver a usar, a app para logo ao arrancar e o seu separador
**Registo** diz `address already in use`. Abre o separador **Configuração** da
app, põe outro número em **Rede** (por exemplo, 8364), carrega em **Guardar** e aceita
quando o Home Assistant te perguntar se reinicia a app. **Abrir a IU da Web** já te
leva à porta nova, e o agente continua ligado.

## Mantê-lo atualizado

Aqui atualizam-se duas coisas, e quase nunca vais ter de fazer nada:

- **O agente**, o que fala com as tuas impressoras, atualiza-se sozinho sempre que
  o BolloPrint publica uma versão nova.
- **A app**, o que põe o agente a funcionar dentro do Home Assistant, atualiza-se
  quando o Home Assistant te avisa de que há uma versão nova do
  **BolloPrint Agent**: carrega em **Atualizar** na sua ficha, ou ativa
  **Auto atualizar** e esquece o assunto.

Atualizar nunca desfaz a ligação do agente. A sua identidade guarda-se nos dados da
app, que também entram nas cópias de segurança do Home Assistant.

## Mudá-lo de equipamento ou retirá-lo

Se reinstalares a app ou a puseres **noutro Home Assistant**, liga-a outra vez:
será um **agente novo**. Adiciona as tuas impressoras com ele e passam com o seu
número e todo o seu histórico. Depois elimina o agente antigo, que terá ficado sem
impressoras.

Para o retirar de vez, elimina primeiro o agente no BolloPrint (**⋮** →
**Eliminar** na sua linha). Em poucos segundos a sua página volta a oferecer **Ligar
ao BolloPrint**. Depois desinstala a app no Home Assistant e, se já não precisares
dele, remove o repositório em **Repositórios**.

Se desinstalares a app sem eliminar antes o agente, no BolloPrint fica como
**Desligado**: elimina-o a partir do seu menu **⋮**.

## Alguma coisa não funciona?

A primeira coisa é o separador **Registo** da app no Home Assistant: conta o que
o agente faz e, se parar, porquê. Os tropeções mais habituais:

- **A app não aparece na loja**: na loja de apps, **⋮** →
  **Procurar atualizações**, e recarrega a página.
- **Não te deixa instalá-la**: o equipamento é de 32 bits. A app precisa de 64 bits.
- **Não encontra nenhuma impressora**: o Home Assistant e as impressoras não estão
  na mesma rede, ou a máquina virtual usa NAT. Adiciona-as por IP e funcionam
  na mesma.
- **Ao ligar, a tua oficina não aparece**: só o proprietário da oficina pode
  ligar um agente.

Para adicionares as tuas impressoras marca a marca, segue o
[tutorial de rede local](/blog/connect-printers-local-network-agent). Tudo o resto, passo a passo, está no guia
[**Agente no Home Assistant**](/help/agente-en-home-assistant).

Aproveita ter as tuas impressoras à vista, com o Home Assistant a fazer de ponte.

![O Bollo, a mascote do BolloPrint, ao lado do logótipo do Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
