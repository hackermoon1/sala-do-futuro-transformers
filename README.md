<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="#df9d04" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
  <path d="M12 2L2 7l10 5 10-5-10-5z"/>
  <path d="M2 17l10 5 10-5"/>
  <path d="M2 12l10 5 10-5"/>
</svg>

# Sala do Futuro Transformers

**Documentação técnica do processo de consulta, interpretação e transformação de atividades da Sala do Futuro.**

O projeto transforma os dados de uma atividade retornados pela API da Sala do Futuro em um mapa de respostas organizado por ID de questão. A ideia central é aproveitar a estrutura já presente nos dados da atividade e convertê-la para o formato esperado pelo sistema, tratando cada tipo de questão de maneira diferente.

> **Importante:** o termo *Transformers* neste projeto se refere à transformação dos dados das atividades, não à arquitetura de redes neurais Transformer.

</div>

## Visão Geral do Processo

<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="#333" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></svg>

</div>

O funcionamento pode ser dividido em quatro etapas principais:

1. **Consulta**: busca os dados completos da atividade na API da Sala do Futuro.
2. **Interpretação**: percorre as questões retornadas e identifica o tipo de cada uma.
3. **Transformação**: converte os dados de cada questão para o formato de resposta correspondente ao seu tipo.
4. **Montagem**: reúne todas as respostas em um único objeto, utilizando o ID de cada questão como chave.

O processo não precisa construir manualmente uma estrutura diferente para cada atividade. Ele trabalha com a estrutura das questões retornadas pela API e aplica a transformação correspondente ao tipo identificado.

Assim, atividades diferentes podem ser processadas pelo mesmo mecanismo, mesmo que tenham quantidades diferentes de questões ou combinações diferentes de tipos.

## Consulta à API

A atividade é consultada pelo endpoint:

```
GET https://edusp-api.ip.tv/tms/task/{TASK_ID}?with_grid=true&with_genre=true&with_target=true&with_questions=true&with_categories=true&with_publications=true&with_assessed_skills=true&with_question_skills=true&with_question_categories=true
```

O parâmetro `{TASK_ID}` representa o identificador da atividade.

A consulta utiliza os parâmetros `with_*` para solicitar informações adicionais relacionadas à atividade, incluindo questões, categorias, habilidades, publicações e outros dados associados.

### Cabeçalhos utilizados

