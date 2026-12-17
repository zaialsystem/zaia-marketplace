# Prospecção

A prospecção converte o lead qualificado em cliente: faz as perguntas que evidenciam a dor (as que ficaram fora da triagem porque não separam o lead por nenhum critério do escritório), esclarece os serviços do escritório, faz a proposta, quebra objeções e busca o aceite. As demais perguntas, que só servem para o trabalho, ficam para o roteiro de complemento, depois que a pessoa aceitar a contratação. Ela não é um bloco genérico de venda: COSTURA com a triagem, usando as PRÓPRIAS dores que o lead informou como argumento de ancoragem.

Use o mesmo formato de pontos da triagem, agora por ETAPA (apresentação, oferta, objeções, fechamento), não por dado coletado. Limite: no máximo 10 passos. Etapas vizinhas podem ser juntadas num passo para caber no limite, mas nunca invertidas.

## Dois pilares

1. **Costura com as dores do lead**: use as dores e dados que a triagem salvou (medo de bloqueio, venda travada, urgência) explicitamente nas mensagens de ancoragem do problema. A prospecção deve soar como continuação do que o lead disse, não um discurso pronto.
2. **Quebra de objeções com passos próprios**: a skill ENTREVISTA o assinante sobre como ele responde a cada objeção. No mínimo cubra: "está caro", "não consigo pagar agora", "vou pensar", "já tenho advogado/contador", "vou ver depois / depois eu te chamo", "quanto eu vou conseguir reduzir/receber?". As respostas de cada objeção vão para a FAQ, categoria "Objeções" (uma FAQ por objeção, no tom dos bons atendimentos). O roteiro tem UM passo próprio ("Tratamento de objeções") com a ordem de tratar e a consulta a essa FAQ. Assim a resposta fica num lugar só e não diverge com o tempo.

## Hierarquia da prospecção (etapas em ordem)

A prospecção tem etapas em ORDEM, e os passos internos de cada etapa também são ordenados e numerados. Ordem recomendada das etapas:

1. **Tratar a validação** (costura com a triagem: o último passo da triagem já fez o resumo e a pergunta de validação; aqui a IA trata a resposta, sem novo resumo, e emenda a próxima etapa).
2. **Ampliação de consciência / problematização** (mostra o risco real, usando a dor do lead).
3. **Pergunta de implicação** (SPIN: o que acontece se não resolver).
4. **Necessidade de solução** (o lead conclui que precisa agir).
5. **Apresentação do método e autoridade** (como o escritório resolve + prova social de casos semelhantes, via FAQ "Exemplos de casos").
6. **Oferta / proposta.**
7. **Quebra de objeções.**
8. **Fechamento ativo.**
9. **Encaminhamento** (ação final do roteiro).

## Ordem interna da quebra de objeção

Cada objeção segue esta sequência, nesta ordem:

1. **Acolher** a objeção sem confrontar.
2. **Validar** que é legítima.
3. **Reancorar na dor** que o lead já trouxe.
4. **Responder com base na FAQ "Objeções"**, no tom do assinante, sem prometer resultado nem cravar valor que depende de análise.
5. **Reperguntar** para retomar o avanço (ex.: "faz sentido pra você?").

Numere os passos internos de cada etapa e mantenha a hierarquia (etapa principal e seus sub-passos), para a IA seguir a ordem e não pular fases.

## Formato de cada etapa

Cada etapa é escrita no formato de pontos enumerados, agora por etapa em vez de por dado (modelo pronto na skill `criar-roteiro-atendimento`, Etapa 6: OBJETIVO, COMO DIZER, COMO RESPONDER, O QUE SALVAR):

1. **Instrução (OBJETIVO)**: o objetivo daquela etapa e por que ela existe (ex.: "ancorar autoridade antes da oferta", "quebrar a objeção de preço sem dar valor em reais").
2. **Como perguntar / como dizer**: a fala ou a oferta exata daquela etapa, uma ideia por mensagem.
3. **Como responder**: SEMPRE com EXEMPLOS de fala. Como conduzir conforme a reação do cliente, com variações (aceitou, hesitou, pediu desconto, quer pensar). Reaproveite as dores trazidas na triagem.
4. **O que salvar e como**: o estado daquela etapa (ex.: `proposta_apresentada = sim`, objeção registrada, `aceite = sim/nao`), no formato e valores definidos.

## Regras fortes da prospecção

- **Nunca prometer resultado.**
- **Não cravar valores que dependem de análise** (consultar a FAQ quando o tema for factual).
- Para exemplos de casos, **consultar a categoria de FAQ "Exemplos de casos"** em vez de fixar exemplos no roteiro (ver `integracao-roteiro-faq.md`). Instrua a IA a escolher o exemplo mais parecido com o caso do lead.
- **Variações no passo final (fechamento) trazem a referência principal + a variação**, não só a variação. Cada variação por tipo de resposta deve conter a mensagem principal daquela etapa e acrescentar o trecho específico, para a IA nunca enviar só o acréscimo solto, sem o contexto principal.

## Aprenda o tom com os bons atendimentos reais

As mensagens de prospecção devem ter a profundidade dos bons atendimentos reais do assinante. Não invente o tom: aprenda lendo as conversas que ele indicar (via MCP). Foque nas mensagens do atendente humano e da IA aprovada: é ali que está o tom bom e as perguntas de validação no estilo SPIN (implicação, necessidade de solução) que convertem. Capture frases reais boas para servir de molde, e gere mensagens com a mesma profundidade e o mesmo tom, nunca mais rasas.
