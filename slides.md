---
theme: default
title: "Pesque: um PDS em elixir que caiu na rede ATproto"
info: |
  ## Pesque: um PDS em elixir que caiu na rede ATproto
  Um servidor do Bluesky em Elixir.

  Elixir |> meetup.(SP, edição 28) — 28/11/2026
  Zoey de Souza Pessanha (@zoedsoupe)
author: Zoey de Souza Pessanha
colorSchema: dark
highlighter: shiki
lineNumbers: false
drawings:
  enabled: true
transition: slide-left
mdc: true
fonts:
  sans: Inter
  serif: Inter
  mono: JetBrains Mono
  local: Space Grotesk
  provider: google
  fallbacks: true
download: true
---

---
layout: cover
---

# Pesque: o seu PDS

Um Servidor de Dados Pessoal em Elixir

<div class="pt-12 text-sm muted">
Elixir |> meetup.(SP, edição 28) - 28/11/2026
</div>

<div class="text-sm muted">
Zoey de Souza Pessanha - @zoedsoupe
</div>

<!-- Abrir com o trocadilho e a promessa de um PDS inteiro numa caixa. -->

---
layout: default
---

# Essas contas usam o Bluesky

- mas o PDS não é o oficial (`https://bsky.social`)
- o login continua pelo cliente oficial
- os dados estão no meu homelab
- nenhum kubernetes foi ferido

<!--
Mostrar @zoedsoupe.zeetech.io e @zeetech.io funcionando.
A conta participa da rede do Bluesky; o que muda é onde os dados ficam hospedados.
IMAGEM: capturas dos dois perfis no cliente oficial.
Se precisar, desenho manualmente uma versão das telas no Excalidraw.
-->

---
layout: default
---

# Pesque? Que isso?

- um servidor de dados pessoal, o PDS do ATproto
- onde ficam os dados da sua conta na atmosfera
- repositórios assinados, blobs, autenticação e firehose
- elixir, phoenix, SQLite e OTP
- capacidade para uma pequena comunidade

<!--
Apresentar o recorte antes da demo.
O repositório guarda os dados; os apps criam projeções sobre eles.
IMAGEM: Pesque entre o cliente e o restante da rede.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: section
---

# e vamos de demo

<!-- Primeiro mostrar, depois explicar. -->

---
layout: default
---

# Postar pelo cliente oficial

- abrir o cliente do bluesky
- entrar com `@zoedsoupe.zeetech.io`
- publicar um post
- encontrar o registro no pesque

<!--
DEMO AO VIVO: publicar um post e localizar o registro `app.bsky.feed.post`.
O cliente oficial usa `applyWrites`, não `createRecord` direto.
IMAGEM: captura do post publicado no cliente oficial.
Se precisar, desenho manualmente uma versão da tela no Excalidraw.
VÍDEO FALLBACK: gravar esse fluxo para usar se a conexão da USP cair.
-->

---
layout: default
---

# O post vira um commit

- o cliente oficial chama `com.atproto.repo.applyWrites`
- o pesque grava os registros gerando um novo commit
- um novo commit traz `rev`, CID e assinatura

<!--
DEMO AO VIVO: mostrar a requisição `applyWrites`, os registros e o commit no terminal.
`applyWrites` existe porque thread, threadgate e postgate precisam de atomicidade: várias operações viram um único commit.
-->

---
layout: default
---

# O Quintal também escreve

- o quintal chama `com.atproto.repo.createRecord` direto
- o mesmo PDS atende clientes diferentes

<!--
DEMO AO VIVO: publicar pelo Quintal e mostrar o `createRecord` no terminal.
O Quintal é um cliente pequeno: chama `createRecord` direto, sem `applyWrites`.
IMAGEM: captura do Quintal publicando e o registro no Pesque.
Se precisar, desenho manualmente a tela no Excalidraw.
VÍDEO FALLBACK: gravar a publicação pelo Quintal.
-->

---
layout: default
---

# O post entra no firehose

- o PDS emite um evento `#commit`
- o evento carrega `seq`, `rev`, CID e blocos
- o relay replica o evento
- a appview projeta o post para o cliente

