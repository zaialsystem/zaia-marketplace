# Checklist da FAQ (obrigatório antes de entregar)

Este checklist confere se a FAQ gravada tem tudo o que a Za.ia pede. Ele vale para criar FAQ nova, para alterar FAQ existente e para a correção feita no diagnóstico.

## Como rodar

1. Confira o que está gravado: com o conector, use `buscar_faq` e `listar_conhecimento` DEPOIS de gravar. Sem conector, use o JSON final. Nunca confira pelo rascunho.
2. Passe por TODOS os itens, na ordem. Marque OK, FALHOU, PENDENTE (escritório) quando só o escritório pode resolver (por exemplo, um dado que ele ainda não tem) ou NÃO SE APLICA. Na dúvida, é FALHOU.
3. Apresente ao escritório no formato do fim deste arquivo: a tabela inteira, o que você fez e o que não fez.
4. Se houver FALHOU, avise o risco e pergunte se ele quer que você refaça até todos os itens ficarem corretos (Portão 3 da skill `criar-faq-atendimento`). Se ele pedir para refazer: corrija, grave, confira e rode o checklist inteiro outra vez. Se ele decidir deixar assim, marque "FALHOU (decisão do escritório)". Não esconda nenhum FALHOU.

## Itens

| Item | O que conferir | Como conferir | Se falhar |
|---|---|---|---|
| F1 | Nenhuma FAQ nova repete uma que já existia. | Antes de gravar, leia TODAS as FAQs com `listar_conhecimento` (fonte `faq`, `limit` 100, `offset` 0, 100, 200... até acabar) e compare pelo sentido. Use `buscar_faq` só como apoio, com duas ou três palavras do tema, com e sem acento: a busca diferencia "honorarios" de "honorários" e não olha categoria nem tags. | Em vez de criar outra, melhore a resposta da existente (`editar_faq`) ou, se estiver toda errada, apague e recrie. |
| F2 | Uma dúvida por FAQ. | Leia a pergunta: ela pergunta uma coisa só. | Divida em duas FAQs. |
| F3 | A pergunta está escrita como o cliente fala, e as variações de como ele pergunta estão nas tags (por exemplo: valor, preço, quanto custa, quanto fica). Exceção: na categoria "Exemplos de casos" a pergunta segue o padrão "Exemplo de caso: [perfil do caso]". | Leia a pergunta e as tags. | Reescreva a pergunta na linguagem do cliente e complete as tags. |
| F4 | Pergunta e resposta não estão trocadas: o campo pergunta tem o que o cliente diz, o campo resposta tem o que a IA responde. | Leia os dois campos. | Troque de lugar. |
| F5 | A resposta traz o dado concreto (valor, prazo, condição, lista), em 1 a 3 parágrafos curtos, sem juridiquês. | Leia a resposta. | Complete com o dado que o escritório deu. Se ele não deu, pergunte; não invente. |
| F6 | A resposta guarda só o dado, não a conduta do atendimento (quando oferecer, como insistir, para onde transferir). | Procure instruções de condução na resposta. | Mova a conduta para o roteiro. |
| F7 | Nenhuma FAQ ensina o que o roteiro proíbe: não promete "vou verificar", "vou analisar e te retorno", resultado, prazo de retorno ou ação que o roteiro não permite. | Leia a resposta junto com as proibições dos roteiros do serviço. | Corrija a resposta para a conduta do roteiro ou apague a FAQ. |
| F8 | Toda categoria que os roteiros mandam consultar existe e tem conteúdo, com o nome padrão de `regras/integracao-roteiro-faq.md`. | Procure "consulte a FAQ da categoria" nos roteiros (`ler_roteiro`) e confira na lista lida no F1, comparando o nome sem ligar para acento nem maiúscula. | Crie as FAQs da categoria que falta. |
| F9 | O básico do serviço está coberto: como funciona o atendimento, se a primeira análise é gratuita ou paga, como são os honorários (por exemplo, só no êxito), formas de pagamento, onde e como atende (online, cidades) e os documentos necessários. | Confira item por item com a entrevista. | Crie a FAQ que falta com o dado do escritório. Se ele não souber o dado agora, marque PENDENTE (escritório) e diga qual dado falta; não invente. |
| F10 | Objeções (quando houver prospecção): uma FAQ por objeção (pelo menos as 6: está caro, não consigo pagar agora, vou pensar, já tenho advogado, depois eu te chamo, quanto vou receber), na categoria "Objeções", com resposta no tom do escritório, sem prometer resultado e sem dar desconto que ele não autorizou. | Na lista lida no F1, filtre pelo campo categoria. | Complete com as respostas que o escritório deu na entrevista. |
| F11 | Exemplos de casos (quando houver prospecção): uma FAQ por caso, com perfil e desfecho, sem nome de cliente e sem prometer o mesmo resultado, na categoria "Exemplos de casos". | Na lista lida no F1, filtre pelo campo categoria. | Reescreva sem dado de cliente e com o aviso de que cada caso é único. |
| F12 | Nenhum dado pessoal de cliente, nenhuma senha e nenhum travessão (—). | Leia as respostas. | Tire. |

## Formato da entrega ao escritório

```
Checklist da FAQ "[serviço ou categoria]" (regras da Za.ia)

| Item | O que confere | Resultado | Onde | O que foi feito |
|---|---|---|---|---|
| F1 | Nada duplicado | OK | | |
| F9 | O básico do serviço | FALHOU | faltava "análise gratuita" | FAQ criada em Honorários |
| ... | ... | ... | ... | ... |

Resultado: [X] OK, [Y] FALHOU, [Z] PENDENTE (escritório), [W] NÃO SE APLICA.

O que eu fiz: [FAQs criadas e melhoradas, em linguagem simples].
O que eu não fiz: [os FALHOU, em linguagem simples, ou "nada ficou fora da regra"].
Pendente com você: [os dados que faltam].
```

Só diga que a FAQ está pronta quando não houver FALHOU (ou quando o escritório tiver decidido deixar assim, depois de ouvir o risco) e os PENDENTE estiverem listados para ele.
