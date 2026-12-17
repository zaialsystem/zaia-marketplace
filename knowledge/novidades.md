# Novidades

Este e o canal "o que da pra fazer agora" do plugin. A Za.ia Legal System edita este arquivo a cada semana com as novidades, o que mudou, o que passou a funcionar, o que vale a pena experimentar. As rotinas leem este arquivo a cada run, entao e por aqui que as novidades chegam ate o assinante sem precisar reinstalar nada.

Cada entrada e datada e fica registrada abaixo, da mais recente para a mais antiga.

## 2026-12-17, v3.5.0

Roteiro e FAQ agora são um procedimento com passos numerados e checklist. Aprendizado de casos reais: IAs conectadas pelo conector criavam roteiros sem ler a skill, ou liam e gravavam no mesmo minuto, sem entrevistar o escritório e sem aprovar o esqueleto. Resultado: triagem com dezenas de perguntas, passo com mais de 10 mil caracteres repetindo o fluxo inteiro, a mesma fala pronta colada no fim de todos os passos e uma IA que soava robótica. O que mudou: a skill `criar-roteiro-atendimento` tem 8 etapas e duas aprovações obrigatórias do escritório, a entrevista e o esqueleto já com a mensagem de exemplo de cada passo; a separação entre roteiro e FAQ é uma verificação que a própria IA faz antes de seguir; nada é gravado antes da aprovação do esqueleto; o roteiro é gravado desligado; no fim, a IA roda o checklist R1 a R24, apresenta o que fez e o que não fez e, se algo ficou fora da regra, avisa que o atendimento pode ficar robótico e oferece refazer até tudo ficar correto, antes de ligar o roteiro e a regra na Recepção (regras/checklist-roteiro.md). A triagem passa a ser só de qualificação: apenas perguntas que separam o lead pelos critérios que o escritório informa na entrevista: direito (tem ou não o direito), persona (é ou não o cliente que o escritório atende) e bom lead (o que acende a chavinha, como tempo de serviço longo na trabalhista), com três resultados (bom lead segue; lead fraco é orientado sem oferta de atendimento; desqualificado é avisado e a IA para de perguntar), a que mais desqualifica primeiro; as perguntas que evidenciam a dor vão para a prospecção, e as demais para o complemento, depois que a pessoa aceita a contratação. O que só o escritório pode fazer, como marcar a ação do último passo na tela, aparece como PENDENTE. A skill de roteiro não grava FAQ: as que faltam vão para a `criar-faq-atendimento`. A `criar-faq-atendimento` tem 5 etapas, aprovação da entrevista e do mapa com as respostas, e o checklist F1 a F12 apresentado no fim (regras/checklist-faq.md). A `diagnosticar-atendimento-ia` passa a esperar o ok antes de gravar a correção e a rodar o checklist depois. Regras que se contradiziam foram alinhadas: limites por tipo (triagem com até 5 passos de coleta e 8 passos, prospecção com até 10, complemento com até 12, passo com até 3.000 caracteres), regras gerais uma vez só no primeiro passo, costura entre triagem e prospecção sem resumo repetido, respostas das objeções na FAQ "Objeções" (o roteiro guarda a ordem de tratar) e nomes de categoria padrão para roteiro e FAQ (regras/integracao-roteiro-faq.md). Modelo novo `roteiros/modelo-triagem-checklist.json`, que passa no checklist; os exemplos trabalhista e tributário ficam só como ideias de conteúdo. Junto com esta versão, o conector da Za.ia passa a conferir o método: só deixa criar, editar ou substituir roteiro se a skill `criar-roteiro-atendimento` foi lida pela mesma conexão nas últimas 12 horas, cria o roteiro novo desligado e pede a nota do checklist para ligar o roteiro e para gravar em roteiro ligado, recusando nota que não bate com o que ele mede sozinho (número de passos, tamanho, ação do último passo). Atualize o plugin em Customizar > Plugins; pelo conector da Za.ia a versão nova já vale.

## 2026-12-10, v3.4.0

