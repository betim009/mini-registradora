# Mini Registradora | Ambiente do professor

Use este painel para preparar a aula, abrir as respostas executadas e corrigir as atividades da RegistroPay.

Na pasta `mini-registradora`, use `git switch professor` para abrir este material e `git switch main` para voltar à versão do aluno. Crie as branches das demandas do aluno a partir da `main`. Mantenha `professor` local para preservar o acesso exclusivo aos gabaritos.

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

1. Siga da DEM-001 à DEM-012. Antes da aula, rode o exemplo do roteiro. Cada roteiro cabe em cerca de 60 minutos. Divida a aula em dois encontros se precisar de mais tempo.
2. Mostre o conceito com o exemplo do roteiro. Em seguida, deixe o aluno fazer a atividade. Se ele travar, abra **Como ajudar sem entregar a resposta**.
3. Use o gabarito para conferir o passo a passo. Use o guia de correção para comparar os resultados e aceitar outras soluções que cumpram a tarefa.
4. Anote a nota e onde o aluno ainda precisa de ajuda em [Acompanhamento](acompanhamento.md). Veja [os pontos para combinar na correção](PENDENCIAS.md).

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

Na pasta `mini-registradora`, com a branch `professor` ativa, use Python 3.12 e o ambiente virtual `.venv`. O ambiente local já está preparado no Windows. Para criar um ambiente novo nesse sistema, execute:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

No macOS, os comandos equivalentes são:

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

No VS Code ou no Cursor, use **File > Open Workspace from File** e escolha [RegistroPay.code-workspace](RegistroPay.code-workspace). Ele abre `gabaritos/` como pasta de trabalho. No notebook, escolha em **Select Kernel** o Python da `.venv` na raiz do projeto.

Para usar o navegador, rode `.\.venv\Scripts\python.exe -m notebook` no PowerShell ou `./.venv/bin/python -m notebook` no macOS, a partir da raiz. Na página que abrir, entre em `gabaritos/` e abra o notebook.

O kernel começa em `gabaritos/`, por isso os notebooks leem `../dados/` e gravam em `../resultados/`. Para conferir a pasta, use `%pwd` em uma célula de teste. Se aparecer a raiz no editor, reabra o workspace e reinicie o kernel. Se preferir, use o navegador. Os gabaritos já têm os resultados salvos. Para refazer, reinicie o kernel e rode as células em ordem. A última tarefa da DEM-012 atualiza cinco CSVs em `resultados/`.

## Avaliação e revisão de Pull Requests

- Confira as quantidades, os valores, as colunas e os filtros do guia de correção. Cada atividade soma 10 pontos. Se parte da tarefa estiver certa, anote o que o aluno fez e atribua até o máximo previsto para a tarefa.
- Aceite outro jeito de chegar ao resultado quando ele usa as mesmas linhas, mantém o mesmo nível de detalhe e atende ao enunciado. Se a tarefa pedir um método pelo nome, confira seu uso.
- Reinicie o kernel da entrega e rode o notebook em ordem. Confira se a branch contém somente os arquivos necessários e se os CSVs de origem foram preservados.
- Na revisão do PR, cite a tarefa, descreva o comportamento observado e indique uma forma de conferir a correção. Peça o ajuste na mesma branch. Após a nova execução e a conferência, atualize a nota e o status no acompanhamento.
- Nos cálculos financeiros, confira filtros, casas decimais e a direção das diferenças. A DEM-007 usa a convenção de arredondamento descrita em [Pendências da origem](PENDENCIAS.md#dem-007--arredondamento-em-empates-de-meio-centavo).

[Planejamento e validações](PLANS.md)
