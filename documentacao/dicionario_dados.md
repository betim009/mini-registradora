# Dicionário de dados

Os arquivos são CSVs de texto em UTF-8, com vírgula entre campos. As datas seguem `YYYY-MM-DD` nas bases regulares. Valores em reais e porcentagens têm duas casas decimais e ponto decimal. As tabelas abaixo indicam o tipo esperado. O Pandas pode carregar datas como texto inicialmente. O CNPJ deve permanecer texto.

## `lojas.csv`

Cada linha representa um estabelecimento comercial. O campo `ativo` descreve o cadastro na data de referência. Lojas hoje inativas podem aparecer no histórico de vendas.

| Coluna | Tipo | Descrição | Exemplo | Possíveis valores | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `loja_id` | Texto | Identificador único da loja | `L001` | `L001` a `L100` | Chave em `vendas` e `recebiveis` |
| `nome_loja` | Texto | Nome comercial fictício | `Mercado Cedro Azul` | Nomes comerciais | — |
| `cnpj` | Texto | Identificador sintético com pontuação e dígito verificador inválido | `00.000.001/0001-37` | Formato `00.000.000/0000-00` | — |
| `cidade` | Texto | Município da loja | `Campinas` | Municípios dos estados presentes na base | — |
| `estado` | Texto | Sigla da unidade federativa | `SP` | `BA`, `ES`, `GO`, `MG`, `PE`, `PR`, `RJ`, `RS`, `SC`, `SP` | — |
| `segmento` | Texto | Ramo comercial | `Padaria` | `Supermercado`, `Farmácia`, `Restaurante`, `Padaria`, `Vestuário`, `Eletrônicos`, `Pet Shop`, `Livraria`, `Academia`, `Material de Construção` | — |
| `data_cadastro` | Data | Data de entrada no cadastro | `2023-08-17` | Datas anteriores a 2026 | — |
| `ativo` | Booleano | Situação atual da loja | `True` | `True` ou `False` | — |

## `credenciadoras.csv`

Cada linha representa uma credenciadora. A taxa `2.50` no CSV significa **2,50%**, ou seja, use `2.50 / 100` como proporção. Uma credenciadora inativa ainda pode constar no histórico.

| Coluna | Tipo | Descrição | Exemplo | Possíveis valores | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `credenciadora_id` | Texto | Identificador único da credenciadora | `C03` | `C01` a `C05` | Chave em `vendas`, `recebiveis` e `totais_credenciadoras` |
| `nome_credenciadora` | Texto | Nome da empresa fictícia | `Trama Fluxo` | Nomes de credenciadoras | — |
| `taxa_percentual` | Decimal | Percentual aplicado ao bruto de cada parcela | `2.50` | De `1.75` a `3.40` | Usado em `recebiveis.valor_taxa` |
| `prazo_recebimento` | Inteiro | Dias corridos até a previsão da primeira parcela | `14` | `2`, `7`, `14`, `21`, `30` | Usado em `recebiveis.data_prevista` |
| `ativo` | Booleano | Situação atual da credenciadora | `True` | `True` ou `False` | — |

## `vendas.csv`

Cada linha representa uma venda. O período cobre janeiro a junho de 2026. Para as demandas financeiras, a base de faturamento são as vendas com `status` igual a `Aprovada`.

| Coluna | Tipo | Descrição | Exemplo | Possíveis valores | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `venda_id` | Texto | Identificador único da venda | `V00001` | `V00001` a `V05000` | Chave em `recebiveis` e na amostra da DEM-009 |
| `loja_id` | Texto | Loja que realizou a venda | `L015` | Identificadores de loja cadastrados | Referência a `lojas.loja_id` |
| `credenciadora_id` | Texto | Credenciadora que processou a venda | `C02` | Identificadores de credenciadora cadastrados | Referência a `credenciadoras.credenciadora_id` |
| `data_venda` | Data | Dia em que a venda foi registrada | `2026-03-15` | De `2026-01-01` a `2026-06-30` | Forma a chave de agrupamento com `credenciadora_id` no resumo externo |
| `valor_bruto` | Decimal | Valor integral em reais | `159.90` | De `5.00` a `15000.00` | Soma dos brutos das parcelas para vendas aprovadas |
| `quantidade_parcelas` | Inteiro | Quantidade de partes do pagamento | `3` | Uma no débito e de uma a 12 no crédito | Define quantos recebíveis cada venda aprovada gera |
| `bandeira` | Texto | Bandeira do cartão | `Elo` | `Visa`, `Mastercard`, `Elo`, `Hipercard`, `American Express` | — |
| `modalidade` | Texto | Forma de pagamento com cartão | `Crédito` | `Crédito`, `Débito` | — |
| `status` | Texto | Situação da venda | `Aprovada` | `Aprovada`, `Cancelada`, `Estornada`, `Pendente` | Somente `Aprovada` gera recebíveis e entra no resumo externo |

