# Planejamento da Mini Registradora

O diretório atual já é a raiz do projeto e está na branch `main`. A única entrega existente é um `README.md` com o título do repositório. O projeto será construído nesta raiz.

1. Definir as convenções dos dados e gerar os cadastros, as vendas e os recebíveis com semente fixa e cálculos em centavos. Criar amostras separadas para qualidade de dados e conciliação.
2. Organizar as doze demandas em ordem de dificuldade. Derivar as células dos notebooks dos mesmos enunciados usados nos arquivos Markdown e fornecer o carregamento guiado nas quatro primeiras demandas.
3. Escrever a documentação de configuração, dados, Git e Pandas. Completar o README e os arquivos de apoio à entrega.
4. Validar a estrutura, os dados, os notebooks e os links com verificações locais. Registrar o resultado da validação.

## Checklist de implementação

- [x] Inspecionar o diretório e definir o escopo e a ordem de implementação.
- [x] Gerar os seis CSVs com uma semente fixa e separar os cenários didáticos.
- [x] Escrever as doze demandas e criar os doze notebooks com enunciados correspondentes.
- [x] Criar configuração do ambiente, dicionário, fluxo Git, glossário e guia Pandas.
- [x] Completar o README, o template de Pull Request e os arquivos de apoio.
- [x] Validar CSVs, integridade financeira, reprodutibilidade e cobertura dos exercícios.
- [x] Validar os notebooks, o carregamento inicial, os links e os arquivos que podem ser versionados.

## Validação concluída

- Python 3.12.16 no Windows com as dependências de `requirements.txt`.
- Seis CSVs lidos com Pandas e reproduzidos com a mesma semente. Verificação de chaves, parcelas, taxas, saldos, filtros e isolamento das inconsistências intencionais.
- Doze notebooks validados com `nbformat`, com 98 tarefas correspondentes aos enunciados e todas as células de resposta sem soluções nem saídas salvas.
- Quatro notebooks iniciais executados em kernel real a partir da raiz e da pasta `notebooks/`.
- 150 links internos conferidos em Markdown e nas células de texto dos notebooks. Verificação do inventário do Git e dos padrões de `.gitignore`.
