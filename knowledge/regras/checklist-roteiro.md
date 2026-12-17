# Checklist do roteiro (obrigatório antes de entregar)

Este checklist confere se o roteiro gravado tem tudo o que a Za.ia pede. Ele vale para criar um roteiro novo, para refazer um roteiro existente e para a correção feita no diagnóstico.

## Como rodar

1. Leia o roteiro como ele está gravado: com o conector, chame `ler_roteiro` DEPOIS de gravar. Sem conector, use o JSON final. Nunca confira pelo rascunho que está na sua memória.
2. Passe por TODOS os itens, na ordem. Os blocos E e F só valem quando o roteiro é de prospecção ou gera documento.
3. Cada item recebe um destes resultados:
   - **OK**: conferido no texto gravado.
   - **FALHOU**: está fora da regra. Na dúvida, é FALHOU.
   - **PENDENTE (escritório)**: só o escritório resolve (por exemplo, marcar a ação do último passo na tela ou dar um dado que ele ainda não tem). Diga o que ele precisa fazer.
   - **NÃO SE APLICA**: o item não vale para este roteiro (diga por quê em poucas palavras).
4. Apresente ao escritório no formato do fim deste arquivo: a tabela inteira (inclusive os itens OK), o que você fez e o que não fez.
5. Se houver FALHOU, avise que, ligando o roteiro assim, ele não segue todos os passos de atendimento da Za.ia e o atendimento da IA pode ficar robótico, repetir frases ou fazer perguntas à toa, e pergunte se ele quer que você refaça os passos até todos ficarem corretos. Se ele pedir para refazer: corrija, grave, leia de novo com `ler_roteiro` e rode o checklist inteiro outra vez. Se ele decidir ligar assim mesmo, marque "FALHOU (decisão do escritório)". Não esconda nenhum FALHOU.
6. PENDENTE não impede a aprovação, mas o roteiro só pode ser ligado depois de resolvido o R7.

## Medidas usadas pelos itens

- **Tamanho do passo:** conte a instrução e o complemento juntos. Se puder executar código, conte os caracteres. Se não puder, conte as palavras: 450 palavras equivalem a cerca de 3.000 caracteres.
- **Frase repetida:** uma sequência de 8 ou mais palavras iguais em dois passos ou mais, com ou sem aspas. As linhas copiadas literalmente do modelo de passo da skill `criar-roteiro-atendimento` (ATALHO, AGUARDE, CONCLUSÃO e o começo do COMO RESPONDER) não contam.
- **Roteiro de entrada:** o primeiro roteiro de serviço que o contato encontra depois da Recepção (em geral a triagem). Prospecção e complemento nunca são de entrada.

## Bloco A. Estrutura do roteiro

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R1 | Nome no padrão, em minúsculas e sem acento: `triagem - servico`, `prospeccao - servico` ou `complemento - servico`. Recepção, Suporte e Agendar Atendimento mantêm o nome de fábrica. | Leia o nome. | Renomeie (`editar_roteiro` com `novoNome`). |
| R2 | A descrição diz só QUANDO ativar o roteiro (quem é o contato, que sinais ele traz), em até 3 frases. Não tem regra de atendimento, tom nem lista de perguntas. | Leia a descrição. | Reescreva só com o quando ativar. Regra de atendimento vai para o bloco REGRAS DESTE ROTEIRO do passo 1. |
| R3 | Limites. Triagem: no máximo 5 perguntas, todas de qualificação, e no máximo 8 passos ao todo. Prospecção: no máximo 10 passos. Complemento: no máximo 12 passos. | Conte os passos. Na triagem, conte os passos que perguntam algo ao cliente (a abertura que já pergunta conta; a recapitulação e o encaminhamento não contam). | Mova a pergunta que não desqualifica para a prospecção (se evidencia a dor) ou para o complemento (se só serve depois da contratação). |
| R4 | Um dado por passo. Cada passo de coleta faz UMA pergunta e o bloco O QUE SALVAR traz UM campo. Pode haver, além dele, campo marcado como facultativo, captado em silêncio sem pergunta. | Leia cada passo: conte as perguntas do COMO PERGUNTAR e os campos do O QUE SALVAR. | Divida o passo, respeitando o R3. Se estourar o limite, o dado menos importante vai para o complemento. |
| R5 | Todo passo que espera resposta termina com a pergunta do passo como última frase. | O passo diz que toda mensagem termina com a pergunta do passo, e o exemplo de fala do COMO PERGUNTAR termina em "?", sem nada depois (nem "pode ser aproximado", nem pedido de foto). | Mova a pergunta para o fim. Sem pergunta no fim, o cliente responde "ok" e a IA trata como encerramento. |
| R6 | O fim do roteiro segue um dos dois desenhos: (a) termina na equipe ou encerra: o penúltimo passo é a recapitulação com validação ("Está certo assim?") e o último só encaminha, sem pergunta e sem coleta; (b) segue para a prospecção (costura): o último passo é a recapitulação com a pergunta de validação e a ação "Próximo roteiro", e o passo 1 da prospecção trata a resposta, sem novo resumo. | Leia os dois últimos passos e a ação do último. | Reorganize para um dos dois desenhos. |
| R7 | A ação do último passo está marcada: "Atendimento humano", "Próximo roteiro" ou "Encerrar conversa", e, em "Atendimento humano", a mensagem de transferência ao cliente está preenchida. | No `ler_roteiro`, veja `acaoConclusao` do último passo. Vazio é PENDENTE (escritório). | O conector não marca essa ação. Peça ao escritório para abrir o roteiro na tela da Za.ia, no último passo, escolher a ação e colar a mensagem que você der pronta. Leia de novo depois que ele disser que fez. |