| Cabeçalho | Valor |
|-------------|-------|
| accept | application/json, text/plain, */* |
| accept-language | en-US,en;q=0.5 |
| origin | https://cmsp.ip.tv |
| priority | u=1, i |
| sec-ch-ua | "Brave";v="159", "Not/A)Brand";v="8", "Chromium";v="159" |
| sec-ch-ua-mobile | ?0 |
| sec-ch-ua-platform | "Windows" |
| sec-fetch-dest | empty |
| sec-fetch-mode | cors |
| sec-fetch-site | same-site |
| sec-gpc | 1 |
| user-agent | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 |
| x-api-key | {JWT_TOKEN} |
| x-dash-version | 1.1.1533 |

A requisição é do tipo `GET`, portanto não possui corpo de envio. Os dados da atividade são recebidos no corpo da resposta, em JSON.

O cabeçalho `x-api-key` utiliza um token JWT associado à autenticação. O token deve ser fornecido por uma sessão autorizada, sem ser armazenado diretamente no código ou publicado no repositório.

### Autenticação e validade do token

O acesso à API depende de um token válido. No fluxo observado, o token utilizado pelo perfil de professor possui validade aproximada de 24 horas a partir da emissão.

Um JWT é composto por três partes separadas por pontos:

- **Header**: informações sobre o token e o algoritmo utilizado.
- **Payload**: dados e declarações associadas à autenticação, podendo incluir a validade.
- **Signature**: assinatura usada para verificar a integridade do token.

A validade efetiva deve ser verificada pela declaração `exp`, quando disponível. Após a expiração, é necessário obter um novo token por meio do fluxo legítimo de autenticação.

O acesso deve permanecer restrito às atividades que a conta autenticada tem autorização para consultar.

## Estrutura Geral da Transformação

Depois que a atividade é recebida, o código percorre suas questões e identifica o tipo de cada uma.

Cada questão possui um identificador próprio. Esse ID é utilizado como chave no objeto final.

O resultado de cada transformação segue esta estrutura:

```json
{
  "ID_DA_QUESTAO": {
    "question_id": 123456,
    "question_type": "tipo_da_questao",
    "answer": {}
  }
}
```

| Campo | Função |
|-------|---------|
| ID_DA_QUESTAO | Chave que identifica a questão no mapa de respostas. |
| question_id | Identificador original da questão. |
| question_type | Tipo de questão identificado pelo código. |
| answer | Resposta convertida para o formato correspondente ao tipo. |

O campo `answer` não possui um formato único. Ele muda conforme o tipo da questão. É justamente essa diferença que torna necessária a existência de transformações específicas.

## Transformações por Tipo de Questão

Cada tipo de questão possui uma estrutura própria na atividade e, consequentemente, precisa ser convertido de uma maneira específica.

### single

Questões do tipo `single` utilizam alternativas. A transformação produz um objeto com índices numéricos representados como strings e valores booleanos.

Cada índice representa uma alternativa:

- `true`: alternativa marcada como resposta.
- `false`: alternativa não marcada.

**Exemplo real de saída:**

```json
{
  "512645254": {
    "question_id": 512645254,
    "question_type": "single",
    "answer": {
      "0": false,
      "1": true,
      "2": false,
      "3": false
    }
  }
}
```

Nesse exemplo, a alternativa de índice `1` está marcada como verdadeira.

A quantidade de índices acompanha a quantidade de alternativas da questão. Portanto, a transformação não depende de uma quantidade fixa de opções.

### fill-words

Questões do tipo `fill-words` utilizam palavras ou expressões para preencher lacunas.

A transformação percorre `options.phrase`, seleciona os elementos cujo `type` é `select` e extrai o respectivo `value`.

O resultado é um array de strings, preservando a sequência dos elementos selecionados.

**Exemplo real de saída:**

```json
{
  "512645255": {
    "question_id": 512645255,
    "question_type": "fill-words",
    "answer": [
      "ELES",
      "NÓS"
    ]
  }
}
```

**Outro exemplo real:**

```json
{
  "512477204": {
    "question_id": 512477204,
    "question_type": "fill-words",
    "answer": [
      "irregularidade",
      "bacias",
      "doce",
      "escassez",
      "insegurança"
    ]
  }
}
```

A quantidade de elementos do array depende da quantidade de lacunas selecionáveis encontradas na questão.

### true-false

Questões do tipo `true-false` também são representadas por índices numéricos e valores booleanos.

Cada índice corresponde a uma afirmação da questão.

**Exemplo real:**

```json
{
  "512645256": {
    "question_id": 512645256,
    "question_type": "true-false",
    "answer": {
      "0": false,
      "1": true,
      "2": false
    }
  }
}
```

**Outro exemplo real:**

```json
{
  "512477205": {
    "question_id": 512477205,
    "question_type": "true-false",
    "answer": {
      "0": false,
      "1": true,
      "2": true,
      "3": false
    }
  }
}
```

A estrutura acompanha a quantidade de afirmações da questão. Cada uma recebe seu próprio valor booleano.

### text_ai

Questões do tipo `text_ai` possuem uma resposta textual, normalmente relacionada a perguntas dissertativas.

A estrutura de saída utiliza um objeto com a chave `"0"`, cujo valor é o texto da resposta.

**Exemplo real de saída:**

```json
{
  "512477211": {
    "question_id": 512477211,
    "question_type": "text_ai",
    "answer": {
      "0": "as usinas binacionais fortalecem a cooperação regional pois nenhum estado assume o controle isolado da produção elétrica. a cada usina construída corresponde uma palavra oficial de acordo entre as nações envolvidas que dividem os custos financeiros e os lucros obtidos.\n\nessa dinâmica exige plena integração técnica e administrativa entre os governos parceiros. como expressão de síntese do modelo, a obra compartilhada elimina rivalidades históricas pelo uso de recursos hídricos comuns.\n\nem contrapartida, o comércio de gás natural gera disputas acirradas devido à forte dependência externa dos compradores. a bolívia controla as reservas fundamentais para abastecer as indústrias e as casas no brasil e na argentina, criando atritos constantes sobre preços e contratos."
    }
  }
}
```

Diferentemente de questões objetivas, a resposta dissertativa não é simplesmente extraída de um gabarito de alternativas. O fluxo utiliza uma etapa separada de geração de texto.

O processamento descrito no código funciona da seguinte maneira:

1. O sistema verifica se já existe uma resposta disponível para aquela atividade e questão, utilizando `buscarAi(taskId, q.id)`.
2. Se houver uma resposta armazenada, ela pode ser reutilizada.
3. Caso não exista, o código chama `generateEssay(q)` para gerar uma resposta com base nos dados da questão.
4. A resposta gerada é colocada no formato esperado para `text_ai`.
5. Respostas novas podem ser adicionadas à fila `pendentesIA`, para persistência após a aceitação do envio.

A geração precisa considerar o enunciado e o contexto da pergunta. O texto deve responder diretamente ao que foi solicitado, apresentar uma justificativa coerente e manter relação com o assunto da atividade.

**Questões que contêm somente imagens:** algumas perguntas podem apresentar seu conteúdo principalmente por meio de uma imagem. Nesses casos, a etapa de geração textual precisa receber uma interpretação adequada do conteúdo visual. Isso exige um modelo capaz de analisar imagens ou uma etapa anterior de visão computacional que transforme o conteúdo visual em contexto textual.

A geração de texto e a interpretação de imagens são etapas distintas da transformação estrutural. O código organiza a resposta no formato `text_ai`, mas isso não significa que a API forneça automaticamente um gabarito dissertativo.

**Avaliação:** uma resposta gerada não possui garantia de aceitação ou de determinada nota. A plataforma pode utilizar critérios automatizados de avaliação e também pode haver análise ou alteração posterior por um professor. A nota final depende dos critérios aplicados à atividade.

### order-sentences

Questões do tipo `order-sentences` trabalham com uma sequência de frases.

A transformação percorre `q.options.sentences` e extrai o campo `value` de cada elemento, formando um array ordenado.

**Representação da transformação:**

```
q.options.sentences
        |
        v
Percorre cada sentença
        |
        v
Extrai sentence.value
        |
        v
Monta um array de strings
```

**Formato conceitual de saída:**

```json
{
  "question_id": 123456,
  "question_type": "order-sentences",
  "answer": [
    "Primeira sentença",
    "Segunda sentença",
    "Terceira sentença"
  ]
}
```

O exemplo acima ilustra a estrutura esperada, não uma resposta real fornecida pela API.

### fill-letters

Questões do tipo `fill-letters` utilizam uma resposta associada à estrutura `q.options.answer`.

A transformação aproveita diretamente esse campo para compor o valor de `answer`.

**Representação:**

```
q.options.answer
        |
        v
Extrai o conteúdo da resposta
        |
        v
Atribui ao campo answer
```

**Formato conceitual:**

```json
{
  "question_id": 123456,
  "question_type": "fill-letters",
  "answer": "RESPOSTA"
}
```

O formato interno depende do valor efetivamente retornado em `q.options.answer`.

### cloud

Questões do tipo `cloud` podem apresentar os elementos necessários à resposta em `q.options.ids` ou `q.options.words`.

A transformação utiliza a seguinte prioridade:

```
q.options.ids ?? q.options.words
```

Isso significa que o código utiliza `ids` quando esse campo está disponível. Caso contrário, utiliza `words`.

**Representação:**

```
q.options.ids
      |
      | se não estiver disponível
      v
q.options.words
      |
      v
Valor atribuído ao campo answer
```

**Formato conceitual:**

```json
{
  "question_id": 123456,
  "question_type": "cloud",
  "answer": []
}
```

O conteúdo real depende da estrutura da questão.

### Tipos adicionais e tratamento padrão

Além dos tipos tratados individualmente, o código possui um caminho genérico para outros formatos.

Nesse caso, ele percorre as propriedades de `options` e utiliza o campo `answer` de cada propriedade. Quando esse campo não está disponível, utiliza `false` como valor padrão.

A lógica conceitual é:

```
Para cada propriedade de options:
    obter options[k].answer
    se não existir, utilizar false
    adicionar o resultado ao objeto answer
```

Isso permite tratar estruturas adicionais sem precisar criar uma implementação inteiramente nova para cada variação.

O tratamento padrão não significa que qualquer tipo desconhecido será automaticamente compatível com a plataforma. O formato produzido ainda precisa corresponder ao que o sistema espera para aquela questão.

## Como uma Atividade Inteira é Processada

O mecanismo não trabalha com uma questão isolada. Ele percorre a coleção de questões da atividade e aplica a transformação correspondente a cada uma.

O fluxo geral é:

```
                  ATIVIDADE
                      |
                      v
              Consulta à API
                      |
                      v
             Dados da atividade
                      |
                      v
              Lista de questões
                      |
                      v
           Percorre cada questão
                      |
                      v
             Identifica o tipo
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        single    fill-words   true-false
          |           |           |
          v           v           v
       Objeto      Array       Objeto
       booleano    strings     booleano

          +-----------+-----------+
                      |
                      v
              Outros tipos
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       text_ai   order-sentences  cloud
          |           |           |
          v           v           v
       Texto       Array       IDs ou
       gerado      ordenado    palavras
                      |
                      v
             Monta answersMap
                      |
                      v
           Resultado da atividade
```

O processo é repetido até que todas as questões consideradas pelo código tenham sido percorridas.

Cada resposta é armazenada usando o ID da questão como chave. Isso permite reunir questões de tipos diferentes em um único objeto sem misturar suas estruturas.

### Por que isso permite processar atividades diferentes?

O código não depende de uma lista fixa de IDs de questões nem de uma quantidade predefinida de alternativas ou lacunas.

Ele utiliza informações estruturais da própria atividade:

- O ID identifica a questão.
- O tipo determina qual transformação aplicar.
- As opções fornecem os dados utilizados pela transformação.
- A quantidade de elementos é determinada pela estrutura encontrada.
- O resultado é inserido no mapa geral de respostas.

Por isso, uma atividade com três questões pode ser processada pelo mesmo mecanismo que uma atividade com dezenas de questões, desde que seus tipos e estruturas sejam compatíveis com as transformações implementadas.

A transformação é orientada pela estrutura dos dados, e não por uma atividade específica.

## Exemplos Reais de Resultados Completos

A seguir estão dois exemplos reais de `answersMap` produzidos pelo processo.

### Exemplo 1

```json
{
  "512645254": {
    "question_id": 512645254,
    "question_type": "single",
    "answer": {
      "0": false,
      "1": true,
      "2": false,
      "3": false
    }
  },
  "512645255": {
    "question_id": 512645255,
    "question_type": "fill-words",
    "answer": [
      "ELES",
      "NÓS"
    ]
  },
  "512645256": {
    "question_id": 512645256,
    "question_type": "true-false",
    "answer": {
      "0": false,
      "1": true,
      "2": false
    }
  }
}
```

Esse exemplo demonstra três tipos diferentes de questão reunidos no mesmo mapa:

- `single`: objeto de alternativas booleanas.
- `fill-words`: array de palavras.
- `true-false`: objeto de afirmações booleanas.

### Exemplo 2

```json
{
  "512477204": {
    "question_id": 512477204,
    "question_type": "fill-words",
    "answer": [
      "irregularidade",
      "bacias",
      "doce",
      "escassez",
      "insegurança"
    ]
  },
  "512477205": {
    "question_id": 512477205,
    "question_type": "true-false",
    "answer": {
      "0": false,
      "1": true,
      "2": true,
      "3": false
    }
  },
  "512477207": {
    "question_id": 512477207,
    "question_type": "single",
    "answer": {
      "0": false,
      "1": false,
      "2": false,
      "3": true
    }
  },
  "512477208": {
    "question_id": 512477208,
    "question_type": "single",
    "answer": {
      "0": false,
      "1": true,
      "2": false,
      "3": false
    }
  },
  "512477209": {
    "question_id": 512477209,
    "question_type": "single",
    "answer": {
      "0": true,
      "1": false,
      "2": false,
      "3": false
    }
  },
  "512477211": {
    "question_id": 512477211,
    "question_type": "text_ai",
    "answer": {
      "0": "as usinas binacionais fortalecem a cooperação regional pois nenhum estado assume o controle isolado da produção elétrica. a cada usina construída corresponde uma palavra oficial de acordo entre as nações envolvidas que dividem os custos financeiros e os lucros obtidos.\n\nessa dinâmica exige plena integração técnica e administrativa entre os governos parceiros. como expressão de síntese do modelo, a obra compartilhada elimina rivalidades históricas pelo uso de recursos hídricos comuns.\n\nem contrapartida, o comércio de gás natural gera disputas acirradas devido à forte dependência externa dos compradores. a bolívia controla as reservas fundamentais para abastecer as indústrias e as casas no brasil e na argentina, criando atritos constantes sobre preços e contratos."
    }
  }
}
```

Esse segundo exemplo demonstra que uma mesma atividade pode combinar questões objetivas, preenchimento de lacunas, verdadeiro ou falso e resposta dissertativa.

O resultado final continua sendo um único `answersMap`, mesmo quando cada questão exige uma estrutura de resposta diferente.

## Controle de Respostas e Conclusão do Processamento

Além de construir o mapa, o código acompanha informações sobre o processamento.

| Propriedade | Finalidade |
|-------------|------------|
| answersMap | Reúne as respostas por ID de questão. |
| questionCount | Registra a quantidade de questões processadas. |
| complete | Indica se o processamento encontrou respostas válidas para todas as questões consideradas. |
| fromCache | Indica a reutilização de dados previamente disponíveis. |
| questionIds | Mantém os identificadores das questões processadas. |
| pendentesIA | Reúne respostas de IA pendentes de persistência. |

Questões dos tipos `info` e `section` são filtradas, pois não representam questões que precisam receber uma resposta.

### Verificação de respostas vazias

O código também verifica se uma resposta está vazia antes de considerá-la válida.

Entre as situações consideradas vazias estão:

- `null` ou `undefined`.
- Texto vazio ou composto somente por espaços.
- Array vazio.
- Array cujos elementos estão todos vazios.
- Objeto vazio.
- Objeto cujos valores são todos falsos ou vazios.

Essa verificação evita considerar uma questão respondida apenas porque existe um objeto associado a ela.

Uma observação importante: um objeto de alternativas com todos os valores `false` também pode ser considerado vazio pela verificação. Portanto, a presença de uma estrutura não é suficiente para garantir que ela seja contabilizada como resposta válida.

O indicador `complete` depende da existência de questões processáveis e da validação das respostas encontradas.

## Cache e Prevenção de Processamento Duplicado

O fluxo também possui mecanismos para evitar trabalho desnecessário.

### Cache persistente

Antes de gerar uma resposta dissertativa novamente, o código pode consultar uma resposta já armazenada por meio de `buscarAi(taskId, q.id)`.

Isso permite reutilizar uma resposta existente para a mesma atividade e questão.

### Controle de execução

A função `resolverUmaVez` evita que a mesma atividade tenha múltiplas resoluções simultâneas.

O objetivo é impedir processamento duplicado enquanto uma resolução anterior ainda está em andamento.

### Persistência após aceitação

As respostas novas geradas pela etapa de IA podem ser mantidas em `pendentesIA`.

A persistência dessas respostas ocorre após a aceitação do envio, por meio de `persistirAposAceite`.

Isso separa a etapa de geração da etapa de armazenamento definitivo.

## Limitações e Observações

O mecanismo depende da estrutura disponibilizada pela API e das transformações implementadas para cada tipo.

Alguns pontos importantes:

- Nem todos os tipos possuem a mesma estrutura de resposta.
- Tipos não previstos podem exigir uma transformação específica.
- A transformação estrutural não garante que uma resposta esteja correta.
- Questões dissertativas dependem de uma etapa adicional de geração textual.
- Questões baseadas em imagens podem exigir interpretação visual.
- A existência de uma resposta no objeto final não garante sua aceitação ou pontuação.
- O token de autenticação precisa estar válido e ter autorização para consultar a atividade.
- O projeto deve manter os tokens e outros dados de autenticação fora do código-fonte e do repositório.

## Resumo Técnico

<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="#333" stroke-width="2"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>

</div>

O funcionamento do projeto pode ser resumido em uma ideia: uma única rotina de processamento, várias transformações especializadas e um único mapa de saída.

Em vez de implementar um fluxo completamente diferente para cada atividade, o código utiliza o tipo de cada questão para decidir como interpretar suas opções e construir sua resposta.

| Tipo | Origem utilizada na transformação | Formato de saída |
|------|------------------------------------|-------------------|
| single | Estrutura das alternativas | Objeto com índices e booleanos |
| fill-words | options.phrase, elementos select e seus value | Array de strings |
| true-false | Estrutura das afirmações | Objeto com índices e booleanos |
| text_ai | Cache ou geração por generateEssay(q) | Objeto com texto na chave "0" |
| order-sentences | options.sentences[].value | Array de strings |
| fill-letters | options.answer | Valor de resposta da questão |
| cloud | options.ids ou options.words | Estrutura de IDs ou palavras |
| Outros | Propriedades de options e seus campos answer | Objeto de respostas com fallback booleano |

O resultado é um objeto que reúne as respostas de toda a atividade, identificadas individualmente pelo ID de cada questão.

Essa abordagem permite que o mesmo mecanismo processe atividades com diferentes quantidades de questões e diferentes combinações de tipos, sem precisar conhecer previamente a composição de cada atividade.

<div align="center">

**Repositório privado**  
https://github.com/hackermoon1/sala-do-futuro-transformers

</div>
