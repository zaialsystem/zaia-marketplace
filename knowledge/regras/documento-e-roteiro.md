# Documento e roteiro: o modelo e o roteiro precisam bater

Leia sempre que o roteiro gerar um documento (procuração, contrato, declaração) ou quando um documento não sair, sair com dado errado ou fizer a IA pedir ao cliente um dado estranho. Vale para criar roteiro novo, para mexer num roteiro que já tem documento e para diagnosticar atendimento.

## Como a plataforma junta modelo e roteiro

- O **modelo** é um documento do Google Docs na pasta Modelos do Drive da conta. Cada dado é um campo entre chaves duplas, por exemplo `{{CPF}}`. Cada campo tem quem preenche: a IA pergunta ao cliente, a equipe preenche (um valor para o roteiro ou um valor por contato, no painel da conversa) ou a Za.ia preenche sozinha (data, valor por extenso, texto escrito pela IA).
- Ao **ligar o modelo ao roteiro** (tela de Documentos ou ferramenta `vincular_modelo_roteiro` do conector), a Za.ia cria no roteiro dois passos: "Coleta de dados do documento" e "Confirmação dos dados". Os campos que a IA pergunta viram os dados exigidos da Coleta, e a coleta só fecha quando todos chegam.
- A Za.ia **atualiza sozinha os dados exigidos** da Coleta quando o modelo muda, mas **nunca reescreve o texto dos passos**. Campo que saiu do modelo continua no texto e a IA continua pedindo; campo que entrou não está no texto e a IA não sabe que precisa pedir.
- O documento só é gerado quando todos os campos têm valor. Campo da equipe vazio faz o documento esperar pela equipe.

## A conferência é automática: a IA confere e conserta

Pelo conector da Za.ia, toda resposta de modelo de documento (`ler_modelo_documento`, `criar_modelo_documento`, `reler_modelo_documento`, `vincular_modelo_roteiro` e as de configuração) traz o bloco `conferencia`: o checklist abaixo já rodado pela própria Za.ia, com o modelo, o Google Docs do modelo e os passos de cada roteiro ligado. Cada achado vem com o conserto, e as chaves erradas vêm com `trocasSugeridas` prontas para `corrigir_chaves_modelo`, que troca no Google Docs do modelo (o arquivo original do escritório não muda), relê os campos e leva a configuração do nome antigo para o novo.

O trabalho da IA não é explicar o checklist, é conferir e consertar:

1. **Achar o documento.** A pessoa diz qual documento quer usar. Com o conector do Google Drive da IA dela (Claude ou ChatGPT), a IA procura pelo nome; sem ele, pede para conectar ou para mandar o link.
2. **Confirmar com a pessoa** mandando o nome e o link do arquivo achado.
3. **Ver o formato.** Word vira Google Docs: a IA converte pelo conector do Google Drive (cópia convertida, mesmo nome, mesma pasta) e a pessoa abre e aprova; sem conector, a pessoa usa Arquivo, Salvar como Google Docs. O documento precisa estar no Drive da conta Google ligada à Za.ia.
4. **Levar à Za.ia** (a pessoa escolhe o documento na tela de Documentos) e ler o modelo: a conferência vem junto.
5. **Consertar** o que a pessoa aprovar: chaves com `corrigir_chaves_modelo`, quem preenche e tipo com `configurar_campos_modelo`, valores e confirmação com `configurar_modelo_no_roteiro`, texto dos passos com `editar_passo`.
6. **Conferir de novo** até não sobrar erro. O que é da tela (Limitar acesso, ZapSign, teste) fica com a pessoa, com o passo a passo.

## Os cinco erros (todos já aconteceram num caso real)

### 1. Word onde o caminho exige Google Docs

A tela de Documentos (botão Escolher no Google Docs) só aceita documento do Google Docs, da mesma conta Google conectada à Za.ia. Um arquivo .docx no Drive não serve ali.

- Conserto: abrir o Word no Google Drive e salvar no formato do Google Docs antes de escolher. Pelo conector (Claude com acesso a arquivos), o Word entra direto com `preparar_upload_midia` e `criar_modelo_documento`.
- Explique a diferença antes de a pessoa tentar; nunca deixe ela repetir a tentativa sem saber por que falhou.

### 2. Chaves erradas no modelo

