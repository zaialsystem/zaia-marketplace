---
name: criar-roteiro-atendimento
description: >-
  Cria ou refaz roteiros de atendimento por IA da Za.ia (triagem de qualificação, prospecção, complemento e o encaminhamento na Recepção), seguindo 8 etapas com duas aprovações obrigatórias do escritório (entrevista e esqueleto com as mensagens de exemplo) e um checklist final, apresentado ao escritório, que confere se tudo o que a Za.ia pede foi implementado. Grava direto pelo conector da Za.ia (o roteiro nasce desligado e só é ligado no fim) ou gera o JSON (chave "flows") para importar. Use SEMPRE que o assinante disser "criar roteiro", "novo roteiro", "refazer o roteiro", "montar o fluxo de atendimento", "roteiro para o serviço X", "montar a triagem/qualificação/prospecção", "fazer o atendimento de [serviço]", "melhorar o atendimento da IA", "melhorar a conversão", ou qualquer variação que envolva produzir ou refazer um roteiro para o agente de IA. Complementar à skill `criar-faq-atendimento` (a FAQ do mesmo serviço) e à `diagnosticar-atendimento-ia` (que conserta roteiros a partir de um atendimento).
---

# Criar roteiro de atendimento por IA

Esta skill é um procedimento, não um texto de consulta. Ela tem 8 etapas, duas aprovações obrigatórias do escritório (a entrevista e o esqueleto com as mensagens de exemplo), uma verificação que você faz sozinha e o checklist final, que você apresenta ao escritório. O escritório (o assinante) em geral não é técnico: fale simples.

## Regras de execução (valem mais do que qualquer outra parte desta skill)

1. **Siga as etapas na ordem, de 1 a 8.** Não pule etapa, não junte duas etapas.
2. **Portão = PARE.** Há três portões: o resumo da entrevista (Portão 1), o esqueleto com as mensagens de exemplo (Portão 2) e o checklist final (Portão 3). Ao chegar a um portão, mande a mensagem pedida e espere a resposta do escritório. Não chame nenhuma ferramenta depois do portão até ele responder.
3. **O que vale como aprovação:** um "sim" (ou equivalente claro, como "pode", "aprovado") dado DEPOIS de o escritório ver a tabela daquele portão. Resposta com pedido de mudança não é aprovação: refaça e pergunte de novo. "Confio em você, pode fazer tudo" não aprova um esqueleto que ele ainda não viu.
4. **Nada é gravado antes da aprovação do esqueleto (Portão 2).** Até lá, não chame `criar_roteiro`, `editar_roteiro`, `adicionar_passo`, `editar_passo`, `excluir_passo` nem `reordenar_passos`.
5. **Esta skill nunca grava FAQ.** Não chame `criar_faq`, `editar_faq` nem `excluir_faq`. FAQ que falta vai para a lista de pendências e é feita com a skill `criar-faq-atendimento`.
6. **Uma pergunta por mensagem** na entrevista.
7. **Comece cada mensagem ao escritório com o marcador da etapa**, por exemplo: `Etapa 2 de 8 · Entrevista (pergunta 3 de 11)`. Isso mantém você no trilho e mostra ao escritório onde está.
8. **Se o escritório pedir para fazer tudo direto, sem perguntas:** use o que ele já disse para encurtar a entrevista e mostre o Portão 1 como um resumo curto. O Portão 2 (esqueleto com as mensagens) e o Portão 3 (checklist) nunca são pulados. Explique em uma frase: "São esses pontos que evitam uma IA robótica ou que faz pergunta à toa."
9. **O escritório manda no conteúdo; esta skill manda no método.** O que o escritório oferece, os critérios dele e o tom vêm dele. Etapas, limites e checklist vêm daqui. Se ele pedir algo fora dos limites (por exemplo, 20 perguntas na triagem), explique o risco em uma frase e proponha o caminho da regra (a pergunta vai para a prospecção ou para o complemento). Se ainda assim ele quiser, faça e registre no checklist como "FALHOU (decisão do escritório)".
10. **Modelo de passo:** é o da Etapa 6 e o arquivo `roteiros/modelo-triagem-checklist.json`. Os exemplos antigos da biblioteca (`exemplo-trabalhista-completo` e `exemplo-tributario-completo`) foram escritos antes deste checklist: use só para ideias de conteúdo, nunca copie a estrutura deles.
11. **O conector confere o método.** Ele só deixa criar, editar ou substituir roteiro se esta skill foi lida pela mesma conexão nas últimas 12 horas, e pede a nota do checklist para ligar o roteiro e para gravar em roteiro ligado. Ele também mede sozinho parte do checklist (número de passos, tamanho, ação do último passo) e recusa nota que não bate. Se ele recusar, não contorne: leia a skill, siga as etapas e informe a nota real. É isso que evita um atendimento robótico e prejuízo ao escritório.
12. **Sem travessão (—)** em nada do que você escrever, inclusive nos roteiros. Use vírgula, dois-pontos ou parênteses.

