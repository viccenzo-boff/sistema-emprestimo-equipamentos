# Tarefa 4 — Fluxo 3

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 4 — Fluxo 3 (concluída):** painel administrativo em `/admin`, com a
tela de senha, a fila de `AGUARDANDO_BAIXA` ("Confirmar Recebimento Físico"), a
visão somente-leitura dos `ATIVO` em `/admin/ativos` e a gestão de inventário em
`/admin/inventario` (alternar `DISPONIVEL`/`MANUTENCAO` e cadastrar item novo).
`tsc`, `lint` e `build` em 0, com as três rotas classificadas como dinâmicas
(`ƒ`) no relatório do build. O fluxo inteiro foi exercitado por HTTP real contra
o `dev.db`: login certo e errado, cookie adulterado e com prazo esticado à mão,
baixa de um empréstimo (que virou `CONCLUIDO` com o equipamento voltando a
`DISPONIVEL`), repetição da mesma baixa, as travas do inventário, o cadastro com
normalização de etiqueta e categoria, e o bloqueio por tentativas.

**Decisões do Fluxo 3** (não refazer sem motivo):

- ~~**A sessão é um HMAC do prazo de validade, com a senha mestre como
  chave.**~~ **Substituída na Tarefa 10**, que trocou a senha mestre por contas
  individuais: a chave do HMAC passou a ser o hash bcrypt do administrador
  logado, e a carga passou a levar `id` e `nome`. As propriedades continuam as
  mesmas, agora por conta em vez de globais — ver as decisões da Tarefa 10. O
  que **não** mudou: `secure` fica **falso** de propósito, porque a rede do
  secretário é HTTP e com a flag ligada o navegador descartaria o cookie.
- **`temSessaoAdmin()` é chamada em cada página e em cada action**, nunca no
  layout. (Desde a Tarefa 17 `alterarStatusEquipamento` chama `sessaoAdmin()`
  — a mesma verificação, devolvendo o `id` e o nome que o histórico grava.) Layout não re-renderiza entre rotas irmãs e não impede um POST direto
  no endpoint da Server Action — usar layout como porta dá sensação de proteção
  sem proteção. Pelo mesmo motivo a barra lateral é o componente `CascaAdmin`,
  composto dentro de cada página: é o que mantém o contador da fila correto ao
  trocar de aba.
- **Cinco senhas erradas bloqueiam novas tentativas por 1 minuto.** A senha é
  única e a rede é local; sem freio, um script tenta o dicionário inteiro. O
  contador vive no `globalThis` pelo mesmo motivo do Prisma (o hot-reload
  recriaria um contador zerado).
- **Datas são formatadas no servidor** e descem como texto pronto para as ilhas
  de cliente. Formatar de novo na hidratação é a receita clássica de divergência
  de fuso/minuto em texto de tempo.
- **`EMPRESTADO` não é um botão no inventário.** O painel só alterna
  `DISPONIVEL` <-> `MANUTENCAO`; equipamento com empréstimo aberto mostra o nome
  de quem está com ele em vez de um botão apagado. Mudar `EMPRESTADO` à mão
  deixaria um `Emprestimo` aberto apontando para um item "disponível".
- **O status de origem é derivado do destino, nunca recebido da tela.** Além de
  fechar o par permitido, dá de graça a trava de concorrência: o `updateMany`
  filtra pela origem e conta as linhas afetadas.
- **Fila é cartão, ativos e inventário são tabela.** A fila é uma tarefa física
  por linha (pegar da bancada, conferir a etiqueta); as outras duas são varredura
  com o olho. Verde só na fila — é a única ação crítica da tela.
- **Cadastro normaliza etiqueta para maiúsculas e adota a grafia de categoria já
  usada no banco** (comparando sem acento e sem caixa). Sem isso, "note-11"
  conviveria com "NOTE-11" no mesmo armário e "notebook" abriria uma categoria
  nova no tablet ao lado de "Notebook".
