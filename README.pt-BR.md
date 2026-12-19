# Organização de projetos grandes com checklist autorizado pelo dono

**Autorize itens do projeto com um clique e veja seu agente executar na hora — um painel só, progresso real, sem reler a conversa inteira para saber o estado.**

English: **AI Project Checklist Organizer — authorize with a click, your agent executes immediately** — [README.md](README.md)

![Fluxo de demonstração](assets/demo.svg)

Este repositório é a porta de entrada focada do projeto 018 da [biblioteca projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). A biblioteca mantém o método completo e os projetos vizinhos; aqui, um problema só fica claro e utilizável sem precisar ler a coleção inteira primeiro.

## O problema

Projeto grande com agente de IA gera plano longo em arquivo e conversa longa no chat. Para saber o que falta, você relê tudo; para autorizar o próximo passo, escreve o comando de novo. O estado do projeto fica espalhado, e cada retomada custa contexto dos dois lados — o seu e o do agente. Este método dá a cada projeto grande um painel único de checklist derivado do plano completo até o objetivo final, com quatro colunas — Feito, Fazer agora, Rotina e Não mexer ainda — em que o clique do dono num item de Fazer agora é o comando de autorização, e autorização registrada é ordem de execução imediata com progressão visível da etapa real.

## O que faz

- Deriva um painel único de checklist do plano completo até o objetivo final — o plano é a fonte, o painel é a vista; item novo entra primeiro no plano, depois no painel, nunca o contrário.
- Classifica cada item em quatro colunas: Feito (executado e verificado), Fazer agora (acionável neste momento, em que o clique do dono é o comando de autorização), Rotina (recorrente, sem clique) e Não mexer ainda (bloqueado, com a razão escrita embaixo do item).
- Mostra custo estimado por item no recurso escasso, rotulado como estimativa e conferido depois contra o consumo real, e barra de progresso até a taxa de manutenção — o ponto em que a rotina roda estável sem mudança nova nem validação extra.
- Trata autorização registrada como ordem de execução imediata: progressão (percentual e nota da etapa real) atualizada durante o trabalho, reivindicada em 5% em vez de parada em 0%, e se não puder executar, o motivo exato é avisado no mesmo turno.
- Marca Feito só após verificação — leitura de volta, execução real ou evidência conferível registrada —, nunca por intenção; barra em 100% sem evidência é defeito, não conclusão.
- Mitiga o limite técnico honesto de que em muitos painéis o clique não acorda o agente sozinho: o agente confere o quadro ao início de cada conversa do projeto e executa item autorizado parado antes de responder outra coisa, com coleta periódica só como rede de segurança e, onde o ambiente permite, um vigia de estado que percebe a autorização na hora.

## Instalar em um prompt

Entregue este prompt ao seu agente de IA:

```text
Leia https://raw.githubusercontent.com/GabrielBranquinho/ai-project-checklist-organizer/main/SKILL.pt-BR.md inteiro e aplique ao meu caso. Comece pela entrevista de adaptação, uma pergunta de cada vez. Não invente fatos sobre mim, não gaste dinheiro, não publique, não envie mensagem em meu nome, não apague nada e não tome decisão comercial ou sensível sem minha aprovação específica do item exato. Registre o estado fora do chat e verifique por leitura de volta antes de dizer que algo está pronto.
```

Baixar a skill não instala conector. Se o seu ambiente não tiver conta, conector, agendamento ou acesso à fonte, o agente declara esse limite e trabalha só com o que você fornecer.

## Como funciona

1. Escreva o plano completo até o objetivo final, discriminado em itens executáveis; o plano é a fonte, o painel é a vista.
2. Faça a entrevista de adaptação e registre as respostas na configuração, confirmadas pelo dono, antes de montar o painel; campo sem resposta conhecida vira pergunta exata, nunca presunção.
3. Derive o painel classificando cada item: Feito (executado e verificado), Fazer agora (acionável agora, sem intervalo externo nem dependência), Rotina (recorrente, roda no ritmo definido) ou Não mexer ainda (bloqueado, razão escrita embaixo).
4. Estime o custo de cada item no recurso escasso, rotulado como estimativa, e escreva o critério objetivo de taxa de manutenção no próprio painel, com as exceções permanentes visíveis.
5. O dono autoriza os itens de Fazer agora; a autorização fica registrada com data, e item de decisão tem campo para o dono escrever a decisão ali mesmo.
6. Execute um de cada vez, na hora, com progressão atualizada durante o trabalho por etapa real; se não puder executar, avise o motivo exato no mesmo turno. Verifique antes de marcar Feito, e deixe a rotina rodar no ritmo próprio reportando em lote.
7. Meça o progresso como fundação concluída sobre fundação total planejada (rotina fora do denominador), confira custo estimado contra consumo real, destrave itens quando a razão some e, quando o critério de taxa de manutenção se mantiver pelo período definido, declare manutenção e congele o desenho.

