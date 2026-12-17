# Configuração do ambiente

## 1. Instale as ferramentas

### Windows

1. Instale o Python Install Manager pelo site do [Python para Windows](https://www.python.org/downloads/windows/). Abra um novo PowerShell e execute `py install 3.12`. Se você já tem Python 3.12, confira com `py -3.12 --version` e prossiga.
2. Instale o [Git para Windows](https://git-scm.com/install/windows) e confirme com `git --version` em um novo PowerShell.
3. Instale o [VS Code](https://code.visualstudio.com/download). Se usar o [Cursor](https://cursor.com/download), use os mesmos comandos no terminal integrado.

### macOS

1. Instale o Python 3.12 com `brew install python@3.12` se usa [Homebrew](https://brew.sh/). O site do [Python para macOS](https://www.python.org/downloads/macos/) também lista instaladores da série 3.12. Abra um novo Terminal e confira com `python3.12 --version`.
2. Execute `git --version` no Terminal. Se o macOS solicitar as ferramentas de linha de comando, conclua a instalação ou siga o [guia oficial do Git para macOS](https://git-scm.com/install/mac).
3. Instale o [VS Code](https://code.visualstudio.com/download) ou o [Cursor](https://cursor.com/download).

No VS Code, abra **Extensions** e instale **Python** (`ms-python.python`) e **Jupyter** (`ms-toolsai.jupyter`), ambas da Microsoft. No Cursor, procure as mesmas extensões. Se a edição de notebooks ou a seleção do kernel não estiver disponível no seu editor, use o VS Code ou o Jupyter no navegador. [Guia oficial de notebooks no VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks).

## 2. Clone e prepare o ambiente virtual

Acesse o projeto no GitHub. Se o professor adotou o fluxo com fork, crie seu fork e copie a URL dele em **Code > HTTPS**. Se você já tem acesso como colaborador, copie a URL do repositório do professor. Nos comandos abaixo, substitua `URL_DO_REPOSITORIO` pela URL copiada.

### Windows PowerShell

```powershell
git clone URL_DO_REPOSITORIO
cd mini-registradora
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
python -m pip install -r requirements.txt
```

### macOS

```bash
git clone URL_DO_REPOSITORIO
cd mini-registradora
python3.12 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install -r requirements.txt
```

O `venv` cria um ambiente Python exclusivo para o projeto. O comando `python --version` deve mostrar `Python 3.12.x` e o terminal normalmente passa a exibir `(.venv)` após a ativação. `requirements.txt` fixa Pandas, Jupyter Notebook, IPython Kernel e `nbformat`, que valida o formato dos notebooks. [Documentação do `venv`](https://docs.python.org/3.12/library/venv.html).

## 3. Selecione o interpretador e o kernel

1. No editor, escolha **File > Open Folder** e abra a pasta `mini-registradora`, onde ficam `dados/` e `requirements.txt`.
2. Abra a paleta de comandos com `Ctrl+Shift+P` no Windows ou `Cmd+Shift+P` no macOS. Selecione **Python: Select Interpreter** e escolha o Python de `.venv`. Se precisar informar o caminho, use `.venv\Scripts\python.exe` no Windows ou `.venv/bin/python` no macOS.
3. Abra [DEM-001.ipynb](../notebooks/DEM-001.ipynb). Em **Select Kernel**, no canto superior direito, escolha **Python Environments** e selecione `.venv` (Python 3.12). O kernel é o processo que executa as células e guarda as variáveis.
4. Clique em **Run Cell** ou use `Shift+Enter` para executar uma célula e avançar. Execute as duas primeiras células de código em ordem e continue pela primeira tarefa.
5. Para validar sua entrega, use **Restart Kernel** e depois **Run All**. A reinicialização apaga as variáveis antigas, portanto a execução completa deve recriá-las na ordem certa. [Como selecionar um kernel no VS Code](https://code.visualstudio.com/docs/datascience/jupyter-kernel-management).

### Alternativa no navegador

Na raiz do projeto, com `.venv` ativo, execute `python -m notebook`. O terminal mostra o endereço local. Abra `notebooks/DEM-001.ipynb` no navegador. Use **Kernel > Restart Kernel and Run All Cells** para reiniciar e executar todas as células. [Instalação oficial do Jupyter](https://jupyter.org/install).

## Diretório de execução

O diretório de execução é a pasta a partir da qual o kernel resolve caminhos relativos. Abra a raiz do projeto no editor ou inicie o Jupyter nela. A interface pode iniciar o kernel na raiz ou diretamente em `notebooks/`. Para descobrir qual pasta o kernel usa, execute em uma célula de consulta:

```python
from pathlib import Path

Path.cwd()
```

| Local mostrado por `Path.cwd()` | Caminho até os CSVs | Caminho até os resultados |
| --- | --- | --- |
| `mini-registradora/` | `dados/` | `resultados/` |
| `mini-registradora/notebooks/` | `../dados/` | `../resultados/` |

As quatro primeiras demandas já usam a pasta `dados/` quando ela existe no diretório de execução, ou `../dados/` quando o kernel começa em `notebooks/`. A partir da DEM-005, importe as bibliotecas e aplique esse mesmo padrão na preparação. `Path` vem com o Python e `/` combina partes do caminho em Windows e macOS.

```python
from pathlib import Path

pasta_projeto = Path(".") if Path("dados").is_dir() else Path("..")
pasta_dados = pasta_projeto / "dados"
pasta_resultados = pasta_projeto / "resultados"
```

Monte o caminho de cada arquivo combinando a pasta e o nome com `/`. Use o exemplo de `read_csv()` no [guia Pandas](guia_pandas.md#leitura-e-inspeção). Se o kernel indicar uma pasta diferente das duas opções da tabela, abra a pasta correta no editor ou reinicie o Jupyter a partir da raiz do projeto.

## Erros comuns

| Erro ou sintoma | Como resolver |
| --- | --- |
| `py -3.12` ou `python3.12` não encontrado | Confirme a instalação do Python 3.12 e abra um novo terminal. O macOS pode sugerir um ajuste de `PATH` após instalar pelo Homebrew. |
| `Activate.ps1` bloqueado pelo PowerShell | Use o Python da `.venv` diretamente: `& .\.venv\Scripts\python.exe -m pip install -r requirements.txt`. No editor, escolha esse mesmo executável como interpretador e kernel. |
| `ModuleNotFoundError: No module named 'pandas'` | Instale as dependências na `.venv`, selecione seu kernel e execute novamente desde o início. |
| `FileNotFoundError` | Confira `Path.cwd()` e a tabela de caminhos acima. Verifique o nome e a extensão `.csv` do arquivo. |
| `NameError` ao usar uma variável | Execute antes a célula que cria a variável. Reinicie o kernel e use **Run All** para conferir a ordem. |
| A `.venv` não aparece no seletor | Escolha **Python Environments**, procure o executável manualmente e confira se `ipykernel` foi instalado nessa `.venv`. Reabra o editor após a instalação, se necessário. |
| O VS Code abre em modo restrito | Confirme que abriu a pasta do seu clone. Se ela for uma origem em que você confia, use **Manage Workspace Trust** para liberar a execução. |
