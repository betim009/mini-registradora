# Planejamento do ambiente do professor

## Refatoração pedagógica

- [x] Conferir o material das duas versões e preparar uma área de revisão do aluno a partir da `main`.
- [x] Simplificar enunciados e sincronizar as 98 tarefas entre demandas, notebooks do aluno e gabaritos.
- [x] Revisar guias, exemplos, aulas, explicações e rubricas na ordem da trilha.
- [x] Padronizar caminhos relativos e separar os exemplos e as soluções em passos.
- [x] Executar os gabaritos e conferir os resultados, os seis CSVs e a separação das versões.

### Conferência da refatoração

- Rodaram os 12 gabaritos no Python 3.12. Os 98 resultados foram comparados com os da versão anterior e os cinco arquivos do relatório final coincidiram byte a byte.
- As quatro atividades guiadas rodaram no ambiente virtual da revisão do aluno. Os 12 notebooks do aluno continuam com as células de resposta vazias.
- Foram conferidos os caminhos do kernel no Jupyter Server, os seis CSVs em cada versão, 24 exemplos executáveis, 361 links internos e as pontuações das 12 rubricas. O VS Code e o Cursor receberam um workspace com a pasta do notebook como raiz. A execução foi testada no Jupyter, sem teste pelas interfaces dos editores.

As mudanças do professor estão na branch `professor`. As do aluno ficam numa área de trabalho temporária do mesmo repositório, aberta no commit da `main`. Assim, dá para revisar as duas versões sem registrar commits.

## Registro da implementação inicial

O ambiente do professor nasceu numa pasta separada, com os arquivos do aluno como referência.

## Checklist

- [x] Confirmar o caminho de origem e criar a pasta separada com este planejamento.
- [x] Ler as 12 demandas, os 12 notebooks, a documentação e os seis CSVs. Registrar hashes da origem para a comparação final.
- [x] Copiar os seis CSVs e preparar as dependências e as pastas de trabalho.
- [x] Escrever as soluções comentadas das 98 tarefas preservando os enunciados e a ordem original.
- [x] Criar os 12 roteiros de aula, com fixação separada da trilha da RegistroPay.
- [x] Executar os 12 notebooks, registrar as saídas e produzir as 12 rubricas com valores de referência e nota total de 10.
- [x] Criar o painel do professor, o acompanhamento e o registro de pendências da origem.
- [x] Verificar hashes, resultados, valores financeiros, notas, links, saídas de execução e integridade do projeto do aluno.

## Validação concluída

- Verificados os SHA-256 dos seis CSVs copiados e o inventário com hashes de 122 arquivos do projeto do aluno, incluindo os metadados do Git. O ambiente virtual foi excluído do inventário de origem.
- Executados os 12 gabaritos em um kernel Python 3.12.16 no Windows. As 98 células de solução têm saída salva e os 98 enunciados correspondem aos originais.
- Executados os 12 exemplos principais dos roteiros, conferidos os 222 links internos e somadas as 12 rubricas, com 10 pontos em cada demanda.
- Conferidos separadamente os resultados com leitura direta dos CSVs e aritmética decimal para valores financeiros. As cinco exportações foram reabertas e verificadas quanto ao conteúdo, cabeçalhos e casas decimais.
- Registrados em `PENDENCIAS.md` os critérios para empates na ordenação, empates de arredondamento e o alcance da junção na conciliação.
