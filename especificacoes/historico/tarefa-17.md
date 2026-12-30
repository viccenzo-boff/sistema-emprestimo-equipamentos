# Tarefa 17 — Índice de Manutenção e histórico de situação

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 17 — Índice de Manutenção e histórico de situação (concluída; a
última antes da implantação — chamou-se "fechamento da `v1.2`" até a
numeração ser recolhida para `v1.0` em 2026-09-18, ver a fila):** os oito
blocos de
[tarefa-17-indice-de-manutencao.md](../../especificacoes/tarefas/concluidas/tarefa-17-indice-de-manutencao.md)
— a tabela `MudancaDeStatus` (uma linha por transição do painel, com `de`,
`para`, `em`, `administrador_id` nulo com `SetNull` e o retrato
`administrador_nome`) e o índice de carona em `Emprestimo.data_retirada`,
numa migration gerada com `--create-only` contra cópia e ensaiada nela;
`alterarStatusEquipamento` com `sessaoAdmin()` e leitura, `updateMany` e
`create` do histórico numa transação só; o relatório **Índice de Manutenção**
(quatro cartões, o gráfico "Entradas em manutenção por dia/semana/mês", as
tabelas por equipamento e por categoria e o **Histórico**), com as duas
regras de período escritas no tipo; a exportação em `.xlsx` com três abas;
o `db:demo` com 25 mudanças de situação (11 estadias, a aberta do `NOTE-09`,
o `EXT-05` sem linha, duas aposentadorias) e a limpeza fora da faixa; a
wiki nos dois idiomas com cinco capturas; e o fechamento da `v1.2`.
`EmDesenvolvimento` sumiu — nenhuma aba está vazia. **Sem dependência nova.**
`tsc`, `lint` e `build` em 0, com as seis rotas do painel dinâmicas (`ƒ`) e a
`/` estática; `mkdocs build --strict`, `vale docs/` (33 arquivos, 0 erro),
`npm run docs:links` (36 páginas, 3071 referências) e
`npm run docs:diagramas -- --verificar` em 0. A migration **só não foi
aplicada no `dev.db` do dono** — decisão dele, como nas Tarefas 14 e 16.

Verificação em seis degraus, tudo contra cópia do `dev.db` e contra o
`dev-demo.db` (recriado do zero), com o `dev.db` do dono **conferido por md5**
no fim (idêntico): as premissas de banco em cópia (23 asserções — `SetNull`
deixando o id nulo e o nome intacto, `Cascade` levando o histórico na
renomeação, duas transações concorrentes com o mesmo destino serializadas
pelo mutex do adapter com a segunda contando 0 e não gravando, o status
mudado por outra conexão antes do clique lido dentro da transação, a escrita
por fora com a transação aberta recebendo `SQLITE_BUSY`, e o `em` indo e
voltando como texto `+00:00`); a aritmética do relatório contra um cálculo
independente pelo driver, em seis períodos, com o aposentado e a saída sem
entrada plantados e desfeitos (102 asserções, duas execuções seguidas); o
`db:demo` conferido por um programa separado (60 — nenhuma estadia cruzando
retirada, nenhuma linha no futuro) e a idempotência por comparação byte a
byte da tabela; HTTP real com o login pela via sem JavaScript (61 — as cinco
transições gravando uma linha cada com o id da conta, as cinco recusas
gravando zero, a rota sem cookie para o login, os 15 pedaços do inventário
sem Recharts nem SheetJS); navegador real por CDP (72 — os números da aba
contra o banco, o "desde —", o Histórico com inativação e manutenção lado a
lado, o seletor de visualização com chave própria, o download lido de volta
pelo `XLSX.read` com as três abas e as contagens da tela, o estado vazio, as
cinco larguras com as três tabelas, o contraste pelo pixel do canvas, e o
clique de verdade no inventário aparecendo no relatório com o nome e a hora,
a volta fechando a estadia, e o `db:demo` desfazendo); e a leitura visual das
cinco capturas, que achou os dois defeitos que nenhuma asserção viu (as
saídas de manutenção às 00:40 e a barra do índice virando um ponto).

**Decisões da Tarefa 17** (não refazer sem motivo):

- **O aposentado com entrada no período entra na tabela por equipamento, com
  selo Inativo, e os dias dele ficam fora do índice.** O enunciado não dizia;
  o precedente da Tarefa 16 decidiu (esconder o que aconteceu faria o número
  de agosto mudar quando o aparelho é aposentado em setembro — e aposentar
  direto do conserto é o caso comum). As entradas dele contam no cartão e na
  coluna da categoria; os dias, não, porque numerador e denominador do índice
  são o estoque de hoje (§0). A linha de detalhe do cartão diz isso. Decisão
  do dono.