## Bloco B. Texto de cada passo

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R8 | Passo completo, no modelo da skill `criar-roteiro-atendimento`. Qualificação e complemento: cabeçalho ITEM, ATALHO e os pontos 1 OBJETIVO (na triagem, dizendo se qualifica por DIREITO, PERSONA ou BOM LEAD, e quando é bom lead), 2 COMO PERGUNTAR (com exemplo de fala), 3 AGUARDE, 4 O QUE SALVAR, 5 CONCLUSÃO, 6 COMO RESPONDER. Prospecção: OBJETIVO, COMO DIZER, COMO RESPONDER e O QUE SALVAR. | Procure cada bloco no texto do passo. | Complete o bloco que falta. |
| R9 | Tamanho. Nenhum passo passa de 3.000 caracteres (cerca de 450 palavras). O passo 1 pode chegar a 4.500 (cerca de 650 palavras), porque leva o bloco REGRAS DESTE ROTEIRO. O complemento do passo de classificação da Recepção pode chegar a 6.000 (cerca de 900 palavras), porque lista uma regra por tema. | Veja "Medidas usadas pelos itens". | Passo grande quase sempre repete o fluxo inteiro ou cola regras gerais. Corte o que é de outro passo. |
| R10 | Nada copiado de um passo para outro: nenhuma frase repetida (8 ou mais palavras iguais) em dois passos ou mais. | Veja "Medidas usadas pelos itens". Compare o fim de cada passo com o fim dos outros: é onde a cópia costuma estar. | Regra que vale para o roteiro inteiro fica uma vez só, no bloco REGRAS DESTE ROTEIRO do passo 1. Fala de exemplo fica só no passo em que é usada. |
| R11 | Nenhuma fala pronta que serviria em qualquer passo e que não cita nada do caso (por exemplo: "os requisitos variam conforme o caso"). | Leia cada exemplo de fala e pergunte: ela responde ao que o cliente acabou de dizer? | Tire ou troque por uma fala ligada ao dado do passo. |
| R12 | Nenhuma confirmação vazia como reação: "anotei", "registrado", "perfeito", "ok", "entendi", "já registrei", quando aparecem sozinhas (com ou sem o nome) antes da próxima pergunta. | Leia os exemplos de fala e as transições. A frase que proíbe essas palavras não conta, nem "Entendi" seguido de algo concreto sobre o caso. | Troque por algo concreto sobre o que o cliente disse, ou por nada (vai direto para a próxima pergunta). |
| R13 | Tom combinado. Todos os exemplos de fala usam o tratamento definido na entrevista ("você" ou "senhor/senhora"), nenhum tem termo jurídico sem explicação e cada frase tem no máximo 30 palavras. | Leia os exemplos de fala. No diagnóstico, compare com o tratamento que o roteiro já usa. | Reescreva no tom das frases-molde da entrevista. |
| R14 | Nenhum passo personifica outro roteiro ("vou te passar para o setor X", "quem confirma é o roteiro Y"). Trocar de roteiro é a mesma IA continuando. | Procure "setor", "departamento", "vou te passar". | Reescreva em primeira pessoa contínua. Só "Atendimento humano" envolve outra pessoa. |

## Bloco C. Roteiro e FAQ

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R15 | Nenhum preço, honorário, prazo do escritório (de análise, de retorno, de entrega), lista de documentos, resposta de objeção ou exemplo de caso escrito no roteiro. Nesses temas, o passo manda consultar a FAQ pela categoria. Prazo da lei usado para qualificar (por exemplo, prescrição) pode ficar no passo que decide. | Procure valores em reais, porcentagens, prazos e listas de documentos nos passos. | Mova o dado para a FAQ e troque por: Quando o cliente perguntar sobre [tema], consulte a FAQ da categoria "[categoria]" e responda com base nela. Não invente: se a FAQ não cobrir, acolha e transfira. |
| R16 | Toda categoria de FAQ citada no roteiro existe e tem conteúdo. | `listar_conhecimento` (fonte `faq`, com `limit` 100 e `offset` até ler tudo) e compare o nome das categorias sem ligar para acento nem maiúscula. | PENDENTE (escritório): liste as FAQs que faltam; elas são criadas com a skill `criar-faq-atendimento`, não por esta skill. |
| R17 | Nenhuma FAQ ensina o que o roteiro proíbe (por exemplo, FAQ que responde "vou verificar com o advogado" quando o roteiro manda transferir). | Leia as FAQs das categorias que o roteiro cita. | Aponte a FAQ e a correção; a correção é feita com a skill `criar-faq-atendimento`. O exemplo concreto da FAQ vence a proibição do roteiro. |

