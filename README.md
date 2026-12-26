# Escassez docente no Brasil: o que os cenários estatísticos indicam para 2035 e 2040?

Pesquisa quantitativa sobre oferta e necessidade docente no Ensino Fundamental e no Ensino Médio, com séries históricas de 2017 a 2025 e cenários condicionais para 2035 e 2040.

![Robustez territorial sob estabilidade da oferta docente](figuras/Figura_06_mapas_estabilidade.png)

*Fonte: elaboração própria com base nos dados do Inep e do IBGE e nos resultados da pesquisa.*

## Objetivo

Investigar em quais condições a oferta docente pode se mostrar insuficiente frente à necessidade condicional, considerando a evolução histórica, a dinâmica demográfica, a variação líquida da oferta e as diferenças entre unidades federativas.

## Dados

- **Inep:** Censo Escolar e informações educacionais utilizadas na caracterização da oferta docente, matrículas e formação.
- **IBGE:** projeções populacionais e referência cartográfica do estudo.
- **RAIS:** informações de vínculos formais de trabalho em 2024, utilizadas como contexto descritivo.

Os microdados não acompanham este repositório. A pasta `dados_agregados/` contém 22 tabelas de resultados e entradas agregadas (ET17, ET18 e ET21), oito mapas vetoriais de referência e o inventário de integridade. Os arquivos preservam sua versão de origem. Consulte as limitações metodológicas em `dados_agregados/tabelas/18_limitacoes_metodologicas.csv`.

## Metodologia

1. Integração e tratamento das bases de dados.
2. Análise de séries históricas de 2017 a 2025.
3. Comparação entre persistência, tendência log-amortecida e tendência log-linear com avaliação retrospectiva.
4. Construção de cenários condicionais de necessidade docente.
5. Simulação de 6.720 combinações determinísticas de estresse, com duas âncoras, três hipóteses de necessidade, dez taxas anuais, dois horizontes, duas etapas de ensino e 28 unidades de análise (Brasil e 27 UFs).
6. Análise de robustez e sensibilidade, consolidação dos resultados e auditorias.

O modelo de persistência foi selecionado nas comparações feitas a partir da avaliação de curto prazo. Os cenários para 2035 e 2040 não constituem previsões de longo prazo empiricamente validadas.

## Estrutura

| Pasta / arquivo | Conteúdo |
| --- | --- |
| `notebooks/` | Código de pesquisa selecionado das etapas 15–21, auditorias da ET23 e sensibilidade da ET26. |
| `dados_agregados/` | Tabelas e mapas de referência, com inventário e hashes de origem. |
| `scripts/verificar_cenarios.py` | Verificação matemática local das combinações de estresse, robustez e alcance territorial. |
| `scripts/gerar_figuras_ET25.py` | Gerador da versão ET25 dos gráficos e mapas, adaptado para ler a pasta de fontes. |
| `figuras/` | Seis figuras principais da versão editorial revisada. |
| `docs/dependencias_colab.md` | Dependências e escopo do fluxo de pesquisa original. |
| `requirements.txt` | Ambiente Python testado dos scripts locais. |

## Como reproduzir a verificação de resultados agregados

Com Python 3.12, abra um terminal na raiz do repositório:

```bash
python -m venv .venv
```

Ative o ambiente. No Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

No macOS ou Linux:

```bash
source .venv/bin/activate
```

Instale as dependências e execute:

```bash
python -m pip install -r requirements.txt
python scripts/verificar_cenarios.py
```

O script confere a integridade das fontes e recalcula as 6.720 combinações de estresse a partir da necessidade condicional previamente calculada. Compara classificações, saldos, alcance territorial e lacunas robustas sob estabilidade com as tabelas preservadas. Não baixa microdados nem ajusta os modelos novamente.

Para gerar as figuras da ET25 (em uma nova pasta, que não deve existir):

```bash
python scripts/gerar_figuras_ET25.py --fontes dados_agregados --saida figuras_geradas
```

As figuras geradas reproduzem a versão ET25, anterior à revisão editorial de rodapés e terminologia. As figuras principais em `figuras/` são as versões editoriais preservadas.

## Código original de pesquisa

Os notebooks mantêm o código das células selecionadas do projeto, sem saídas antigas, duplicatas exatas ou metadados de execução. O fluxo original utiliza Google Colab e Google Drive e depende de arquivos intermediários e checkpoints que não estão todos incluídos.

A reprodução de ponta a ponta a partir dos microdados não foi testada nesta organização do repositório. As etapas de preparação anteriores à ET15 não integram esta primeira versão. Consulte `docs/dependencias_colab.md` antes de executar as células.

## Resultados e interpretação

Sob estabilidade da oferta docente (variação líquida anual de 0%), Roraima apresenta lacuna em todas as seis hipóteses no Ensino Fundamental em 2035 e no Ensino Médio em 2035 e 2040. Mato Grosso e Santa Catarina apresentam lacuna em todas as seis hipóteses no Ensino Médio em ambos os horizontes.

Esses resultados são condicionais às hipóteses adotadas. A razão matrículas/docente não é tamanho de turma nem uma medida normativa de necessidade. As taxas líquidas representam mudanças hipotéticas na oferta, e não taxas observadas de abandono da profissão. Os registros da RAIS representam vínculos de trabalho, não necessariamente pessoas distintas. Frequências de resultados entre cenários não são probabilidades de escassez.

## Autoria e fontes

Pesquisa desenvolvida por Vitória, com elaboração própria dos resultados e das visualizações a partir dos dados das instituições indicadas. Consulte os respectivos órgãos para as condições de uso e a documentação original dos dados. A malha territorial histórica utilizada nos mapas da pesquisa foi obtida via API do IBGE; ano da edição não declarado no arquivo original.