## `recebiveis.csv`

Cada linha é uma parcela de uma venda aprovada. A data de referência do retrato financeiro é **31 de agosto de 2026** (`2026-08-31`).

| Coluna | Tipo | Descrição | Exemplo | Possíveis valores | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `recebivel_id` | Texto | Identificador único da parcela a receber | `R000001` | Identificador com prefixo `R` | Chave do arquivo |
| `venda_id` | Texto | Venda aprovada de origem | `V00001` | Identificadores de vendas aprovadas | Referência a `vendas.venda_id` |
| `loja_id` | Texto | Loja da venda | `L015` | Identificadores de loja cadastrados | Referência a `lojas.loja_id`, igual à loja da venda |
| `credenciadora_id` | Texto | Credenciadora da venda | `C02` | Identificadores de credenciadora cadastrados | Referência a `credenciadoras.credenciadora_id`, igual à credenciadora da venda |
| `numero_parcela` | Inteiro | Posição da parcela dentro da venda | `2` | De um até `quantidade_parcelas` da venda | A combinação com `venda_id` é única |
| `data_prevista` | Data | Dia previsto para liquidação | `2026-10-05` | Data da venda somada ao prazo inicial e ao intervalo das parcelas | Derivada de `vendas.data_venda` e `credenciadoras.prazo_recebimento` |
| `valor_bruto` | Decimal | Parte do bruto da venda em reais | `100.00` | Positivo, com duas casas decimais | A soma por `venda_id` equivale a `vendas.valor_bruto` |
| `valor_taxa` | Decimal | Tarifa cobrada sobre o bruto da parcela | `2.50` | De zero até o bruto da parcela | Calculado com `credenciadoras.taxa_percentual` |
| `valor_liquido` | Decimal | Bruto da parcela menos a tarifa | `97.50` | De zero até o bruto da parcela | Base para os saldos disponível e bloqueado |
| `valor_bloqueado` | Decimal | Parte do líquido retida | `20.00` | De zero até o líquido, zero se liquidado | Depende do status do recebível |
| `valor_disponivel` | Decimal | Parte do líquido disponível no retrato financeiro | `77.50` | De zero até o líquido, zero se liquidado | Líquido menos bloqueado para parcelas em aberto |
| `status` | Texto | Situação do recebível na data de referência | `Parcialmente bloqueado` | `Disponível`, `Bloqueado`, `Parcialmente bloqueado`, `Liquidado` | Determina os saldos em aberto em conjunto com a data prevista |

### Regras do cenário

- Veja `prazo_recebimento` para a primeira parcela. As parcelas seguintes vencem a cada 30 dias corridos, contados a partir da primeira previsão.
- O bruto é dividido em centavos inteiros. Quando há sobra, as primeiras parcelas recebem um centavo a mais, uma por vez, até distribuir a sobra.
- A taxa é calculada sobre o bruto de cada parcela. Cada taxa é arredondada ao centavo mais próximo e os empates de meio centavo sobem. Arredondar uma taxa única no valor original da venda pode produzir um total de taxas diferente.
- Na data de referência, parcelas com previsão até esse dia, inclusive, têm status `Liquidado` e saldo bloqueado e disponível zerados.
- Com data futura, `Disponível` tem bloqueio zero, `Bloqueado` tem todo o líquido retido e `Parcialmente bloqueado` tem parte do líquido retida. Em todos esses casos, `valor_disponivel` é o líquido menos o bloqueado.
- A geração usou semente fixa `20260312`. Essas regras são uma simplificação para os exercícios da RegistroPay.