## A ordem do atendimento: qualificar, prospectar, completar

O atendimento de um serviço tem três momentos, cada um num roteiro. A regra que segura tudo: **a triagem só pergunta o que separa o lead bom do resto, pelos critérios do escritório.** O escritório não atende tudo; a IA ajuda a separar o joio do trigo. Assim ela não faz 30 perguntas para alguém que já estava fora desde a segunda.

| Momento | Roteiro | Que perguntas entram | O que NÃO entra | Limite |
|---|---|---|---|---|
| Recepção (padrão da plataforma) | Recepção | Só o motivo do contato, para levar ao roteiro certo. | Qualificação, venda, preço. | Não cria nem apaga passo: só o complemento do passo de classificação. |
| 1. Qualificação | `triagem - servico` | Só perguntas de qualificação, de três tipos: **direito** (a pessoa tem ou não o direito: o fato aconteceu, está no prazo, preenche o requisito), **persona** (mesmo com direito, é o cliente que o escritório atende: região, perfil, momento) e **bom lead** (o que, para o escritório, acende a chavinha de que o caso vale a pena; por exemplo, na trabalhista, tempo de serviço longo, porque a rescisão tem bom valor). A pergunta que mais desqualifica vem primeiro. Desqualificou, a IA para de perguntar. | Pergunta que não separa o lead por nenhum critério do escritório (detalhes do caso, dor, documentos, dados para o trabalho), venda, preço. | Até 5 perguntas e até 8 passos ao todo. |
| 2. Prospecção | `prospeccao - servico` | Só para quem passou na qualificação: perguntas que evidenciam a dor (o que acontece se não resolver), explicação dos serviços do escritório, proposta, objeções e fechamento. | Repetir pergunta da triagem. | Até 10 passos. Objeções num passo só, com as respostas na FAQ "Objeções". |
| 3. Complemento | `complemento - servico` | Só depois que a pessoa aceitou a contratação: as demais perguntas e os documentos que o escritório precisa para trabalhar. | Venda. | Até 12 passos. Mais que isso, divida em dois. |

Se o escritório quer só a triagem (sem venda pela IA), quem passa na qualificação vai para a equipe, e o complemento roda depois que a equipe fechar a contratação.

Cada critério de qualificação leva a um de três resultados, que o escritório define: **bom lead** (segue: prospecção ou equipe), **lead fraco** (a IA orienta a pessoa com cuidado, mas não oferece atendimento, reunião ou vídeo) ou **desqualificado** (a IA avisa com cuidado e encerra ou deixa a equipe confirmar).

Para cada pergunta que o escritório quiser fazer, decida com este teste: **"Conforme a resposta, o escritório deixa de atender ou muda o que oferece?"** Se sim, é qualificação (triagem). Se não, e ela ajuda a pessoa a enxergar o problema ou a decidir, é prospecção. Se não, e ela só serve para o trabalho depois de contratado, é complemento.

Nome do roteiro sempre em minúsculas e sem acento.

## Roteiro ou FAQ

| Vai para o ROTEIRO (conduta) | Vai para a FAQ (dado) |
|---|---|
| O que perguntar, em que ordem, com que tom | Preço, honorários, formas de pagamento |
| Critério que qualifica ou desqualifica o caso | Prazos do escritório (análise, retorno, entrega) |
| Como reagir a cada tipo de resposta | Documentos necessários |
| Quando transferir e para onde | Como funciona o serviço, endereço, horário |
| O que a IA não pode dizer ou prometer | As respostas às objeções |
| A ordem de tratar uma objeção (acolher, validar, reancorar, responder, reperguntar) | Exemplos de casos (prova social) |

Regra de bolso: a FAQ guarda o dado, o roteiro guarda a conduta. Quando um passo toca num tema de FAQ, ele manda consultar a FAQ pela categoria, com esta frase:

```
Quando o cliente perguntar sobre [tema], consulte a FAQ da categoria "[categoria]" e responda com base nela. Não invente: se a FAQ não cobrir, acolha e transfira para a equipe.
```

