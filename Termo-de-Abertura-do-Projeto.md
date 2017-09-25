Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
20/08/2017|0.2|Recursos humanos|Iolane Andrade|
26/08/2017|0.3|Preenchimento parcial do documento|Stefania Bezerra|
28/08/2017|0.4|Introdução, Justificativa e Partes Interessadas|Thiago Felix|
31/08/2017|0.5|Descrição,Escopo, Riscos, Cronograma|Stefania Bezerra|
08/09/2017|0.6| Aquisições e serviços|Stefania Bezerra; Iolane Andrade|
08/09/2017|1.0|Estratégia de comunicação|Thiago Felix|

# Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#1-introdu%C3%A7%C3%A3o)
2. [Justificaticativa](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#2-justificativa-do-projeto)
3. [Objetivo](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#3-objetivos-do-projeto)
* 3.1 [Objetivos Gerais](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#31-objetivos-gerais)
* 3.2 [Objetivos Específicos](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#32-objetivos-espec%C3%ADficos)
4. [Descrição do projeto](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#4-descri%C3%A7%C3%A3o-do-projeto)
5. [Partes interessadas](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#5-partes-interessadas)
6. [Escopo do projeto](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#6-escopo-do-projeto)
    * 6.1 [Dentro do Escopo](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#61-dentro-do-escopo)
    * 6.2 [Fora do Escopo](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#62-fora-do-escopo)
7. [Estratégia de Comunicação](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#7-estrat%C3%A9gia-de-comunica%C3%A7%C3%A3o)
8. [Recursos do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#8-recursos-do-projeto)
    * 8.1 [Recursos Humanos](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#81-recursos-humanos)
    * 8.2 [Aquisições e serviços](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#82-aquisi%C3%A7%C3%B5es-e-servi%C3%A7os)
    * 8.3 [Custo Total](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Termo-de-Abertura-do-Projeto#83---custo-total)
9. [Riscos Iniciais](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#9-riscos-iniciais)
10. [Cronograma e Marcos](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#10-cronograma-e-marcos)

[Referências](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Termo-de-Abertura-do-Projeto#refer%C3%AAncias)

<a name="Introdução"></a>
# 1. Introdução

<p align="justify">O Programa Nacional de Educação Alimentar (PNAE) é responsável por oferecer merenda e educação alimentar a todas as escolas estaduais e municipais. O governo repassa recursos financeiros às escolas de acordo com sua necessidade, durante dez meses ao ano. </p>

<p align="justify">Para o acompanhamento e monitoramento do uso dos recursos repassados às escolas, foi criado o Conselho de 
Alimentação Escolar (CAE). Este conselho é formado por pessoas voluntárias, as quais fazem visitas em escolas para avaliar as condições das instalações e merenda das mesmas.
Atualmente, as anotações das visitas são feitas no papel, utilizando checklists. Estas checklists não são padronizadas para todo o Brasil, cada conselho tem sua própria checklist. As marcações de visitas são feitas presencialmente.</p>

<a name="Justificativa do Projeto"></a>
# 2. Propósito ou justificativa do Projeto

<p align="justify">A Secretaria de Controle Externo da Educação busca pela padronização das checklists por todo o Brasil, pela informatização dos dados gerados para que fiquem mais acessíveis quando solicitado. Também é do interesse deles saber dados estatísticos sobre o que é colhido dos conselheiro e também da utilização da própria aplicação, a qual será implantada gradativamente.</p>

<p align="justify">Assim sendo, é necessário o desenvolvimento de uma aplicação web que funcionará integralmente com a aplicação mobile, a ser desenvolvida por terceiros. Deseja-se que todas as atividades possam ser realizadas nessa aplicação web, desde o agendamento de uma visita à geração de relatórios pelos conselheiros.</p>

<a name="Objetivos do Projeto"></a>
# 3. Objetivos do Projeto

* O projeto tem como objetivo criar um website que tenha como funcionalidades principais auxiliar os conselheiros a realizarem um melhor acompanhamento durante as realizações das visitas nas escolas. Esse auxílio seria realizado por meio de agendamento de visitas nas escolas, realização de _checklists_, registar as escolas que já foram visitadas, enviar e-mail para a vigilância sanitária, geração de relatórios,  entre outros.
* Disponibilizar informações aos conselheiros
* Fazer a integração de dados com a Nuvem Cívica, com requisições e envios de dados
* A aplicação deverá ter uma cobertura de teste de no mínimo 90% e integração com a Nuvem Cívica do TCU.

<a name="Objetivos Gerais"></a>
##  3.1 Objetivos Gerais
Desenvolver uma aplicação web para auxiliar as atividades dos conselheiros do CAE.

<a name="Objetivos Específicos"></a>
##  3.2 Objetivos Específicos
Cadastro dos presidentes e conselheiros do CAE
* Realização de agendamentos de visitas
* Realização de checklist
* Realização de relatórios

<a name="Descrição do projeto"></a>
# 4. Descrição do projeto
O projeto tem como finalidade criar um website que tenha como funcionalidades principais auxiliar os conselheiros a realizarem um melhor acompanhamento durante as realizações das visitas nas escolas. Esse auxílio seria realizado por meio de agendamento de visitas nas escolas, realização de checklists, registar as escolas que já foram visitadas, enviar e-mail para a vigilância sanitária, geração de relatórios, entre outros.

<a name="Partes interessadas"></a>
# 5. Partes interessadas
* TCU - Tribunal de Contas da União
* CAE - Conselho de Alimentação Escolar
* GPP - Gestão de Portfólios e  Projetos
* MDS - Métodos de Desenvolvimento de  Software

<a name="Escopo do projeto"></a>
# 6. Escopo do projeto

<a name="Dentro do Escopo"></a>
## 6.1 Dentro do Escopo
* Cadastro Presidente e Conselheiro
* Realização de checklists
* Agendamento de visitas 
* Geração de relatórios

<a name="Fora do Escopo"></a>
## 6.2 Fora do Escopo
* Canal de Denúncias
* Link para comunicação entre os conselheiros
* Disponibilização da cartilha
* Envio de e-mail para a vigilância sanitária

<a name="Estratégia de Comunicação"></a>
# 7. Estratégia de Comunicação

|Ferramenta|Evento|Envolvidos|Descrição|
|---|---|---|---|
|Email|Contato com cliente|Equipe de gerenciamento e cliente|Utilizado para receber informações do cliente e marcar reuniões|
|Telegram|Mensagens internas de curto e longo prazo|Equipes de gerenciamento de desenvolvimento|Mensageiro para troca de mensagens entre os membros de desenvolvimento e gerenciamento|
|Hangouts|Reuniões não presenciais|Equipes de gerenciamento e desenvolvimento e cliente|Realização de reuniões não presenciais|
|GitHub|Documentação|Equipes de gerenciamento e desenvolvimento e demais envolvidos|Serão disponibilizados as documentações desenvolvidas durante o projeto para o fácil acesso dos demais interessados|
|Google Drive|Documentação|Equipes de gerenciamento e desenvolvimento|Antes de serem postados na wiki, os documentos serão desenvolvidos através do Google Drive|
|Slack|Comunicação externa|Equipes de gerenciamento e desenvolvimento, coaches e professora|Recados importantes relacionados às disciplinas serão compartilhados por esse meio|

<a name="Recursos do Projeto"></a>
# 8. Recursos do Projeto

<a name="Recursos Humanos"></a>
## 8.1 Recursos Humanos
<p align="justify">O custo relativo aos recursos humanos está ligado ao número de membros envolvidos na gerência e desenvolvimento e consultoria do produto.</p>

<p align="justify">O salário de cada membro será calculado com base no custo de um discente para a Universidade de Brasília (UnB), campus Gama. Segundo estudo realizado pela Fernanda Silva de Araújo, graduada em Ciências Contábeis na Universidade de Brasília no ano de 2016 referente aos valores de 2011 à 2014, um aluno da Faculdade Gama (FGA) custa cerca de R$ 7.642,00 por ano à UnB. Com base nesse valor, temos que cada aluno custa R$ 636,83 ao mês.</p>

<p align="justify">As disciplinas de Método de Desenvolvimento de Software(MDS) e de Gestão de Portfólio de Projetos de Software(GPP) prevê cerca de 10 horas semanais de trabalho extraclasse para que cada membro obtenha sucesso ou seja, 40 horas mensais. Com base nas horas previstas de trabalho pela disciplina e o custo mensal de um discente para a FGA, obtemos o valor de R$ 15.92 hora.</p>
<p align="justify">O Custo estimado do projeto será orçado em cima de 19 semanas de trabalho que equivale à duração da disciplina.</p>

-|Número de membros|Horas por semana|Semanas|Custo por hora|Custo final|
---------|------|---------|--------|---------|---------
Membro(Metodologia tradicional)|12|12|6|R$ 15.92|R$ 13754.88
Membro(Metodologia ágil)|12|15|13|R$ 15.92|R$ 37252.8
Coach|1|2|19|R$ 15.92|R$ 604.96
-|-|-|-|Total|R$ 51612.64

<a name="Aquisições e serviços"></a>
## 8.2 Aquisições e serviços
<p align="justify">Esta seção referem-se a todos os custos relacionados as aquisições e serviços necessários para o projeto.</p>

<p align="justify">Os cálculo dos valores referentes aos notebooks e desktops da equipe se basearam no somatório de cada item que cada membro possui. Cada máquina possui requisitos mínimos para elaboração do projeto e ambiente configurado para o desenvolvimento pleno do produto.</p>

<p align="justify">Itens como canetas hidrográficas, pincel para quadro branco, cartolinas, post-it, entre outros, são necessários para o gerenciamento do projeto e visibilidade do status do projeto durante a fase de desenvolvimento.</p>

<p align="justify">Os serviços de banda larga e servidor são extremamente importantes para o desenvolvimento e disponibilidade do projeto. Para o cálculo da banda larga foi considerado uma banda larga de 35 megas, fornecida pela OI pelo valor unitário de R$ 84.90 ao mês, multiplicando esse valor por membro e por duração do projeto. Já o servidor foi considerado o valor de do plano escolhido no Droplet Digital Ocean que custa US$ 5.00, convertido para o valor do real na cotação do início de setembro onde o dólar custava R$ 3.09. Desta forma o servidor custa R$ 15.45 ao mês, e este valor foi multiplicado pelo tempo restante do projeto a partir de setembro, onde ele começa a ser necessário.</p>

<p align="justify">Há também o custo mensal de energia elétrica gasta. Para o seu cálculo foi considerado que o preço do kWh seria de aproximadamente R$ 0.608.</p> 

<p align="justify">Considerando o consumo energético de uma pequena empresa semelhante ao de uma residência temos que o consumo de uma casa com 12 pessoas (número de membros do projeto) seja de aproximadamente 600 kWh e a duração do projeto é de 5 meses. temos que:</p>

    600kWh * R$ 0.608 * 5 meses = R$ 1824.00

<p align="justify">Levando em consideração todos esses itens, temos a tabela abaixo onde está mais detalhado os valores de cada tópico e o valor final correspondendo à R$ 39097.88.</p>

Item|Descrição|Preço|Quantidade|Total/item (R$)
---------|------|---------|--------|---------
Dell Inspirion 14 7000|Processador: 7ª geração do Processador Intel® Core™ i5-7200U (2.5 GHz expansível até 3.1 GHz, Cache de 3 MB).Memoria RAM: 8GB, DDR4, 2400MHz (Velocidade máxima de 2133MHz devido ao barramento do processador).HD: Disco rígido de 1 TB (5400 RPM).| R$ 3199|1| R$ 3199
MacBook Air|11-inh, Mid 2013. Mac OS x sierra|R$ 1569|1|R$ 1569
Dell Inspiron I14-5458-D37P|Intel:registered: Core:tm: i5-5200U,8GB, 1TB, Leitor de Cartões, HDMI,Wireless, Bluetooth, Webcam, LED 14" e Linux|R$ 1859|1|R$ 1859
E557151AF Acer|Processador: intel core i5 5200U 5°geraçao,HD: 1TB,RAM: 4GB,SO: Windows 10 e Ubuntu 16.04|R$ 1799|1|R$ 1799
Dell vostro 5470|Processador: Intel core i5-4210U dual-core de 1.7GHz,RAM: 4GB,HD: 500GB|R$ 2199|1|R$ 2199
Samsung RV411|Processador Intel i5 6600k,Memória 8gb ram DDR4,1 HD 500gb,1 SSD 120gb,Windows 10 pro|R$ 4,800|1|R$ 4,800
PC Personalizado|1tb, Gtx 1050ti, 8gb de ram, Dual Boot windows 10 pro e Ubuntu 16.04.03|R$ 3500|1|R$ 3500
Dell Inspiron i15 5547 a30|Intel Core i7 - 16GB, 1TB Windows 8.1 LED 15,6,HDMI Placa Vídeo 2GB|R$ 2969.99|1|R$ 2969.99
Dell inspiron 15|intel core i7 com placa GeForce 930|R$ 3500|1|R$ 3500
ASUS N56JR|Intel i7, 1TB, 16gb ram|R$ 3200|1|R$ 3200
Dell inspiron|Intel® Core™ i5-3337U CPU @ 1.80GHz × 4,HD: 1TB,RAM: 6 GB|R$ 2100|1|R$ 2100
pincel quadro branco|Kit com 4 pinceis para quadro branco(1 vermelho, 1 azul e 2 pretos)|R$ 15.9|1|R$ 15.9
post-it|Bloco Adesivo Post-it Novas Cores- 38 mm x 50 mm- 4 unidades de 100 folhas cada(total 400 folhas) PT 4 UN|R$ 11.3|1|R$ 11.3
Caneta hidrográfica|kit Caneta para retro-projetor c/6 cores 2mm 10303 Pilot PT 6 UN|R$ 17.8|1|R$ 17.8
Fita adesiva|Fita adesiva multiuso 48mmx05m silver tape branca Adelbras PT 1 UN|R$ 5.6|1|R$ 5.6
Cartolina|Cartolinas brancas|R$ 0.75|6|R$ 4.5
CEB|por 5 meses|R$ 364.8|1|R$ 1.824
Banda larga OI|12 por 5 meses|R$ 84.9|12|R$ 5.094
Droplet Digital Ocean (mês)|1 por 4 meses|R$ 15.45|1|R$ 61.8
-|-|-|Total|R$ 39.097.88

<a name="Custo Total"></a>
## 8.3 - Custo Total
<p align="justify">Considerando os valores orçados para Recursos Humanos, Aquisições e Serviços e considerando uma margem de erro de 20%, temos que o orçamento para a realização de todo o projeto é de  R$ 108852.62 (cento e oito mil oitocentos e cinquenta e dois mil reais e sessenta e dois centavos).</p>

<a name="Riscos Iniciais"></a>
# 9. Riscos Iniciais

Riscos|Plano de Ação
---------|------
Equipes com pouca experiência com as tecnologias|Equipes com pouca experiência com as tecnologias
Equipe de GPP com pouca experiência de gerência|Procurar ajuda da professora e dos coaches para o melhor entendimento e andamento da gerência
Equipe de GPP sem experiência de gerência de um grupo grande|Melhorar a comunicação e a integração entre os membros da equipe
Tamanho da equipe|Melhorar a comunicação, para evitar perda de informação sobre o projeto

<a name="Cronograma e Marcos"></a>
# 10. Cronograma e Marcos

Ponto de Controle|Data|Resumo
---------|------|------
Primeira entrega|30/09/2017|Entrega dos documentos de gerência e das funcionalidades mais fundamentais do sistema
Segunda entrega|13/12/2017|Entrega de todas as funcionalidades proposta no projeto

<a name="Referências"></a>
# Referências
ARAÚJO, F.S.Análise da variação do custo aluno da Universidade de Brasília nos anos de 2011 a 2014. Brasília: Universidade de Brasília – UnB, Faculdade de Economia, Administração e Contabilidade – FACE. Departamento de Ciências Contábeis e Atuariais - CCA. 2016
Disponível em: <http://bdm.unb.br/bitstream/10483/14169/1/2016_FernandaSilvadeAraujo_tcc.pdf> acesso em agosto de 2017.
