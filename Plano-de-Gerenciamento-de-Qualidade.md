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

# 4. Ferramentas Técnicas
## Visão geral

Logo|Nome|Descrição
:--------:|:--------:|:--------:
![](https://upload.wikimedia.org/wikipedia/en/thumb/2/22/Logo_jasmine.svg/1200px-Logo_jasmine.svg.png)|Jasmine|É um framework de testes JS que possui a maioria das ferramentas necessárias para executar os testes no navegador.
![](https://avatars3.githubusercontent.com/u/3284117?v=4&s=400)|Karma|É um executor de testes, ideal para testes unitários.
![](https://camo.githubusercontent.com/92dfff4f8e1aea77b8c44732e074a15ffea4b194/68747470733a2f2f692e7974696d672e636f6d2f692f626e314f674765692d4456376153526f5f48614169772f6d71312e6a70673f763d3466386632636339)|Angular Testing Utilities|Permite controlar a aplicação dentro de um ambiente isolado do Angular. Além disso, possui módulos que facilitam a criação dos testes.
![](https://2.bp.blogspot.com/-w7oeP1geosE/V82a740bTbI/AAAAAAAAAu4/-zJxZsmmH6garbdmUplX0n5Yz5zDsvcVQCLcB/s1600/tslint.png)|TSLint|Semelhante ao ESLint, porém com o foco no TypeScript. Por meio deste, são verificadas _issues_ nos arquivos do código, referenciando questões que não estão adequadas aos padrões descritos pela ferramenta. O CODEBEAT o TSLint como um dos seus drivers.
![](https://pbs.twimg.com/profile_images/692315368602337280/_suDHMfV.png)|CODEBEAT|É uma ferramenta para análise estática do código e coleta de métricas com base nos drivers utilizados e nas métricas obtidas. A escolha da ferramenta foi devido ao suporte nativo de Typescript.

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

### 5.1.1 Objetivos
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

### 5.1.2 Questões
- Abstraction Sheets

#### AB.1
<table>
  <tr>
    <th>Foco na Qualidade</th>
    <th>Fatores de Variação</th>
  </tr>
  <tr>
    <td>
		<p align="center">Q.1.1 - Qual a cobertura de teste do código? </p>
		<p align="center">Q.1.2 - Qual a complexidade do código?</p>
		<p align="center">Q.1.3 - Qual o nível de adequação do código às boas práticas?</p>
    </td>
    <td>
	<p align="center">Falta de conhecimento das equipes em relação às boas práticas das tecnologias utilizadas;</p>
	<p align="center">Falta de conhecimento técnico das equipes em relação às tecnologias utilizadas;</p>
	<p align="center">Falta de motivação para superar as dificuldades técnicas que o projeto apresenta.</p>
    </td>
  </tr>
  <tr>
    <td><p align="center"><b>Hipóteses de <i>baseline</i></b></p></td>
    <td><p align="center"><b>Impacto nas hipóteses de <i>baseline</i></b></p></td>
  </tr>
  <tr>
    <td>
		<p align="center">Q.1.1 - 30% de cobertura de código, até a primeira entrega.</p>
		<p align="center">Q.1.2 - O pior arquivo no momento, “user.service..ts”, está com o índice igual a 20. </p>
		<p align="center">Q.1.3 - O pior arquivo no momento, “user-edit.component.ts”, está com o índice igual a 0,06. </p>
	</td>
    <td>
		<p align="center">Código com ausência de testes;</p>
		<p align="center">Código complexo e de difícil manutenção ou entendimento;</p>
		<p align="center">A falta de conhecimento técnico e boas práticas podem afetar todas as questões Q1.* levantadas.</p>
	</td>
  </tr>
</table>

#### AB.2

<table>
  <tr>
    <th>Foco na Qualidade</th>
    <th>Fatores de Variação</th>
  </tr>
  <tr>
    <td>
		<p align="center">Q.2.1 - Qual o tempo médio dedicado por semana ao projeto?</p>
		<p align="center">Q.2.2 - Qual é o nível de conhecimento da equipe?</p>
		<p align="center">Q.2.3 - Qual é o nível de motivação médio da equipe por semana?</p>
    </td>
    <td>
		<p align="center">Falta de conhecimento das tecnologias utilizadas no projeto;</p>
		<p align="center">Problemas pessoais;</p>
		<p align="center">Problemas internos ao grupo, como organização pessoal ou organização do grupo;</p>
		<p align="center">Dedicação de membros à outras matérias sendo cursadas no semestre;</p>
		<p align="center">Redução da frequência de aprendizado das tecnologias e técnicas necessárias.</p>
	</td>
  </tr>
  <tr>
    <td><p align="center"><b>Hipóteses de <i>baseline</i></b></p></td>
    <td><p align="center"><b>Impacto nas hipóteses de <i>baseline</i></b></p></td>
  </tr>
  <tr>
    <td>
		<p align="center">Q.2.1 - 12 horas trabalhadas semanalmente</p>
		<p align="center">Q.2.2 - 2, em uma escala de 1 a 5, por tecnologia, sendo:
			<ul>
				<li>1  - Muito Pouco</li>
				<li>2 - Pouco</li>
				<li>3 - Conhece</li>
				<li>4 - Conhece Bem</li>
				<li>5 - Domina a tecnologia</li>
			</ul>
		</p>
		<p align="center">Q.2.3 - 2, em uma escala de 1 a 5</p>
	</td>
    <td>
		<p align="center">Redução no aprendizado dos conhecimentos necessários;</p>
		<p align="center">A dedicação à outras matérias pode acabar levando a não priorização do projeto pelos membros da equipe;</p>
	</td>
  </tr>
</table>

### 5.1.3 Métricas

#### _Template_ de rastreabilidade das métricas
* Objetivo OX - Onde X é o número do objetivo
* Questão Q.X.Y - Onde X é o número do objetivo e Y é o número da questão relacionada com esse objetivo X.
* Métrica M.X.Y.Z - Onde X é o número do objetivo, Y é o número da questão e Z é o número da métrica relacionada com a questão Y.

#### Objetivo O1 - Questão Q.1.1 - Métrica M.1.1.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Garantir que o software tenha a menor quantidade possível de erros e que ele esteja adequado aos critérios da matéria.</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">CT = QCT / QCTE, onde:
			<ul>
				<li>CT é a Cobertura de testes.</li>
				<li>QCT é a quantidade de casos de testes.</li>
				<li>QCTE é a quantidade de casos de teste executáveis.</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Racional</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> Avaliação é calculada pela ferramenta e então apresentada<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b> O dado retornado pela ferramenta é uma porcentagem dos testes realizados no projeto.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>A meta para o projeto é o máximo de cobertura possível, no caso, 100% de cobertura de testes.</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
	Até a Release 1: >= 30%<br>
	Até a Relase 2: >= 90%<br>
</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Dimensão: Qualidade do Produto<br>
		Característica : Testabilidade<br>
	</td>
  </tr>
</table>

#### Objetivo O1 - Questão Q.1.2 - Métrica M.1.2.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Identificar regiões de elevada complexidade no código a fim de corrigi-las e tratá-las.
</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">A ferramenta CODEBEAT fornece o resultado ao utilizar sua própria lógica de cálculo.<br>
			<br>C = NCB <br><br>
			Onde:<br>
			<ul>
				<li>C = Complexidade do arquivo</li>
				<li>NCB = Número inteiro dado pelo CODEBEAT</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Absoluta</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> Avaliação é calculada pela ferramenta e então apresentada<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b>  O dado retornado pela ferramenta é verificado com os índices da seção de tolerância.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>Manter o nível da complexidade do código < 60</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
		<p align="justify">
			Na documentação do CODEBEAT, a métrica possui certos limites que ativam as categorias de erro para o arquivo. Os limites foram adaptados para o projeto.
		</p>
		<ul>
			<li>De 0 a 60: Dentro da tolerância. O Código está provavelmente bom.</li>
			<li>Entre 61 e 150 (INFO): Tolerável. O código pode ser simplificado utilizando técnicas de programação e refatoração.</li>
			<li>Entre 150 e 250 (WARNING): Pouco tolerável. O código deve passar por técnicas de refatoração para redução da complexidade.</li>
			<li>Maior que 250 (ERROR - CRITICAL): Intolerável. O código deve passar por técnicas de refatoração para redução da complexidade.</li>
		</ul>
		<a href="https://hub.codebeat.co/docs/namespace-level-metrics">Mais informações - CODEBEAT</a>
	</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Dimensão: Qualidade do Produto<br>
		Característica : Manutenibilidade.<br>
	</td>
  </tr>
</table>

#### Objetivo O1 - Questão Q.1.3 - Métrica M.1.3.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Verificar se o código produzido está de acordo com as boas práticas propostas pela comunidade da tecnologia.
</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">
			<br>I = NI / LC<br><br>
			Onde:<br>
			<ul>
				<li>I = Índice obtido pelo cálculo</li>
				<li>NI = Número de issues apresentadas pela ferramenta CODEBEAT</li>
				<li>LC = Linhas de código, apresentadas pela ferramenta</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Racional</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> Avaliação das variávels é calculada pela ferramenta, o cálculo é feito manualmente e então apresentada<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b>  O dado retornado pela verificado com os índices da seção de tolerância.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>O índice igual a 0, seria o ideal.</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
		<ul>
			<li>>= 0,3: Intolerável. O código precisa ser corrigido aplicando-se boas práticas.</li>
			<li>< 0,3: Tolerável.</li></ul>
	</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Dimensão: Qualidade do Produto<br>
		Característica : Manutenibilidade.<br>
	</td>
  </tr>
</table>

#### Objetivo O2 - Questão Q.2.1 - Métrica M.2.1.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Identificar se a equipe, de forma geral, está se dedicando ao projeto em relação às horas trabalhadas.
</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">
			<br>T = (THT / NM)<br><br>
			Onde:<br>
			<ul>
				<li>T = Tempo médio de dedicação (h)</li>
				<li>THT = Total de horas trabalhadas; no caso, referente a um período selecionado pela equipe que está fazendo a medição (h)</li>
				<li>NM = Número de membros; que contribuíram para o THT (Inteiro)</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Absoluta</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> As variáveis são coletadas da “Tabela de horas trabalhadas”<br>
			<b>Armazenamento:</b> Tabela de horas trabalhadas<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b>  As variáveis são colocadas na fórmula de obtenção e a análise é feita.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>> 12 horas trabalhadas, por período de medição.</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
		<ul>
			<li>< 6 horas: Intolerável. Necessário tomar atitudes urgentemente para melhorar a produtividade da equipe.</li>
			<li>Entre 6 e 10: Pouco tolerável. Necessário atitudes para melhorar o índice de produtividade.</li></ul>
			<li>Entre 10 e 12: Tolerável. Se possível ou necessário, tomar atitudes para melhorar a produtividade.</li></ul>
			<li>> 12: Tolerável. O projeto, provavelmente, está progredindo corretamente.</li></ul>
	</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Não se aplica
	</td>
  </tr>
</table>

#### Objetivo O2 - Questão Q.2.2 - Métrica M.2.2.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Conhecer o nível de alinhamento, das tecnologias utilizadas, entre os membros da equipe.
</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">
			<br>C = SC / NM<br><br>
			Onde:<br>
			<ul>
				<li>C = Nível de alinhamento de conhecimento. É indicado pelo valor inteiro de SC/NM e então aplicado na escala de conhecimento utilizada.</li>
				<li>SC = Soma dos níveis de conhecimento da tecnologia.</li>
				<li>NM = Número de membros</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Ordinal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> Os dados são coletados a partir de uma tabela de conhecimentos.<br>
			<b>Armazenamento:</b> Quadro de conhecimentos.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b>Os dados são calculados e comparados com a seção de tolerância definida abaixo.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>Nível >= 4, da tecnologia analisada</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
		<ul>
			<li><= 2: Intolerável. Necessário aplicar mais estudos.</li>
			<li>3: Tolerável. Mesmo assim, necessário aplicar mais estudos.</li>
			<li>>= 4: Tolerável. Os conhecimentos estão, provavelmente, alinhados com as necessidades do projeto.</li>
		</ul>
	</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Não se aplica
	</td>
  </tr>
</table>

#### Objetivo O2 - Questão Q.2.3 - Métrica M.2.3.1

<table>
  <tr>
    <th><b>Objetivo da medição</b></th>
    <th>Conhecer a motivação de cada um dos membros da equipe.
</th>
  </tr>
  <tr>
    <td><b>Fórmula de obtenção</b></td>
    <td>
		<p align="justify">
			<br>M = SM / NDbr><br>
			Onde:<br>
			<ul>
				<li>M = Motivação, valor inteiro da divisão, seguindo a escala definida no quadro.</li>
				<li>SM = Soma dos valores de motivação</li>
				<li>ND = Número de dados, para cada membro, no intervalo definido.</li>
			</ul>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Escala da medição</b></td>
    <td>Ordinal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Periodicidade ou Evento:</b><br>
			<ul>
				<li>Até R1: No final da interação</li>
				<li>Até R2: A cada Sprint Review</li>
			</ul>
			<b>Procedimentos:</b> Definido um intervalo de tempo, os dados de cada membro entre esse intervalo são coletados para análise, dado uma tabela.<br>
			<b>Armazenamento:</b> Quadro de sentimentos.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
		<p align="justify">
			<b>Responsável:</b> Equipe de GPP.<br>
			<b>Procedimentos:</b>Os dados são calculados e comparados com a seção de tolerância definida abaixo.<br>
		</p>
	</td>
  </tr>
  <tr>
    <td><b>Meta</b></td>
    <td>Nível >= 4, para cada membro</td>
  </tr>
  <tr>
    <td><b>Tolerância</b></td>
    <td>
		<ul>
			<li><= 2: Intolerável. Necessário buscar formas de melhorar a motivação do membro em questão.</li>
			<li>3: Tolerável. Mesmo assim, se possível, buscar formas de melhorar a motivação do membro.</li>
			<li>>= 4: Tolerável. O membro está, provavelmente, motivado com o projeto.</li>
			</ul>
	</td>
  </tr>
  <tr>
    <td><b>Classificação ISO Série 25000</b></td>
    <td>
		Não se aplica
	</td>
  </tr>
</table>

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

## Qualidade dos Documentos

<table>
  <tr>
    <th>Atividade</th>
    <th>Responsável</th>
  </tr>
  <tr>
    <td>Produção da documentação</td>
    <td>Todos os membros do grupo</td>
  </tr>
  <tr>
    <td rowspan="2">Revisão da documentação</td>
    <td>GPP</td>
  </tr>
  <tr>
    <td>Coaches</td>
  </tr>
  <tr>
    <td>Correção da documentação</td>
    <td>Membros responsáveis pelo documento produzido</td>
  </tr>
  <tr>
    <td rowspan="3">Propor melhorias</td>
    <td>Todos os membros do grupo</td>
  </tr>
  <tr>
    <td>Coaches</td>
  </tr>
  <tr>
    <td>Professora</td>
  </tr>
</table>

## Qualidade do Código

<table>
  <tr>
    <th>Atividade</th>
    <th>Responsável</th>
  </tr>
  <tr>
    <td rowspan="2">Coletar dados</td>
    <td>Matheus de Oliveira</td>
  </tr>
  <tr>
    <td>Stefânia Bezerra</td>
  </tr>
  <tr>
    <td>Interpretação dos dados coletados</td>
    <td>Matheus de Oliveira</td>
  </tr>
  <tr>
    <td></td>
    <td>Stefânia Bezerra</td>
  </tr>
  <tr>
    <td rowspan="2">Analisar resultados das medições</td>
    <td>Iolane Andrade</td>
  </tr>
  <tr>
    <td>Thiago Félix</td>
  </tr>
  <tr>
    <td rowspan="2">Revisão de código</td>
    <td>Thiago Félix</td>
  </tr>
  <tr>
    <td>Gabriel Viana</td>
  </tr>
  <tr>
    <td>Refatoração do código</td>
    <td>Membros que desenvolveram</td>
  </tr>
  <tr>
    <td>Propor melhorias</td>
    <td>Todos os membros da equipe</td>
  </tr>
</table>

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
