---
name: criar-faq-atendimento
description: >-
  Cria ou melhora a FAQ (base de conhecimento) do agente de IA da Za.ia, seguindo 5 etapas com duas aprovações obrigatórias do escritório (entrevista e mapa das FAQs com a resposta proposta de cada uma) e um checklist final, apresentado ao escritório, que confere se tudo o que a Za.ia pede foi implementado: nada duplicado, uma dúvida por FAQ, dado concreto sem conduta, as categorias que os roteiros consultam, objeções e exemplos de casos. Grava direto pelo conector da Za.ia ou gera o JSON (chave "faqs") para importar. Use SEMPRE que o assinante disser "criar FAQ", "montar a base de conhecimento", "cadastrar perguntas frequentes", "a IA precisa saber responder sobre X", "adicionar respostas de preço/prazo/documentos", "criar objeções", "exemplos de casos para a IA usar", ou qualquer variação que envolva produzir FAQs para o agente consultar no atendimento. Complementar à skill `criar-roteiro-atendimento` (gere as duas juntas ao montar um serviço) e à `recomendar-faq-da-semana`.
---

# Criar FAQ do atendimento por IA

Esta skill é um procedimento, não um texto de consulta. Ela tem 5 etapas, duas aprovações obrigatórias do escritório (a entrevista e o mapa das FAQs com a resposta proposta de cada uma), uma verificação que você faz sozinha e o checklist final, que você apresenta ao escritório. A FAQ é o que a IA consulta para responder dúvidas sem sair do roteiro: ela guarda o dado; o roteiro guarda a conduta.

## Regras de execução (valem mais do que qualquer outra parte desta skill)

1. **Siga as etapas na ordem, de 1 a 5.** Não pule, não junte etapas.
2. **Portão = PARE.** Há três portões: o resumo da entrevista (Portão 1), o mapa com as respostas (Portão 2) e o checklist final (Portão 3). Mande a mensagem pedida e espere a resposta do escritório antes de qualquer outra ferramenta.
3. **O que vale como aprovação:** um "sim" (ou equivalente claro) dado DEPOIS de o escritório ver a tabela daquele portão. Resposta com pedido de mudança não é aprovação: refaça e pergunte de novo.
4. **Nada é gravado antes da aprovação do mapa (Portão 2).** Até lá, não chame `criar_faq`, `editar_faq` nem `excluir_faq`.
5. **Uma pergunta por mensagem** na entrevista.
6. **Comece cada mensagem ao escritório com o marcador da etapa**, por exemplo: `Etapa 2 de 5 · Entrevista (pergunta 4 de 8)`.
7. **Antes de criar qualquer FAQ, procure a que já existe.** Nunca duplique. O jeito de procurar está na Etapa 1 e no F1 do checklist.
8. **Não invente dado.** Valor, prazo, condição e documento vêm do escritório. Se ele não souber, a FAQ fica de fora e entra no checklist como PENDENTE (escritório), com o dado que falta.
9. **O Portão 3 (checklist) nunca é pulado.**
10. **Sem travessão (—)** em nada do que você escrever. Use vírgula, dois-pontos ou parênteses.

## O que é FAQ e o que é roteiro

| Vai para a FAQ (dado) | Vai para o ROTEIRO (conduta) |
|---|---|
| Preço, honorários, formas de pagamento | Quando falar de preço e como apresentar |
| Se a primeira análise é gratuita | O que perguntar e em que ordem |
| Prazos do escritório (análise, retorno, entrega) | Critério que qualifica ou desqualifica |
| Documentos necessários | Quando transferir e para onde |
| Como funciona o serviço, endereço, horário | O que a IA não pode dizer ou prometer |
| As respostas às objeções | A ordem de tratar uma objeção |
| Exemplos de casos (prova social) | |

---

## Etapa 1 de 5 · Preparar (sem falar com o escritório ainda)

