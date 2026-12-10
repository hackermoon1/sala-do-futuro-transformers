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

A API de consulta de gabaritos pode ser encontrada navegando em https://cmsp.ip.tv/. É possível consultar qualquer ID de atividade através dos modelos disponíveis, ou simplesmente trocando o ID da tarefa na URL.

Exemplo de requisição (com token redigido):

```bash
curl --url "https://edusp-api.ip.tv/tms/task/104015667?with_grid=true&with_genre=true&with_target=true&with_questions=true&with_categories=true&with_publications=true&with_assessed_skills=true&with_question_skills=true&with_question_categories=true" \
  -H "accept: application/json, text/plain, */*" \
  -H "accept-language: en-US,en;q=0.5" \
  -H "origin: https://cmsp.ip.tv" \
  -H "priority: u=1, i" \
  -H "sec-ch-ua: \"Brave\";v=\"159\", \"Not/A)Brand\";v=\"8\", \"Chromium\";v=\"159\"" \
  -H "sec-ch-ua-mobile: ?0" \
  -H "sec-ch-ua-platform: \"Windows\"" \
  -H "sec-fetch-dest: empty" \
  -H "sec-fetch-mode: cors" \
  -H "sec-fetch-site: same-site" \
  -H "sec-gpc: 1" \
  -H "user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36" \
  -H "x-api-key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...." \
  -H "x-dash-version: 1.1.1533"
```

O cabeçalho `x-api-key` contém um **TOKEN JWT do professor**. O exemplo acima mostra apenas o início do token para demonstração.

A requisição é do tipo `GET` e não possui corpo. Os dados da atividade são recebidos no corpo da resposta em JSON.

### Exemplo real de resposta da API

Abaixo um trecho real da resposta para a atividade `104015667` (estrutura completa é bem maior, com dezenas de publicações e questões):

```json
{
  "id": 104015667,
  "type": "model",
  "title": "Tarefa 10: Comparar documentos legais e normativos",
  "score": 60,
  "question_count": 12,
  "questions": [
    {
      "id": 484772145,
      "type": "info",
      "statement": "<h2>💡Introdução</h2>"
    },
    {
      "id": 484778800,
      "type": "single",
      "statement": "De acordo com o vídeo, qual é o principal objetivo do ECA?",
      "options": {
        "0": { "answer": false, "statement": "A) Substituir a Constituição..." },
        "1": { "answer": true, "statement": "B) Garantir os direitos previstos na Constituição..." },
        "2": { "answer": false, "statement": "C) Estabelecer regras apenas para as escolas..." },
        "3": { "answer": false, "statement": "D) Proibir que crianças e adolescentes trabalhem..." }
      }
    },
    {
      "id": 484780141,
      "type": "cloud",
      "statement": "Ordene as palavras para formar a frase que melhor define o que o ECA estabelece.",
      "options": {
        "ids": ["Estabelece", "os", "direitos", "e", "a", "proteção", "de", "crianças", "e", "adolescentes", "no", "Brasil."],
        "words": ["Brasil.", "a", "crianças", "e", "de", "Estabelece", "e", "proteção", "os", "direitos", "adolescentes", "no"]
      }
    }
  ]
}
```

A resposta completa contém todos os campos da atividade (categorias, publicações, questões com enunciados em HTML, etc.). O processo de transformação trabalha principalmente com o array `questions`.

### Autenticação e validade do token

O acesso à API depende de um token JWT válido de professor. O token possui validade de aproximadamente **24 horas** a partir do momento exato em que foi criado. Por exemplo, se o token foi gerado às 12:00 do dia 01, ele permanece válido até às 12:00 do dia 02.

Um JWT é composto por três partes separadas por pontos (Header.Payload.Signature). A validade efetiva deve ser verificada pela declaração `exp` no payload. Após a expiração, é necessário obter um novo token por meio do fluxo legítimo de autenticação.

O acesso deve permanecer restrito às atividades que a conta autenticada tem autorização para consultar. Tokens não devem ser armazenados diretamente no código ou publicados.

## Estrutura Geral da Transformação

Depois que a atividade é recebida, o processo percorre suas questões e identifica o tipo de cada uma.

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
| question_type | Tipo de questão identificado. |
| answer | Resposta convertida para o formato correspondente ao tipo. |

O campo `answer` não possui um formato único. Ele muda conforme o tipo da questão.

## Transformações por Tipo de Questão

---

### `single`

Questões do tipo `single` utilizam alternativas. A transformação produz um objeto com índices numéricos representados como strings e valores booleanos.

- `true`: alternativa marcada como resposta.
- `false`: alternativa não marcada.

**Exemplo de saída:**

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

---

### `fill-words`

Questões do tipo `fill-words` utilizam palavras ou expressões para preencher lacunas.

A transformação percorre `options.phrase`, seleciona os elementos cujo `type` é `select` e extrai o respectivo `value`. O resultado é um array de strings.

**Exemplo de saída:**

```json
{
  "512645255": {
    "question_id": 512645255,
    "question_type": "fill-words",
    "answer": ["ELES", "NÓS"]
  }
}
```

---

### `true-false`

Questões do tipo `true-false` são representadas por índices numéricos e valores booleanos. Cada índice corresponde a uma afirmação da questão.

**Exemplo de saída:**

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

---

### `text_ai`

Questões do tipo `text_ai` possuem uma resposta textual dissertativa.