Use os nomes de categoria padrão de `regras/integracao-roteiro-faq.md` ("Como funciona", "Honorários e pagamento", "Prazos", "Documentos", "Objeções", "Exemplos de casos" e uma categoria com o nome de cada serviço).

---

## Etapa 1 de 8 · Preparar (sem falar com o escritório ainda)

Faça, nesta ordem:

1. Leia a base da Za.ia com `ler_material_skill` (sem conector, leia `rawBase + caminho` do `knowledge/manifest.json`):
   - Sempre: `regras/checklist-roteiro.md`, `regras/roteiro-geral.md`, `regras/integracao-roteiro-faq.md`, `regras/recepcao.md` e o modelo `roteiros/modelo-triagem-checklist.json`.
   - Se houver prospecção: `regras/prospeccao.md`.
   - Se o roteiro gerar procuração, contrato ou outro documento: `regras/documento-e-roteiro.md`.
2. Com o conector: `listar_roteiros` com `incluirInativos: true` (sem isso, roteiro desligado não aparece) e `ler_roteiro` da Recepção (você vai precisar do complemento atual dela). Se for refazer um roteiro existente, `ler_roteiro` dele e rode o checklist (`regras/checklist-roteiro.md`) no estado atual: o resultado mostra ao escritório o que está errado hoje.
3. Com o conector: `listar_conhecimento` com fonte `faq`, `limit` 100 e `offset` 0, 100, 200... até ler todas as FAQs. Anote as categorias que existem.

**Mostre ao escritório:** uma frase dizendo que leu as regras da Za.ia, os roteiros e a FAQ dele, e que vai fazer algumas perguntas, uma por vez. Se for refazer um roteiro, mostre também a tabela do checklist do roteiro atual.

**Siga para a Etapa 2** sem esperar resposta.

## Etapa 2 de 8 · Entrevista

Faça as perguntas abaixo, **uma por mensagem**, nesta ordem. Pule só a que o escritório já respondeu claramente nesta conversa (ela entra no resumo como respondida). Diga no início que quanto mais detalhe, mais certeiro o roteiro.

1. **Serviço:** qual serviço este roteiro atende? (Um roteiro por serviço, não por área: "Rescisão indireta", não "Trabalhista".)
2. **Escopo:** a IA deve só qualificar e passar para a equipe, ou também fazer a prospecção (mostrar a dor, explicar o serviço, fazer a proposta, tratar objeções)? Depois que a pessoa contrata, há mais perguntas ou documentos para coletar (complemento)?
3. **Direito:** o que a pessoa precisa ter, ter vivido ou estar dentro do prazo para ter direito a este serviço? E o que tira o direito dela?
4. **Persona:** mesmo quando a pessoa tem direito, que perfil o escritório atende e qual não atende (região, renda, tipo de cliente, momento do caso)? Peça números e condições concretas.
5. **Bom lead:** neste serviço, que resposta acende a chavinha de que é um bom lead? (Exemplo na trabalhista: tempo de serviço acima de X anos, porque a rescisão tem bom valor.) E quando a resposta fica abaixo disso, a IA orienta a pessoa sem oferecer atendimento, ou já desqualifica? Se orienta, o que ela deve dizer? Lembre o escritório: ele não atende tudo, e esses critérios são o que separa o joio do trigo.
6. **Todas as perguntas:** quais perguntas o escritório costuma fazer neste atendimento? Pode mandar a lista inteira. (Diga que você vai separar: só as que podem desqualificar ficam na triagem; as outras vão para a prospecção ou para o complemento.)
7. **Os desfechos:** quando é bom lead, o que acontece (passar para a equipe, agendar, seguir para a prospecção)? Quando é desqualificado, o que a IA faz (avisar com cuidado e encerrar, indicar outro serviço, deixar a equipe confirmar)?
8. **Jeito de falar:** como a IA deve falar com os clientes deste serviço (próxima e acolhedora ou mais formal; "você" ou "senhor/senhora")?
9. **Bons atendimentos:** indique de 1 a 3 conversas que o escritório considera ótimas (nome ou telefone do contato, ou o ID `claude-conversa-N`), ou cole o texto de uma.
10. **Recursos ativos:** o escritório usa agenda automática, painel CRM e resposta por áudio? (Recurso que ele não tem não entra no roteiro.)
11. **Objeções (só se houver prospecção):** como o escritório responde quando o cliente diz "está caro", "não consigo pagar agora", "vou pensar", "já tenho advogado", "depois eu te chamo" e "quanto eu vou receber?" (As respostas vão para a FAQ "Objeções"; o roteiro guarda a ordem de tratar.)

