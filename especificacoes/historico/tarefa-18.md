# Tarefa 18 — Implantação local no Windows 11

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 18 — Implantação local no Windows 11 (concluída; o
`instalar.cmd` com administrador rodou na máquina do dono em 2026-09-18 e
passou 14 de 15 etapas — a 15ª caiu na permissão do arquivo do banco, ver a
decisão sobre `icacls` abaixo; a reinstalação com a correção é dele):** a primeira tarefa de
operação, e não de produto —
[tarefa-18-implantacao-local.md](../../especificacoes/tarefas/concluidas/tarefa-18-implantacao-local.md).
Entrega `scripts/implantacao/` (`instalar`, `atualizar`, `desinstalar` como
`.cmd` que se eleva e chama um `.ps1`; `backup.mjs`; quatro `consultas/*.sql`
com `LEIA-ME`), a bandeira `--somente-administradores` do seed
(`db:seed:producao`), o `db:deploy`, o guia
[Instalar no Windows 11](../../docs/instalacao/windows-11.md) (nova seção
"Instalação" do `nav`, só em português com fallback no `/en/`), o
`content.code.copy` do Material, e a correção do `better-sqlite3`. Nenhuma
tela mudou. Nasceu de um plano em 23 itens apresentado ao dono e aprovado em
bloco, com uma exigência dele a mais — **a base de produção nasce vazia, só
as quatro contas** — e com o pedido de que o guia fosse para leigo e ficasse
versionado. `tsc`, `lint`, `mkdocs build --strict`, `vale docs/` (34
arquivos, 0 erro) e `npm run docs:links` (38 páginas, 3253 referências) em 0.

Verificação, tudo em clone limpo numa pasta de verificação
(`EMPRESTIMOS_RAIZ`, porta 3101), com o `dev.db` do dono conferido por md5
(idêntico): os três `.ps1` no parser do PowerShell 5.1; o
`instalar.ps1 -SomenteAplicacao` de ponta a ponta (`npm ci`, migrations, seed
com 4 administradores e zero nas outras sete tabelas, `build`, download do
NSSM); o `next start` do clone respondendo 200 no `/` e no `/admin` por
`localhost` e pelo IP da rede, sem o indicador de desenvolvimento; o
`backup.mjs` com o servidor no ar (`integrity_check` ok, retenção, a recusa
de pasta errada); as quatro consultas contra o `dev-demo.db`, com a
conversão de fuso provada (15:09 UTC → 12:09). **O que não foi visto
acontecer:** serviço, ACL, firewall, tarefa agendada e atalhos — exigem
elevação, e a sessão não a tinha. O dono roda o `instalar.cmd` e o
resultado entra aqui.

**Decisões da Tarefa 18** (não refazer sem motivo; a tabela da §0 do
enunciado tem o porquê de cada uma):

- **A base de produção nasce vazia: `db:seed:producao` cria só as quatro
  contas.** Exigência do dono. O seed comum insere 20 equipamentos e 4
  pessoas de exemplo sem condição — em produção viraria inventário de
  mentira. Categorias entram pelo painel, na ordem em que a coordenação as
  criar (o guia manda Notebook, Tablet, Extensão, nessa ordem). Bandeira por
  `process.argv`, não por variável de ambiente: `VAR=1 npm run` não existe no
  cmd, e o `tsx` repassa o argumento igual nos dois sistemas.
- **`better-sqlite3` desceu de `^13.0.3` para `^12.6.0`, a faixa do adapter
  — defeito antigo, desde o primeiro commit, commit próprio.** A cópia de
  cima nunca foi usada pelo app (só o `@prisma/adapter-better-sqlite3` toca o
  banco, com a própria 12.11.1 aninhada), e era ela que derrubava o `npm ci`
  num clone limpo: o 13 traz o binário dentro do tarball e declara
  `gypfile: false`, mas o arborist do npm lê o `gypfile` **do lockfile**
  (que não carrega o campo), vê o `binding.gyp` e manda `node-gyp rebuild` —
  que morre sem Visual Studio. Medido com o npm 11.18 e com o 11.6.1 do Node
  24. Esta máquina só não sentia porque o `node_modules` já existia. Uma
  cópia só agora, a 12.11.1, que baixa o binário do release no GitHub. **Se
  um dia subir para o 13, rode `npm ci` num clone limpo antes de commitar.**
