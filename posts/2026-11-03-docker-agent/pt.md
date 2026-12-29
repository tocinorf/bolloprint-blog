---
slug: install-bolloprint-agent-docker
title: "Docker: liga todas as tuas impressoras 3D"
description: "Num NAS, mini-PC ou Raspberry Pi com Docker: cola o docker-compose que o BolloPrint te dá e liga as tuas Bambu Lab, Prusa ou Klipper pela rede local."
date: 2026-12-29
updated: 2026-12-29
tags: [tutoriais]
---

O **agente local** é o pequeno programa que fala com as tuas impressoras pela tua
própria rede e conta ao BolloPrint o que vê. Se na oficina já há um equipamento
que usa **Docker**, esse equipamento é tudo o que o agente precisa.

- **Qualquer equipamento com Docker**: um NAS, um mini-PC, o PC da oficina, um
  Raspberry Pi ou um servidor que já tenhas. Também com **Portainer**.
- **Um só ficheiro, já preenchido**: o BolloPrint dá-te o manifesto com as chaves
  do teu agente lá dentro. Não há nada para editar.
- **Não mexes no router**: nada de portas abertas, nem IP fixo, nem regras de
  firewall.
- **Atualiza-se sozinho**: quando sai uma versão nova, é ele que a instala.

:::info 💡 O teu equipamento é uma Synology, um QNAP, um TrueNAS, um PC com Windows ou o Home Assistant?
Então vê primeiro o seu pacote: instala-se como qualquer outra aplicação e
liga-se com um clique, sem manifesto pelo meio. Tens todos no
[tutorial de rede local](/blog/connect-printers-local-network-agent). O Docker é para tudo o resto.
:::

## O que precisas

- Um equipamento da oficina **sempre ligado**.
- **Docker** com **Docker Compose**, ou **Portainer**.
- O ideal é que o equipamento esteja **na mesma rede que as impressoras**, para que
  o agente as encontre sozinho.

O agente é leve: não precisa de um equipamento potente, o manifesto limita-o a
512 MB de memória e a imagem funciona igual em Intel/AMD e em ARM.

:::info 💡 Docker Desktop no Windows ou no Mac
Aí o Docker corre dentro de uma máquina virtual que não vê a tua rede, por isso as
impressoras não são descobertas sozinhas. O agente funciona exatamente igual; só
tens de adicionar cada impressora pelo seu IP. No Windows, o
[instalador do Windows](/blog/install-bolloprint-agent-windows) não tem essa limitação.
:::

## 1. Cria o agente no BolloPrint

No BolloPrint, vai a **Definições → Impressoras**, abre o separador **Agente
local** e carrega em **Novo agente**. Pergunta-te **Onde o vais instalar?**:
escolhe **Docker**, em **Com um contentor**.