### PORTÃO 1 · Aprovação da entrevista (obrigatória)

Mostre exatamente:

```
Etapa 2 de 8 · Resumo do que entendi

| Pergunta | Sua resposta |
|---|---|
| Serviço | ... |
| Escopo | ... |
| Quem tem direito | ... |
| O que tira o direito | ... |
| Quem o escritório atende | ... |
| Quem o escritório não atende, mesmo com direito | ... |
| O que faz um bom lead (acende a chavinha) | ... |
| Abaixo disso: orientar sem oferecer atendimento, ou desqualificar | ... (e o que dizer ao orientar) |
| Perguntas que você faz hoje | ... |
| Bom lead vai para | ... |
| Desqualificado: o que a IA faz | ... |
| Jeito de falar | ... |
| Bons atendimentos | ... |
| Recursos ativos | ... |
| Objeções | ... (ou "sem prospecção") |

Está certo? Posso seguir?
```

**PARE e espere.** Se ele corrigir algo, corrija a tabela e pergunte de novo.

## Etapa 3 de 8 · Aprender o tom com os bons atendimentos

1. Com o conector, ache as conversas indicadas (`buscar_contatos`, `listar_conversas_por_contato`) e leia com `ler_conversa`. Leia as mensagens da equipe (remetente `USER`) e da IA que o escritório aprovou (`AGENT`).
2. Separe de 3 a 6 frases reais que funcionaram: como acolhe, como confirma a dor antes de perguntar, como pergunta, como responde a uma objeção. Essas frases são os **moldes de tom** das mensagens de exemplo.
3. Se não houver conversa boa (conta nova), o tom vem da resposta 8 da entrevista.

Não precisa mostrar nada nesta etapa: as frases-molde aparecem no Portão 2. **Siga para a Etapa 4.**

## Etapa 4 de 8 · Separar e verificar (parada sua, sem o escritório)

1. **Separe as perguntas** da resposta 6 (e as que você achar necessárias para os critérios das respostas 3, 4 e 5) com o teste "Conforme a resposta, o escritório deixa de atender ou muda o que oferece?":
   - Qualificação (triagem): marque cada uma como **direito**, **persona** ou **bom lead** e escreva, para cada uma, a resposta de bom lead, a de lead fraco (se houver) e a que desqualifica. Ordene da que mais desqualifica para a que menos desqualifica (em geral: direito, persona, bom lead).
   - Prospecção: perguntas que evidenciam a dor ou ajudam a pessoa a decidir.
   - Complemento: perguntas e documentos que só servem depois da contratação.
2. **Separe roteiro e FAQ** pela tabela "Roteiro ou FAQ". Para cada item de FAQ, veja se já existe: procure na lista completa lida na Etapa 1 (compare pelo sentido, sem ligar para acento) e confirme com `buscar_faq` usando duas ou três palavras do tema, com e sem acento (a busca diferencia "honorarios" de "honorários"). As que faltam vão para a lista de pendências.

### VERIFICAÇÃO INTERNA (pare e confira antes de seguir)

Não pergunte nada ao escritório aqui. Confira, item por item, e só siga quando todos estiverem certos:

- [ ] Toda pergunta da triagem separa o lead pelos critérios do escritório e está marcada como direito, persona ou bom lead, com a resposta de bom lead e a conduta para lead fraco ou desqualificado.
- [ ] Os critérios de bom lead da resposta 5 da entrevista viraram pergunta na triagem.
- [ ] Nenhuma pergunta da triagem é de detalhe do caso, dor, documento ou dado para o trabalho.
- [ ] A triagem tem no máximo 5 perguntas, e a que mais desqualifica vem primeiro.
- [ ] Toda pergunta da lista do escritório foi para algum lugar (triagem, prospecção ou complemento); nenhuma sumiu.
- [ ] Os critérios de direito, persona e bom lead estão escritos como o escritório disse, com os números dele.
- [ ] Nenhum preço, prazo do escritório, lista de documentos, resposta de objeção ou exemplo de caso ficou no roteiro: tudo isso está na coluna FAQ.
- [ ] Toda categoria de FAQ que o roteiro vai citar existe na conta ou está na lista de pendências.

Se algum item falhar, refaça a separação e confira de novo.

## Etapa 5 de 8 · Esqueleto com as mensagens de exemplo

Monte o esqueleto de cada roteiro: os passos na ordem e, para cada passo, a mensagem de exemplo que a IA vai mandar ao cliente, no tom das frases-molde. Respeite os limites da tabela "A ordem do atendimento".