<!--
DEMO AO VIVO: assinar `com.atproto.sync.subscribeRepos` e mostrar o evento do post.
IMAGEM: fluxo PDS -> relay -> appview -> cliente.
Se precisar, desenho manualmente esse fluxo no Excalidraw.
VÍDEO FALLBACK: gravar o evento chegando e o post indexado no cliente.
-->

---
layout: default
---

# Tudo isso roda num homelab

- um nó, sem cluster
- uma VM do BEAM
- um banco SQLite para contas, repositórios e eventos
- blobs em um diretório no disco
- pico medido: cerca de 500 MB de RAM

<!--
DEMO AO VIVO: mostrar o consumo de memória, o banco SQLite e o diretório de blobs.
IMAGEM: visão simples do homelab com BEAM, SQLite e blobs.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
VÍDEO FALLBACK: gravar a inspeção do processo e dos arquivos.
-->

---
layout: section
---

# O protocolo

<!-- O modelo mental, sem virar aula de spec. -->

---
layout: default
---

# O protocolo

- bluesky é uma AppView na atmosfera
- `app.bsky.*` é o vocabulário desse app
- o repositório guarda registros de vários apps
- o dado não precisa morrer com o app

<!--
Comparar uma API fechada com um protocolo compartilhado.
Bluesky é um app na Atmosfera.
Os apps mudam; o repositório e os registros continuam endereçáveis.
IMAGEM: dois apps lendo e escrevendo coleções no mesmo repositório.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: default
---

# Quem faz o quê

- cliente: escreve pelo PDS e lê projeções e replicacoes
- PDS: guarda a conta, os dados e emite eventos
- relay: agrega e retransmite eventos
- appview: indexa registros e monta projeções
- o repositório continua sendo a fonte canônica

<!--
Separar hospedagem, distribuição e visão de aplicação.
Relay e AppView não são os donos dos dados.
IMAGEM: cliente, PDS, relay e appview com suas responsabilidades.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: default
---

# Dentro do repositório

- registros organizados em coleções
- `app.bsky.feed.post`: uma coleção
- `rkey`: a chave de um registro
- `at://did/collection/rkey`: o endereço
- MST e CIDs: conteúdo endereçável e verificável

<!--
Usar o post da demo como exemplo de AT URI.
O DID identifica a pessoa; a hospedagem física é resolvida separadamente.
IMAGEM: repositório -> coleção -> registro, com uma AT URI ao lado.
Se precisar, desenho manualmente essa estrutura no Excalidraw.
-->

---
layout: default
---

# Como uma publicação é pescada?

- cliente -> PDS: `applyWrites`
- PDS -> repositório: registro, MST e commit
- PDS -> firehose: `#commit`
- relay -> appview: evento retransmitido
- appview -> cliente: post na projeção

<!--
Repetir o caminho da demo, agora nomeando cada salto.
O commit assinado permite verificar o dado sem confiar no relay ou na appview.
IMAGEM: diagrama de sequência do post atravessando a rede.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: section
---

# As partes difíceis

<!-- Três problemas: árvore, commit e stream. OAuth fica para o backup. -->

---
layout: default
---

# A árvore de busca de Merkle

- mesmos registros, mesmos bytes, mesma raiz
- zeros iniciais de `SHA-256(key)` definem a profundidade
- chaves ordenadas e prefixos comprimidos
- o CID de cada nó autentica suas subárvores
- a atualização incremental reescreve só o caminho alterado

```mermaid
flowchart TD
    R[00a3...]
    A[0f2c...]
    B[7b2c...]
    C[1e9a...]
    D[a84d...]
    R --> A
    R --> B
    A --> C
    A --> D
```

<!--
A profundidade conta os zeros em blocos de 2 bits.
No Pesque, funções puras constroem e atualizam a árvore; o banco só fornece blocos.
IMAGEM: uma MST antes e depois de um post, destacando apenas o caminho reescrito.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: default
---

# O commit v3

- `did`: qual repositório mudou
- `data`: CID da nova raiz da MST
- `rev`: revisão monotônica em formato TID
- `prev`: campo obrigatório, normalmente `null`
- `DRISL-CBOR` transforma o commit em bytes canônicos

