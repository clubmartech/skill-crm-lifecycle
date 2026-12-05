# crm-lifecycle

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

CRM, segmentação e ciclo de vida: o que decidir antes da ferramenta (entidade, identificador, estágios, eventos, base legal, dono), modelo mínimo de contato, RFM e sua versão de engajamento, régua a partir de gatilho observável, e o que já existe antes de desenhar.

**Quando usar.** Use para "CRM", "segmentação", "base de contatos", "modelo de contato", "RFM", "automação de marketing", "régua de relacionamento", "lifecycle", "reativação", "lead frio", "melhores clientes".

**Quando não usar.** NÃO use para escrever os e-mails (`emails`), pontuação e roteamento de lead (`revops`), cancelamento e win-back (`churn-prevention`), prospecção fria (`cold-email`) nem o processo/SLA (`operacoes-marketing`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe o CRM ou a planilha em uso e o tipo de negócio (SaaS, loja, serviço, curso).
2. Peça o desenho do ciclo de vida: estágios, gatilhos e segmentos por comportamento.
3. Confira com quem cuida da base o que depende de consentimento antes de ligar qualquer automação.
4. Use a seção de NPS e feedback para decidir a ação de cada resposta.

## Exemplo

**Pedido ao agente:**

> Sou um SaaS B2B no México com 800 contas em teste gratuito. Desenha o ciclo de vida e as três primeiras automações.

**O que você recebe:**

Estágios: cadastro, ativado, em uso, em risco, cancelado.
Segmentos por comportamento (trial sem ativação em 3 dias, queda de uso, conta perto do limite do plano).
Três automações com gatilho, mensagem, canal e métrica de sucesso, todas ligadas só para quem tem consentimento registrado.
Pendências de entregabilidade para checar antes do disparo.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  feedback-nps-acao.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `crm.estado_atual` | ver `references/contexto-do-projeto.md` da skill |
| `crm.estagios` | ver `references/contexto-do-projeto.md` da skill |
| `crm.segmentos` | ver `references/contexto-do-projeto.md` da skill |
| `crm.dominio_de_envio` | ver `references/contexto-do-projeto.md` da skill |
| `crm.templates_de_automacao` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-crm-lifecycle
cd skill-crm-lifecycle
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `crm-lifecycle` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`email-html`](https://github.com/clubmartech/skill-email-html)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`marketing-conversacional`](https://github.com/clubmartech/skill-marketing-conversacional)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
