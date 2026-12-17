# Guia de consulta do Pandas

Os exemplos usam dados de uma papelaria. As seções podem ser consultadas na ordem das demandas. Nos exemplos com `produtos`, execute primeiro o bloco de preparação.

## Índice

- **Básico** · [Fundamentos de Python](#fundamentos-de-python) · [Leitura e inspeção](#leitura-e-inspeção) · [Seleção e posições](#seleção-e-posições) · [Filtros simples](#filtros-simples) · [Filtros combinados](#filtros-combinados)
- **Intermediário** · [Ordenação e ranking](#ordenação-e-ranking) · [Estatísticas básicas](#estatísticas-básicas) · [Criação de colunas](#criação-de-colunas) · [Agrupamento de dados](#agrupamento-de-dados) · [Qualidade de dados](#qualidade-de-dados) · [Relacionamento entre tabelas](#relacionamento-entre-tabelas)
- **Avançado** · [Comparação e exportação](#comparação-e-exportação)

## Fundamentos de Python

Uma **variável** é um nome que você atribui a um valor com `=`. Uma **string** é um texto delimitado por aspas. Números inteiros são escritos como `3`. Para um número decimal, use ponto em Python, como `7.50`. Os valores booleanos `True` e `False` representam verdadeiro e falso. Uma **lista** guarda valores em ordem dentro de colchetes.

```python
produto = "Lápis"
quantidade = 3
preco_unitario = 2.50
em_estoque = True
categorias = ["Escrita", "Papel"]
```

| Recurso | Exemplo | Resultado ou leitura |
| --- | --- | --- |
| Sintaxe de função | `print(produto)` | Chama `print()` para mostrar o texto `Lápis`. |
| Sintaxe de método | `produto.upper()` | Chama um método do texto e devolve `LÁPIS`. |
| Atributo | `produtos.shape` | Lê uma característica da tabela. Atributos são acessados sem parênteses. |
| Índice e posição de lista | `categorias[0]` | A primeira posição começa em zero e contém `Escrita`. |
| Parênteses em operações | `(2 + 3) * 4` | A operação dentro dos parênteses acontece primeiro. O resultado é `20`. |
| Colchetes em tabelas | `produtos["preco"]` | Seleciona a coluna `preco`. |
| Importação e apelido | `import pandas as pd` | Permite chamar funções da biblioteca pelo nome curto `pd`. |

Os operadores matemáticos `+`, `-`, `*` e `/` fazem adição, subtração, multiplicação e divisão. Por exemplo, `quantidade * preco_unitario` resulta em `7.5`. Em uma coluna numérica, aplicar `*` a um número multiplica cada linha pelo mesmo número.

Os operadores relacionais comparam valores. `==` compara igualdade, `!=` compara diferença, `>` e `<` comparam maior e menor, e `>=` e `<=` incluem igualdade. `quantidade >= 3` retorna `True`. Aplicada a uma coluna, uma comparação gera um booleano por linha.

## Leitura e inspeção

`pd.DataFrame()` cria uma tabela. No exemplo, cada nome antes de `:` identifica uma coluna, e a lista correspondente guarda os dados em ordem. Cada linha reúne as posições equivalentes de todas as listas.

```python
import pandas as pd

produtos = pd.DataFrame({
    "produto": ["Lápis", "Caneta", "Caderno", "Bloco", "Pasta"],
    "categoria": ["Escrita", "Escrita", "Papel", "Papel", "Organização"],
    "preco": [2.50, 4.00, 12.00, 4.00, 9.50],
    "quantidade": [3, 12, 5, 0, 7],
    "disponivel": [True, True, True, False, True],
})
```

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `pd.read_csv()` | Lê um CSV com `pd.read_csv(caminho)` | `pd.read_csv("papelaria.csv")` | Se o arquivo existir no caminho informado, devolve um DataFrame cujos nomes de coluna vêm do cabeçalho. Use `dtype={"codigo": "string"}` para preservar zeros iniciais em códigos de texto. |
| Nome do DataFrame | Exibe uma tabela ao escrever seu nome como última expressão da célula | `produtos` | O notebook mostra a tabela. Para arquivos grandes, a visualização pode omitir algumas linhas. |
| `head()` | Mostra as primeiras linhas com `tabela.head(n)` | `produtos.head(2)` | Mostra Lápis e Caneta. Sem `n`, mostra até cinco linhas. |
| `tail()` | Mostra as últimas linhas com `tabela.tail(n)` | `produtos.tail(2)` | Mostra Bloco e Pasta. Sem `n`, mostra até cinco linhas. |
| `shape` | Lê as dimensões com `tabela.shape` | `produtos.shape` | Devolve `(5, 5)` na ordem linhas, colunas. `produtos.shape[0]` pega apenas a contagem de linhas. |
| `columns` | Lê os nomes das colunas com `tabela.columns` | `produtos.columns` | Devolve os rótulos das colunas na ordem da tabela. |
| `dtypes` | Lê o tipo de cada coluna com `tabela.dtypes` | `produtos.dtypes` | Mostra tipos como `int64` para inteiros, `float64` para decimais, `bool` para booleanos e `object` ou `string` para texto. |

## Seleção e posições

Em um DataFrame, o **índice** guarda os rótulos das linhas. Um índice inicial costuma começar em zero. Após filtrar ou ordenar, os rótulos originais podem continuar na tabela. `iloc` usa posições na ordem atual e `loc` usa rótulos.

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| Seleção de uma coluna | `tabela["coluna"]` devolve uma Series | `produtos["produto"]` | Mostra todos os nomes em uma única coluna. |
| Seleção de várias colunas | `tabela[["coluna_a", "coluna_b"]]` devolve um DataFrame | `produtos[["produto", "preco"]]` | Mostra somente os nomes e os preços, nessa ordem. O par de colchetes interno forma a lista de colunas. |
| `unique()` | Lista valores distintos com `serie.unique()` | `produtos["categoria"].unique()` | Apresenta Escrita, Papel e Organização na ordem em que aparecem. |
| `nunique()` | Conta diferentes valores preenchidos com `serie.nunique()` | `produtos["categoria"].nunique()` | Devolve `3`, pois há três categorias distintas. |
| `iloc` | Seleciona por posição com `tabela.iloc[posicao]` | `produtos.iloc[0]` | Mostra a linha de Lápis, na primeira posição. `produtos.iloc[1:4]` pega as posições 1, 2 e 3. O limite final 4 fica de fora. |
| `index` e `loc` | Lê rótulos com `tabela.index` e seleciona por rótulo com `tabela.loc[rotulos]` | `produtos.loc[[4, 0]]` | Mostra Pasta e Lápis nessa ordem. Você pode usar os rótulos de `outra_tabela.index` para selecionar linhas correspondentes de uma tabela ou série de origem. |

## Filtros simples

Uma **máscara booleana** é uma sequência de `True` e `False`. O Pandas avalia a condição para cada linha. Use a máscara entre colchetes para obter as linhas com `True`.

```python
mascara = produtos["preco"] <= 4
produtos[mascara]
```

O resultado contém Lápis, Caneta e Bloco. Outras comparações possíveis são `produtos["categoria"] == "Papel"`, `produtos["categoria"] != "Escrita"`, `produtos["preco"] > 5`, `produtos["preco"] < 4` e `produtos["quantidade"] >= 5`. Quando a coluna já contém booleanos, `produtos[produtos["disponivel"]]` usa essa coluna diretamente como máscara.

## Filtros combinados

Coloque cada comparação entre parênteses ao combinar condições em colunas.

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `&` | Exige as duas condições com `(condicao_a) & (condicao_b)` | `(produtos["categoria"] == "Papel") & (produtos["preco"] >= 10)` | Só Caderno atende às duas condições. |
| `\|` | Aceita pelo menos uma condição com `(condicao_a) \| (condicao_b)` | `(produtos["preco"] < 3) \| (produtos["preco"] > 10)` | Seleciona Lápis e Caderno quando usada como máscara. |
| `~` | Inverte uma máscara com `~mascara` | `produtos[~produtos["disponivel"]]` | Mostra Bloco, que tem `disponivel` igual a `False`. |
| `isin()` | Testa se os valores pertencem a uma lista com `serie.isin(lista)` | `produtos["categoria"].isin(["Papel", "Organização"])` | A máscara tem `True` para Caderno, Bloco e Pasta. Pode ser invertida com `~`. |
| `between()` | Testa uma faixa com `serie.between(inicio, fim)` | `produtos["preco"].between(4, 10)` | A máscara tem `True` para valores de 4 a 10. Os dois limites entram por padrão. |

Para aceitar os produtos de Papel ou de Organização, mas exigir disponibilidade, agrupe primeiro a alternativa:

```python
papel = produtos["categoria"] == "Papel"
organizacao = produtos["categoria"] == "Organização"
produtos[(papel | organizacao) & produtos["disponivel"]]
```

O resultado contém Caderno e Pasta.

## Ordenação e ranking

| Método | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `sort_values()` | Ordena linhas por uma ou mais colunas com `tabela.sort_values(colunas, ascending=ordem)` | `produtos.sort_values(["categoria", "preco"], ascending=[True, False])` | Ordena categorias em ordem crescente. Dentro de cada categoria, mostra os preços do maior para o menor. Para uma coluna, use seu nome e escolha `True` ou `False`. |
| `nlargest()` | Seleciona os maiores valores com `tabela.nlargest(n, "coluna")` | `produtos.nlargest(2, "preco")` | Mostra Caderno e Pasta, os dois produtos mais caros. |
| `nsmallest()` | Seleciona os menores valores com `tabela.nsmallest(n, "coluna")` | `produtos.nsmallest(2, "quantidade")` | Mostra Bloco e Lápis, os dois menores estoques. |
| `rank()` | Atribui posições com `serie.rank(method="dense", ascending=False)` | `produtos["preco"].rank(method="dense", ascending=False)` | O preço mais alto recebe posição 1. Caneta e Bloco compartilham posição, pois têm o mesmo preço. No ranking denso, a posição seguinte é consecutiva. |

## Estatísticas básicas

Use os métodos em uma coluna por vez para entender valores numéricos e contar registros preenchidos.

| Método | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `sum()` | Soma os valores com `serie.sum()` | `produtos["quantidade"].sum()` | Devolve `27`, o total de unidades. |
| `mean()` | Calcula a média com `serie.mean()` | `produtos["quantidade"].mean()` | Devolve `5.4` unidades por produto. |
| `median()` | Calcula a mediana com `serie.median()` | `produtos["quantidade"].median()` | Devolve `5`, posição central dos valores ordenados. Com quantidade par de elementos, usa a média dos dois centrais. |
| `max()` | Obtém o maior valor com `serie.max()` | `produtos["quantidade"].max()` | Devolve `12`. |
| `min()` | Obtém o menor valor com `serie.min()` | `produtos["quantidade"].min()` | Devolve `0`. |
| `count()` | Conta valores preenchidos com `serie.count()` | `produtos["produto"].count()` | Devolve `5`. Valores ausentes são ignorados. |
| `describe()` | Resume uma coluna com `serie.describe()` | `produtos["quantidade"].describe()` | Mostra `count`, `mean`, `std` (dispersão), `min`, `max` e os quartis, que marcam posições da distribuição ordenada. O quartil `50%` é a mediana. |

## Criação de colunas

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `copy()` | Prepara uma cópia de trabalho com `tabela.copy()` | `estoque = produtos.copy()` | Permite acrescentar colunas a `estoque` e preservar `produtos`. |
| Atribuição de coluna | Cria ou atualiza uma coluna com `tabela["nova"] = expressao` | `estoque["valor_estoque"] = estoque["preco"] * estoque["quantidade"]` | Cada linha ganha o valor de seu estoque. Lápis tem `7.50` em estoque. |
| `round()` | Arredonda números com `serie.round(casas)` | `(estoque["valor_estoque"] / 3).round(2)` | Devolve uma série arredondada para dois decimais. Para guardar o resultado, atribua a série a uma variável ou coluna. |

Para transformar `12%` em proporção, use `12 / 100`. Você pode multiplicar cada número de uma coluna por essa proporção. O arredondamento altera o valor calculado. A configuração de exibição ou exportação controla quantas casas aparecem no texto.

## Agrupamento de dados

Agrupar é reunir linhas que têm algo em comum e calcular um resumo para cada grupo. Antes de escolher um método como `sum()`, selecione a coluna cujos valores devem ser agregados.

| Método | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `groupby()` com `sum()` | Soma por categoria com `tabela.groupby("chave")["coluna"].sum()` | `produtos.groupby("categoria")["quantidade"].sum()` | Devolve o total em unidades de cada categoria. Escrita soma `15`. |
| `groupby()` com `mean()` | Calcula médias por grupo com `tabela.groupby("chave")["coluna"].mean()` | `produtos.groupby("categoria")["preco"].mean()` | Devolve o preço médio de cada categoria. Papel tem média de `8.0`. |
| `groupby()` com `count()` | Conta registros preenchidos por grupo com `tabela.groupby("chave")["coluna"].count()` | `produtos.groupby("categoria")["produto"].count()` | Devolve a quantidade de produtos em cada categoria. |
| `agg()` | Calcula várias medidas com `grupo.agg(nome=("coluna", "operacao"))` | `produtos.groupby("categoria").agg(itens=("produto", "count"), preco_medio=("preco", "mean"))` | Devolve uma tabela com uma linha por categoria e as colunas `itens` e `preco_medio`. |
| `reset_index()` | Transforma as chaves do índice em colunas com `resumo.reset_index()` | `produtos.groupby("categoria")["quantidade"].sum().reset_index(name="total")` | A série agrupada vira uma tabela com as colunas `categoria` e `total`. Use `name` para nomear a coluna da agregação quando o resultado agrupado for uma série. |

Para agrupar por duas colunas, passe uma lista a `groupby()`.

```python
produtos.groupby(["categoria", "disponivel"])["quantidade"].sum().reset_index(name="unidades")
```

O resultado tem uma linha por combinação de categoria e disponibilidade. A categoria Papel, por exemplo, aparece em dois grupos nesse conjunto.

## Qualidade de dados

`None` é um valor vazio em Python. O Pandas também pode representar ausências numéricas como `NaN` e datas ausentes como `NaT`. Inspecione a tabela antes de decidir se uma linha será mantida, corrigida ou descartada segundo a regra da demanda.

```python
inventario = pd.DataFrame({
    "item": ["Lápis", "Lápis", "Caderno", "Pasta", "Cola"],
    "unidades": [3, 3, None, -2, 8],
    "data_contagem": ["2025-06-01", "2025-06-01", "2025-06-02", "2025-02-30", "2025-06-03"],
})
```

| Método | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `isna()` | Marca ausências com `tabela.isna()` ou `serie.isna()` | `inventario.isna().sum()` | A máscara de ausências tem `True` onde falta um valor. Ao somar a máscara por coluna, cada `True` conta como 1. |
| `duplicated()` | Marca cópias repetidas com `tabela.duplicated()` | `inventario[inventario.duplicated()]` | Mostra a segunda linha de Lápis. O método compara a linha inteira e mantém a primeira ocorrência fora da máscara por padrão. |
| `drop_duplicates()` | Remove cópias repetidas com `tabela.drop_duplicates()` | `inventario.drop_duplicates()` | Devolve uma tabela com apenas uma linha de Lápis. |
| `pd.to_datetime()` | Interpreta datas com `pd.to_datetime(serie, format=padrao, errors="coerce")` | `pd.to_datetime(inventario["data_contagem"], format="%Y-%m-%d", errors="coerce")` | Converte o texto para data. `errors="coerce"` troca a data inválida de 30 de fevereiro por `NaT`. Use `isna()` para localizar a linha. |
| `dropna()` | Descarta linhas com ausências em campos selecionados com `tabela.dropna(subset=colunas)` | `inventario.dropna(subset=["unidades"])` | Devolve a tabela sem a linha de Caderno, cuja quantidade está vazia. |

Comparações também ajudam a revisar o conteúdo. Por exemplo, `inventario[inventario["unidades"] < 0]` localiza Pasta. Para aplicar várias regras de qualidade, combine máscaras ou faça a limpeza em etapas e confira o resultado final.

## Relacionamento entre tabelas

Use uma **chave** para identificar o par correto de registros. Se a chave do cadastro deveria ser única, use `duplicated()` para conferi-la. Quando o mesmo identificador aparece várias vezes nas duas tabelas, uma junção pode multiplicar linhas.

```python
emprestimos = pd.DataFrame({"livro_id": [1, 1, 2, 3], "dias": [7, 14, 10, 3]})
catalogo = pd.DataFrame({"livro_id": [1, 2], "titulo": ["Contos", "Atlas"]})
```

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `merge()` com `inner` | Junta apenas linhas com chave presente nas duas tabelas com `esquerda.merge(direita, on="chave", how="inner")` | `emprestimos.merge(catalogo, on="livro_id", how="inner")` | Devolve os três empréstimos dos livros 1 e 2, incluindo seus títulos. |
| `merge()` com `left` | Mantém todas as linhas da tabela esquerda com `esquerda.merge(direita, on="chave", how="left")` | `emprestimos.merge(catalogo, on="livro_id", how="left")` | Mantém os quatro empréstimos. Para o livro 3, `titulo` fica ausente. |
| `indicator=True` | Adiciona uma coluna indicando a origem da linha | `emprestimos.merge(catalogo, on="livro_id", how="left", indicator=True)` | `_merge` contém `both` para as linhas com correspondência e `left_only` para o empréstimo do livro 3. |
| `on` com lista | Usa várias colunas na mesma junção com `esquerda.merge(direita, on=["a", "b"])` | `locacoes.merge(tarifas, on=["loja", "tipo"], how="left")` | Se existirem essas duas tabelas, a tarifa será associada somente quando loja e tipo coincidirem. |

## Comparação e exportação

Uma conferência entre duas fontes começa pela associação de chaves e pela escolha do sentido da subtração. Neste exemplo, positivo significa que o estoque contado excede o esperado. Negativo significa que a contagem ficou abaixo do esperado.

```python
conferencia = pd.DataFrame({"item": ["Caneta", "Pasta"], "contado": [10, 7], "esperado": [10, 6]})
conferencia["diferenca"] = conferencia["contado"] - conferencia["esperado"]
conferencia[conferencia["diferenca"] != 0]
```

Pasta aparece com diferença `1`. Para conferir totais de entradas monetárias dadas em centavos e lidas como `float`, use `.round(2)` na diferença antes de comparar com zero. Isso descarta resíduos de representação menores que um centavo. Antes de calcular, confira se as chaves têm correspondência para poder interpretar as ausências.

| Recurso | Finalidade e sintaxe | Exemplo | Como ler o resultado |
| --- | --- | --- | --- |
| `pd.DataFrame()` com uma linha | Reúne indicadores nomeados em um dicionário cujos valores são listas | `pd.DataFrame({"unidades": [27], "itens": [5]})` | Cria uma linha com duas colunas, pronta para exibir ou exportar. |
| `to_csv()` | Grava uma tabela com `tabela.to_csv(caminho, index=False, float_format="%.2f")` | `produtos.to_csv("papelaria.csv", index=False, float_format="%.2f")` | Grava as colunas sem o índice. Os valores decimais são escritos com duas casas. O formato padrão usa vírgula entre campos e UTF-8. |

Ao passar uma pasta no caminho de exportação, verifique se ela existe. Para voltar aos CSVs originais ou usar a pasta de entrega, consulte [diretório de execução](configuracao.md#diretório-de-execução).