<!--
`DRISL-CBOR` é o nome atual; `DAG-CBOR` é o nome anterior.
Na spec atual, `prev` é praticamente sempre nulo; o código do Pesque guarda o CID anterior.
IMAGEM: registro -> MST -> `data` -> commit -> CID.
Se precisar, desenho manualmente esse fluxo no Excalidraw.
-->

---
layout: default
---

# A assinatura

- `secp256k1` assina os bytes do commit
- a chave pública vem do documento DID
- prova origem e integridade do commit
- não prova que o post diz a verdade :P

<!--
A assinatura entra no objeto antes de calcular o CID do commit.
Relay e AppView podem retransmitir o dado sem virar sua autoridade.
IMAGEM: commit -> assinatura -> CID -> verificação com a chave do documento DID.
Se precisar, desenho manualmente esse fluxo no Excalidraw.
-->

---
layout: default
---

# O firehose também precisa de contrapressão

- websocket binário: cabeçalho + corpo em `DRISL-CBOR`
- `#commit` carrega operações e blocos em CAR
- `cursor` e `seq`: retomada e deduplicação
- registrar antes da retomada evita perder eventos
- filas limitadas em quantidade e bytes
- consumidor lento recebe `ConsumerTooSlow`

<!--
O socket é server-push; frames do cliente são ignorados.
Um evento pode chegar pela retomada e pela caixa de entrada; o `seq` descarta a cópia.
IMAGEM: eventos ao vivo entrando na caixa de entrada enquanto o histórico é reproduzido.
Se precisar, desenho manualmente esse diagrama no Excalidraw.
-->

---
layout: section
---

# Identidade e migração

<!-- O endereço do servidor muda; a identidade não precisa mudar junto. -->

---
layout: default
---

# O handle não é a identidade

- `@zoedsoupe.zeetech.io`: nome legível e mutável
- `did:plc:...`: identificador persistente
- documento DID liga handle, chave pública e PDS
- `at://did/...` aponta para a identidade, não para o servidor
- `did:web`: o domínio publica o documento
- `did:plc`: o diretório guarda operações assinadas

<!--
Handle e documento DID precisam confirmar a associação nos dois sentidos.
`did:web` depende do domínio; `did:plc` depende do diretório para resolver e atualizar.
IMAGEM: handle -> DID -> documento DID -> `serviceEndpoint` -> PDS.
Se precisar, desenho manualmente essa cadeia no Excalidraw.
-->

---
layout: default
---

# Pra migração: mesmo DID, mesmo handle, outro PDS

- criar a conta no novo PDS, ainda inativa
- importar o repositório em CAR e todos os blobs
- assinar um novo commit com uma `rev` mais recente
- atualizar chave e endereço no documento DID
- ativar o novo PDS e desativar o antigo
- avisar a rede: `#identity`, `#account` e crawl

<!--
O PDS antigo assina a operação PLC; o novo envia a operação ao diretório.
A migração automatizada do Pesque usa `did:plc`; `did:web` não segue esse fluxo.
IMAGEM: `bsky.social` -> Pesque, mantendo DID e handle e trocando endereço e credenciais.
Se precisar, desenho manualmente esse fluxo no Excalidraw.
-->

---
layout: section
---

# A arquitetura

<!-- Sair do protocolo e entrar no código. -->

---
layout: default
---

# O núcleo não conhece o Phoenix

- `Pesque.Mst`: atualiza a árvore
- `Pesque.Commit`: monta e assina o commit
- `CBOR`, `CID` e `Car`: transformam dados em bytes
- entram valores, saem valores
- nada de banco, HTTP ou processos no núcleo

<!--
Functional core, imperative shell: a borda conhece o mundo; o núcleo conhece o protocolo.
IMAGEM: núcleo puro no centro; RepoServer, SQLite e HTTP na borda.
Se precisar, desenho manualmente esse recorte no Excalidraw.
-->

---
layout: default
---

# Um `RepoServer` por DID

- um processo para cada repositório ativo
- guarda `rev`, chave privada e CIDs do commit atual
- `Registry` encontra; `DynamicSupervisor` supervisiona
- escritas passam em fila pelo mesmo processo
- concorrência entre contas; serialização dentro da conta

<!--
Não existe um GenServer global para todas as contas.
O estado vem do SQLite na inicialização; o processo não é a fonte canônica.
IMAGEM: supervision tree com RepoSupervisor e um RepoServer para cada DID.
Se precisar, desenho manualmente a árvore no Excalidraw.
-->