## `vendas_inconsistentes.csv`

Amostra modificada para a DEM-009. Cada `venda_id` veio de `vendas.csv`. Há células vazias, cópias repetidas, datas inválidas, valores brutos negativos e débitos com parcelamento incompatível. Identificadores de lojas e credenciadoras seguem válidos.

| Coluna | Tipo esperado | Descrição | Exemplo | Possíveis valores na amostra | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `venda_id` | Texto | Identificador original, com possíveis repetições | `V00180` | Identificadores de `vendas` | Referência a `vendas.venda_id` |
| `loja_id` | Texto | Loja da venda original | `L008` | Identificadores de loja cadastrados | Referência a `lojas.loja_id` |
| `credenciadora_id` | Texto | Credenciadora da venda original | `C05` | Identificadores de credenciadora cadastrados | Referência a `credenciadoras.credenciadora_id` |
| `data_venda` | Data | Data informada na linha | `2026-02-15` | Data válida ou conteúdo inválido | Corresponde à data original nas linhas sem erro de data |
| `valor_bruto` | Decimal | Valor integral informado em reais | `90.00` | Positivo, negativo ou vazio | Corresponde ao bruto original nas linhas sem erro de valor |
| `quantidade_parcelas` | Inteiro | Parcelamento informado | `1` | Inteiros de um a 12, incluindo débitos com mais de uma parcela | Corresponde ao original nas linhas sem erro de modalidade e parcelas |
| `bandeira` | Texto | Bandeira do cartão | `Visa` | Mesmas opções de `vendas.csv` | — |
| `modalidade` | Texto | Modalidade informada | `Débito` | `Crédito`, `Débito` | Pode aparecer em combinação incompatível com `quantidade_parcelas` |
| `status` | Texto | Situação informada | `Aprovada` | Mesmas opções de `vendas.csv` ou vazio | — |

## `totais_credenciadoras.csv`

Resumo externo simulado para a DEM-011. Cada linha reúne vendas aprovadas de um dia e de uma credenciadora. `data_venda` e `credenciadora_id` formam uma chave única quando usadas juntas. Alguns valores foram alterados intencionalmente para a conciliação.

| Coluna | Tipo | Descrição | Exemplo | Possíveis valores | Relacionamento |
| --- | --- | --- | --- | --- | --- |
| `data_venda` | Data | Dia das vendas resumidas | `2026-04-10` | Dias com ao menos uma venda aprovada | Parte da chave de agrupamento de `vendas` |
| `credenciadora_id` | Texto | Credenciadora responsável pelo resumo | `C04` | Identificadores de credenciadora cadastrados | Referência a `credenciadoras.credenciadora_id` e parte da chave de agrupamento de `vendas` |
| `quantidade_vendas` | Inteiro | Quantidade externa de vendas aprovadas | `7` | Inteiros positivos, com diferenças intencionais em alguns grupos | Comparável à contagem de vendas aprovadas no grupo |
| `valor_total` | Decimal | Total externo de valores brutos em reais | `1465.80` | Positivo, com diferenças intencionais em alguns grupos | Comparável à soma de `vendas.valor_bruto` das aprovadas no grupo |

## Relacionamentos entre arquivos

Linhas pontilhadas destacam a origem da amostra ou a associação com um resumo agrupado.

```mermaid
erDiagram
    LOJAS ||--o{ VENDAS : realiza
    CREDENCIADORAS ||--o{ VENDAS : processa
    VENDAS ||--o{ RECEBIVEIS : gera
    LOJAS ||--o{ RECEBIVEIS : recebe
    CREDENCIADORAS ||--o{ RECEBIVEIS : registra
    VENDAS ||..o{ VENDAS_INCONSISTENTES : origina
    CREDENCIADORAS ||--o{ TOTAIS_CREDENCIADORAS : informa
    TOTAIS_CREDENCIADORAS o|..|{ VENDAS : agrupa_aprovadas
```
