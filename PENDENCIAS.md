# Pendências da origem

Os três pontos abaixo são ambiguidades de correção ou limites da conferência proposta. Nenhum bloqueou a execução dos gabaritos. As diferenças presentes nas duas bases de prática pertencem ao cenário didático.

## DEM-005 — Empates nas listas sem desempate expresso

As tarefas 01 a 05 não fixam um critério secundário. Para valores iguais, a ordem entre linhas pode variar com a forma de ordenação, principalmente quando um empate cruza o limite da seleção. A tarefa 06 fixa `venda_id` crescente no desempate. O guia de correção considera a diferença entre esses casos.

## DEM-007 — Arredondamento em empates de meio centavo

O enunciado solicita duas casas decimais sem fixar a regra exata de empate. Por exemplo, a venda `V00157` tem bruto de R$ 600,20 e taxa simulada exata de R$ 15,005. Em aritmética decimal, empates para o par arredondam esse valor para R$ 15,00, e empates para cima, para R$ 15,01.

O gabarito adota `.round(2)` do Pandas sobre os valores lidos do CSV, como no guia do aluno. Aceite uma convenção alternativa consistente e documentada, aplicada a cada componente antes dos demais cálculos. Nesse caso, confira líquido, deduções, filtro e total com a mesma convenção. As regras do dicionário para taxa dos recebíveis originais continuam sendo a referência para aquelas parcelas.

## DEM-011 — Cobertura da junção à esquerda

A tarefa 06 pede uma junção `left` para verificar se todas as chaves internas têm correspondência. A checagem responde exatamente a essa pergunta. Ela não revela linhas que existam apenas no arquivo externo. Uma comparação independente dos CSVs confirmou que os dois conjuntos de chaves coincidem nos dados atuais. O gabarito continua usando a junção pedida, e a rubrica avalia a cobertura das chaves internas.
