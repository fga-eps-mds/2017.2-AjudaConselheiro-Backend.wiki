Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
28/08/2017|0.2|Estruturação do documento|Filipe Dias|
31/08/2017|0.3|Criação Tópicos 10 e 11|Caio Azevedo|
31/08/2017|0.4|Criação Tópicos 8 e 1.5|Thiago Ferreira|
31/08/2017|0.5|Criação Tópicos 1.1,1.2, 1.3 e 3|Gustavo Carvalho e Gabriel Ziegler|
01/09/2017|0.6|Criação Tópicos 4, 4.1|João Carlos Porto dos Reis|

1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
2. [Representação da Arquitetura](#2-representação-da-arquitetura)
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
    * 4.1 [Realizações de Casos de Uso](#41-realizações-de-casos-de-uso)
5. [Visão Lógica](#5-visão-lógica)
    * 5.1 [Visão Geral](#51-visão-geral)
    * 5.2 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)
6. [Visão de Processos](#6-visão-de-processos)
7. [Visão de Implantação](#7-visão-de-implantação)
8. [Visão de Implementação](#8-visão-de-implementação)
    * 8.1 [Visão Geral](#81-visão-geral)
    * 8.2 [Camadas](#82-camadas)
9. [Visão de Dados (opcional)](#9-visão-de-dados-opcional)
10. [Tamanho e Desempenho](#10-tamanho-e-desempenho)
11. [Qualidade](#11-qualidade)

## 1. Introdução

### 1.1 Finalidade

<p align="justify">O documento em questão tem como objetivo expor a arquitetura que é empregada neste projeto, descrevendo todos os fundamentos aplicados na construção do software e como se dá a interação dos elementos computacionais que o compõe, de modo a estabelecer a estruturação do sistema, que tem como cliente alvo o Tribunal de Contas da União.</p>

### 1.2 Escopo

<p align="justify">O desenvolvimento do projeto tem como referência arquitetural toda a base apresentada neste documento, desde sua organização até a estruturação, expondo a tecnologia utilizada para o desenvolvimento,consequentemente servindo como guia para a evitar a inexatidão e garantir sua coerência.</p>

### 1.3 Definições, Acrônimos e Abreviações

* MVC- Model,view e controller.
* MTV- Model, template e view.
* CSS- Cascading Style Sheets.
* HTML- Hypertext Markup Language.
* HTTP- Hypertext Transfer Protocol.

### 1.4 Referências

*[Esta subseção deve apresentar uma lista completa de todos os documentos mencionados no Documento de Arquitetura de Software. Cada documento deve ser identificado por título, número de relatório (se aplicável), data e organização responsável pela publicação. Especifique as fontes das quais é possível obter referências. Essas informações podem ser fornecidas por um anexo ou outro documento.]*

### 1.5 Visão Geral

<p align = "justify">O documento visa aprofundar e clarificar os escopos do projeto, trazendo maior detalhes a respeito dos requisitos do mesmo e sua arquitetura. Este abordará na respectiva sequência, a arquitetura do projeto, as metas estabelecidas para o mesmo assim como as restrições para a arquitetura, os casos de uso, a visão lógica geral e de design, de processos, de implantação e implementação, essa abordando as camadas e a visão geral do projeto, a visão de dados, o tamanho e o desempenho do software e sua qualidade.</p>

## 2. Representação da Arquitetura

*[Esta seção descreve qual é a arquitetura de software do sistema atual e como ela é representada. Nas Visões de Casos de Uso, Lógica, do Processo, de Implantação e de Implementação, este documento enumera as visões necessárias e, para cada uma delas, explica os tipos de elementos do modelo que contém.]*

## 3. Metas e Restrições de Arquitetura

<p align = "justify">A aplicação do modelo MTV arquitetural no projeto terá como metas e restrições as seguintes:  

* Modularidade: o sistema deve seguir o padrão de arquitetura MTV (model, template, view), em que as interações internas são bem definidas pelos módulos.
* Reusabilidade: o modelo deve possibilitar o reuso de código, o que favorece diretamente na qualidade do software
* Manutenibilidade: a decisão arquitetural em módulos traz maior facilidade na manutenção do software. 
* Utilização do framework Django, versão 1.11.4, associado com python3.
* Utilização do banco de dados MongoDB 3.4.
</p>

## 4. Visão de Casos de Uso

*[Esta seção lista os casos de uso ou cenários do modelo de casos de uso se eles representam uma funcionalidade central e significativa do sistema final ou se têm uma ampla cobertura de arquitetura, ou seja, se experimentam muitos elementos arquiteturais ou se enfatizam ou ilustram um determinado ponto frágil da arquitetura.]*

### 4.1 Realizações de Casos de Uso
### 4.1 Atores de Casos de Uso

| **Ator** | **Descrição** |
| --- | --- |
| **Admin** | O admin irá consultar cadastro e pode excluir ou não |
| **Conselheiro** | O conselheiro poderá, cadastrar, agendar visitas, fazer o checklist das visitas nas escolas|
| **Presidente** | Mesmas funções de um conselheiro (exceto cadastrar) e validação de cadastros dos mesmos|



*[Esta seção ilustra o funcionamento do software, apresentando algumas realizações (ou cenários) de casos de uso selecionadas e explica como os diversos elementos do modelo de design contribuem para a respectiva funcionalidade.]*

## 5. Visão Lógica

*[Esta seção descreve as partes significativas do ponto de vista da arquitetura do modelo de design, como sua divisão em subsistemas e pacotes. Além disso, para cada pacote significativo, ela mostra sua divisão em classes e utilitários de classe. Apresente as classes significativas do ponto de vista da arquitetura e descreva suas responsabilidades, bem como alguns relacionamentos, operações e atributos de grande importância.]*

### 5.1 Visão Geral

[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]

### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

*[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.

Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]*

## 6. Visão de Processos

*[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]*

## 7. Visão de Implantação

*[Esta seção descreve uma ou mais configurações da rede física (hardware) na qual o software é implantado e executado. Ela é uma visão do Modelo de Implantação. Para cada configuração, ela deve indicar no mínimo os nós físicos (computadores, CPUs) que executam o software e as respectivas interconexões (barramento, LAN, ponto a ponto e assim por diante.) Inclua também um mapeamento dos processos da Visão de Processos nos nós físicos.]*

## 8. Visão de Implementação

<p align="justify">No pacote de Templates, serão armazenados todos os arquivos que correspondem a parte visual, sendo estes representados por arquivos de HTML, CSS e Javascript. Neste pacote também será feita a integração do Back-End com o Front-End do projeto, que será feito com a plataforma Angular4.</p>
<p align="justify">Nas pacote das Views, acontecerá a administração de requisições dentro do software, manipulando informações e arquivos, enviando-os para os locais adequados para o processamento da informação e  redirecionando-o de acordo com a informação ou função solicitada dentro do site.</p>
<p align="justify">Com relação ao pacote de Models, este faz a comunicação entre os objetos e o banco de dados, sendo responsável pela manipulação e o comportamento das informações que circulam dentro do software.</p>

### 8.1 Visão Geral

*[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas.]*

### 8.2 Camadas

*[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]*

## 9. Visão de Dados (opcional)

*[Uma descrição da perspectiva de armazenamento de dados persistentes do sistema. Esta seção será opcional se os dados persistentes forem poucos ou inexistentes ou se a conversão entre o Modelo de Design e o Modelo de Dados for trivial.]*

## 10. Tamanho e Desempenho

<p align="justify">No Brasil existem cerca de 7 conselheiros por município, totalizando aproximadamente 80 mil conselheiros, tendo em vista que todos os conselheiros serão cadastrados no sistema e além disso será proporcionado agendamentos disponíveis a cada município. Está prevista uma grande quantidade de acessos e processamento de um grande volume de dados  por parte do nosso software.O desempenho pode ser definido, pela conexão à internet, mas também pela qualidade do código, que seguirá padrões de programação visando uma maior facilidade de manutenção do mesmo.</p>

## 11. Qualidade

<p align="justify">A arquitetura utilizada no sistema tem efeito direto em sua consistência, pois propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código com uma maior facilidade de compreensão e manutenção, seguindo os padrões utilizados na arquitetura MTV (necessária devido à utilização do framework Django), teremos um sistema mais confiável. Além desta ser uma arquitetura com uma grande comunidade por trás torna-se, de certa forma, mais fácil de ocorrer a manutenção da aplicação. O software garantirá a segurança dos dados informados pelo usuário, de modo que esses dados sejam guardados de forma segura e confiável, por meio de padrões de segurança que proporcionará ao usuário sua devida privacidade. Além de disponibilizar ferramentas simples, funcionais e intuitivas ao usuário.</p>
