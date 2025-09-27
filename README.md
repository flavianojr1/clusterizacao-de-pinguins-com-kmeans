# Clusterização de Pinguins com K-Means

Este projeto foi desenvolvido como parte do curso da EBAC no módulo 30, com o objetivo de aplicar o algoritmo de clusterização K-Means para segmentar espécies de pinguins com base em características físicas.

## Descrição do Projeto

O projeto utiliza o dataset `penguins` do pacote `seaborn`, que contém informações sobre três espécies de pinguins: Adelie, Chinstrap e Gentoo. As variáveis disponíveis incluem medições físicas dos pinguins coletadas na Antártica, como:

- Comprimento do bico (`bill_length_mm`)
- Profundidade do bico (`bill_depth_mm`)
- Comprimento da nadadeira (`flipper_length_mm`)
- Massa corporal (`body_mass_g`)

O objetivo é explorar a versatilidade do algoritmo K-Means para identificar agrupamentos naturais nos dados.

## Etapas do Projeto

1. **Carregamento e Limpeza dos Dados**:
   - Remoção de valores nulos e colunas categóricas não utilizadas no modelo.

2. **Análise Exploratória**:
   - Visualização dos dados com a função `pairplot` para identificar possíveis agrupamentos.

3. **Padronização dos Dados**:
   - Aplicação do `StandardScaler` para normalizar os dados.

4. **Aplicação do K-Means**:
   - Configuração do número de clusters como 3, correspondente ao número de espécies no dataset.

5. **Visualização dos Resultados**:
   - Criação de gráficos de dispersão com os clusters e centróides utilizando `plotly`.

6. **Discussão**:
   - Identificação de possíveis aplicações do algoritmo de clusterização em outros contextos.

## Tecnologias Utilizadas

- **Linguagem**: Python
- **Bibliotecas**:
  - `pandas`
  - `seaborn`
  - `scikit-learn`
  - `plotly`

## Como Executar o Projeto

1. Certifique-se de ter o Python instalado em sua máquina.
2. Instale as dependências necessárias:
   ```bash
   pip install pandas seaborn scikit-learn plotly
   ```
3. Abra o arquivo Jupyter Notebook `Profissao Cientista de Dados M30 Pratique.ipynb`.
4. Execute as células sequencialmente para reproduzir os resultados.

## Resultados

Os gráficos gerados mostram claramente os agrupamentos das espécies de pinguins, com os centróides bem definidos. O projeto demonstra a eficácia do K-Means em identificar padrões em dados biológicos.

## Aplicações do Algoritmo de Clusterização

Além deste exemplo, o K-Means pode ser aplicado em:

1. Segmentação de clientes em marketing.
2. Agrupamento de documentos em análise de texto.
3. Identificação de padrões em imagens para visão computacional.

---

Projeto desenvolvido como parte do curso da EBAC.

---