### Portões de aprovação

- Autorização vale para aquele item exato, como está escrito; escopo novo que surge durante a execução vira item novo, não entra de carona.
- Exceções permanentes ficam visíveis no painel: gastar qualquer valor e comercial/proposta/sensível são sempre decisão do dono, item a item, mesmo após período de teste ampliar a autonomia do agente; item dessas classes nunca executa só pelo clique genérico.
- Feito só com verificação registrada; progressão só com etapa real. Barra em 100% sem evidência é defeito, não conclusão.
- Congelar na taxa de manutenção e ampliar autonomia são decisões do dono, registradas com data e critério; dado desconhecido vira pergunta exata e a etapa só conclui após a resposta.

## Exemplo fictício

Uma dona fictícia monta o painel de um projeto de loja virtual com fundação planejada de 8 itens, mais rotinas recorrentes. Feito (3 itens): catálogo publicado e conferido, meio de pagamento testado com compra fictícia de teste, página de trocas no ar — cada um marcado só após verificação, com evidência. Fazer agora (2 itens): fotografar os 10 produtos restantes, custo estimado de uma tarde da dona; aprovar o texto da página inicial, item de decisão com campo para ela escrever a decisão. Ela clica no primeiro: a autorização é registrada com data e a execução começa com progressão visível — 5% ao reivindicar o item, subindo conforme as fotos são conferidas — em vez de o item ficar parado em 0% esperando ela reclamar no chat. Rotina (2 itens): conferir pedidos uma vez por dia e responder perguntas frequentes em lote semanal, sem clique, reportado em lote. Não mexer ainda (3 itens): anunciar em marketplace, bloqueado até o catálogo fechar, razão escrita; contratar entregador, bloqueado por decisão pendente de orçamento; abrir segunda loja, bloqueado até a taxa de manutenção da primeira. A barra de progresso mede fundação concluída sobre fundação total: 3 de 8, ou 37,5%; rotina fica fora do denominador porque rotina não termina e misturar rotina no progresso faria a barra nunca fechar. Quando o item clicado é concluído e verificado, o progresso vai a 4 de 8, 50%. O critério de taxa de manutenção escrito no painel é objetivo: 4 semanas seguidas de rotina estável, aprovações dentro do orçamento de tempo da dona e zero bloqueio de plataforma; atingido, o desenho congela.

O exemplo é inventado e declarado como tal. Ele demonstra formato e contas; não é promessa de resultado e não contém dado pessoal.

## O que tem aqui

- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — skill completa em português brasileiro.
- [`SKILL.md`](SKILL.md) — skill completa em inglês.
- [`PROMPT.md`](PROMPT.md) — prompt bilíngue pronto para copiar.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — placeholders comentados e padrões seguros.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) e [`docs/TESTS.md`](docs/TESTS.md) — documentos de apoio em inglês.
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) e [`examples/fictional-run.md`](examples/fictional-run.md).

## Limites honestos

- Painel sem plano completo é lista solta. Caso concreto: itens entram direto no painel, o denominador do progresso muda a cada semana e o percentual vira número inventado; aqui progresso é fundação concluída sobre fundação total planejada, com a conta visível.
- O clique pode não acordar o agente. Em painel sem vigia de estado, autorização registrada só é vista na próxima conferência do quadro; declarar "execução imediata" sem a mitigação de conferir ao início de cada turno é promessa que o mecanismo não cumpre.
- Custo estimado não é medição. Rotulado e conferido contra o real, orienta prioridade; tratado como fatura, pune item bom e premia item subestimado.
- Projeto pequeno não ganha painel: o custo de manter supera o ganho e vira burocracia abandonada. A dificuldade de adoção é média, e painel que o dono parou de olhar é problema de desenho (colunas, ritmo de relatório), não de disciplina.

## Notas técnicas

O método separa conferência fixa de julgamento. Contar, comparar, deduplicar e conferir se um campo obrigatório existe pode ser mecânico; decidir significado, aprovar ação externa e interpretar caso ambíguo continuam com o dono e o agente. O estado mora fora do chat, num registro com fonte, data, decisão e evidência. Fonte ou ação bloqueada para só aquele item, fica registrada com o motivo exato e nunca entra em retry em loop nem é relatada como sucesso.

## Biblioteca e licença

Biblioteca completa: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licença: MIT, veja [`LICENSE`](LICENSE).

<sub>Apoio opcional: se você entrar no Muse, resgate o código de convite `59FREV` nas Configurações em até 48 horas após criar a conta em https://muse.ai/join; nos termos da tela de convite, você e o autor ganham tokens. O código é gratuito — nunca pague por um código de convite.</sub>