- **Serviço do Windows via NSSM, como `LocalService`.** Sobe no boot antes
  de qualquer login; PM2 no Windows só sobe no logon; Docker Desktop sobe com
  a sessão. `LocalService` e não SYSTEM: uma brecha no servidor vale o que a
  conta pode fazer. A conta vai por `sc.exe config obj=` (o `sc` do
  PowerShell é apelido de `Set-Content`; o espaço depois de `obj=` é
  obrigatório).
- **A saída do NSSM não é lida; o registro do Windows é.** Ele escreve em
  UTF-16 quando redirecionado (e `nssm help` **trava** com a saída
  redirecionada — custou um processo pendurado nesta sessão). O instalador
  confere o código de saída e lê `AppParameters` em
  `HKLM\SYSTEM\CurrentControlSet\Services\Emprestimos\Parameters`.
- **`AppParameters` sem aspas, e a raiz não pode ter espaço.** O caminho do
  `next` vai cru (`C:\emprestimos\app\node_modules\next\dist\bin\next start
  -p 3000`); aspas dentro do parâmetro atravessariam duas camadas (PowerShell
  → NSSM → CreateProcess) e o Node receberia a linha inteira como um arquivo.
  O instalador recusa raiz com espaço.
- **Nada de `2>$null` em executável nativo sob `$ErrorActionPreference =
  "Stop"`**: lança. Os nativos rodam por `Rodar()`/`Nssm()`, que baixam para
  `Continue` e conferem `$LASTEXITCODE`.
- **Os `.ps1` são UTF-8 com BOM e CRLF; os `.cmd`, ASCII.** O 5.1 lê acento
  sem BOM como ANSI; o cmd mostra lixo em qualquer acento. Os atalhos `.cmd`
  gerados na área de trabalho são escritos sem acento pelo mesmo motivo.
- **Firewall em todos os perfis.** O serviço roda sem sessão, então o pop-up
  "permitir acesso" nunca aparece; e rede nova nasce "Pública" no Windows 11
  — com `private,domain` o tablet não conectaria na primeira rede. Quem
  limita quem alcança o sistema é a rede (roteador próprio da coordenação),
  não o perfil.
