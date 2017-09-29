Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2017|0.1|Criação do documento|Stefania Bezerra|
27/09/2017| 0.2| Iniciando transferência dos dados do Drive para a wiki- tabelas e gráficos| Iolane Andrade|
28/09/2017| 0.3| Análise do Valor agregado, VC, VPr, IDC e IDP | Iolane Andrade|
29/09/2017| 0.4| Fechando relatório de custos | Iolane Andrade|

## Sumário

1. [Valor Agregado](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#valor-agregado)
2. [Variação de Custos(VC) vs. Variação de Prazo(VPr)](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#2-varia%C3%A7%C3%A3o-de-custosvc-vs-varia%C3%A7%C3%A3o-de-prazovpr)
3. [Indice de Desempenho de Custo (IDC) vs. Indice de Desempenho de Prazos(IDP)](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Relat%C3%B3rio-dos-Custos#3-%C3%8Dndice-de-desempenho-de-custo-idc-vs-indice-de-desempenho-de-prazosidp)

## 1. Valor Agregado 

<p align="justify">O Valor Agregado leva em consideração o tempo e o custo planejado, o tempo e custo do que real e a porcentagem de completude das atividades. Nas tabelas abaixo estão os valores referentes ao projeto Ajuda Conselheiro, no período de 07/08/2017 à 29/09/2017. As tabelas também podem ser acessadas via <a href="https://docs.google.com/spreadsheets/d/1OfBKi7cd2YmQEFzkXy7NYAn9x72UOWxsIqoTlM6wJIc/edit?usp=sharing">Google Drive.</a>  As atividades na cor laranja representam atividades coletivas entre MDS e GPP, as atividades na cor verde representam as tarefas de GPP, já as atividades em azul claro representam as tarefas de MDS.</p>

<a href="https://imgur.com/xUnhq7X"><img src="https://i.imgur.com/xUnhq7X.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/ThLMSon"><img src="https://i.imgur.com/ThLMSon.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/5EkEWJi"><img src="https://i.imgur.com/5EkEWJi.png" title="source: imgur.com" /></a>

<p align="justify">O gráfico abaixo reflete o custo planejado (azul), o custo real(vermelho) e o valor agregado(amarelo). Ao que podemos observar, as estimativas de Custo estão bem próximas do Custo Real nas Iterações 0 e 1. Entretanto na Iteração 2 e 3 os valores começas a se distanciar, apresentando um custo abaixo do esperado, devido a atrasos de tarefas ou mesmo um erro de estimativa da duração de atividades.</p>

<a href="https://imgur.com/j62igCQ"><img src="https://i.imgur.com/j62igCQ.png" title="source: imgur.com" /></a>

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

<p align="justify">A Variação de Prazo (vermelho) leva em consideração o Valor Agregado e o Custo Real. Logo, com esses dados é possível abstrair que a partir da Interação 1 há um pequeno atraso das atividades, entretanto, na iteração 2 as tarefas retornam para o prazo esperado. Já na iteração 3 varias atividades sofrem atraso e acarretam em algumas dividas para a Release 2.</p>

<a href="https://imgur.com/aBysDzx"><img src="https://i.imgur.com/aBysDzx.png" title="source: imgur.com" /></a>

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
<p align="justify">O IDP (Índice de Desempenho de Prazo), representado pela linha vermelha, aponta atraso de atividades dentro da Iteração 1 e na Iteração 3. Já o IDC(Índice de Desempenho de Custo), representado pela linha azul, aponta que na Iteração 0 ocorreram atividades que apresentaram um custo mais baixo que o esperado, na Iteração 1 e 3 apresentaram atividades com custos ligeiramente mais baixos que o estimado e outras atividades com o custo mais alto que o planejado. </p>

<a href="https://imgur.com/fNGasyZ"><img src="https://i.imgur.com/fNGasyZ.png" title="source: imgur.com" /></a>
