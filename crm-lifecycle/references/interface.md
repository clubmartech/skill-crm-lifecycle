# Interface — crm-lifecycle

**Quando entra:** CRM, segmentação e ciclo de vida: o que decidir antes da ferramenta (entidade, identificador, estágios, eventos, base legal, dono), modelo mínimo de contato, RFM e sua versão de engajamento, régua a partir de gatilho observável, e o que já existe antes de desenhar. Use para "CRM", "segmentação", "base de contatos", "modelo de contato", "RFM", "automação de marketing", "régua de relacionamento", "lifecycle", "reativação", "lead frio", "melhores clientes". NÃO use para escrever os e-mails (`emails`), pontuação e roteamento de lead (`revops`), cancelamento e win-back (`churn-prevention`), prospecção fria (`cold-email`) nem o processo/SLA (`operacoes-marketing`).

**Recebe:** eventos, modelo de contato, segmentos e consentimento

**Entrega:** régua de relacionamento e contrato de segmentação

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter HTML de e-mail testado, com links, rodapé e estados de fallback → email-html** (`propria:email-html`). Entregue: régua de relacionamento e contrato de segmentação; decisões, fontes, restrições e pendências preservadas. Localização: `../email-html/SKILL.md`.
- **Se for necessário obter fluxo conversacional e critérios de passagem para atendimento → marketing-conversacional** (`propria:marketing-conversacional`). Entregue: régua de relacionamento e contrato de segmentação; decisões, fontes, restrições e pendências preservadas. Localização: `../marketing-conversacional/SKILL.md`.
- **Se a decisão depender de medida ou comparação → dados-e-metricas** (`propria:dados-e-metricas`). Entregue: régua de relacionamento e contrato de segmentação; decisões, fontes, restrições e pendências preservadas. Localização: `../dados-e-metricas/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir segmentação, estado, deduplicação, supressão e métricas; escrever uma mensagem não autoriza enviá-la.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