![A janela Novo agente local: pacotes para Synology, QNAP, Windows, Home Assistant e TrueNAS, e Docker e Kubernetes em Com um contentor](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Dá-lhe um nome que daqui a seis meses ainda te diga alguma coisa: **onde está, não
o que é**. «Rés do chão» ou «Pavilhão 2» servem; «Agente 1», não. Depois carrega em
**Criar agente**.

![Passo 2 de 3: o nome do agente, Rés do chão, e o botão Criar agente](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Copia o manifesto

Agora o BolloPrint mostra-te o **manifesto**: um `docker-compose.yml` curto com o
código do teu agente, a sua identidade e a versão certa **já escritos lá dentro**.
Deixa selecionado o separador **Docker Compose**, carrega em **Copiar** e guarda-o
num sítio seguro. Depois carrega em **Guardar**.

![O manifesto Docker Compose do agente novo, com as suas duas chaves (aqui desfocadas) e o botão Copiar](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Copia-o agora: as chaves só são mostradas uma vez
Não as guardamos, por isso não tas podemos voltar a mostrar. Se perderes o
manifesto, não faz mal: abre o agente com **Editar** (no seu menu **⋮**), vai a
**Instalação** e carrega em **Regenerar chaves**. Se nunca chegou a ligar-se, não
se corta nada.
:::

Há duas linhas que convém perceber, mesmo que não lhes vás mexer:

- `BP_AGENT_CODE` e `BP_AGENT_INSTANCE_ID` são **as chaves do agente**: em que
  oficina trabalha e quem é. Trata-as como uma palavra-passe.
- `network_mode: host` é o que deixa o agente **ver a tua rede** para encontrar as
  impressoras. Não abre nenhuma porta.

## 3. Arranca-o no teu equipamento

Cola o manifesto **tal como está**. Escolhe a forma como usas o Docker:

**Docker Compose.** Cria uma pasta, por exemplo `bolloprint-agent`, guarda lá
dentro o manifesto como `docker-compose.yml` e, a partir dessa pasta, executa:

```
docker compose up -d
```

**Portainer.** Vai a **Stacks → Add stack**, dá-lhe o nome `bolloprint-agent`,
cola o manifesto no **Web editor** e carrega em **Deploy the stack**.

O que colas é o manifesto inteiro, que se parece com isto. O teu leva as tuas
duas chaves onde aqui diz `<…>`: copia sempre o do BolloPrint, não este.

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
      BP_AGENT_CODE: <o código do teu agente>
      BP_AGENT_INSTANCE_ID: <a identidade do teu agente>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**O gestor de contentores do teu NAS.** Se o teu NAS traz o seu (o **Container
Manager** da Synology, por exemplo), cria um **projeto** novo e cola o
manifesto como o seu `docker-compose.yml`. É Docker Compose com ecrã.

## 4. Confirma que está online

De volta ao BolloPrint, a linha do agente diz **Por instalar** até se ligar pela
primeira vez. Não é um erro: é que ainda não o arrancaste. O seu botão
**Instalar** dá-te a versão curta destes passos, caso precises.

![O agente Docker novo, Por instalar, com o seu botão Instalar, por cima de outro agente que está Online](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

Em menos de um minuto depois de arrancares o contentor, passa a **Online**, com
o nome do equipamento onde corre e a sua versão. Não te vai pedir para autorizares
nada: essa instalação já vem autorizada.

![O agente Docker Online, com o logótipo do Docker, o nome do equipamento e a sua versão](/blog/media/2026-11-03-docker-agent/06-online.png)

Se não ficar online, vê o que diz o agente nesse equipamento:

```
docker logs bolloprint_agent --tail 50
```

Quase sempre é uma destas três coisas: o manifesto foi colado **pela metade**, o
equipamento **não tem internet** ou uma **firewall** bloqueia a saída.

A partir daqui, as tuas impressoras aparecem sozinhas em **Impressoras na rede
local**, prontas para **Adicionar**. O resto do caminho, marca a marca, tens em
[liga as tuas impressoras pela tua própria rede](/blog/connect-printers-local-network-agent).

## Mantê-lo atualizado

Desde a versão **2026.1.1** o agente **atualiza-se sozinho**: descarrega a versão
nova, confirma que é mesmo nossa e reinicia-se com ela. Nunca o faz enquanto
alguma das suas impressoras está a imprimir. Não tens de mexer no teu ficheiro.

Só se o BolloPrint te pedir para atualizar à mão (um agente instalado há algum
tempo, de antes da atualização automática) é que tens de fazer alguma coisa, e é
pouco: mudar **só a versão** no final da linha `image:` e voltar a instalar.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

A versão certa é a da linha `image:` no separador **Instalação** do agente
(**⋮ → Editar**). Depois, a partir da pasta do teu `docker-compose.yml`:

```
docker compose pull
docker compose up -d
```

No Portainer, abre o stack, muda a versão, ativa **Re-pull image and
redeploy** e carrega em **Update the stack**.

![O separador Instalação do agente: o manifesto com CHANGE_ME em vez das chaves, e Regenerar chaves em baixo](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Não coles o manifesto do separador Instalação por cima do teu ficheiro
Num agente que já existe, o BolloPrint mostra **CHANGE_ME** onde vão as chaves,
porque não as guarda. Se o colares por cima do teu ficheiro, o agente perde as
suas chaves. Muda só a versão.
:::

## Mudá-lo para outro equipamento

A identidade do agente vai **dentro do manifesto**, por isso o mesmo ficheiro
arrancado noutra máquina **é o mesmo agente**, com todas as suas impressoras e sem
autorização para dar.

1. Para-o no equipamento antigo: `docker compose down` na sua pasta, ou apaga o
   stack no Portainer.
2. Copia o `docker-compose.yml` para o novo e arranca-o lá com
   `docker compose up -d`.

Para o antigo **antes**: dois equipamentos com as mesmas chaves ao mesmo tempo
atropelam a ligação um do outro vezes sem conta.

## Quando regenerar as chaves

**Regenerar chaves** (no separador **Instalação** do agente) cria um código e
uma identidade novos e mostra-te um manifesto novo. Usa-o só se **perdeste o
manifesto** ou achas que **mais alguém tem as tuas chaves**. Desliga o agente que
está a funcionar nesse momento, até instalares o manifesto novo em vez do
antigo.

Para atualizar o agente nunca precisas disso.

## Perguntas frequentes

### Preciso de um agente por impressora?

Não. **Um agente leva a frota toda.** Só precisas de vários se tiveres redes separadas ou
espaços diferentes, um por sítio.

### Posso usar o mesmo manifesto em dois equipamentos?

Não. Para dois equipamentos, cria dois agentes no BolloPrint, cada um com o seu manifesto.

### O que acontece se desligar o equipamento?

Nada. Quando volta, o agente volta a ligar-se sozinho. E se a internet for abaixo, o
agente continua a ler as impressoras e envia tudo quando a ligação voltar.

### Como o retiro?

Elimina-o no BolloPrint (**⋮ → Eliminar** na sua linha) e depois para e apaga o
contentor no teu equipamento (`docker compose down`). As suas impressoras mantêm o
seu número e o seu histórico se as voltares a adicionar mais tarde.

:::info 💡 Precisas de ajuda?
Abre um pedido no [suporte](/help/soporte), a partir da **Ajuda** no BolloPrint. As
últimas linhas de
`docker logs bolloprint_agent` são a primeira coisa que te vamos pedir.
:::

## Documentação relacionada

- [Agente no Docker](/help/agente-en-docker): todos os passos e todos os detalhes
- [O agente local](/help/el-agente-local): que instalação te convém
- [Impressoras por rede local](/help/impresoras-por-red-local): adicionar as tuas impressoras
- [Impressoras compatíveis](/help/impresoras-compatibles): procura o teu modelo