## Bloco D. Regras do negócio

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R18 | Os critérios do escritório estão no roteiro exatamente como ele disse: quem tem direito, o que tira o direito, quem é e quem não é a persona do escritório, o que faz um bom lead e o que a IA faz abaixo disso (valores, prazos, regiões, tempo, perfil), sem critério a mais e sem critério a menos. | Compare com o resumo aprovado no Portão 1. No diagnóstico, sem entrevista: NÃO SE APLICA. | Corrija o passo que decide. Não invente critério que o escritório não deu. |
| R19 | A triagem só qualifica. Toda pergunta dela separa o lead por um critério do escritório (direito, persona ou bom lead) e diz o que a IA faz em cada resultado: bom lead segue para o destino combinado; lead fraco recebe a orientação combinada, sem oferta de atendimento, reunião ou vídeo; desqualificado é avisado com cuidado e a IA para de perguntar. A pergunta que mais desqualifica vem primeiro. | Para cada passo da triagem, aplique o teste "conforme a resposta, o escritório deixa de atender ou muda o que oferece?" e confira se os passos seguintes pulam quando o lead já foi desqualificado. Fora da triagem: NÃO SE APLICA. | Mova a pergunta que não separa o lead para a prospecção ou para o complemento, reordene e acrescente a conduta que falta (lead fraco ou desqualificado). |
| R20 | O contato chega a este roteiro. Roteiro de entrada: a Recepção tem uma regra própria, numa linha, no padrão "Caso o contato informe [sinais], classifique como [tema] e transfira para [slug]", e o slug existe. Prospecção ou complemento: o último passo do roteiro anterior tem a ação "Próximo roteiro" apontando para este. | `ler_roteiro` da Recepção (ou do roteiro anterior) e `listar_roteiros` com `incluirInativos: true`. | Acrescente a regra no complemento da Recepção sem apagar as outras (o complemento é gravado inteiro) e sem contradizer as regras dos outros temas (regras/recepcao.md); ou peça ao escritório para marcar o "Próximo roteiro" na tela. |

## Bloco E. Prospecção (só em roteiro de prospecção)

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R21 | Etapas na ordem de `regras/prospeccao.md`: tratar a validação que veio da triagem, problematização, implicação, necessidade de solução, método e prova social (consulta à FAQ "Exemplos de casos"), oferta, objeções, fechamento, encaminhamento. Etapas vizinhas podem ser juntadas para caber em 10 passos, mas nunca invertidas. | Leia os títulos e os objetivos. | Reordene ou junte etapas vizinhas. |
| R22 | Existe UM passo de objeções que traz a ordem de tratar cada objeção (acolher, validar, reancorar na dor que o cliente trouxe, responder com base na FAQ da categoria "Objeções", reperguntar) e manda consultar essa FAQ. | Leia o passo de objeções. | Reescreva o passo com a ordem e a consulta. As respostas em si ficam na FAQ "Objeções" (R16). |
| R23 | A prospecção não refaz perguntas que a triagem já fez e usa as dores que a triagem salvou. | Compare com os campos salvos na triagem. | Tire a pergunta repetida e cite a dor do cliente. |

## Bloco F. Documento (só quando o roteiro gera documento)

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| R24 | O checklist por documento e por roteiro de `regras/documento-e-roteiro.md` passou inteiro. | Com o conector, `ler_modelo_documento` traz a `conferencia` pronta. | Siga o conserto de cada achado (skill `montar-documento` do conector). |

## Formato da entrega ao escritório

Mostre exatamente assim, com todas as linhas, e termine com a pergunta do Portão 3 da skill `criar-roteiro-atendimento` (ligar, ou refazer até todos ficarem corretos):

```
Checklist do roteiro "[nome do roteiro]" (regras da Za.ia)

| Item | O que confere | Resultado | Onde | O que foi feito |
|---|---|---|---|---|
| R1 | Nome no padrão | OK | | |
| R3 | Até 5 passos de coleta na triagem | FALHOU | 9 passos de coleta | 4 dados movidos para o complemento |
| R7 | Ação do último passo | PENDENTE (escritório) | passo 7 sem ação | marcar "Atendimento humano" na tela e colar a mensagem |
| ... | ... | ... | ... | ... |

Resultado: [X] OK, [Y] FALHOU, [Z] PENDENTE (escritório), [W] NÃO SE APLICA.

O que eu fiz: [em linguagem simples, o que foi montado e conferido].
O que eu não fiz: [os FALHOU, em linguagem simples, ou "nada ficou fora da regra"].
Pendente com você: [o que só o escritório pode fazer].
```

Só diga que o roteiro está pronto quando não houver FALHOU (ou quando o escritório tiver decidido ligar assim mesmo, depois de ouvir o risco) e os PENDENTE estiverem listados para ele.