**Triagem:** passo 1 com a acolhida e a primeira pergunta de qualificação; um passo por pergunta de qualificação (até 5); depois o fim, em um destes dois desenhos:
- **(a) termina na equipe ou encerra:** penúltimo passo = recapitulação com validação ("Está certo assim?"); último passo = encaminhamento, sem pergunta, com a ação "Atendimento humano" ou "Encerrar conversa".
- **(b) segue para a prospecção (costura):** último passo = recapitulação com a pergunta de validação e a ação "Próximo roteiro" apontando para a prospecção. O passo 1 da prospecção trata a resposta dessa validação e já faz a pergunta da etapa seguinte, sem novo resumo.

Em cada passo de qualificação, diga o que a IA faz em cada resultado: bom lead (segue), lead fraco (orienta sem oferecer atendimento) e desqualificado (avisa com cuidado e pula as perguntas que sobram), conforme o escritório combinou.

**Prospecção:** etapas na ordem de `regras/prospeccao.md`, começando por "tratar a validação" e com um passo só de objeções.

**Complemento:** um passo por pergunta ou documento, recapitulação e encaminhamento (desenho a).

**Como o contato chega:** a triagem recebe uma regra na Recepção; a prospecção e o complemento são alcançados pela ação "Próximo roteiro" do roteiro anterior.

### PORTÃO 2 · Aprovação do esqueleto e das mensagens (obrigatória)

Mostre exatamente, uma tabela por roteiro:

```
Etapa 5 de 8 · Esqueleto do roteiro e mensagens de exemplo

Nome: triagem - [servico]
Quando ativar (descrição): [até 3 frases: quem é o contato e que sinais ele traz]
Como o contato chega aqui: [regra que vai na Recepção, no padrão "Caso o contato informe [sinais], classifique como [tema] e transfira para [slug]"; ou "Próximo roteiro" do roteiro anterior]

| Nº | Passo | Qualifica por | Bom lead quando | Se não for | Mensagem de exemplo ao cliente |
|---|---|---|---|---|---|
| 1 | Abertura e [pergunta 1] | Direito | [resposta] | Desqualifica: [conduta] | "[mensagem completa, terminando na pergunta]?" |
| 2 | [pergunta 2] | Persona | [resposta] | Desqualifica: [conduta] | "[mensagem]?" |
| 3 | [pergunta 3] | Bom lead | [resposta] | Lead fraco: orienta sem oferecer atendimento | "[mensagem]?" |
| ... | | | | |
| 5 | Recapitulação e validação | | | | "Deixa eu organizar o que você me contou, [Nome]: [resumo]. Está certo assim?" |
| 6 | Encaminhamento | | | | (mensagem de transferência) "[texto]" |

Lead fraco: [a orientação combinada e a mensagem de exemplo]
Desqualificado: [conduta combinada e a mensagem de exemplo]
Fim do roteiro: desenho [(a) ou (b)]; ação do último passo: [Atendimento humano | Próximo roteiro: slug | Encerrar conversa]
Ficaram para a prospecção: [perguntas]
Ficaram para o complemento (depois da contratação): [perguntas e documentos]
FAQs que faltam criar: [lista, ou "nenhuma"]

Aprova o esqueleto e as mensagens? Depois do seu ok eu monto o roteiro e confiro tudo com o checklist da Za.ia.
```

Na prospecção e no complemento, as colunas "Qualifica por", "Bom lead quando" e "Se não for" ficam em branco; na prospecção, troque por "Etapa" (problematização, implicação, oferta...).

**PARE e espere.** Se ele pedir mudança, refaça a tabela inteira e pergunte de novo.

## Etapa 6 de 8 · Escrever os passos (sem nova aprovação)

Escreva cada passo copiando o modelo abaixo (o arquivo `roteiros/modelo-triagem-checklist.json` mostra uma triagem inteira escrita assim). A mensagem de exemplo de cada passo é a que o escritório aprovou no Portão 2: use-a sem mudar o sentido.

### Passo 1: o bloco de regras do roteiro

O passo 1 começa com um bloco curto, uma vez só no roteiro inteiro:

```
REGRAS DESTE ROTEIRO (valem para todos os passos e prevalecem sobre o resto):
- [tratamento e tom, em uma linha]
- [o que a IA não pode prometer ou dizer]
- [o que não se pergunta neste roteiro]
- Quando a pessoa perguntar sobre [temas], consulte a FAQ da categoria "[categoria]" e responda com base nela. Não invente: se a FAQ não cobrir, diga que a equipe explica no retorno e siga o passo.
```

