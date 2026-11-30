# River pessoal no Telegram

Registro da análise de 29/11/2026 para um bot privado de Telegram que delega
tarefas ao Copilot cloud agent neste repositório. As APIs estão em public
preview; os contratos devem ser conferidos novamente antes da implementação.

## Decisão técnica

O caminho selecionado é `RIVER_MODE=tasks`, usando a API pública
`POST /agents/repos/{owner}/{repo}/tasks`.

- A API Start a task exige Copilot Business ou Enterprise.
- O repositório `hgovrs/myproject` é público. Automações do Copilot exigem
  repositório privado ou interno e, portanto, não atendem à configuração atual.
- Uso do plano, permissões, políticas aplicáveis e orçamento precisam estar
  autorizados antes de qualquer execução. Acesso técnico não substitui essa
  autorização.
- O merge permanece uma ação humana no GitHub.

## Evidências e limites da validação

Foi confirmado por leitura que o repositório é público, sua branch padrão é
`main` e a credencial utilizada na análise tem acesso administrativo.
As consultas GET de listagem e detalhe de tarefas funcionaram.

Isso não comprova permissão para iniciar tarefas via POST. A credencial do bot
também precisará ser validada separadamente, sem registrar seu conteúdo.

Na análise, o repositório continha apenas `README.md`: não havia aplicação,
stack, testes ou UI para fundamentar um `AGENTS.md` ou a skill `provar-ui`.
O esqueleto Python do documento de referência foi lido, mas não executado
contra Telegram ou GitHub.

## Fluxo proposto

1. Um processo Python recebe mensagens por long polling, restrito ao usuário
   autorizado e a chats privados.
2. Cada tarefa tem um tópico e um card de confirmação. No esqueleto, o card
   apenas repete o pedido; não existe planejamento por IA.
3. Somente após o clique em Executar, o bot inicia a tarefa no GitHub.
4. O bot acompanha sessão, branch, PR e CI, mantendo o estado em SQLite.
5. Ajustes posteriores usam `head_ref` e `base_ref` para trabalhar no mesmo PR.
6. O usuário revisa e faz o merge no GitHub.

## Correções necessárias no esqueleto

| Problema | Correção necessária |
|---|---|
| A criação remota pode funcionar e o processo cair antes de salvar o ID local. | Persistir a intenção e reconciliar resultados incertos antes de permitir nova tentativa. Não repetir POST automaticamente. |
| O offset do Telegram avança mesmo quando o processamento falha. | Persistir o recebimento antes da confirmação e deduplicar updates. A próxima chamada com offset maior confirma os updates anteriores. |
| O texto acumulado pode ultrapassar o limite dos cards. | Respeitar os 4.096 caracteres após o processamento das entidades, preservando o pedido completo separadamente. |
| Ajustes podem iniciar trabalhos concorrentes sobre o mesmo PR. | Serializar ajustes por tarefa/PR e informar quando estiverem aguardando. |
| O contrato manda criar branch novo mesmo em um ajuste com `head_ref`. | Separar as instruções de criação das instruções de ajuste no PR existente. |
| Falhas na criação/edição de tópicos e no download de imagens são ocultadas. | Expor erros e indicar explicitamente qualquer modo degradado. |
| O status apresenta consumo sem reconciliação com a cobrança. | Validar a unidade e o significado do valor real antes de apresentar uma estimativa de custo. |

## Compatibilidade documental

- Start a task documenta `prompt`, `model`, `create_pull_request`, `base_ref`
  e `head_ref`. Omitir `model` deixa a seleção a cargo do Copilot.
- O GET de detalhe documenta `sessions[].usage` com `type` e `amount`.
  Não assumir que um número observado já está reconciliado com a cobrança.
- A Bot API documenta tópicos em chats privados e estilos `success` e
  `danger` nos botões inline.
- A API de tasks requer token de usuário compatível; tokens de instalação de
  GitHub App não são aceitos. Tokens fine-grained precisam de Agent tasks
  com leitura para GET e leitura/escrita para iniciar tarefas.

## Validações pendentes

Leituras adicionais podem conferir contratos, permissões e o estado de tarefas
existentes sem iniciar trabalho. Não confirmam comportamento de escrita.

Exigem aprovação explícita antes da execução:

- Iniciar uma tarefa por POST e confirmar acesso, modelo e ambiente utilizado.
- Criar/configurar o bot e verificar tópicos privados e callbacks reais.
- Abrir um PR de teste, solicitar um ajuste e confirmar que o PR é reutilizado.
- Validar screenshots e estados reais de CI, inclusive aprovação pendente.
- Reconciliar consumo da sessão com a cobrança.

### Teste ponta a ponta proposto, ainda não executado

Após aprovação, enviar ao bot um pedido pequeno de documentação. Confirmar que
nenhuma tarefa é criada antes do clique, que Executar produz uma única tarefa
e que o PR resultante é um rascunho. Reiniciar o bot e conferir a retomada sem
duplicação. Enviar um ajuste no tópico e confirmar novos commits no mesmo PR.
Conferir os comandos e resultados reportados pelo agente; ausência de checks
não deve ser apresentada como CI aprovado. Não fazer merge automaticamente.

Screenshots ficam para um teste posterior, quando existir uma UI executável.
`AGENTS.md` e `provar-ui` devem usar comandos reais da stack, sem placeholders.
Segredos devem ser configurados fora do código e nunca enviados em mensagens,
logs ou commits.

## Fontes

Documentação consultada em 29/11/2026:

- [REST: agent tasks](https://docs.github.com/en/rest/agent-tasks/agent-tasks)
- [Copilot automations: disponibilidade e permissões](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations)
- [REST: agent automations](https://docs.github.com/en/rest/agent-automations/agent-automations)
- [Políticas de Copilot na nuvem](https://docs.github.com/en/copilot/concepts/enterprise/cloud-agent-access)
- [Cobrança de sandboxes](https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes)
- [Telegram: createForumTopic](https://core.telegram.org/bots/api#createforumtopic)
- [Telegram: InlineKeyboardButton](https://core.telegram.org/bots/api#inlinekeyboardbutton)
- [Telegram: sendMessage](https://core.telegram.org/bots/api#sendmessage)
- [Telegram: getUpdates](https://core.telegram.org/bots/api#getupdates)