**Importante:** as respostas de `text_ai` geralmente **não vêm do gabarito** fornecido pela API da EDUSP. Elas precisam ser geradas à parte com base no contexto fornecido pela questão dissertativa, utilizando um motor externo de IA.

Em alguns casos a pergunta dissertativa contém apenas uma imagem, que precisa ser interpretada primeiro (via modelo de visão ou etapa anterior de análise visual) para então gerar a resposta com base nela.

As questões dissertativas geralmente exigem respostas **diretas e que respondam exatamente o que foi perguntado**.

A resposta gerada está sujeita a revisão automatizada de IA, que pode ou não recusar a resposta se ela não atender aos critérios da atividade. Também pode haver revisão manual por um professor, que pode alterar a nota final da resposta do aluno.

Em casos específicos, a tarefa pode ser anulada de forma automática ou através de revisão se for mais clara a confirmação de automação.

A estrutura de saída utiliza um objeto com a chave `"0"`, cujo valor é o texto da resposta.

---

### `order-sentences`

Questões do tipo `order-sentences` trabalham com uma sequência de frases. A transformação percorre `options.sentences` e extrai o campo `value` de cada elemento, formando um array ordenado.

---

### `fill-letters`

Questões do tipo `fill-letters` utilizam a resposta associada à estrutura `options.answer`.

---

### `cloud`

Questões do tipo `cloud` podem apresentar os elementos em `options.ids` ou `options.words`. Utiliza-se `ids` quando disponível, caso contrário utiliza-se `words`.

---

### Tipos adicionais

Para outros formatos, percorre-se as propriedades de `options` e utiliza-se o campo `answer` de cada uma (com fallback para `false`).

## Exemplos Reais de Resultados Completos

### Exemplo 1

```json
{"512645254":{"question_id":512645254,"question_type":"single","answer":{"0":false,"1":true,"2":false,"3":false}},"512645255":{"question_id":512645255,"question_type":"fill-words","answer":["ELES","NÓS"]},"512645256":{"question_id":512645256,"question_type":"true-false","answer":{"0":false,"1":true,"2":false}}}
```

### Exemplo 2

```json
{"512477204":{"question_id":512477204,"question_type":"fill-words","answer":["irregularidade","bacias","doce","escassez","insegurança"]},"512477205":{"question_id":512477205,"question_type":"true-false","answer":{"0":false,"1":true,"2":true,"3":false}},"512477207":{"question_id":512477207,"question_type":"single","answer":{"0":false,"1":false,"2":false,"3":true}},"512477208":{"question_id":512477208,"question_type":"single","answer":{"0":false,"1":true,"2":false,"3":false}},"512477209":{"question_id":512477209,"question_type":"single","answer":{"0":true,"1":false,"2":false,"3":false}},"512477211":{"question_id":512477211,"question_type":"text_ai","answer":{"0":"as usinas binacionais fortalecem a cooperação regional pois nenhum estado assume o controle isolado da produção elétrica. a cada usina construída corresponde uma palavra oficial de acordo entre as nações envolvidas que dividem os custos financeiros e os lucros obtidos.\n\nessa dinâmica exige plena integração técnica e administrativa entre os governos parceiros. como expressão de síntese do modelo, a obra compartilhada elimina rivalidades históricas pelo uso de recursos hídricos comuns.\n\nem contrapartida, o comércio de gás natural gera disputas acirradas devido à forte dependência externa dos compradores. a bolívia controla as reservas fundamentais para abastecer as indústrias e as casas no brasil e na argentina, criando atritos constantes sobre preços e contratos."}}}
```

## Controle de Respostas e Conclusão do Processamento

O processo acompanha informações sobre o processamento, como a quantidade de questões processadas e se todas as respostas válidas foram encontradas.

Questões dos tipos `info` e `section` são filtradas, pois não representam questões que precisam receber uma resposta.

Também é feita verificação se uma resposta está vazia (null, texto vazio, array vazio, objeto com todos os valores false, etc.) antes de considerá-la válida.

## Limitações e Observações

- Nem todos os tipos possuem a mesma estrutura de resposta.
- Tipos não previstos podem exigir uma transformação específica.
- A transformação estrutural não garante que uma resposta esteja correta.
- Questões dissertativas dependem de geração textual externa e podem depender de interpretação de imagem.
- A existência de uma resposta no objeto final não garante sua aceitação ou pontuação.
- O token de autenticação precisa estar válido e ter autorização para consultar a atividade.

## Resumo Técnico

| Tipo | Origem utilizada na transformação | Formato de saída |
|------|------------------------------------|-------------------|
| single | Estrutura das alternativas | Objeto com índices e booleanos |
| fill-words | options.phrase (elementos select) | Array de strings |
| true-false | Estrutura das afirmações | Objeto com índices e booleanos |
| text_ai | Geração externa por IA (não vem do gabarito da API) | Objeto com texto na chave "0" |
| order-sentences | options.sentences[].value | Array de strings |
| fill-letters | options.answer | Valor de resposta da questão |
| cloud | options.ids ou options.words | Estrutura de IDs ou palavras |
| Outros | Propriedades de options e seus campos answer | Objeto de respostas com fallback booleano |

O resultado é um objeto que reúne as respostas de toda a atividade, identificadas individualmente pelo ID de cada questão.

Essa abordagem permite que o mesmo mecanismo processe atividades com diferentes quantidades de questões e diferentes combinações de tipos, sem precisar conhecer previamente a composição de cada atividade.
