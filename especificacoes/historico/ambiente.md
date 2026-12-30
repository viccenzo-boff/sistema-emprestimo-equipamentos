# Ambiente, até 2026-09-23

> Histórico, copiado do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Esta máquina" é a máquina daquela época.

### Ambiente

- **Não existe mais `ADMIN_PASSWORD`** (Tarefa 10). As contas do painel estão na
  tabela `Administrador` e nascem com `npm run db:seed`, todas com a senha
  `Mudar@123` — **trocar antes de usar no balcão**, e a partir da Tarefa 11
  isso se faz pelo próprio painel ("Alterar senha", no rodapé da barra lateral).
  O `.env` agora só tem `DATABASE_URL`.
- **`better-sqlite3` na faixa `^12.6.0`, a mesma do adapter — uma cópia só
  (12.11.1), e o binário vem pré-compilado do release no GitHub** (Tarefa
  18). O `^13` que estava no `package.json` desde o primeiro commit era cópia
  duplicada que nada usava e derrubava o `npm ci` em qualquer PC sem Visual
  Studio (ver as decisões da Tarefa 18). Só o
  [backup.mjs](../../scripts/implantacao/backup.mjs) importa o pacote direto; o app
  passa pelo `@prisma/adapter-better-sqlite3`. **Um clone limpo precisa de
  acesso ao github.com no `npm ci`** — é de lá que o binário vem; sem ele o
  `prebuild-install` cai no `node-gyp` e falha.
- **`bcryptjs` (não `bcrypt`) e sem `@types/bcryptjs`.** O `bcryptjs` é
  JavaScript puro, sem compilação nativa — o que importa numa máquina Windows
  do secretário sem toolchain de C++. E o pacote `@types/bcryptjs` que o
  enunciado da Tarefa 10 pedia é um **stub deprecado**: o próprio npm avisa que
  "bcryptjs provides its own type definitions, so you do not need this
  installed". Instalá-lo só somaria um pacote inútil.
- `npm audit` reporta 8 avisos (7 "high", 1 "critical") em 2026-09-16 — os de
  `deepmerge-ts`/`mysql2` via `@prisma/config` (dependência **só de
  desenvolvimento**, sem exposição no app), `fast-uri`, `js-yaml` e `sharp`
  (transitivas) e **um crítico no próprio `next` 16.3.1, com correção
  não-major disponível (16.3.5)** — anterior à Tarefa 14, que não tocou nele:
  subir o Next é decisão do dono, com o `build` e o degrau de navegador
  refeitos depois. **Não rode `npm audit fix --force`**: ele rebaixa o Prisma
  para 6.x e quebra este setup.
- **`recharts` 3.10.1 e `react-is` 19.2.8 são as dependências da Tarefa 16**,
  as duas com versão exata (sem `^`), por decisão da §0. O Recharts só é
  importado pelos dois componentes de `src/components/admin/graficos/`, que
  entram por `next/dynamic` com `ssr: false`; em produção ele é um pedaço de
  368 KB que só `/admin/relatorios` pede, e o SheetJS um de 375 KB que só
  desce no clique de "Baixar planilha". O `react-is` está no topo porque o
  `npm` satisfazia o peer do Recharts com a 16 do ESLint — ver as decisões da
  Tarefa 16. `npm audit` continua com os mesmos 8 avisos.
- **`qrcode` 1.5.4 (mais `@types/qrcode`) é a única dependência da Tarefa 14**,
  aprovada no enunciado. JavaScript puro, sem rede — conferido: nenhum módulo
  de `http`/`https`/`net`/`dns` no `lib/` dela, e o `npm audit` tem os mesmos
  8 avisos antes e depois. Ela traz `yargs` e `pngjs` para a CLI e o PNG, que
  este projeto não usa; o que se usa é `toString(url, { type: "svg" })`, no
  servidor.
- **A dependência `xlsx` aponta para uma URL do CDN da SheetJS, e é de
  propósito.** O pacote no npm parou na 0.18.5 (2022), com duas advisories sem
  correção; a SheetJS distribui as versões novas apenas pelo próprio CDN. Trocar
  para `npm i xlsx` reinstala a versão vulnerável. Para atualizar, troque o
  número da versão na URL dentro do `package.json`.