- **Clique errado em Manutenção não se apaga: o clique de volta desfaz, e as
  duas linhas ficam.** A estadia de um minuto conta como entrada e entra na
  mediana. A alternativa — ignorar estadias abaixo de N minutos — inventaria
  uma regra que esconde dado de auditoria. Está na §6 da página de relatórios.
  Decisão do dono.
- **A `spec.md` §3 também tinha o `perfil` como "ALUNO ou PROFESSOR"**, e foi
  corrigido no mesmo commit de defeito antigo que o `Equipamento`. Decisão do
  dono.
- **A frase do estado vazio sai do formatador único:** "Nenhuma entrada em
  manutenção em setembro de 2026." — o enunciado escreveu "entre 3 e 9 de
  agosto", que nenhum formatador do projeto produz. A aba da planilha é
  `Histórico`, com acento (o formato aceita e o rótulo da tela tem).
- **A barra do índice por categoria é proporcional ao maior da tabela**, como
  nos rankings — e não à escala absoluta, que foi a primeira versão. Índices
  típicos ficam nas unidades de por cento, e 6% virava um ponto: visto na
  captura, não em asserção.
- **`montarEstadias` ignora uma segunda entrada com estadia aberta.** A
  alternância é garantida pela transação; duas entradas seguidas só vêm de
  escrita à mão. Abrir outra estadia deixaria a primeira aberta para sempre,
  contando até hoje em todo período — medido num roteiro que plantou as
  mesmas linhas duas vezes.
- **O mutex do adapter serializa só transações entre si**, e uma escrita por
  outra conexão com a transação aberta recebe `SQLITE_BUSY` (journal em modo
  `delete`, medido). É o que dispensa qualquer trava própria na action; o
  `de` lido dentro da transação é o de verdade.
- **O histórico da Tarefa 16 deixou de gerar ciclos que terminariam depois de
  hoje** — defeito antigo, commit próprio: uma retirada de ontem com 70 h de
  uso e 48 h de prateleira dava um `CONCLUIDO` com a baixa no futuro, e foi a
  aposentadoria do `NOTE-10` (que precisa vir depois da última baixa dele)
  que pegou. São **37** concluídos agora, não 38; a faixa é 9001–9047.
- **As estadias do `db:demo` não cruzam retiradas do mesmo aparelho, e entram
  e saem em horário de balcão.** Sorteio com rejeição, ainda determinístico;
  a primeira versão dava alta às 00:40, visto na captura do Histórico.
- **As capturas usam o intervalo de 90 dias, e não o mês corrente.** É o
  único período que garante o `NOTE-03` com as três entradas em qualquer
  data — um mês de calendário não garante. O gráfico sai "por semana".
- **A captura do Histórico é recortada nas dez primeiras linhas.** Vinte e
  cinco linhas davam 1,6 mil pixels de altura sem acrescentar informação.
- **A migration do `dev.db` do dono fica para ele**, como nas Tarefas 14 e
  16; o `dev.db` desta máquina está idêntico ao do começo da sessão.
- **O `npm run dev` do dono, na porta 3000, foi encerrado pela sessão.** O
  Next reconhece o projeto e recusa um segundo servidor; e aquele servidor
  passaria a servir o client regenerado contra um banco sem a tabela. É a
  receita do CONTRIBUTING — mas é o servidor dele, e está dito no relatório.
- **Um `chrome.exe --version` abriu uma janela e foi encerrado com `taskkill
  /IM chrome.exe`** — que derruba todo Chrome da máquina, e a sessão não
  conferiu antes se havia um aberto. Está dito no relatório; não repita:
  confira `ls` no executável em vez de executá-lo.
- **`innerText` traz o texto `sr-only`**: a célula "Disponível → Manutenção"
  lê "Disponível → para Manutenção" no roteiro. A asserção usa expressão
  regular com o "para" opcional.
- **Duas escritas de script por heredoc quebraram na mesma sessão** (o
  `\n` de uma string virou quebra de linha; um bloco com acento e aspas morreu
  com "unexpected EOF"). A regra do CLAUDE.md global vale para reescrever
  roteiro, não só para o primeiro; o script vai pela ferramenta de arquivo.