- **Campo quebrado:** chave faltando (`{Nome completo}}`), espaço entre as chaves ou caractere que a Za.ia não aceita no nome. Nome de campo válido tem só letras (com ou sem acento), números, espaço, hífen e sublinhado. `/`, `.`, `º`, `?`, `:` e parênteses quebram o campo, que fica escrito no documento. Escreva `nº {{Número}}`, não `{{Nº}}`; `{{Cidade}}/{{Estado}}`, não `{{Cidade/UF}}`.
- **Nome fora do padrão:** `{{rua ou avenida}}` no lugar de `{{Rua}}`, `{{número da casa}}` no lugar de `{{Número}}`.
- **O mesmo dado com dois nomes:** `{{CPF}}` e `{{cpf}}`, `{{email}}` e `{{e-mail}}`. A Za.ia trata como dois campos, e o dado que o cliente já deu com um nome não vale para o outro: a IA pede de novo.
- Conferência: comparar cada `{{...}}` do texto com a lista de campos que a plataforma devolveu (`ler_modelo_documento` ou `reler_modelo_documento`). Campo do texto que não aparece na lista está quebrado; campo da lista que ninguém esperava é grafia trocada.
- Conserto: corrigir no Google Docs do modelo e reler o modelo. Ao trocar o nome de um campo, o dado salvo com o nome antigo não é aproveitado.

Nomes padrão, iguais em todos os documentos da conta: `{{Nome completo}}`, `{{Nacionalidade}}`, `{{Estado civil}}`, `{{Profissão}}`, `{{RG}}`, `{{CPF}}`, `{{Rua}}`, `{{Número}}`, `{{Bairro}}`, `{{Cidade}}`, `{{Estado}}`, `{{CEP}}`, e para outros dados comuns `{{E-mail}}`, `{{Telefone}}`, `{{Data de nascimento}}`, `{{Órgão emissor do RG}}`, `{{Valor dos honorários}}` e `{{Número do processo}}`. Um campo por dado: nunca "Qualificação", "Dados pessoais" ou "Endereço completo".

### 3. Roteiro pedindo o que o modelo não tem

A instrução ou o exemplo de um passo cita um `{{campo}}` ou um dado ("honorários", "data") que não é campo do modelo, ou que não é a IA que preenche. Isso costuma sobrar de uma versão antiga do modelo (o texto do passo não acompanha). A IA pede ao cliente um dado que não vai para lugar nenhum e insiste quando ele não responde.

- Conferência: ler todos os passos do roteiro (`ler_roteiro`) e cruzar cada dado citado com os campos da IA no modelo. Atenção aos exemplos de fala ("Só ficou faltando: honorários"): a IA copia exemplo.
- Conserto: tirar o dado da instrução e dos exemplos (`editar_passo`), usando nos exemplos só campos que a IA de fato pergunta.

### 4. Modelo com campo que o roteiro nunca pede

O contrário: um campo da IA no modelo que a instrução da Coleta não cita, ou um campo da equipe sem valor no roteiro e sem valor por contato. A coleta não fecha e o documento não sai; quando o campo é da equipe, o documento fica esperando.

- Conferência: cada campo do modelo precisa de uma fonte. Campo da IA: está na instrução da Coleta e da Confirmação. Campo da equipe: tem valor para o roteiro ou a equipe sabe que preenche no painel de cada contato. Campo automático: tem regra.
- Conserto: incluir o campo no texto da Coleta e da Confirmação, gravar o valor do roteiro ou mudar quem preenche.

### 5. Perguntar ao cliente o que não é dele, e o mesmo dado com grafias diferentes

Honorários, valores, percentuais, número do processo, nome do advogado, local e data do documento não são dados do cliente. Se o campo fica com a IA ou aparece no texto da coleta, a IA pergunta ao cliente quanto ele vai pagar.

- Conserto: valores e honorários com a equipe (valor do roteiro ou por contato); data do documento e valor por extenso automáticos. Tirar do texto e dos exemplos dos passos.
- O mesmo vale entre roteiros e modelos: se a triagem salva `email` e o contrato pede `{{e-mail}}`, a IA pede de novo. Use o mesmo nome padrão em tudo.

## Outras armadilhas do mesmo caso

