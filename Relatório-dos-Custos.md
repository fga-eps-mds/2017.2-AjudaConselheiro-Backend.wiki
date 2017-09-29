Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2017|0.1|Criação do documento|Stefania Bezerra|
27/08/2017| 0.2| Iniciando transferência dos dados do Drive para a wiki- tabelas e gráficos| Iolane Andrade|
28/08/2017| 0.3| Análise do Valor agregado, VC, VPr, IDC e IDP | Iolane Andrade|
## Sumário

1. [Valor Agregado](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#valor-agregado)
2. [Variação de Custos(VC) vs. Variação de Prazo(VPr)](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#2-varia%C3%A7%C3%A3o-de-custosvc-vs-varia%C3%A7%C3%A3o-de-prazovpr)
3. [Indice de Desempenho de Custo (IDC) vs. Indice de Desempenho de Prazos(IDP)](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#3-%C3%8Dndice-de-desempenho-de-custo-idc-vs-indice-de-desempenho-de-prazosidp)

## 1. Valor Agregado 

<p align="justify">O Valor Agregado leva em consideração o tempo e o custo planejado, o tempo e custo do que realmente foi realizado e a porcentagem de completude das atividades. Na tabelas abaixo estão os valores referentes ao projeto Ajuda Conselheiro, no período de 07/08/2017 à 27/09/2017. As tabelas também podem ser acessadas via <a href="https://docs.google.com/spreadsheets/d/1OfBKi7cd2YmQEFzkXy7NYAn9x72UOWxsIqoTlM6wJIc/edit?usp=sharing">Google Drive.</a> </p>

<a href="https://imgur.com/6zUpLyG"><img src="https://i.imgur.com/6zUpLyG.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/DktBzNm"><img src="https://i.imgur.com/DktBzNm.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/TejDVbd"><img src="https://i.imgur.com/TejDVbd.png" title="source: imgur.com" /></a>

<p align="justify">O gráfico abaixo reflete o custo planejado (azul), o custo real(vermelho) e o valor agregado(amarelo). Ao que podemos observar, as estimativas de Custo estão bem próximas do Custo Real nas Iterações 0 e 1. Entretanto na Iteração 2 os valores estão bem distantes, indicando que o Custo Planejado foi bem superior ao Custo real. Já na Iteração 3 os valores, mesmo discrepantes, voltam a se aproximar, todavia a incompletude de algumas atividades acabou gerando no final um valor agregado inferior ao custo real.</p>
<p align="justify"> Já em relação ao Variação de Custos, é possível observar que nas Iterações 0 e 1 o custo está bem próximo ao planejado, entretanto a partir da Iteração 2 as atividades receberam um valor abaixo do estimado. 

<a href="https://imgur.com/BLzJX9E"><img src="https://i.imgur.com/BLzJX9E.png" title="source: imgur.com" /></a>

## 2. Variação de Custos(VC) vs. Variação de Prazo(VPr)

Para interpretarmos o gráfico abaixo devemos levar em consideração as seguintes informações:
<ul>
<li>VC > 0	Custo mais baixo que o planejado </li>
<li>VC < 0	Custo mais alto que o planejado</li>
<li>VC = 0	Custo conforme planejado</li>
<li>VPr > 0	Adiantado</li>
<li>VPr < 0	Atrasado</li>
<li>VPr = 0	No prazo</li>
</ul>

<p align="justify">A Variação de Prazo (vermelho) leva em consideração o Valor Agregado e o Custo Real. Logo, com esses dados é possível abstrair que a partir da Interação 1 as atividades começaram a sofrer atrasos cada vez maiores. Entretanto, esse indicativo pode não está refletindo corretamente os atrasos nas interações, pois o valor agregado é ligado diretamente ao Custo Planejado onde foi verificado uma estimativa de horas por atividade muito excedente em relação ao real para a conclusão das atividades.</p>

<a href="https://imgur.com/XkT7mge"><img src="https://i.imgur.com/XkT7mge.png" title="source: imgur.com" /></a>

## 3. Índice de Desempenho de Custo (IDC) vs. Indice de Desempenho de Prazos(IDP)

Para interpretarmos o gráfico abaixo devemos levar em consideração as seguintes informações:
<ul>
<li>IDC > 1	Custo mais baixo que o planejado</li>
<li>IDC < 1	Custo mais alto que o planejado</li>
<li>IDC = 1	Custo conforme planejado</li>
<li>IDP > 1	Adiantado</li>
<li>IDP < 1	Atrasado</li>
<li>IDP = 1	No prazo</li>
</ul>
<p align="justify">Ao interpretarmos os dados presentes indicam de uma maneira geral, as Iterações apresentaram o IDC com custo mais baixo que o planejado e IDP com prazos sempre adiantados.</p>

<a href="https://imgur.com/sTT22qH"><img src="https://i.imgur.com/sTT22qH.png" title="source: imgur.com" /></a>