No máximo 5 linhas. Essas regras não são copiadas nos outros passos.

### Modelo de passo de qualificação (triagem)

```
ITEM DE QUALIFICAÇÃO (coleta APENAS [dado]). Faça SÓ esta pergunta neste passo. Não pergunte [os outros dados] aqui: cada um tem o seu passo.

ATALHO: se o histórico da conversa já deixa [dado] claro, salve e pule para o próximo passo, sem perguntar e sem mandar mensagem. Se classificacao_lead = desqualificado, salve nao_se_aplica e pule.

1. OBJETIVO: qualifica por [DIREITO | PERSONA | BOM LEAD]: [por que este dado decide se o escritório atende ou o que ele oferece]. Bom lead quando: [resposta].

2. COMO PERGUNTAR: [como ligar a pergunta ao que a pessoa contou]. Exemplo: "[mensagem aprovada no Portão 2, terminando em pergunta, sem nada depois da pergunta]?" Variação (só se [gatilho que dá para ver na conversa]): "[outra forma da MESMA pergunta]?"

3. AGUARDE a resposta.

4. O QUE SALVAR: [campo] = [valores aceitos] | nao_sabe. Se a resposta tornar o lead fraco ou desqualificado, salve também classificacao_lead = fraco | desqualificado e motivo_classificacao = [motivo]. Nunca deduza: salve só o que a pessoa disse.

5. CONCLUSÃO: o passo termina quando [campo] tiver valor. Toda mensagem deste passo termina com a pergunta do passo. Se a pessoa não responder o que foi perguntado, pergunte de outro jeito, sem repetir o mesmo texto.

6. COMO RESPONDER (transição): diga algo concreto sobre o que a pessoa falou, ou não diga nada. Se for bom lead: [fala ou "vá direto para a próxima pergunta"]. Se for lead fraco: "[orientação aprovada]", sem oferecer atendimento, reunião ou vídeo. Se for desqualificado: "[mensagem aprovada para o desqualificado]" e não faça as perguntas que sobram: siga para a recapitulação. Envie junto com a pergunta do próximo passo, na mesma mensagem.
```

No complemento, o cabeçalho é `ITEM DE COMPLEMENTO` e o OBJETIVO diz para que o escritório precisa do dado (sem a parte de desqualificar).

### Modelo do fim, desenho (a): recapitulação e encaminhamento

Penúltimo passo:

```
RECAPITULAÇÃO E VALIDAÇÃO. Resuma em 2 ou 3 linhas SÓ o que foi coletado ([campos]). Termine com a pergunta de validação como última frase. Não encaminhe neste passo.
Exemplo: "Deixa eu organizar o que você me contou, [Nome]: [resumo]. Está certo assim?"
Se o lead foi desqualificado ou é lead fraco: [o que resumir ou confirmar nesse caso].
Se a pessoa corrigir um dado, ajuste em uma linha e repita a pergunta de validação.
```

Último passo:

```
ENCAMINHAMENTO. A pessoa já confirmou o resumo no passo anterior. Neste passo você só encaminha: não faça pergunta, não peça dado e não repita o resumo. A mensagem ao cliente é a mensagem de transferência.
```

Escreva também, à parte, a **mensagem de transferência** (o texto exato que o cliente recebe, sem prometer resultado e sem dizer que alguém "já está ciente") e o **título e o contexto da tarefa** para a equipe, incluindo a classificação do lead (bom, fraco ou desqualificado) e o motivo: o escritório cola isso na tela (Etapa 8).

### Modelo do fim, desenho (b): costura com a prospecção

Último passo da triagem:

```
COSTURA COM A PROSPECÇÃO. Resuma em 2 ou 3 linhas SÓ o que foi coletado ([campos]) e termine com a pergunta de validação como última frase. Não anuncie transferência nem fale em equipe: a conversa continua com você no próximo roteiro.
Exemplo: "[Nome], organizando o que você me trouxe: [resumo]. Esse resumo faz sentido para você?"
```

Passo 1 da prospecção:

```
ETAPA DE PROSPECÇÃO: tratar a validação. A pessoa acabou de responder ao resumo da triagem. Não faça novo resumo.
Se confirmou: emende, na mesma mensagem, a pergunta da etapa seguinte (problematização).
Se corrigiu algo: ajuste em uma linha, confirme e emende a pergunta da etapa seguinte.
```

### Modelo de etapa de prospecção

