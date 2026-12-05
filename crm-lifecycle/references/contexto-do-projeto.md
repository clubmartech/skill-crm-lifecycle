# Contexto do projeto — campos usados por `crm-lifecycle`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Não grave dado pessoal de contato aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.modelo`, `mercado.segmento` | entidade central (pessoa × conta) e segmentos típicos | B2C educação; B2B SaaS | sim |
| `mercado.jurisdicao_privacidade` | base legal ou aviso, consentimento, retenção de cada campo | GDPR; LGPD; CCPA/CPRA | sim |
| `publico.principal` | o que prevê comportamento naquele público | "donos de pequenas lojas" | recomendado |
| `oferta.produtos`, `oferta.preco_e_modelo` | estágios de cliente e o que é "ativo", "parado" e "concluído" | assinatura mensal | recomendado |
| `canais.crm`, `canais.esp` | ferramenta existente (ou planilha) e de envio | HubSpot; Brevo; planilha | sim |
| `canais.ativos` | de onde vêm os contatos | site, ferramentas gratuitas, eventos | recomendado |
| `dados.analytics` | onde cada evento do segmento precisa existir | GA4 | recomendado |
| `operacao.automacao`, `operacao.regras_do_projeto` | execução da régua e guardrails | n8n; "envio só com aprovação" | opcional |
| `crm.estado_atual` | o que existe hoje: sistema implantado ou não, campos, quem opera | "sem CRM; planilha + ferramenta de e-mail" | **sim** |
| `crm.estagios` | estágios do projeto e o evento que marca cada passagem | lead → qualificado → cliente → inativo | recomendado |
| `crm.segmentos` | segmentos já definidos, com regra e ação | tabela abaixo | opcional |
| `crm.dominio_de_envio` | domínio/subdomínio de envio e estado de SPF/DKIM/DMARC | `mail.exemplo.com`, DMARC em quarentena | recomendado |
| `crm.templates_de_automacao` | acervo de workflows prontos que cobrem a régua | "n8n: CRM 15, e-mail 25" | opcional |

## Sem o campo

- Sem `crm.estado_atual`: pergunte se existe sistema e o que ele guarda. **Se não há CRM implantado, o conselho é desenhar antes de comprar**: a pergunta não é "como configuro", é "o que precisa estar decidido antes de existir sistema". "Planilha disciplinada + ferramenta de e-mail" precisa ser avaliada explicitamente como opção.
- Sem decisão de identificador e de evento de captura (nome do evento no analytics, para onde vai o contato capturado, campos do formulário): as decisões 2 e 4 não fecham; registre como `[PENDENTE DE CONFIRMAÇÃO]`.
- Sem `mercado.jurisdicao_privacidade`: **não envie** e pergunte onde estão os contatos.
- Sem plataforma de entrega ou de cobrança integrada: segmentos de cliente ativo, parado e concluído não são calculáveis, e a régua de "abandonou a compra" fica bloqueada. Diga isso.
- Sem `crm.dominio_de_envio` autenticado (SPF, DKIM, DMARC com política efetiva): não ligue volume de e-mail marketing no domínio principal; use subdomínio dedicado para envio em massa e corrija a autenticação antes (`infra-web`). É a forma mais rápida de queimar a reputação da caixa corporativa.

## Como o projeto usa a skill (a preencher)

### O que precisa estar decidido antes de escolher ferramenta

As seis decisões do `SKILL.md` (entidade, identificador, estágios e evento, eventos a gravar, base legal e retenção, quem opera). Se o projeto já tem captura (formulário, pop-up, CTA de ferramenta ligado ao dataLayer), documente: quais campos coleta, para onde vai o contato, nome do evento de envio.

### Segmentação: exemplos por tipo de negócio

Segmentar por demografia erra o alvo em muitos negócios; **o que a pessoa consumiu e quando** prevê comportamento. Adapte:

| Tipo de negócio | Segmentos úteis (regra → ação típica) |
| --- | --- |
| Educação / infoproduto | usuário de ferramenta gratuita sem cadastro (≥2 usos → oferta de valor no momento da entrega) · leitor recorrente (≥3 artigos em 30 dias → conteúdo mais profundo) · lead frio (60 dias sem engajamento → reativação ou remoção) · interesse declarado por tema (≥2 conteúdos do mesmo eixo → trilha) · aluno ativo (progresso em 14 dias → suporte) · aluno parado (sem progresso há 21 dias → retomada, o momento mais rentável) · concluído (comunidade, indicação, próximo passo) |
| SaaS | trial sem ativação em 3 dias · usuário que atingiu o "momento aha" · conta com queda de uso · conta que se aproxima do limite do plano (upsell) · cliente em risco (sem login em 30 dias) |
| E-commerce / varejo | comprador de primeira compra · cliente recorrente · carrinho abandonado · cliente inativo há N ciclos de recompra · melhores clientes (RFM) |
| Serviço / clínica / B2B consultivo | contato que pediu orçamento e não fechou · cliente que está no ciclo de retorno (retoque, revisão, renovação) · indicador que já trouxe alguém |

**RFM** funciona quando existe transação; sem transação recorrente, use a versão de engajamento: recência do último acesso, frequência de consumo, profundidade (leu artigo × concluiu módulo). A recência é a variável mais preditiva e a mais barata. Valide o segmento com **coorte** (as views de retenção do data warehouse, se houver): segmento que não muda comportamento é rótulo.

### Régua: gatilhos e escrita

Gatilho observável antes da mensagem (tabela do `SKILL.md`). Para escrever as mensagens, use a skill de e-mails; para o texto no padrão da marca, `redacao-editorial`; para retenção e cancelamento, a skill de churn; para indicação, a skill de referral; para a pesquisa que embasa a segmentação, a de pesquisa com cliente.

### Automação já disponível

Se o projeto tem acervo de workflows prontos (CRM, e-mail marketing, geração de leads, prospecção, mensageria), procure antes de desenhar (`grep -i "<termo>" <índice-do-acervo>`). Execução em [`automacoes-integracoes`](../../automacoes-integracoes/SKILL.md). Playbooks de operação de outras empresas (SLA, MQL, listas, fluxos, propriedades) servem de estrutura: copie a estrutura, não os critérios.

### Guard-rails

Modelar, segmentar e desenhar régua: livre. **Enviar e-mail para a base, importar ou exportar lista de contatos, ativar automação que dispara mensagem, apagar contato: pergunte uma vez antes** — diga o que muda e como reverter (`operacao.regras_do_projeto`).