Roteiro com documento: o modelo e o roteiro precisam bater. Aprendizado de um caso real, em que contratos montados com ajuda de IA nasceram com Word no lugar de Google Docs, campos com nomes trocados (`email` e `e-mail`), roteiro pedindo "honorários" e "data" que não eram campos do modelo, e modelo com campo que o roteiro nunca pedia. Resultado: a IA pediu ao cliente o valor dos honorários, pediu de novo o e-mail que já tinha e o contrato não saiu. Regra nova com os cinco erros, o conserto de cada um, os nomes padrão dos campos e um checklist por documento e por roteiro para rodar antes de dar a montagem por pronta (regras/documento-e-roteiro.md). Causas-raiz novas 12 a 16 no catálogo. As skills `criar-roteiro-atendimento` e `diagnosticar-atendimento-ia` passam a usar a regra: atualize o plugin em Customizar > Plugins. Com a próxima atualização do conector da Za.ia, o checklist passa a rodar sozinho: toda leitura de modelo de documento traz a conferência pronta, e a ferramenta `corrigir_chaves_modelo` conserta as chaves erradas no Google Docs do modelo. A skill `montar-documento` do conector acha o documento no Google Drive, converte o Word em Google Docs com a aprovação da pessoa, confere e conserta.

## 2026-07-06, v3.2.5

Roteiro é continuidade da mesma IA: transferir de um roteiro para outro não é passar o cliente para um setor ou outra pessoa, é a própria IA seguindo o atendimento com os passos e ferramentas do roteiro de destino. Humano só entra quando o passo tem `TRANSFER_HUMAN`. Instruções de transferência devem ser redigidas em primeira pessoa contínua ("deixa eu confirmar a agenda"), nunca personificando o roteiro ("vou te passar para o setor X"), que induz a IA a se despedir ou a tratar o destino como terceiro. Nova seção com errado x certo e item novo no checklist de mecânica. (regras/mecanica-plataforma.md)

## 2026-07-01, v3.2.4