- **`dados\` fecha para conta comum; `LocalService` escreve na raiz
  inteira.** O `next start` grava cache em `.next\` e o NSSM grava os logs;
  restringir por pasta era a chance de o serviço não subir por permissão.
  SIDs (`*S-1-5-19`, `*S-1-5-18`, `*S-1-5-32-544`) em vez de nomes: "Users"
  chama-se "Usuários" no Windows em português.
- **As entradas de permissão vão SÓ na pasta `dados\`; os arquivos são
  resetados para herdar (`icacls dados\* /reset /T`).** A primeira instalação
  de verdade (2026-09-18, na máquina do dono) parou no último passo com
  `unable to open database file` — no backup **e** no serviço (`/` respondeu
  200 porque é estático; o `/admin` acusou `SQLITE_CANTOPEN` no
  `servico.err.log`). Causa, reproduzida em pasta de teste: aplicar
  `(OI)(CI)M` com `/T` faz as marcas de herança chegarem num **arquivo**, e o
  Windows as descarta — o `emprestimos.db` ficou com a DACL **vazia**, e nem
  administrador o abria. Por isso a etapa de permissões passou para **antes**
  do banco (uma reinstalação precisa consertar o arquivo antes de o
  `migrate deploy` tentar abri-lo), com `takeown` de reserva para arquivo que
  ficou sem dono acessível. E o instalador passou a conferir o `/admin` e o
  `servico.err.log` depois de subir, porque o 200 da home não prova banco.
- **Só o atalho do painel vai à área de trabalho** (decisão do dono, depois
  de ver os três): `reiniciar.cmd` e `atualizar-copia-para-consulta.cmd` são
  arquivos estáticos de `scripts\implantacao`, que acham a raiz por
  `%~dp0..\..\..`. O instalador apaga os dois `.cmd` que a primeira versão
  gerava na área de trabalho.
- **O instalador instala o Node pelo `winget` se faltar, e o atualiza se
  for mais velho que 24** (pedido do dono). O Git também, mas na prática ele
  já existe — foi o `git clone` que trouxe o script. Depois do `winget`, a
  janela ainda não vê o PATH novo: os programas são procurados nos caminhos
  padrão (`C:\Program Files\nodejs`, `C:\Program Files\Git\cmd`).
- **Função do PowerShell que roda um nativo devolve a saída dele junto com o
  código.** A primeira versão de `Executar()` fez o `npm ci` (que passou)
  virar "terminou com erro (código <571 pacotes>)". A saída do nativo vai
  para `Out-Host` dentro da função; só `$LASTEXITCODE` volta.
- **A cópia de consulta, e não "abrir o banco vivo somente leitura".** SQLite
  não tem contas; e mesmo uma leitura segura lock compartilhado que bloqueia
  o `commit` do serviço — `journal_mode` `delete` (medido no adapter, sem
  pragma nenhum no projeto) e `timeout` de 5 s no `better-sqlite3` (lido no
  `lib/database.js`). O `backup.mjs` usa `db.backup()` (online backup) e
  grava em `.tmp` + `rename`: se a cópia estiver aberta no DB Browser, recusa
  com frase em vez de sobrescrever arquivo em uso. Ele se recusa a rodar de
  um clone que não se chame `app\`, para não criar `backups\` ao lado de
  `C:\Projetos\`.
- **Atualização por tag, com o serviço parado, `git checkout --force`.** Um
  `push` na `main` não muda o que está instalado. O serviço para porque o
  `next build` reescreve `.next\` embaixo do servidor e a migration não pode
  disputar lock. ~~`--force` porque o `prisma generate` do `npm ci` reescreve
  `src/generated`, que **é versionado**~~ — **esta razão era falsa, e foi
  corrigida em 2026-09-23**: `/src/generated/prisma` está no `.gitignore` e
  nunca foi versionado (`git log --all -- src/generated` não devolve um único
  commit), então o checkout jamais reclamaria daquela pasta. O `--force`
  continua no script pelo motivo que sobra: arquivo mexido à mão nesta máquina
  não pode travar a atualização de um sistema que está no balcão.
- **O DATABASE_URL de produção é absoluto** (`file:C:/emprestimos/dados/
  emprestimos.db`), provado contra o `migrate deploy` e o adapter antes de
  virar decisão. O `.env` só é escrito se não existir — reinstalar preserva.
- **Guia na wiki, só em português, com o bloco "Para quem mantém o sistema"
  recolhido no fim como dono dos detalhes**; o CONTRIBUTING aponta para lá e
  guarda só o que é do dev. `pymdownx.tabbed` não foi ligado por causa de
  Android/iPad (virou lista) — o precedente da D11; `content.code.copy` foi,
  porque o guia é feito de linhas para colar.
- **As consultas comparam data por `julianday` dos dois lados.** O texto
  gravado tem `T` e `+00:00`; comparar texto com `datetime('now', …)` erraria
  a linha da fronteira (regra da Tarefa 13). Todas convertem com
  `'localtime'`.
- **A porta 3000 desta máquina estava com o `next dev` do dono** (pid
  24728, `start-server.js`). O instalador **recusa** porta ocupada dizendo
  qual programa é, em vez de escolher outra: o serviço tem que ficar na 3000
  que o tablet e os atalhos conhecem.
- **Um `nssm help` com a saída redirecionada ficou pendurado** e foi morto
  com `Stop-Process`. Não redirecione a saída do NSSM; leia o registro.
