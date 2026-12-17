# Mini Registradora | Ambiente do professor

Use este painel para planejar a aula, consultar os gabaritos executados e corrigir as entregas da RegistroPay. Mantenha esta pasta no seu ambiente privado. O material compartilhado com o aluno vem da pasta irmã `mini-registradora`.

Esta pasta é a área de trabalho da branch local `professor`. A pasta `mini-registradora` usa a `main` para o aluno. Mantenha a branch `professor` local para preservar o acesso exclusivo aos gabaritos.

## Painel de aulas

| Demanda | Assunto | Aula | Gabarito | Correção |
| --- | --- | --- | --- | --- |
| DEM-001 | Conhecendo os dados | [Roteiro](aulas/DEM-001.md) | [Notebook](gabaritos/DEM-001.ipynb) | [Rubrica](correcoes/DEM-001.md) |
| DEM-002 | Seleção de informações | [Roteiro](aulas/DEM-002.md) | [Notebook](gabaritos/DEM-002.ipynb) | [Rubrica](correcoes/DEM-002.md) |
| DEM-003 | Filtros simples | [Roteiro](aulas/DEM-003.md) | [Notebook](gabaritos/DEM-003.ipynb) | [Rubrica](correcoes/DEM-003.md) |
| DEM-004 | Filtros combinados | [Roteiro](aulas/DEM-004.md) | [Notebook](gabaritos/DEM-004.ipynb) | [Rubrica](correcoes/DEM-004.md) |
| DEM-005 | Ordenação e classificação | [Roteiro](aulas/DEM-005.md) | [Notebook](gabaritos/DEM-005.ipynb) | [Rubrica](correcoes/DEM-005.md) |
| DEM-006 | Estatísticas básicas | [Roteiro](aulas/DEM-006.md) | [Notebook](gabaritos/DEM-006.ipynb) | [Rubrica](correcoes/DEM-006.md) |
| DEM-007 | Criação de colunas | [Roteiro](aulas/DEM-007.md) | [Notebook](gabaritos/DEM-007.ipynb) | [Rubrica](correcoes/DEM-007.md) |
| DEM-008 | Agrupamento de dados | [Roteiro](aulas/DEM-008.md) | [Notebook](gabaritos/DEM-008.ipynb) | [Rubrica](correcoes/DEM-008.md) |
| DEM-009 | Qualidade de dados | [Roteiro](aulas/DEM-009.md) | [Notebook](gabaritos/DEM-009.ipynb) | [Rubrica](correcoes/DEM-009.md) |
| DEM-010 | Relacionamento entre arquivos | [Roteiro](aulas/DEM-010.md) | [Notebook](gabaritos/DEM-010.ipynb) | [Rubrica](correcoes/DEM-010.md) |
| DEM-011 | Conciliação financeira | [Roteiro](aulas/DEM-011.md) | [Notebook](gabaritos/DEM-011.ipynb) | [Rubrica](correcoes/DEM-011.md) |
| DEM-012 | Relatório gerencial | [Roteiro](aulas/DEM-012.md) | [Notebook](gabaritos/DEM-012.ipynb) | [Rubrica](correcoes/DEM-012.md) |

## Como usar o material

1. Siga a sequência DEM-001 a DEM-012. Antes de cada encontro, abra o roteiro e teste o exemplo de sala. Cada roteiro propõe uma aula de cerca de 60 minutos, com possibilidade de dividir as demandas mais densas.
2. Durante a aula, use os exemplos do roteiro para apresentar o conceito. Reserve a demanda original para o aluno e use a seção **Como ajudar sem entregar a resposta** se ele precisar de apoio.
3. Consulte o notebook do professor para conferir o raciocínio, a saída e os erros comuns. Use a rubrica junto à entrega para verificar os valores e aceitar outras soluções equivalentes.
4. Registre a nota, as dificuldades e a evidência de aprendizagem em [Acompanhamento](acompanhamento.md). Consulte [Pendências da origem](PENDENCIAS.md) para os pontos que pedem um critério combinado.

Os exemplos e os exercícios de fixação ficam nos roteiros. Os gabaritos reproduzem as 98 tarefas originais na mesma ordem e usam os seis CSVs copiados da base do aluno.

## Mapa de evolução das competências

| Etapa | Demandas | Evidência observável |
| --- | --- | --- |
| Primeiras consultas | 001–002 | Importa dados, reconhece variáveis e tipos, seleciona colunas e identifica posições. |
| Lógica e preparação | 003–005 | Traduz uma regra em operadores e filtros, aplica desempates e explica o ranking. |
| Análise e transformação | 006–008 | Interpreta estatísticas, cria colunas calculadas e agrupa pela chave adequada. |
| Qualidade e relacionamento | 009–010 | Identifica problemas de dados, comprova a limpeza e explica o resultado de uma junção. |
| Conciliação e relatório | 011–012 | Compara fontes na mesma granularidade, explica diferenças e entrega um relatório reproduzível. |
| Competências transversais | 001–012 | Interpreta a demanda, usa Git e PRs, explica a abordagem e resolve problemas com autonomia crescente. |

## Executar os gabaritos

Na pasta `mini-registradora-professor`, use Python 3.12 e o ambiente virtual `.venv`. O ambiente local já está preparado no Windows. Para criar um ambiente novo nesse sistema, execute:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

No macOS, os comandos equivalentes são:

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Para abrir o Jupyter no navegador, use `.\.venv\Scripts\python.exe -m notebook` no PowerShell ou `./.venv/bin/python -m notebook` no macOS. No VS Code ou Cursor, abra a pasta do professor, escolha o interpretador de `.venv` e use a mesma opção em **Select Kernel**.

Os caminhos dos notebooks funcionam da raiz ou de `gabaritos/`. Os gabaritos já incluem os resultados. Para refazer a execução, reinicie o kernel e execute todas as células em ordem. A última tarefa da DEM-012 atualiza cinco CSVs em `resultados/`.

## Avaliação e revisão de Pull Requests

- Confira as quantidades, os valores, as colunas e os filtros descritos na rubrica. Cada demanda soma 10 pontos. Para crédito parcial, registre qual requisito da tarefa foi atendido e use a pontuação dela como limite.
- Considere equivalente o código que preserva o universo analisado, a granularidade e o resultado. Quando a demanda pede explicitamente um método, avalie seu uso como parte da atividade.
- Reinicie o kernel da entrega e rode o notebook em ordem. Confira se a branch contém somente os arquivos necessários e se os CSVs de origem foram preservados.
- Na revisão do PR, cite a tarefa, descreva o comportamento observado e indique uma forma de conferir a correção. Peça o ajuste na mesma branch. Após a nova execução e a conferência, atualize a nota e o status no acompanhamento.
- Nos cálculos financeiros, confira filtros, casas decimais e a direção das diferenças. A DEM-007 usa a convenção de arredondamento descrita em [Pendências da origem](PENDENCIAS.md#dem-007--arredondamento-em-empates-de-meio-centavo).

[Planejamento e validações](PLANS.md)