1. Leia com `ler_material_skill` (sem conector, `rawBase + caminho` do `knowledge/manifest.json`): `regras/checklist-faq.md`, `regras/integracao-roteiro-faq.md` e os modelos `faqs/exemplos-de-casos.json` e `faqs/precos-prazos.json`.
2. Com o conector: leia TODAS as FAQs com `listar_conhecimento` (fonte `faq`, `limit` 100, `offset` 0, 100, 200... até acabar) e anote as categorias. Depois `listar_roteiros`. Para cada roteiro do serviço, `ler_roteiro` e anote as categorias de FAQ que ele manda consultar ("consulte a FAQ da categoria ...").

Se você veio da skill `criar-roteiro-atendimento` com uma lista de FAQs que faltam, comece por ela e pergunte na entrevista só o que ainda não foi respondido.

**Mostre ao escritório:** uma frase dizendo que leu as regras e a FAQ atual, quantas FAQs existem e quais categorias os roteiros consultam. **Siga para a Etapa 2.**

## Etapa 2 de 5 · Entrevista

Uma pergunta por mensagem, nesta ordem. Pule a que o escritório já respondeu nesta conversa.

1. **Serviços:** para quais serviços vamos montar a FAQ?
2. **Como funciona:** como é o atendimento do começo ao fim? A primeira análise é gratuita ou paga?
3. **Honorários e pagamento:** como o escritório cobra (fixo, só no êxito, percentual, entrada) e quais formas de pagamento aceita?
4. **Prazos:** em quanto tempo o escritório dá retorno, analisa o caso e entrega o trabalho?
5. **Documentos:** que documentos o cliente precisa ter para cada serviço?
6. **Dúvidas frequentes:** o que os clientes mais perguntam sobre cada serviço?
7. **Objeções:** o que o cliente fala para não fechar, e como o escritório responde? (está caro, não consigo pagar agora, vou pensar, já tenho advogado, depois eu te chamo, quanto vou receber)
8. **Casos de exemplo:** que casos parecidos o escritório já conduziu que podem servir de exemplo (sem nome do cliente)?

### PORTÃO 1 · Aprovação da entrevista (obrigatória)

Mostre a tabela "Pergunta | Sua resposta" com as 8 respostas e pergunte: `Está certo? Posso seguir?` **PARE e espere.**

## Etapa 3 de 5 · Mapa das FAQs com as respostas

1. Transforme as respostas em uma lista de FAQs: uma dúvida por FAQ, na linguagem do cliente.
2. Para cada uma, procure na lista completa lida na Etapa 1 (compare pelo sentido, sem ligar para acento) e confirme com `buscar_faq` usando duas ou três palavras do tema, com e sem acento. Decida: **criar** (não existe), **melhorar** (existe, mas a resposta está fraca ou desatualizada) ou **nada** (existe e está boa).
3. Escreva a resposta de cada FAQ a criar ou melhorar:
   - **Pergunta:** como o cliente fala ("Quanto custa a análise do meu caso?"), não título ("Preço"). Na categoria "Exemplos de casos", o padrão é "Exemplo de caso: [perfil]".
   - **Resposta:** o dado concreto, em 1 a 3 parágrafos curtos, tom acolhedor, sem juridiquês. Inclua o próximo passo quando fizer sentido ("é só me mandar a foto do documento").
   - **Tags:** as outras formas de perguntar (valor, preço, quanto custa, quanto fica).
   - **Categoria:** use os nomes padrão de `regras/integracao-roteiro-faq.md`: "Como funciona", "Honorários e pagamento", "Prazos", "Documentos", "Objeções", "Exemplos de casos" e uma categoria com o nome de cada serviço. Se a conta já usa outro nome para a mesma coisa, mantenha o da conta.
   - **Objeção:** acolhe, valida, responde no tom do escritório, sem prometer resultado e sem desconto não autorizado.
   - **Exemplo de caso:** perfil e desfecho, sem nome de cliente, terminando com o aviso de que cada caso é único e não há promessa de resultado.
   - Proibido na resposta: "vou verificar", "vou analisar e te retorno", prometer resultado ou prazo de retorno que o escritório não deu, instrução de conduta (quando oferecer, para onde transferir).

### VERIFICAÇÃO INTERNA (pare e confira antes de seguir)