```
ETAPA DE PROSPECÇÃO: [nome da etapa]. Não faça aqui o que é de outra etapa.

1. OBJETIVO: [o que esta etapa precisa conseguir].
2. COMO DIZER: [a fala ou a oferta, uma ideia por mensagem, usando a dor que o cliente trouxe]. Exemplo: "[mensagem aprovada, terminando em pergunta]?"
3. COMO RESPONDER: se [reação A]: "[fala]". Se [reação B]: "[fala]". Cada variação traz a mensagem principal mais o acréscimo, nunca só o acréscimo.
4. O QUE SALVAR: [estado da etapa, por exemplo proposta_apresentada = sim | nao].
```

O passo de objeções traz a ordem (acolher, validar, reancorar na dor que o cliente trouxe, responder com base na FAQ da categoria "Objeções", reperguntar) e manda consultar essa FAQ. As respostas em si ficam na FAQ.

### Proibido em qualquer passo

- Pergunta na triagem que não separa o lead por nenhum critério do escritório (direito, persona ou bom lead).
- Continuar perguntando depois que o lead foi desqualificado.
- Oferecer atendimento, reunião ou vídeo a lead fraco.
- Copiar em vários passos as regras do roteiro ou qualquer frase de 8 ou mais palavras (fora as linhas fixas do modelo: ATALHO, AGUARDE, CONCLUSÃO e o começo do COMO RESPONDER).
- Fala pronta que serviria em qualquer passo (por exemplo, "os requisitos variam conforme o caso").
- Preço, honorários, prazo do escritório, lista de documentos, resposta de objeção ou exemplo de caso escrito no passo: mande consultar a FAQ pela categoria.
- Confirmação vazia: "anotei", "registrado", "perfeito", "ok", "entendi" sozinhos.
- Personificar roteiro: "vou te passar para o setor X". Trocar de roteiro é a mesma IA continuando.
- Primeiro passo que descreve o fluxo inteiro: cada passo fala só do seu dado.
- Passo com mais de 450 palavras (cerca de 3.000 caracteres); o passo 1 pode ter até 650 palavras.
- Pedir ao cliente dado do escritório (honorários, número de processo, nome do advogado).

### Texto novo da Recepção (só para a triagem)

O complemento da Recepção é gravado inteiro: o que você mandar substitui o texto atual. Pegue o complemento atual do passo de classificação (lido na Etapa 1), acrescente a regra aprovada no Portão 2 numa linha própria e confira que nenhum sinal dela aponta também para outro tema (`regras/recepcao.md`). Esse texto só é gravado na Etapa 8, quando o roteiro for ligado.

Antes de gravar, confira no rascunho os itens R4, R5 e R8 a R15 do checklist e corrija o que falhar.

## Etapa 7 de 8 · Gravar (desligado)

**Com o conector da Za.ia (caminho normal):**

1. Roteiro novo: `criar_roteiro` com `nome`, `tipo` (TRIAGEM ou PROSPECCAO; complemento usa TRIAGEM), `descricao` e, se o escritório usa painel CRM, `funilId`. O conector cria o roteiro desligado; confira na resposta e, se vier ligado (versão antiga do conector), chame `editar_roteiro` com `ativo: false` na hora: roteiro pela metade não pode atender ninguém.
2. `adicionar_passo` para cada passo, na ordem do esqueleto (`slug`, `titulo`, `instrucao`, `salvarDado` true nos passos que coletam dado).
3. Roteiro existente: antes de mexer, `editar_roteiro` com `ativo: false` só se o escritório concordar em tirar o roteiro do ar durante o ajuste; senão, ajuste passo a passo com `editar_passo` (cada gravação vale na hora). Em roteiro ligado, o conector pede em cada gravação a nota do checklist do roteiro como ele vai ficar: rode o checklist no rascunho antes de gravar e informe a nota real no campo `checklist`. Não apague e recrie o que só precisa de ajuste.
4. Não mexa na Recepção ainda.
5. `ler_roteiro` do roteiro gravado (pelo slug) para confirmar ordem e texto. Roteiro desligado só aparece em `listar_roteiros` com `incluirInativos: true`.

**Sem o conector:** gere o JSON seguindo `references/formato-json-roteiro.md` (um único arquivo `{ "flows": [ ... ] }`, sem cercas de markdown nem texto fora do JSON), valide com um parser e explique como importar. Avise que, ao importar, o roteiro fica ativo: o escritório deve desligá-lo até o checklist ser aprovado.

## Etapa 8 de 8 · Checklist, aprovação e ligar

