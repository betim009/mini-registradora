# Mini Registradora | RegistroPay

A RegistroPay é uma empresa fictícia que registra, organiza e disponibiliza informações sobre recebíveis de cartão. Você assume o papel de engenheiro de dados recém-contratado, atende pedidos de áreas da empresa e entrega suas análises para revisão do professor, que atua como Tech Lead.

O projeto foi pensado para quem está começando em Python. Você vai ler e explorar CSVs com Pandas, evoluir até uma conciliação financeira e um relatório gerencial e praticar o fluxo de trabalho com branches, commits, Pull Requests e revisão.

## Instalação

Você precisa do **Python 3.12**, **Git**, de uma conta no **GitHub** para o fluxo de revisão e do **VS Code** ou **Cursor**. Instale as extensões **Python** e **Jupyter** no editor. O ambiente virtual é criado com `venv`, e as dependências instalam Pandas, Jupyter Notebook e IPython Kernel.

No GitHub, copie em **Code > HTTPS** a URL do repositório do professor (como colaborador) ou a do seu fork. Substitua `URL_DO_REPOSITORIO` nos comandos pelo endereço copiado.

**Windows PowerShell**

```powershell
git clone URL_DO_REPOSITORIO
cd mini-registradora
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS**

```bash
git clone URL_DO_REPOSITORIO
cd mini-registradora
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Abra `mini-registradora` no editor, selecione o interpretador Python de `.venv` e escolha o mesmo ambiente em **Select Kernel** no notebook. Se preferir o navegador, execute `python -m notebook` na raiz do projeto após ativar `.venv`. O [guia de configuração](documentacao/configuracao.md) traz os caminhos dos CSVs e instruções para erros de instalação, de kernel ou de execução.

## Como começar

1. Leia a [DEM-001](demandas/DEM-001.md) e confira os critérios de aceite.
2. Atualize a `main` e crie a branch `feat/DEM-001-conhecendo-dados`. O [guia de Git](documentacao/fluxo_git.md) mostra os comandos para fork e para colaborador.
3. Abra o [notebook DEM-001](notebooks/DEM-001.ipynb), execute as duas células guiadas e resolva as tarefas na ordem proposta. Use o [guia Pandas](documentacao/guia_pandas.md) para consultar os recursos de cada etapa.
4. Reinicie o kernel e execute todas as células. Revise o que mudou com `git status`, faça o commit e publique a branch.
5. Abra um Pull Request para a `main` do professor. Responda à revisão na mesma branch. Após o merge, atualize sua `main` antes de iniciar a próxima demanda.

## Demandas

| Código | Demanda | Dificuldade | Requisitos | Notebook |
| --- | --- | --- | --- | --- |
| DEM-001 | Conhecendo os dados | Básico | [Acessar](demandas/DEM-001.md) | [Abrir](notebooks/DEM-001.ipynb) |
| DEM-002 | Seleção de informações | Básico | [Acessar](demandas/DEM-002.md) | [Abrir](notebooks/DEM-002.ipynb) |
| DEM-003 | Filtros simples | Básico | [Acessar](demandas/DEM-003.md) | [Abrir](notebooks/DEM-003.ipynb) |
| DEM-004 | Filtros combinados | Básico | [Acessar](demandas/DEM-004.md) | [Abrir](notebooks/DEM-004.ipynb) |
| DEM-005 | Ordenação e classificação | Intermediário | [Acessar](demandas/DEM-005.md) | [Abrir](notebooks/DEM-005.ipynb) |
| DEM-006 | Estatísticas básicas | Intermediário | [Acessar](demandas/DEM-006.md) | [Abrir](notebooks/DEM-006.ipynb) |
| DEM-007 | Criação de colunas | Intermediário | [Acessar](demandas/DEM-007.md) | [Abrir](notebooks/DEM-007.ipynb) |
| DEM-008 | Agrupamento de dados | Intermediário | [Acessar](demandas/DEM-008.md) | [Abrir](notebooks/DEM-008.ipynb) |
| DEM-009 | Qualidade de dados | Intermediário | [Acessar](demandas/DEM-009.md) | [Abrir](notebooks/DEM-009.ipynb) |
| DEM-010 | Relacionamento entre arquivos | Intermediário | [Acessar](demandas/DEM-010.md) | [Abrir](notebooks/DEM-010.ipynb) |
| DEM-011 | Conciliação financeira | Avançado | [Acessar](demandas/DEM-011.md) | [Abrir](notebooks/DEM-011.ipynb) |
| DEM-012 | Relatório gerencial | Avançado | [Acessar](demandas/DEM-012.md) | [Abrir](notebooks/DEM-012.ipynb) |

## Estrutura do projeto

```text
mini-registradora/
├── dados/                         # 4 bases principais e 2 CSVs de exercício
├── demandas/                      # Enunciados e critérios de aceite
├── notebooks/                     # Um notebook por demanda
├── documentacao/                  # Guias de consulta
├── resultados/                    # Exportações locais do relatório final
├── .github/
│   └── pull_request_template.md
├── .gitignore
├── requirements.txt
├── PLANS.md
└── README.md
```

## Documentação

- [Configuração do ambiente](documentacao/configuracao.md)
- [Dicionário dos CSVs e diagrama dos relacionamentos](documentacao/dicionario_dados.md)
- [Fluxo de Git e GitHub](documentacao/fluxo_git.md)
- [Glossário de negócio e dados](documentacao/glossario.md)
- [Guia de consulta do Pandas](documentacao/guia_pandas.md)

## Entrega e avaliação

Use uma branch e um Pull Request por demanda. Altere somente o notebook indicado, preserve os CSVs de `dados/` e mantenha as exportações da DEM-012 na pasta local `resultados/`. Preencha o [template de Pull Request](.github/pull_request_template.md) com a abordagem, a validação e o que aprendeu.

O professor vai avaliar se as tarefas atendem aos critérios de aceite, se os cálculos e recortes estão coerentes, se o código está legível e se o notebook executa desde um kernel reiniciado. Alterações pedidas na revisão entram na mesma branch.

Todos os dados são fictícios. As regras financeiras foram simplificadas para o ensino.