Não pergunte nada ao escritório aqui. Confira e só siga quando tudo estiver certo:

- [ ] Nenhuma FAQ do mapa repete uma que já existe na conta.
- [ ] Cada FAQ tem uma dúvida só, escrita como o cliente fala.
- [ ] Cada resposta traz o dado que o escritório deu, sem nada inventado.
- [ ] Nenhuma resposta tem conduta de atendimento nem promessa que o escritório não fez.
- [ ] Toda categoria que os roteiros consultam aparece no mapa ou já existe na conta.
- [ ] Nada de travessão, nome de cliente ou dado pessoal.

Se algum item falhar, corrija o mapa e confira de novo.

### PORTÃO 2 · Aprovação do mapa e das respostas (obrigatória)

Mostre exatamente:

```
Etapa 3 de 5 · Mapa das FAQs

1. "Quanto custa a análise do meu caso?" | Honorários e pagamento | Criar
   Resposta proposta: [texto]
2. "Vocês atendem online?" | Como funciona | Já existe ("Atendimento online") | Nada
3. ...

Categorias que os roteiros consultam: [lista] (todas cobertas / falta: ...)
Dados que faltam para fechar alguma FAQ: [lista, ou "nenhum"]

Aprova as perguntas e as respostas? Depois do seu ok eu gravo e confiro tudo com o checklist da Za.ia.
```

**PARE e espere.** Se ele mudar algo, refaça o mapa e pergunte de novo.

## Etapa 4 de 5 · Gravar

**Com o conector:** `criar_faq` para cada FAQ nova (`pergunta`, `resposta`, `categoria`, `tags`); `editar_faq` para as que serão melhoradas. Use o texto aprovado no Portão 2. Não apague e recrie o que só precisa de ajuste.

**Sem o conector:** gere o JSON seguindo `references/formato-json-faq.md` (um único arquivo `{ "faqs": [ ... ] }`, sem cercas de markdown nem texto fora do JSON), valide com um parser e explique como importar.

## Etapa 5 de 5 · Checklist e aprovação

1. Confira o que foi gravado (`listar_conhecimento` paginado e `buscar_faq`; sem conector, o JSON final).
2. Rode TODOS os itens de `regras/checklist-faq.md`, do F1 ao F12. Na dúvida, é FALHOU. Não marque OK sem ter conferido.
3. Monte a apresentação no formato do fim do checklist: a tabela completa, o que você fez, o que não fez e os PENDENTE do escritório.

### PORTÃO 3 · Aprovação do checklist

**Se não houver nenhum FALHOU**, mostre a apresentação e diga que a FAQ passou em todos os itens, listando as pendências com ele, se houver.

**Se houver algum FALHOU**, mostre a apresentação e pergunte:

```
Etapa 5 de 5 · Atenção: do jeito que está, a FAQ não segue todas as regras de atendimento da Za.ia.
Ficou fora da regra: [lista curta dos FALHOU, em linguagem simples].
Com isso, a IA pode responder com dado errado, repetir respostas ou deixar o cliente sem resposta.
Quer que eu refaça até todos os itens ficarem corretos, ou prefere deixar assim?
```

**PARE e espere.** "Refaça": corrija, grave, confira e rode o checklist inteiro outra vez. "Deixar assim": marque os itens como "FALHOU (decisão do escritório)".

Encerre dizendo quais categorias foram criadas e se todas as que os roteiros consultam estão cobertas. Se algum roteiro cita categoria que não existe, ou traz dado fixo que deveria estar na FAQ, indique a skill `criar-roteiro-atendimento` para ajustar o roteiro.

Só diga que a FAQ está pronta depois desta etapa.

## Arquivos de referência

- `regras/checklist-faq.md`: o checklist F1 a F12 e o formato da apresentação. Obrigatório.
- `regras/integracao-roteiro-faq.md`: a ponte entre roteiro e FAQ, os nomes de categoria padrão e o padrão de exemplos de casos.
- `references/formato-json-faq.md`: o formato do JSON, para quem não usa o conector.
- Biblioteca `faqs/` do manifest: modelos de estilo.