- **Confirmação desligada, texto que promete confirmar.** Se a confirmação com o cliente está desligada, nenhum passo pode dizer "confirme na etapa seguinte". Se está ligada, a descrição do roteiro não pode mandar "gerar sem falar com o cliente". Quando a IA lê dados de foto de documento ou comprovante, deixe a confirmação ligada: um dado lido errado vai direto para o documento.
- **Pedir de novo o documento que já veio.** Passo que pede documento com foto ou comprovante diz "se já estiver na conversa, não peça de novo".
- **Prometer o documento antes da coleta.** Passos anteriores à Coleta não dizem "já vou preparar o seu contrato".
- **Roteiro do documento com acesso limitado.** Com "Limitar acesso" ligado, a IA não leva para o roteiro um contato sem a etiqueta ou o status permitido. Se nada no atendimento aplica essa etiqueta, o roteiro fica inalcançável. Deixe aberto ou ligue a uma etiqueta ou etapa que o atendimento de fato aplica. O conector não mostra essa opção: confira na tela do roteiro.
- **Nome do modelo com sinais.** O nome do modelo aparece para a equipe, pode ir no nome do arquivo e na mensagem de assinatura. Sem `=`, `_` ou abreviações: "Contrato de Benefício por Incapacidade".
- **Assinatura sem ZapSign.** Envio automático ou pelo botão só acontece com a ZapSign conectada. Sem ela, avise que a assinatura fica por fora.

## Checklist por documento e por roteiro

Rodar antes de dar a montagem por pronta e sempre que o modelo ou o roteiro mudar. Um checklist para cada par documento e roteiro. Pelo conector da Za.ia ele roda sozinho (`conferencia` em `ler_modelo_documento`); sem o conector, conferir com o que a tela mostra, item por item, nunca de memória.

1. **Formato do arquivo:** o modelo está no Google Docs da conta (pela tela, Word não entra).
2. **Chaves válidas:** cada `{{...}}` do texto aparece na lista de campos; nenhum quebrado; nenhum que junte vários dados.
3. **Nomes padrão:** um nome por dado, o mesmo em todos os modelos e roteiros da conta.
4. **Cada campo do modelo tem fonte:** IA (está no texto da Coleta e da Confirmação), equipe (valor no roteiro ou por contato) ou automático (regra).
5. **Cada dado pedido no roteiro existe no modelo:** nenhum passo, exemplo ou fala pede dado que não é campo da IA.
6. **Nada que não é do cliente perguntado:** honorários, valores, processo, advogado, local e data fora da Coleta.
7. **Tipos:** CPF, e-mail, telefone e data com o tipo certo (a Za.ia confere o dado antes de aceitar).
8. **Confirmação coerente** com o texto dos passos e a descrição do roteiro.
9. **Documentos pedidos antes:** "se já estiver na conversa, não peça de novo".
10. **Assinatura:** modo de envio coerente com a ZapSign conectada; quem assina e a ordem certos.
11. **Destino:** formato, pasta e nome do arquivo legível.
12. **Entrada no roteiro:** existe caminho real até ele (transferência, gatilho ou botão Iniciar roteiro) e o acesso limitado não barra.
13. **Teste** na tela de teste da Za.ia: a IA pede cada dado pelo nome, não pede nada fora do modelo e confirma antes de gerar.

Entregar em tabela (item, situação ok / consertado / pendente, o que foi feito ou falta). O que depende da pessoa na tela fica como pendente, com o passo a passo.

## Quem faz o quê

- Montar, conferir e consertar o documento pelo conector: skill `montar-documento` do próprio conector da Za.ia (`ler_skill` com o nome `montar-documento`), disponível nas contas com Documentos liberado. Ela tem o passo a passo completo, inclusive achar o documento no Google Drive, converter o Word e tratar a conferência automática.
- Roteiro em JSON (`criar-roteiro-atendimento`): não escreva no JSON os passos de coleta dos dados do documento. Os passos "Coleta de dados do documento" e "Confirmação dos dados" nascem ao ligar o modelo; os outros passos do roteiro não pedem dado do documento com outro nome.
- Diagnóstico (`diagnosticar-atendimento-ia`): documento que não sai, IA pedindo dado estranho ou pedindo de novo o que o cliente já deu caem nas causas 12 a 16 do catálogo.
