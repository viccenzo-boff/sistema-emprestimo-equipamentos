# Fila de trabalho e entrega, até 2026-09-23

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

### Fila de trabalho — "faça a próxima tarefa" quer dizer isto

Atualizada em 2026-09-22, no fim da execução da Tarefa 19 (o alinhamento que
a dividiu e criou a 20 é do mesmo dia; o corpo sobre a Tarefa 18, de
2026-09-18). O dono do repositório abre a sessão só com esse prompt; esta
seção é a resposta.

**A Tarefa 19 — Tela cheia no tablet — foi executada em 2026-09-22**, e o
enunciado está em `concluidas/`. Ela ficou **concluída, menos o degrau do
iPad**: o aparelho é do dono e ele ainda não testou (ver o bloco da Tarefa
19 no estado atual, que diz exatamente o que falta conferir lá).

**A próxima tarefa é a entrega à coordenação — e ela não é tarefa de
código.** Depois dela vem a **Tarefa 20 — HTTPS na rede local**, enunciada
em
[especificacoes/tarefas/pendentes/tarefa-20-https-na-rede-local.md](../../especificacoes/tarefas/pendentes/tarefa-20-https-na-rede-local.md)
no alinhamento de 2026-09-22 e marcada **para depois da entrega**, por
decisão do dono. **A ordem é 19 (feita), entrega, depois 20.** Se a sessão
abrir com "faça a próxima tarefa" e a entrega ainda não tiver acontecido,
**pergunte antes de começar a 20** — ela muda o endereço que os tablets
usam, e fazer isso na véspera da entrega é trocar o chão debaixo de quem
vai apresentar.

A 20 não toca `src/`: é Caddy como proxy, CA interna, certificado instalado
uma vez por tablet, e a porta 3000 fechada na rede. O motivo que a
justifica sozinha **não é o PWA** — é que hoje a senha do secretário e os
dados pessoais dos estudantes trafegam em texto claro no Wi-Fi. O que ela
destrava de quebra é o Android: o install do Chrome exige o protocolo
`https://`, e por isso a 19 entregou o iPad e **não** o Android.

**Quando a 20 rodar, o endereço muda** de `http://192.168…:3000/` para
`https://192.168…/` — e todo ícone que a 19 instalou numa tela de início de
iPad aponta para o endereço velho e para de abrir. Quem já instalou
**remove e adiciona de novo**. O guia já diz isso ao leigo, sem citar
número de tarefa, na caixa "Se o endereço do sistema mudar um dia" do Passo
6 de [Instalar no Windows 11](../../docs/instalacao/windows-11.md).