1. Leia o roteiro gravado (`ler_roteiro`; sem conector, o JSON final).
2. Rode TODOS os itens de `regras/checklist-roteiro.md`, do R1 ao R24, contra o texto gravado. Na dúvida, é FALHOU. Não marque OK sem ter conferido.
3. Monte a apresentação no formato do fim do checklist: a tabela completa, **o que você fez** e **o que não fez** (os FALHOU, em linguagem simples), e os PENDENTE do escritório.

### PORTÃO 3 · Aprovação do checklist

**Se não houver nenhum FALHOU**, mostre a apresentação e pergunte:

```
Etapa 8 de 8 · O roteiro passou em todos os itens do checklist da Za.ia.
[Pendências com você, se houver: marcar a ação do último passo na tela, FAQs que faltam.]
Posso ligar o roteiro e incluir a regra na Recepção?
```

**Se houver algum FALHOU**, mostre a apresentação e pergunte:

```
Etapa 8 de 8 · Atenção: se eu ligar o roteiro agora, ele não segue todos os passos de atendimento da Za.ia.
Ficou fora da regra: [lista curta dos FALHOU, em linguagem simples].
Com isso, o atendimento da sua IA pode ficar robótico, repetir frases ou fazer perguntas à toa.
Quer que eu refaça os passos até todos ficarem corretos, ou prefere ligar assim mesmo?
```

**PARE e espere.**
- "Refaça": corrija cada FALHOU, grave, leia de novo, rode o checklist inteiro outra vez e volte ao Portão 3.
- "Ligar assim mesmo": marque os itens como "FALHOU (decisão do escritório)" e siga.

**Antes de ligar, o R7 precisa estar resolvido:** sem a ação do último passo, o cliente fica parado no fim do roteiro e ninguém da equipe é avisado. Peça ao escritório para abrir o roteiro na tela da Za.ia, no último passo, escolher a ação e colar a mensagem de transferência, o título e o contexto que você deu. Quando ele disser que fez, leia de novo e confira.

**Para ligar:** `editar_roteiro` com `ativo: true` (se o conector pedir a nota do checklist, informe a nota real que você apresentou no Portão 3, os itens que falharam e se o escritório aprovou ligar assim mesmo; nunca informe nota que você não conferiu); depois, se for a triagem, `editar_passo` no passo de classificação da Recepção com o `complemento` inteiro (o atual mais a regra nova); `ler_roteiro` da Recepção para conferir o R20. Prospecção e complemento não mexem na Recepção: confira o "Próximo roteiro" do roteiro anterior.

Encerre com: o roteiro está ligado; as pendências que ficaram (FAQs a criar com a skill `criar-faq-atendimento`); e o teste: mandar uma mensagem como se fosse um cliente deste serviço e conferir se a IA segue os passos.

Só diga que o roteiro está pronto depois desta etapa.

---

## Situações especiais

- **Roteiro que gera documento:** os passos que coletam os dados do documento não entram no roteiro: eles nascem quando o modelo é ligado ao roteiro (skill `montar-documento` do conector). Nenhum passo pede ao cliente honorários, valores ou data. Detalhes e checklist próprio em `regras/documento-e-roteiro.md` (item R24).
- **Classificação da Recepção:** uma regra por tema, uma por linha. Nenhum sinal pode apontar para dois temas sem regra de prioridade. Detalhes em `regras/recepcao.md`.
- **Layout dos passos:** roteiros de serviço usam a instrução do passo; Recepção, Suporte e Agendar Atendimento usam só o complemento. Ao alterar um roteiro, mantenha o layout que ele já usa.
- **Atualização do plugin (só no Claude com o plugin instalado):** se `manifest.pluginVersion` for maior que a versão instalada, avise: "Saiu uma atualização do plugin Za.ia. Atualize em Customizar > Plugins." Pelo conector, ignore: a skill já vem na versão mais recente.

## Arquivos de referência

- `regras/checklist-roteiro.md`: o checklist R1 a R24, como conferir cada item e o formato da apresentação. Obrigatório.
- `roteiros/modelo-triagem-checklist.json`: uma triagem de qualificação inteira escrita no modelo desta skill, que passa no checklist.
- `regras/roteiro-geral.md`: limites, regras de escrita e o formato de cada passo.
- `regras/integracao-roteiro-faq.md`: a ponte entre roteiro e FAQ e os nomes de categoria padrão.
- `regras/prospeccao.md`: ordem das etapas da prospecção e objeções.
- `regras/recepcao.md`: classificação da Recepção sem contradição.
- `regras/documento-e-roteiro.md`: roteiro que gera documento.
- `references/formato-json-roteiro.md`: o formato do JSON, para quem não usa o conector.