Identidade do interlocutor: quando o cliente encaminha uma mensagem de um terceiro (plano de saúde, auditoria, médico, perito), a IA pode confundir e passar a responder ao terceiro, chegando a se passar pelo próprio cliente e a agendar ou autorizar coisas. Novo padrão de causa-raiz no catálogo (#11), com sinais e correção: ancorar a identidade no dono do número, nunca no terceiro citado no texto encaminhado; nunca responder, representar o cliente, negociar ou agendar com o terceiro; tratar como comunicação recebida e transferir. Inclui exemplo errado x certo. (causas-raiz/catalogo.md #11)

## 2026-07-01, v3.2.3

FAQ não pode ensinar o que o roteiro proíbe. Aprendizado de um caso real: a IA copiou de uma FAQ a frase "vou verificar com o advogado e te retorno" e violou o roteiro (que proíbe verificar/analisar o processo e manda transferir). O mecanismo: a IA é probabilística e o exemplo concreto da FAQ vence a proibição abstrata do roteiro. Então FAQ e roteiro têm de estar alinhados na conduta, e o conflito se resolve na origem (corrigir ou apagar a FAQ, não confiar que o roteiro segura). Inclui sinais de FAQ perigosa e o gotcha de pergunta/resposta invertidas no cadastro. (regras/integracao-roteiro-faq.md e causas-raiz/catalogo.md #7)

## 2026-06-12, v3.2.2

Mídia nas conversas: documentado como o `ler_conversa` entrega áudio, imagem e documento. A transcrição já vem no campo `content` (é só ler como texto), e o `mediaUrl` é um caminho autenticado do app que as skills não conseguem baixar, ele serve de ponteiro para o assinante abrir no painel. Marcador `[audio]`/`[image]` significa mídia sem transcrição, não mensagem vazia. (regras/mecanica-plataforma.md)

## 2026-06-12, v3.2.1

Antes de indicar a criação de uma FAQ nova, as skills agora verificam se ela já existe (buscar_faq / listar_conhecimento). Se já existir, o caminho é melhorar a resposta, ou excluir e recriar, ou corrigir a ponte no roteiro: nunca duplicar. (regras/integracao-roteiro-faq.md)

## 2026-06-12, v3.2.0

Atualização do criar-roteiro e do setup:

- **Triagem enxuta**: no máximo 5 perguntas, depois prospecção. Para serviços com muitos dados, crie um roteiro de complemento que roda depois da contratação.
- **Padrão de nome**: `triagem - servico` / `prospeccao - servico` (sem acento). Ao renomear um roteiro, exclua o de nome antigo (o import casa pelo nome: igual atualiza, diferente cria duplicado).
- **Planos**: o configurar-zaia agora pergunta o plano (inicial, equipe, avançado) e respeita os limites (inicial = 5 roteiros, sem CRM; equipe = ilimitado + CRM; avançado = + drive + voz). Mudança estrutural: atualize o plugin.

## 2026-06-12, v3.1.0

A pergunta de escopo (triagem, ou triagem + prospecção) agora está cravada no procedimento da skill criar-roteiro-atendimento (Passo 1.2), não só na base. É mudança estrutural: atualize o plugin em Customizar > Plugins para garantir.

## 2026-06-12, v3.0.3

O criar-roteiro-atendimento agora pergunta o ESCOPO antes de montar: só triagem, ou triagem + prospecção.

- **Triagem**: empatia e conexão, coleta os dados e tira dúvidas, sem vender (mais leve). Molde: exemplo-trabalhista-completo.
- **Prospecção** (depois da triagem, quando o assinante quer vender pela IA): autoridade + prova social + ancoragem de valor na dor/prejuízo. Molde: exemplo-tributario-completo.

## 2026-06-12, v3.0.2

Dois exemplos-ouro entraram na biblioteca de roteiros (anonimizados), para o criar-roteiro-atendimento partir de um molde real bem-feito:

- **exemplo-tributario-completo**: recepção com classificação em lista fechada, triagem de débito em 6 blocos e uma consulta consultiva (SPIN) completa.
- **exemplo-trabalhista-completo**: recepção separando cliente de lead, e triagem de rescisão indireta por tema (assédio, gestante, saúde, acidente, e outros), todos os passos em 6 blocos com recapitulação e validação.

## 2026-06-12, v3.0.1

Dois aprendizados do uso real entraram na base, e o criar-roteiro-atendimento já os aplica:

- **Classificação é lista fechada, não pergunta aberta**: todo passo de classificação/roteamento lista os motivos com gatilhos observáveis, em ordem (primeiro "já é cliente?"), mapeia cada um para um roteiro nominado, salva um campo de valores fechados e só conclui quando esse campo está preenchido. (regras/recepcao.md)
- **Todo passo de coleta conduz e termina em pergunta**: nada de passo "só de acolhimento" sem pergunta (a empatia vira a primeira linha do passo que já pergunta); o fechamento é recapitulação + validação terminando em pergunta antes do TRANSFER_HUMAN. (regras/roteiro-geral.md)

## 2026-06-09, v3.0.0

O plugin esta com sete skills funcionando. Em uma linha cada:

- **configurar-zaia**: faz o setup inicial do assinante (conecta o que precisa, registra as preferencias e liga ou desliga as rotinas).
- **diagnosticar-atendimento-ia**: explica por que a IA respondeu de um jeito e ensina a ajustar o roteiro ou a FAQ para o erro nao se repetir.
- **criar-roteiro-atendimento**: cria roteiros de atendimento por IA, entrevistando o assinante sobre o negocio antes de gerar o fluxo pronto para importar.
- **criar-faq-atendimento**: monta a base de conhecimento (perguntas e respostas) que a IA consulta durante o atendimento.
- **recomendar-faq-da-semana**: olha os atendimentos da semana e sugere FAQs novas a partir do que mais se repetiu nas conversas.
- **rotina-analise-diaria**: varre o dia e entrega ao assinante pendencias, contatos em silencio, follow-ups e lembretes, ja com rascunhos de mensagem para aprovar.
- **automacao-pecas**: detecta atendimentos de coleta concluidos e gera a peca (em .docx) para o assinante revisar e assinar.

Nota de manutencao: edite este arquivo a cada semana com novidades; mudanca estrutural de skill sobe pluginVersion no manifest.