**O estado da entrega, medido nesta máquina em 2026-09-22 — não lembrado.**
O `push` **aconteceu**: a `main` local e a `origin/main` estão no mesmo
`420c962`, a Action `Documentacao` passou em verde e o Pages republicou em
seguida. A **implantação está de pé e sã**: o serviço `Emprestimos` está
`Running`, a `/` e o `/admin` respondem 200, e o `/admin` traz o formulário
de login **sem** o aviso de instalação incompleta — ou seja, o banco abre e
as quatro contas existem, que é a conferência que a Tarefa 18 fixou ("o 200
da home não prova banco"). A pasta `dados\` recusa acesso à conta comum,
como o `icacls` corrigido desenhou, e há backup diário de 19, 20, 21 e
22/09, todos às 19:00. **O `SQLITE_CANTOPEN` que ainda está no
`servico.err.log` é resíduo de 2026-09-18**, e não o estado de hoje: quem
responde pelo hoje é o `/admin` servido agora.

**Falta uma coisa, e ela bloqueia a Tarefa 19 no balcão.** O que está
instalado em `C:\emprestimos\app` é o commit `9c1a308`, de 2026-09-18 —
quatro dias antes da 19. Conferido pelo que o serviço **serve**, e não pelo
`git log`: `/manifest.webmanifest` responde **404** e a tag
`apple-mobile-web-app-capable` **não está** no HTML da `/`. Instalar o
ícone num iPad hoje daria um atalho do Safari **com** barra de endereço, e a
19 pareceria quebrada sem nada estar quebrado. A ordem é: **mover a tag
`v1.0`** (ainda em `5515ba1`, de 2026-08-24, mais de 120 commits atrás) para
o commit da entrega, rodar o `atualizar.cmd` escolhendo `v1.0`, e **só
então** testar o ícone no iPad. O `atualizar.ps1` já faz
`git fetch --tags --force` — tag movida é tag que chega, e isso foi lido no
script, não suposto.

**A coordenação recebeu uma instalação em 2026-09-23, e o estado dela NÃO é
conhecido aqui.** O dono rodou o `instalar.cmd` no computador da coordenação
(usuário Windows `403077`, outra máquina), disse que "aparentemente deu certo",
e a página não abriu em `http://192.168.0.105:3000/`. Os únicos logs que
chegaram foram os do npm em `%LOCALAPPDATA%\npm-cache\_logs`, que cobrem só a
fatia do instalador que usa npm. O que eles provam:

- **A primeira execução (00:50) falhou no `npm ci`, e a causa está escrita no
  log:** `cmd.exe /d /s /c node scripts/preinstall-entry.js` seguido de
  `'node' não é reconhecido como um comando interno ou externo`. O instalador
  achava o `node.exe` pelo caminho absoluto e não punha a pasta dele no
  `$env:PATH`, então todo script de ciclo de vida que o npm lança por `cmd.exe`
  não encontrava o `node`. Reproduzido nesta máquina e corrigido no commit
  `69e3ce6` (o `atualizar.ps1` tinha o mesmo buraco). **O efeito colateral era
  pior que a falha:** o `DiagnosticoDoNpm` testava os quatro endereços de rede,
  os quatro respondiam, e a tela concluía "não é falta de internet" mandando
  investigar proxy e certificado — num problema de PATH.
- **A segunda execução (01:23–01:24) passou:** `npm ci`, `db:deploy`,
  `db:seed:producao` e `build`, os quatro em 0. Depois do `build` o instalador
  não usa npm, então a ausência de log dali em diante é o esperado e **não
  informa nada** sobre serviço, firewall ou rede.

**O endereço testado não é evidência sobre a coordenação, e isso foi medido:**
`192.168.0.105` é o IP da placa **Ethernet desta máquina de desenvolvimento**,
que responde 200 agora (a de Wi-Fi é `192.168.0.123`, e responde também). Ou o
dono digitou o endereço da máquina errada, ou a máquina da coordenação tem
coincidentemente o mesmo número em outra rede. **Quem responde isso é o
`diagnostico.cmd` rodado lá**, e nada nesta máquina.

**O que esta sessão entregou** (commits `69e3ce6`, `1ff040d`, `006af39`,
`f907336`): a propagação do PATH; uma etapa nova no instalador que confere o
acesso **pela rede** antes de imprimir o quadro verde (em que endereço o
servidor escuta, se cada IPv4 responde, o perfil de firewall) e que declara o
que ela não prova; o `instalar.cmd` lendo o código de saída e dizendo em
português se terminou bem ou não — era o `pause` idêntico nos dois casos que
produzia o "aparentemente deu certo"; e o `diagnostico.cmd`, que responde "por
que o tablet não abre?" em nove seções sem mudar nada e grava
`C:\emprestimos\logs\diagnostico-<data>.txt`.

**Quatro fatos medidos nesta sessão que enganam quem os supõe:**

- **O `next start` escuta em `::`, e não em `0.0.0.0`.** A ajuda do Next diz
  que o padrão é `0.0.0.0`; o `Get-NetTCPConnection` do serviço real devolve
  uma linha só, `::`. É soquete de pilha dupla, e o IPv4 da máquina responde
  200 pelo mesmo teste. Quem "corrigir" a verificação para aceitar só
  `0.0.0.0` faz o instalador reprovar toda instalação boa.
- **A data de modificação do `servico.err.log` não diz quando o erro
  aconteceu:** o NSSM abre o arquivo toda vez que o serviço sobe, e isso
  atualiza a data sem acrescentar linha. Medido: `node` criado às 11:00:50,
  arquivo modificado às 11:00:50, conteúdo inteiro (458 bytes) de 2026-09-18 —
  ou seja, o `SQLITE_CANTOPEN` **continua sendo resíduo**, como este arquivo já
  dizia. O teste honesto é "o arquivo cresceu **depois** da subida?".
- **O npm não registra `info run` do postinstall do pacote raiz**, só dos
  pacotes em `node_modules`. O silêncio no log não quer dizer que o
  `prisma generate` não rodou; quem prova que ele rodou é o `db:seed:producao`
  ter saído em 0, porque o seed importa `../src/generated/prisma/client`.
- **No PowerShell o nome de variável não distingue caixa:** `$SERVICO` e
  `$servico` são a mesma variável. Custou dois defeitos no `diagnostico.ps1`
  antes de ele ser rodado — e nenhum deles dava erro.

A Tarefa 18 — Implantação local no Windows 11 — foi executada
em 2026-09-18, na mesma sessão em que foi alinhada
(o dono pediu execução imediata, contra o ciclo habitual de "enunciado
numa sessão, execução na outra"); o enunciado está em `concluidas/`. Ela
entrega os scripts de `scripts/implantacao/`, o `db:seed:producao`, o
`db:deploy` e o guia [Instalar no Windows 11](../../docs/instalacao/windows-11.md).
**O que ficou com o dono:** (1) **reinstalar** com o `instalar.cmd`
corrigido: a primeira execução dele (2026-09-18, 16:54) registrou serviço,
firewall, energia e tarefa, e caiu no último passo porque o `icacls` com
`/T` deixou o `emprestimos.db` sem permissão nenhuma — a correção move as
permissões para antes do banco e reseta o arquivo para herdar da pasta; a
reinstalação é o teste dela; (2) o `push` — **sem ele o `git clone` do guia não traz
os scripts**; para o teste local de hoje, o clone pode vir da pasta
`C:\Projetos\sistema-emprestimo-equipamentos` em vez do GitHub; (3) mover a
tag `v1.0` do remoto (aponta para `5515ba1`, de agosto) para o commit da
entrega — o `atualizar.cmd` lista tags, e um `atualizar v1.0` hoje seria uma
volta no tempo. **Dos três, (1) e (2) foram feitos e conferidos em
2026-09-22 — ver o bloco "O estado da entrega" acima; só o (3) continua
aberto.** Os quatro relatórios declarados na Tarefa 13 existem, e
`especificacoes/tarefas/pendentes/` está vazia. O que sobra são ideias, não
tarefas: as de "Próximos passos possíveis", no fim do estado atual, **não
estão na spec** e precisam de uma sessão de alinhamento e de um enunciado
antes de virar código — o dono conduz isso como fez para a 16 e a 17
(varredura, estratégia, decisões em lote, enunciado no formato da tarefa
mais recente em `concluidas/`, execução em outra sessão). A primeira versão
**depois da implantação** entra no `mike` ao lado da `v1.0`: a tabela da
seção "Como a wiki é publicada" do [CONTRIBUTING.md](../../CONTRIBUTING.md) diz os
quatro lugares a mexer, e o número é decisão de entrega, não de tarefa.

**Uma versão só: tudo é `v1.0` (decisão do dono, 2026-09-18).** Entre
2026-09-14 e 2026-09-18 a numeração foi por tarefa — a `v1.1` "fechou" com a
Tarefa 13 e a `v1.2` com a 17, e o `mike` publicou as três lado a lado —, mas
nada tinha sido implantado: a entrega à coordenação é a semana de 21/09, e a
17 era a última tarefa. O workflow voltou a publicar `v1.0` e a apontar o
padrão para ela, com um passo de limpeza que tira `v1.1/` e `v1.2/` da
`gh-pages` na primeira execução (e não faz nada depois; pode ser removido); as
duas homes, o README, o `mkdocs.yml`, a §2.1 da spec-wiki e o estudo de caso
dizem "v1.0"; o `package.json` passou a `1.0.0`. **Os blocos das Tarefas 13
a 17 abaixo continuam dizendo "fechou a `v1.1`" e "abriu/fechou a `v1.2`" —
é história, e está certo como história**; o que vale hoje é este parágrafo.
Duas coisas ficaram com o dono: **mover a tag `v1.0` do remoto** (ela aponta
para `5515ba1`, de 2026-08-24, antes da Tarefa 13) para o commit da entrega —
`git tag -fa v1.0 <commit>` e `git push --force origin v1.0`, ou apagar e
recriar —, e o `push` da `main`, que dispara a Action que republica e limpa.

**O `dev.db` desta máquina recebeu a migration
`20260917214045_mudanca_de_status` (a nona da fila) em 2026-09-18, por
decisão do dono**, pelo `prisma migrate deploy`: as sete tabelas com as
mesmas contagens de antes, `MudancaDeStatus` vazia, os dois índices em
`sqlite_master`, `foreign_key_check` vazio. O `push` continua sendo do dono,
a menos que ele autorize na mensagem.

O que **não** precisa ser refeito: o Pages está no ar, apontado para a
`gh-pages`; o workflow publica `v1.0` e aponta o padrão para ela.

**Esta máquina tem um `dev-demo.db` na raiz** (ignorado pelo Git), criado na
Tarefa 16 pela receita "Capturar sem mexer no seu `dev.db`" do CONTRIBUTING e
**recriado do zero na Tarefa 17** (reset + seed + demo, com a migration nova):
é o banco de captura, com o cenário do `db:demo`, o histórico de 90 dias e as
25 mudanças de situação. O `next dev` da sessão subiu na porta 3100 apontando
para ele e **foi encerrado no fim**; o `dev.db` do dono não foi tocado pela
verificação (md5 `66245a887a3f11cf9952c6df1716b9b1` conferido no começo e no
fim da sessão) — só recebeu a migration no dia seguinte, quando ele
autorizou. Para ver o
relatório cheio, `DATABASE_URL="file:./dev-demo.db" npx next dev -p 3100`.

**A porta 3000 desta máquina estava ocupada pelo `npm run dev` do próprio
dono** (contra o `dev.db`, subido antes da sessão da Tarefa 17), e não por
"outro processo" como este arquivo dizia: o Next reconheceu o projeto e
recusou subir o segundo servidor, e ele foi encerrado pela sessão (a receita
do CONTRIBUTING — o servidor antigo serviria código velho contra um banco sem
a tabela nova). Antes de subir um servidor, confira **quem** está na porta.

**O `dev.db` desta máquina recebeu duas migrations na Tarefa 14**, e não uma:
ele estava com a `20260822160000_perfil_estudante` (Tarefa 8.1) **por aplicar**
— os cinco cadastros gravavam `ALUNO`/`PROFESSOR` e o app só funcionava porque
`rotuloDePerfil` converte o legado. O `npm run db:migrate` do fim da tarefa
aplicou as duas, por decisão do dono; a guarda daquela migration passou e só o
`perfil` mudou (ensaiado em cópia antes). O registro da D01 que dizia "a
receita reset + seed + demo resolveu junto" valia para o banco de captura, não
para este arquivo.