---
layout: default
---

# O commit e o evento entram juntos

- validar todas as escritas antes de mexer no banco
- preparar MST, assinatura e blocos
- uma transação SQLite com `mode: :immediate`
- gerar `seq` e frame dentro da transação
- gravar blocos, registros, head e evento
- publicar no firehose só depois da transação

<!--
`swapCommit` também é verificado dentro da serialização do RepoServer.
`mode: :immediate` evita uma cópia antiga que não consegue virar escrita no SQLite.
IMAGEM: caixa de transação envolvendo banco e evento; broadcast fora da caixa.
Se precisar, desenho manualmente esse fluxo no Excalidraw.
-->

---
layout: default
---

# O que o BEAM dá

- processos: um dono para cada repositório
- caixas de entrada: filas de trabalho por processo
- supervisores: isolar e recuperar falhas
- binários: CBOR e CAR entre HTTP, banco e websocket
- pattern matching: formatos e erros nas cláusulas
- sem cluster: distribuição não é requisito

<!--
OTP entra porque o problema tem concorrência e falhas, não para parecer distribuído.
IMAGEM: requisição -> caixa de entrada -> RepoServer -> SQLite, com supervisor observando.
Se precisar, desenho manualmente esse caminho no Excalidraw.
-->

---
layout: default
---

# Os números

- 1 nó, sem cluster
- 1 banco SQLite + diretório de blobs
- implantação com docker + NixOS

<!--
Os 500 MB são o pico observado no meu homelab, não um benchmark nem um limite do Pesque.
IMAGEM: um único nó com BEAM, SQLite e blobs, atrás do proxy TLS.
Se precisar, desenho manualmente o homelab no Excalidraw.
-->

---
layout: default
---

# O que eu não implementei

- linha do tempo, ranking e moderação (labeler)
- relay e appview (nao preciso)
- hospedagem multi-tenant agressiva (pequena comunidade)
- interface de administração e assistente de configuração
- TLS, caddy e email embutidos

<!--
É recorte de escopo, não confissão: o Pesque é um PDS, não a Atmosfera inteira.
O proxy e os certificados ficam com quem opera; os limites suportados ficam explícitos.
-->

---
layout: statement
---

# Especificação é código

- a especificação define o formato
- a implementação de referência responde os casos chatos
- o teste compara o CID com a referência
- interoperar vale mais que “funciona na minha casa”

<!--
Os testes de MST e CID do Pesque comparam resultados com implementações de referência.
-->

---
layout: statement
---

# Protocolo é menu

- escolher o escopo: aqui, PDS
- implementar o contrato desse escopo
- ser explícita sobre o que ficou de fora
- `501` é mais honesto que um stub silencioso

<!--
Menu não significa ignorar a parte obrigatória: significa não implementar os outros serviços da rede por reflexo.
-->

---
layout: statement
---

# Reuso

- phoenix, bandit e ecto na borda
- `:crypto`, `:httpc` e `JSON` antes de outra dependência
- CBOR, CID, CAR e MST no núcleo do pesque
- reusar a fundação, não terceirizar o protocolo

<!--
A experiência com o proto_rune ajudou a entender o caminho; ele não virou dependência do Pesque.
-->

---
layout: statement
---

# Software pequeno e honesto

- pequeno na implantação, não no contrato
- um nó, um banco e blobs no disco
- cópia de segurança com `VACUUM INTO`, sem sistema distribuído
- é essa direção que também quero seguir com o tainá

<!--
Não precisa virar uma plataforma para ser útil: algumas contas já são uma comunidade.
-->

---
layout: two-cols
---

# Quem guarda os seus dados?

- código: [github.com/zeeetech/pesque](https://github.com/zeeetech/pesque)
- bluesky: [@zoedsoupe.zeetech.io](https://bsky.app/profile/zoedsoupe.zeetech.io)
- site: [zeetech.io](https://zeetech.io)

::right::

<img src="/images/pesque-repo.png" class="w-64 mx-auto" alt="QR code para o repositório do Pesque" />

<div class="pt-4 text-center text-sm muted">
Perguntas?
</div>

<!-- Deixar este slide aberto durante o Q&A. -->
