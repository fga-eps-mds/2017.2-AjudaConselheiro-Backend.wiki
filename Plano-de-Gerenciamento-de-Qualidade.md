Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefânia Bezerra|
19/09/2017|0.2|Estrutura do documento, Processo de qualidade|Stefânia Bezerra|
20/09/2017|0.3|Estrutura; Metodologia; Outras ferramentas|Matheus Oliveira|
27/09/2017|0.4|Finalização do documento|Matheus Oliveira, Stefânia Bezerra|

# Sumário
1. [Introdução](#intro)
2. [Metodologia](#metodologia)
    - 2.1 [Planejar o gerenciamento da qualidade]()
    - 2.2 [Realizar a garantia da qualidade]()
    - 2.3 [Realizar o controle da qualidade]()

3. [Processos de Qualidade]()
   * 3.1 [Qualidade dos artefatos]()
   * 3.2 [Qualidade do código]()
4. [Ferramentas Técnicas]()
   - Visão geral

5. [Ferramentas da metodologia]()
   * 5.1 [GQM](#GQM)
      - 5.1.1 [Objetivos]()	
      - 5.1.2 [Questões]()
      - 5.1.3 [Métricas]()

   * 5.2 [Série ISO 25000 - SQuaRE]()
   * 5.3 [Benchmarking]()
6. [Monitoramento e Controle]()
   * 6.1 [Periodicidade]()
   * 6.2 [Responsáveis]()

10. [Referências Bibliográficas]()

<a name="intro"></a>
# 1. Introdução

De acordo com o PMBoK 5ª Edição (Página 227), o gerenciamento da qualidade do projeto inclui processos e atividades da organização em que são determinados políticas de qualidade, objetivos e responsabilidades para que projeto atenda as necessidades para o qual foi designado. Além disso, o gerenciamento da qualidade do projeto trabalha de forma a garantir que os requisitos do projeto e do produto sejam cumpridos e validados.
É essencial a definição dessas políticas, processos e atividades para garantir o sucesso do projeto, durante todo o seu ciclo de vida.
Este documento, então, faz parte da metodologia escolhida para realizar a gerência de qualidade, indicando a primeira parte da metodologia que é a criação do plano de gerenciamento da qualidade.

<a name="metodologia"></a>
# 2. Metodologia

A metodologia que será aplicada no projeto possui como base os processos de gerenciamento de qualidade do projeto que estão descritos no PMBoK 5ª Edição. De forma geral, os processos utilizados são:

## **Planejar o gerenciamento da qualidade**
Neste processo, são identificados requisitos e padrões de qualidade do projeto, além de documentação de como o projeto deverá demonstrar conformidade com os requisitos e padrões de qualidade definidos.
De acordo com o PMBok 5ª Edição (Página 235), foram escolhidas algumas ferramentas que melhor se encaixam com o atual estado do projeto.

**Ferramentas e técnicas:** Custo da qualidade (CDQ); Ferramentas de qualidade básicas (Diagramas de causa e efeito, fluxogramas, gráficos de controle); _Brainstorm_; Reuniões.

**Saídas:** Plano de gerenciamento da qualidade; Plano de melhorias no processo; Métricas da qualidade.

## **Realizar a garantia da qualidade**
Neste processo, são feitas verificações e validações para garantir o uso dos padrões de qualidade definidos, com base em resultados das medições feitas. Aqui também está incluído a melhoria contínua do processo, de forma a melhorar a qualidade em todos os processos. O foco deste processo está mais relacionado com os processos em si do que com os entregáveis.
De acordo com o PMBok 5ª Edição (Página 245), foram escolhidas algumas ferramentas que melhor se encaixam com o atual estado do projeto.

**Ferramentas e técnicas:** Audições de qualidade; Análise de Processos.

**Saídas:** Solicitações de mudança; Atualizações nos planos de gerenciamento; Atualizações nos documentos do projeto.

## **Realizar o controle da qualidade**
Neste processo, são feitos registros e monitoramento dos resultados da execução das atividades de qualidade, para que possam ser avaliados a adequação com os padrões de qualidade e recomendar mudanças necessárias. O foco deste processo está um pouco mais relacionado com os entregáveis do que o processo anterior.
De acordo com o PMBok 5ª Edição (Página 252), foram escolhidas algumas ferramentas que melhor se encaixam com o atual estado do projeto.

**Ferramentas e técnicas:** Inspeções; Ferramentas básicas de qualidade; Análise das solicitações de mudança aprovadas.

**Saídas:** Medições de controle da qualidade; Validação das mudanças; Informações sobre o desempenho do trabalho; Solicitações de mudança; Atualizações nos planos de gerenciamento; Atualizações nos documentos do projeto.

<a name="Processos de Qualidade"></a>
# 3. Processos de Qualidade

O processo de qualidade escolhido pelo grupo será o PDCA - Plan, Do, Check, Act. 

![](https://imgur.com/14f1hBI.png)

![](https://imgur.com/2Iig6Bw.png)

Esse ciclo será utilizado durante todo o processo de execução do projeto e o seu principal objetivo é a melhoria contínua do processo de desenvolvimento. Os resultados serão comparados frequentemente com as baselines de artefatos e as métricas definidas para se obter um código de qualidade.

<a name="Qualidade dos artefatos"></a>
## 3.1 Qualidade dos artefatos

![](https://imgur.com/ilotMMt.png)

<a name="Qualidade do código"></a>
## 3.2. Qualidade do código

![](https://imgur.com/Q7HEpTd.png)

4. Ferramentas Técnicas
   - Visão geral

<a name="Ferramentas da metodologia "></a>
# 5. Ferramentas da metodologia 

<a name="GQM"></a>
## 5.1 GQM

O GQM (_Goal - Question - Metric_) é um paradigma de medição baseado na ideia de que para uma organização realizar medições com um propósito, essa deverá primeiro identificar e definir objetivos para si mesma e seus projetos. Então, a organização deverá observar a relação desses objetivos com os dados que definem operacionalmente esses objetivos e por fim ela deve fornecer uma forma de interpretar esses dados com respeito aos objetivos.

O projeto que está sendo desenvolvido necessita de uma especificação de métricas, que servirão para observar a conformidade do projeto com os padrões de qualidade especificados. Para isso, o paradigma GQM é uma boa solução, já que no final da elaboração, as métricas estão relacionadas diretamente com objetivos e questões que ela responde.

Definindo o paradigma, é possível separar em três níveis, cada um relacionado com uma das letras do GQM. Esses níveis possuem uma hierarquia top-down, na ordem:

* **Nível Conceitual (Objetivo):** Um objetivo pode ser definido a um objeto, por diversos motivos e diferentes pontos de vista. Esses objetos podem ser produtos, processos e recursos.
* **Nível Operacional (Questão):** Esse nível utiliza um conjunto de questões para caracterizar uma conquista ou um objetivo em específico. As questões tentam caracterizar o objeto de medição definido no nível anterior, com respeito à questão de qualidade.
* **Nível Quantitativo (Métrica):** Um conjunto de dados é associado com cada questão, de forma a responder a questão de forma quantitativa. Esses dados podem ser objetivos ou subjetivos.

![](https://imgur.com/a8Nt8nZ.png)

- 5.1.1 Objetivos
   - Template Objetivo
	
|Analisar|Objetivo da medição
|----|----------
|Com o propósito de|Conhecer, entender, melhorar ou controlar o objeto
|Com respeito a|Foco da qualidade do objeto que será medido
|Do ponto de vista de|Pessoa que deseja a avaliação
|No contexto de|Ambiente no qual se deseja realizar a medição

   - Objetivo 1

|Analisar|Qualidade do código
|----|----------
|Com o propósito de|Melhorar
|Com respeito a|Qualidade interna do software
|Do ponto de vista de|Equipe de GPP
|No contexto de|Projeto “Ajuda Conselheiro”

   - Objetivo 2

|Analisar|Equipe de desenvolvimento
|----|----------
|Com o propósito de|Conhecer
|Com respeito a|Dedicação, produtividade e conhecimento da equipe
|Do ponto de vista de|Equipe de GPP
|No contexto de|Projeto “Ajuda Conselheiro”

Importante notar que a equipe de desenvolvimento varia de acordo com a metodologia que está sendo usada. Até a R1, utilizando a metodologia RUP, a equipe de desenvolvimento é a equipe de MDS. A partir da R2, a equipe de desenvolvimento serão as equipes de GPP e MDS.

- 5.1.2 Questões
  - Quais questões se deseja responder?
  - Derivar de cada objetivo as perguntas que devem ser respondidas para determinar se os objetivos foram atingidos.

- Abstraction Sheets

- 5.1.3 Métricas


<a name="iso25000"></a>
## 5.2 Série ISO 25000 - SQuaRE

A definição da arquitetura de normas SQuaRE teve início em 1999 e vem orientando a revisão das normas já publicadas pela ISO, bem como a criação de novas normas que atendem aos requisitos do mercado e a evolução da Engenharia de Software, é umas das normas mais importantes a respeito de caracterização e medição de qualidade de produto de software.

Ela é a reformulação das normas ISO/IEC 9126 (Características de qualidade de software)

O objetivo geral é melhorar e unificar os três principais processos pertinentes a qualidade de software:
- especificação de requisitos
- medições de qualidade
- avaliação

### A norma SQuaRE

A  norma SQuaRE foi construída com base nas seguintes premissas:

a) Unir as normas ISO/IEC 9126 e ISO/IEC 1498 em uma única estrutura de normas

b) Introduzir uma nova organização de normas

c) Apresentar um novo modelo de referência geral e qualidade

d) Padronizar guias de qualidade detalhados 

e) Introduzir um padrão de primitivas de medição

f) Normalizar os requisitos de qualidade

g) Apresentar um guia prático de uso de normas com exemplos

![](https://imgur.com/Ea2axs3.png)

## Benchmarking
Benchmarking é uma técnica que envolve a comparação de práticas e foram executadas ou planejadas em outros projetos com o projeto atual. Com isso, são identificadas ideias e melhorias que poderiam ser aplicadas no projeto, fornecendo uma base ao planejamento do projeto.

Para este projeto, foram analisados dois grupos de GPP do semestre 1/2017, EscolaX e PlataformaJogosUnB. Por meio da análise da equipe de GPP nas práticas realizadas pelo grupo, foi possível estimar quais dessas seriam adequadas à realidade do projeto atual.

Dessas práticas, algumas se mostraram úteis em serem aplicadas:
Utilização do paradigma GQM para a atividade de medição e análise
Utilização do PDCA para melhoria de processos


<a name="Monitoramento e Controle"></a>
# 6. Monitoramento e Controle

<a name="Periodicidade"></a>
# 7. Periodicidade
É possível dividir a periodicidade do monitoramento e controle do gerenciamento de qualidade em duas grandes fases, que caracterizam a matéria. São elas:

  - Até Release 1: Durante essa fase do projeto, no qual é utilizada a metodologia RUP, as atividades de monitoramento e controle irão ser realizadas uma vez caso não exista necessidade de correção (Fluxos alternativos).
  - Após Release 1: Durante essa fase do projeto, onde será utilizada metodologias ágeis, as atividades de monitoramento e controle irão ocorrer várias vezes durante essa fase. No caso, uma vez por semana, ao final de cada sprint.

<a name="Responsáveis"></a>
# 8. Responsáveis

![](https://imgur.com/JYiaQMI.png)

![](https://imgur.com/Kx09Qh7.png)

<a name="referencias"></a>
# 9. Referências Bibliográficas
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013
* BASILI, ROMBACH. Goal Question Metric Paradigm. Encyclopedia of Software Engineering - 2 Volume Set, 1994.
* http://www.venki.com.br/blog/o-que-e-ciclo-pdca/
* http://www.blogdaqualidade.com.br/o-que-e-pdca/
* https://maisqual.squoring.com/wiki/index.php/ISO/IEC_SQuaRE 
* Software engineering — Software product Quality Requirements and Evaluation (SQuaRE) — Guide to SQuaRE, ISO/IEC, 2005
* https://angular.io/guide/testing
* https://docs.codeclimate.com/docs/eslint
* https://docs.codeclimate.com/docs/tslint
