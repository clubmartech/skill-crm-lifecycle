---
name: crm-lifecycle
description: >-
  CRM, segmentação e ciclo de vida: o que decidir antes da ferramenta (entidade, identificador,
  estágios, eventos, base legal, dono), modelo mínimo de contato, RFM e sua versão de engajamento,
  régua a partir de gatilho observável, e o que já existe antes de desenhar. Use para "CRM",
  "segmentação", "base de contatos", "modelo de contato", "RFM", "automação de marketing", "régua
  de relacionamento", "lifecycle", "reativação", "lead frio", "melhores clientes". NÃO use para
  escrever os e-mails (`emails`), pontuação e roteamento de lead (`revops`), cancelamento e
  win-back (`churn-prevention`), prospecção fria (`cold-email`) nem o processo/SLA
  (`operacoes-marketing`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.modelo`, `mercado.segmento`, `mercado.jurisdicao_privacidade`, `publico.principal`, `oferta.produtos`, `oferta.preco_e_modelo`, `canais.crm`, `canais.esp`, `canais.ativos`, `dados.analytics`, `operacao.automacao`, `operacao.regras_do_projeto`, `crm.estado_atual`, `crm.estagios`, `crm.segmentos`, `crm.dominio_de_envio`, `crm.templates_de_automacao`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# CRM e ciclo de vida — desenhar antes de comprar

Ferramenta de CRM implantada sobre modelo não decidido produz base suja em três meses. A pergunta útil não é "como configuro" — é **"o que precisa estar decidido antes de existir sistema"**.

## Antes de escolher ferramenta

1. **Entidade central.** Em B2C, pessoa é quase sempre a resposta — leitor, usuário de ferramenta, lead e cliente são a **mesma pessoa** em momentos diferentes. Em B2B, decida a relação entre **conta (empresa)**, **contato** e **negócio**; a ferramenta de CRM só funciona depois que isso está escrito.
2. **Identificador estável.** Sem ele a mesma pessoa entra três vezes.
3. **Estágios e o evento observável** que marca cada passagem.
4. **Eventos a gravar** no contato — cada um precisa existir no analytics ou no formulário, senão a segmentação é intenção sem dado.
5. **Base legal (ou aviso e opt-out, conforme a jurisdição) e retenção** de cada campo, antes de coletar.
6. **Quem opera a base toda semana.** Sem dono, vira depósito.

Só então a ferramenta — e "planilha disciplinada + ferramenta de e-mail" precisa ser avaliada explicitamente como opção.

## Modelo de dados mínimo

| Campo | Por quê |
| --- | --- |
| identificador único (e-mail) | identidade |
| nome | personalização |
| origem da primeira visita / do cadastro | atribuição |
| estágio | lead / qualificado / cliente / concluído / inativo |
| consentimento + data + finalidade (ou a base legal/aviso da jurisdição, ver `governanca-e-privacidade`) | sem isto não se envia nada |
| último engajamento | a base de toda segmentação |
| interesses (derivados do consumo) | segmentar por tema, não por demografia |
| origem do dado | qual formulário/ferramenta capturou |

Campo que ninguém usa para decidir mensagem não deveria ser coletado.

## Segmentação que prevê comportamento

Demografia erra o alvo; **o que a pessoa consumiu e quando** acerta. Segmentos típicos: usuário recorrente sem cadastro · leitor recorrente · lead frio (sem engajamento em 60 dias) · interesse declarado por tema · cliente ativo · cliente parado (o momento mais rentável de agir) · concluído.

**RFM** funciona com transação; sem transação recorrente, use recência do último acesso, frequência de consumo e profundidade. **Recência é a variável mais preditiva e a mais barata.** Segmento que não muda comportamento não é segmento, é rótulo — valide com coorte.

## Régua: o gatilho antes da mensagem

| Gatilho | Mensagem faz sentido? |
| --- | --- |
| baixou material X | sim — continuação do tema |
| usou a ferramenta Y duas vezes | sim — o próximo passo |
| abandonou a compra no meio | sim — remoção de dúvida específica |
| 60 dias sem abrir nada | uma vez — depois é remoção |
| "é terça-feira" | não. Cadência sem gatilho é ruído |

**Entregabilidade define se a régua existe.** Confira SPF/DKIM/DMARC do domínio antes de ligar volume; considere subdomínio dedicado para envio em massa.

## Procedimento complementar

Quando precisar transformar respostas de NPS em acompanhamento com responsável e resolução, use a [ficha operacional](references/feedback-nps-acao.md). Carregue apenas neste caso; os princípios e as políticas existentes continuam nas suas fontes.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| o estado do CRM do seu projeto, os segmentos por tipo de negócio, os templates de automação e as pendências de entregabilidade; como preencher o contexto | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Definir SLA, MQL e o processo | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) |
| Instrumentar o evento que alimenta o segmento | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| Base legal, consentimento, retenção | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |
| Escolher a ferramenta | [`stack-martech`](../stack-martech/SKILL.md) |
| Executar a automação | [`automacoes-integracoes`](../automacoes-integracoes/SKILL.md) |
| Mensagem como canal de relacionamento | [`marketing-conversacional`](../marketing-conversacional/SKILL.md) |
| Entregabilidade do e-mail | [`infra-web`](../infra-web/SKILL.md) |
| Ascensão, recorrência e a conta da oferta | [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md) |

## Guard-rails

Modelar, segmentar e desenhar régua: livre. Enviar e-mail para a base, importar/exportar lista, ativar automação que dispara mensagem, apagar contato: pergunte uma vez antes. Sem base legal (ou consentimento, onde a lei o exige) registrada não se envia, mesmo com pedido.
