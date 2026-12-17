# Pendências da origem

Estes são três pontos para combinar antes de corrigir. As diferenças nos dois arquivos de prática foram plantadas para as atividades.

## DEM-005 — Empates nas listas sem desempate expresso

Nas tarefas 01 a 05, a ordem de vendas com o mesmo valor pode mudar, inclusive quando um empate cai na última posição da lista. Na tarefa 06, quem tiver `venda_id` menor aparece primeiro no empate.

## DEM-007 — Arredondamento em empates de meio centavo

O enunciado pede duas casas decimais. A venda `V00157`, de R$ 600,20, tem uma taxa simulada de R$ 15,005 antes de arredondar. No empate para o par, fica R$ 15,00. No empate para cima, fica R$ 15,01.

O gabarito adota `.round(2)` do Pandas sobre os valores lidos do CSV, como no guia do aluno. Aceite uma convenção alternativa consistente e documentada, aplicada a cada componente antes dos demais cálculos. Nesse caso, confira líquido, deduções, filtro e total com a mesma convenção. As regras do dicionário para taxa dos recebíveis originais continuam sendo a referência para aquelas parcelas.

## DEM-011 — Cobertura da junção à esquerda

A tarefa 06 usa `left` para perguntar se cada grupo interno achou um par. A junção mantém as linhas internas e deixa de fora os grupos que só existam no arquivo externo. Nos CSVs atuais, os dois arquivos têm o mesmo conjunto de chaves. A correção pede a conferência dos grupos internos, como no enunciado.