- **A porta 3000 desta máquina é o SISTEMA EM PRODUÇÃO, e não mais o
  `npm run dev` do dono.** Quem escuta ali é o serviço do Windows
  `Emprestimos` (NSSM + `next start` a partir de `C:\emprestimos\app`),
  rodando como `LocalService` — por isso a linha de comando do processo não
  se lê com a conta comum, e um `node.exe` anônimo na porta **não** é um
  servidor de desenvolvimento esquecido. **Não o encerre:** um `taskkill`
  ali derruba o balcão. Confira com `Get-Service Emprestimos` antes de
  concluir qualquer coisa sobre quem está na porta, e suba servidor de
  verificação em 3100+, como as Tarefas 17 a 19 fizeram. **Pelo mesmo
  motivo, não rode `npm run build` nesta pasta sem pensar**: ele reescreve
  `.next\` — o que derrubaria o serviço se a pasta instalada fosse esta (não
  é: o serviço roda de `C:\emprestimos\app`, e o `build` daqui não o
  alcança). Na Tarefa 17 quem estava na porta era o `npm run dev` do dono,
  que o Next reconhece e por isso **recusa** subir um segundo servidor (com
  outro processo qualquer ele cairia para 3001+ sozinho).
- **As ferramentas da wiki são Python e ficam fora do `package.json`** (D02):
  `mkdocs-material`, `mkdocs-static-i18n` e `mike`, com versões **fixadas** em
  `docs-requirements.txt` — o site é publicado por uma Action, e faixa de versão
  faria o build de amanhã ser outro sem que nenhum commit mudasse. O ambiente
  (`.venv-docs/`) e o `site/` gerado estão no `.gitignore`. Conferido com Python
  3.14.0, que é a versão que a Action também usa. **Esta máquina tem um MkDocs
  solto no Python 3.13**, e é ele que o `PATH` acha quando o ambiente não está
  ativado — ver a decisão da D02 sobre isso.
- **O Vale é a exceção: não é Python e não está no `docs-requirements.txt`**
  (D03). É um binário Go de ~44 MB, baixado do release oficial para `.tools/`,
  que está no `.gitignore`. O que **é** versionado é o [.vale.ini](../../.vale.ini) e o
  vocabulário em `.vale/styles/config/vocabularies/Wiki/`. Conferido com a
  v3.18.0; a receita está na seção "Documentação" do
  [CONTRIBUTING.md](../../CONTRIBUTING.md). Quem clonar o repositório e rodar
  `vale docs/` sem baixar o binário não tem erro de configuração — tem
  ferramenta ausente. **O estilo Microsoft (D13) também não é versionado:** ele
  vem do `vale sync`, na versão fixada pela URL dentro do `.vale.ini`, e cai em
  `.vale/styles/Microsoft/`, no `.gitignore`. Sem o `sync` o Vale reclama de
  estilo inexistente — de novo, pacote ausente e não configuração quebrada.
- **O lychee mora em `.tools/lychee/`, pela mesma regra** (D13): binário Rust,
  não é Python nem Node, não entra em `package.json` nem em
  `docs-requirements.txt`. O que é versionado é o
  [verificador](../../scripts/verificar-links.mjs), que é quem guarda os argumentos —
  duplicá-los no workflow criaria a segunda cópia que diverge em silêncio.
  Conferido com a v0.24.2. `LYCHEE_PATH` sobrescreve o caminho; sem ele o script
  procura `.tools/` e depois o `PATH`. **A versão aparece em dois lugares** — a
  receita do CONTRIBUTING e o `env:` do workflow —, e o mesmo vale para o Vale:
  ao subir uma, suba as duas, senão o portão da máquina deixa de ser o do CI.
- **O bpmn-js também mora em `.tools/`, e pela mesma regra** (D04): é dependência
  da wiki, não do sistema, então não entra no `package.json`. O que é versionado
  é o [exportador](../../scripts/exportar-diagramas.mjs), as fontes `.bpmn` e os SVG.
  Conferido com a v18.6.2. Ele precisa do Chrome, que já é premissa deste
  repositório desde a Tarefa 2 (as verificações de interface usam o mesmo binário
  por CDP); em outra máquina, aponte o caminho em `CHROME_PATH`.
- **O Mermaid não está no `docs-requirements.txt`, e não está lá porque não é
  Python nem fica no repositório** (D10): ele é JavaScript e roda no navegador de
  quem lê. O Material **não o empacota** — o bundle do tema busca
  `https://unpkg.com/mermaid@11/...`, uma **faixa** de versão maior resolvida na
  hora da leitura. Por isso o `mkdocs.yml` carrega a versão exata
  (`mermaid@11.17.2`) por `extra_javascript`: o arquivo termina em
  `globalThis["mermaid"] = ...`, e a guarda do próprio tema
  (`typeof mermaid=="undefined"`) então não busca a faixa. **Ao subir o
  `mkdocs-material`, confira se essa URL mudou de versão maior dentro do bundle**
  — se mudar e o pino ficar para trás, o tema volta a buscar as duas.
- **`.tools/**` está nos `globalIgnores` do ESLint, e isso não é higiene.** O
  ESLint 9 de configuração plana **não lê o `.gitignore`**: no instante em que o
  bundle minificado do bpmn-js apareceu em `.tools/`, o `npm run lint` foi de 0
  para **2054 problemas** em código que não é nosso — medido, foi assim que
  apareceu. É a mesma armadilha que a D02 já tinha registrado para `.venv-docs/`
  e `site/`, e que a D13 mediu pela terceira vez: assim que o `.site-links/`
  passou a existir, o lint foi de 0 para **863 problemas (42 erros)**. Rode os
  portões do projeto **depois** de baixar qualquer ferramenta nova ou de
  acrescentar qualquer diretório gerado, mesmo que a tarefa não fale deles.
- `prisma/data/usuarios.csv` (planilha real, dados pessoais) está no `.gitignore`.
  Versione apenas `usuarios.example.csv`.
