# Análise Integrada de Acidentes Rodoviários Federais (2023 a 2025)

Este projeto resolve o exercício prático usando Python, pandas e Plotly com os
dados públicos de acidentes da Polícia Rodoviária Federal.

## Arquivo principal

O arquivo que deve ser entregue e executado é:

`analise_acidentes.ipynb`

O notebook é autocontido. Todo o código está dentro dele, organizado na ordem
do enunciado:

1. ingestão e integração dos três CSVs;
2. diagnóstico e limpeza;
3. criação das novas variáveis;
4. criação e validação das bases analítica e modelável;
5. respostas das questões 1 a 12;
6. gráficos;
7. síntese dos achados.

## Como executar em outro computador

1. Instale Python 3.10 ou mais recente.
2. Instale as bibliotecas necessárias:

   ```bash
   python -m pip install pandas plotly jupyter
   ```

3. Abra esta pasta no VS Code ou no Jupyter.
4. Abra `analise_acidentes.ipynb`.
5. Execute **Restart & Run All**.

O notebook usa `Path.cwd()` e pastas relativas. Portanto, não há caminho
fixo vinculado ao computador em que o trabalho foi produzido. Para funcionar
corretamente, abra o notebook a partir da pasta principal do projeto.

## Pastas e arquivos

- `dados_originais/`: os três arquivos de entrada, `datatran2023.csv`,
  `datatran2024.csv` e `datatran2025.csv`.
- `dados_tratados/base_analitica.csv`: cópia completa de
  `df_enriquecido`.
- `dados_tratados/base_modelavel.csv`: variáveis conhecidas antes do acidente
  e `acidente_fatal`. As variáveis de resultado proibidas pelo enunciado não
  estão nessa base.
- `resultados/`: os três gráficos salvos como HTML pelo Plotly.

Os arquivos HTML são versões interativas dos gráficos. Eles podem ser abertos
diretamente no navegador, mas são apenas complementos: os gráficos também são
gerados e exibidos na célula de gráficos do notebook.

## Critérios utilizados

- Taxa de letalidade: porcentagem de acidentes fatais dentro do grupo.
- Acidente fatal: acidente com pelo menos uma morte.
- As comparações são descritivas. O texto usa “associado a” e não afirma
  causalidade.
- Os CSVs originais não são sobrescritos.
- Os arquivos são lidos e exportados em UTF-8/UTF-8-SIG para preservar
  acentos e caracteres especiais.
