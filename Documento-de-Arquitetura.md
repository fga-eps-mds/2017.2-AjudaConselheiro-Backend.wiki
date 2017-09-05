Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
28/08/2017|0.2|Estruturação do documento|Filipe Dias|
31/08/2017|0.2|Criação Tópicos 10 e 11|Caio Azevedo|
31/08/2017|0.3|Criação Tópicos 7 e 1.5|Thiago Ferreira|
31/08/2017|0.4|Criação Tópicos 1.1, 1.2, 1.3 e 3|Gustavo Carvalho e Gabriel Ziegler|
01/09/2017|0.5|Criação Tópicos 4, 4.1|João Carlos|
01/09/2017|0.6|Criação Tópico 5.1|Filipe Dias, João Carlos|
01/09/2017|0.7|Alteração Tópicos 1.5 e 7|Thiago Ferreira e Caio Azevedo|
01/09/2017|1.0|Criação tópico 7.1; Desenvolvimento do tópico 2|Caio Azevedo, Amanda Pires e Gabriel Ziegler|
02/09/2017|1.1|Criação tópico 6|Gustavo Carvalho|
04/09/2017|1.2|Revisão|Filipe Dias, Caio Azevedo, Gabriel Ziegler|


1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
2. [Representação da Arquitetura](#2-representação-da-arquitetura)
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
    * 4.1 [Atores de Casos de Uso](#41-atores-de-casos-de-uso)
5. [Visão Lógica](#5-visão-lógica)
    * 5.1 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#51-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)
6. [Visão de Processos](#6-visão-de-processos)
7. [Visão de Implementação](#7-visão-de-implementação)
    * 7.1 [Visão Geral](#71-visão-geral)
8. [Tamanho e Desempenho](#8-tamanho-e-desempenho)
9. [Qualidade](#9-qualidade)

# 1. Introdução

## 1.1 Finalidade

<p align="justify">O documento em questão tem como objetivo expor a arquitetura que é empregada neste projeto, descrevendo todos os fundamentos aplicados na construção do software e como se dá a interação dos elementos computacionais que o compõe, de modo a estabelecer a estruturação do sistema, que tem como cliente alvo o Tribunal de Contas da União.</p>

## 1.2 Escopo

<p align="justify">O desenvolvimento do projeto tem como referência arquitetural toda a base apresentada neste documento, desde sua organização até a estruturação, expondo a tecnologia utilizada para o desenvolvimento,consequentemente servindo como guia para a evitar a inexatidão e garantir sua coerência.</p>

## 1.3 Definições, Acrônimos e Abreviações

* MVC- Model,view e controller.
* MTV- Model, template e view.
* CSS- Cascading Style Sheets.
* HTML- Hypertext Markup Language.
* HTTP- Hypertext Transfer Protocol.

## 1.4 Referências

*  [Template do Documento](https://github.com/DroidFoundry/DroidMetronome/wiki/Documento-de-Arquitetura-de-Software-(DAS))
*  [Arquitetura do Django](https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django)
*  [General](https://docs.djangoproject.com/en/1.11/faq/general/)
*  [Models](https://docs.djangoproject.com/en/1.11/topics/db/models/)
*  [Templates](https://docs.djangoproject.com/en/1.11/topics/templates/)


## 1.5 Visão Geral

<p align = "justify">O documento visa aprofundar e clarificar os escopos do projeto, trazendo maior detalhes a respeito dos requisitos do mesmo e sua arquitetura. Este abordará na respectiva sequência, a arquitetura do projeto, as metas estabelecidas para o mesmo assim como as restrições para a arquitetura, os casos de uso, a visão lógica geral e de design, de processos, de implementação, essa abordando as camadas e a visão geral do projeto, o tamanho e desempenho do software e sua qualidade.</p>

# 2. Representação da Arquitetura

<p align="justify">O modelo arquitetural utilizado no desenvolvimento do back-end da aplicação é o MTV (model-template-view), que é padrão do framework Django e para o front-end será utilizada a arquitetura MVC (model-view-controller) do framework AngularJS. Esses modelos partem a aplicação em três módulos para o back-end e três módulos para o front-end.</p>
<p align="justify">O MTV tem o objetivo de mapear as entradas, o processamento e as saídas de um programa. É bastante similar ao MVC, utilizado no AngularJS e em vários outros frameworks, mudando a nomenclatura das definições de view para template e controller para view.</p>
<p align="justify">A comunicação desses dois lados (back end e front end) da aplicação será feita através de uma API no back end criada com Django REST framework que o AngularJS chamará para que essa integração ocorra.</p>
<p align="justify">O front-end é a camada que conversa com o usuário, por onde há entrada e saída de informação.</p>
<p align="justify">Para o armazenamento, consulta e alteração de dados da aplicação, será usada a Nuvem Cívica e o MongoDB 3.4 como banco de dados local. A Nuvem cívica é uma API que disponibiliza uma conjunto de serviços REST para servir qualquer aplicativo de cunho social. Foi criada para facilitar o acesso a dados abertos do governo. </p>
<p align="justify">Para exemplificar os conceitos abordados acima, tomemos como base o cadastro de um conselheiro. O front-end receberá os dados básicos do usuário para cadastro e enviará para o back-end por meio da API. Nessa camada, serão mapeadas as ações necessárias para o cadastro e os dados serão enviados ao modelo do back-end, que fará o insert nas tabelas corretas da base de dados local (MongoDB). Após isso, na camada de modelo ainda, esses mesmos dados inseridos serão selecionados e enviados na forma de JSON, por meio de um serviço, para a Nuvem Cívica. A camada de modelo manda a resposta a view do back-end para ser tratada e retornada ao front-end, e ser exibida ao usuário.</p>
<p align="justify">A Nuvem Cívica funciona como na imagem, em que o cliente (aplicação) envia uma URL (endpoint) para acessar os serviços da API (nuvem cívica), e tem como retorno um objeto na forma e um JSON.</p>

![](https://conselhotcu.files.wordpress.com/2017/09/yyygt.png)

[Fonte da imagem](https://pt.stackoverflow.com/questions/86399/qual-a-diferen%C3%A7a-entre-endpoint-e-api)


<p align="justify">Na imagem abaixo, está ilustrada a comunicação entre as camadas do modelo MTV do Django.</p>

![](https://conselhotcu.files.wordpress.com/2017/09/si8ly3rgt026cdy3wwbf_mtv1.png)

[Fonte da imagem](https://pt.stackoverflow.com/questions/86399/qual-a-diferen%C3%A7a-entre-endpoint-e-api)

<p align="justify">
MTV no Django:

 
* Model:  
As Models do MVC e do MVT são equivalentes em responsabilidades.   


* View:  
	A camada View é responsável pela implementação das regras de apresentação e negócio do nosso sistema. É nela onde iremos nos comunicar com a Model e a Template, cadastrando e tratando as informações recebidas. Retornando para o usuário uma resposta, como HTMLs, XML, ou erros encontrados.  


* Template:  
	A camada template não será utilizada neste projeto visto que o retorno de dados para o usuário será efetuado pelo front-end 


Arquitetura MVC no AngularJS:  

![](https://conselhotcu.files.wordpress.com/2017/09/mvc-framework.png?w=275&h=166)


[Fonte da imagem](http://angularjstutorials.net/angularjs_mvc.html)

MVC no AngularJS:


* Model:
Representa as classes de domínio. Leituras e escritas de dados (interface com o banco de dados).


* Controller:
Recebe e processa requisições dos usuários. Controla as models e views a serem utilizadas.


* View:
Exibição de dados para o usuário por meio de uma interface.


</p>

# 3. Metas e Restrições de Arquitetura

<p align = "justify">A aplicação do modelo MTV arquitetural no projeto terá como metas e restrições as seguintes:  

* Modularidade: o sistema deve seguir o padrão de arquitetura MTV (model, template, view), em que as interações internas são bem definidas pelos módulos.
* Reusabilidade: o modelo deve possibilitar o reuso de código, o que favorece diretamente na qualidade do software
* Manutenibilidade: a decisão arquitetural em módulos traz maior facilidade na manutenção do software. 
* Utilização do framework Django, versão 1.11.4, associado com python3.
* Utilização do banco de dados MongoDB 3.4.
* Interação entre front e back-end através de AngularJS e Django REST
</p>

# 4. Visão de Casos de Uso

![](https://conselhotcu.files.wordpress.com/2017/09/usecase.png?w=1024)

## 4.1 Atores de Casos de Uso

| **Ator** | **Descrição** |
| --- | --- |
| **Administrador** | O administrador irá consultar cadastro e poderá gerenciar qualquer informação contida no sistema|
| **Conselheiro** | O conselheiro poderá, cadastrar, agendar visitas, fazer o checklist das visitas nas escolas|
| **Presidente** | Mesmas funções de um conselheiro (exceto cadastrar) e validação de cadastros dos mesmos|

# 5. Visão Lógica
## 5.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
* 5.1.1 Classe

![](https://conselhotcu.files.wordpress.com/2017/09/2017-09-01-15-03-59.jpg?w=840)

* 5.1.2 Pastas

![](https://conselhotcu.files.wordpress.com/2017/09/2017-09-01-15-37-00.jpg?w=768)

# 6. Visão de Processos

![](https://conselhotcu.files.wordpress.com/2017/09/processo.png)

# 7. Visão de Implementação
<p align = "justify>Neste projeto será adotado um sistema de arquitetura em camadas, especificamente o MTV (Model, Template, View), própria do framework Django, que é, basicamente, uma variação do sistema MVC (Model, View, Controller). De acordo como o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. Essa separação por camadas tem por objetivo tornar cada camada independente logicamente uma das outras, tendo em vista que cada uma possa ser modificada sem proporcionar uma alteração no funcionamento da outra.</p>
<p align="justify">No pacote de Templates, serão armazenados todos os arquivos que correspondem a parte visual, sendo estes representados por arquivos de HTML, CSS e Javascript. Neste pacote também será feita a integração do Back-End com o Front-End do projeto, que será feito com a plataforma Angular4.</p>
<p align="justify">Nas pacote das Views,  acontecerá a administração de requisições dentro do software, manipulando informações e arquivos, enviando-os para os locais adequados para o processamento da informação e  redirecionando-o de acordo com a informação ou função solicitada dentro do site.</p>
<p align="justify">Com relação ao pacote de Models, este faz a comunicação entre os objetos e o banco de dados, sendo responsável pela manipulação e o comportamento das informações que circulam dentro do software.</p>

## 7.1 Visão Geral

<p align="justify">Neste projeto será adotado um sistema de arquitetura em camadas, especificamente o MTV (Model, Template, View), própria do framework Django, que é, basicamente, uma variação do sistema MVC (Model, View, Controller). De acordo como o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. Essa separação por camadas tem por objetivo tornar cada camada independente logicamente uma das outras, tendo em vista que cada uma possa ser modificada sem proporcionar uma alteração no funcionamento da outra. O framework adotada oferece uma interface com o banco de dados que permite uma comunicação entre suas classes e o banco. Além disso, a própria estrutura faz resoluções de urls.</p>

![](https://conselhotcu.files.wordpress.com/2017/09/screenshot-from-2017-09-03-13-04-48.png?w=557&h=377)

# 8. Tamanho e Desempenho

<p align="justify">No Brasil existem cerca de 7 conselheiros por município, totalizando aproximadamente 80 mil conselheiros. Tendo em vista que todos os conselheiros serão cadastrados no sistema, será possível agendar reuniões e visitas específicas a cada município. </p>
<p align="justify">Está prevista uma grande quantidade de acessos ao sistema e um grande processamento de  volume de dados por parte do nosso software. Volume este, referente aos dados pessoais de todos os 80 mil possíveis usuários cadastrados no sistema, além dos dados relacionados às funcionalidades de agendamento e checklist.</p>
<p align="justify">O desempenho pode ser definido, com base em análises referentes ao tempo de execução de determinadas ações, como a conexão à internet para o carregamento da página, estruturas desenvolvidas especificamente para a funcionalidade de salvar informações. Além da capacidade de segurança de informação referentes ao banco de dados do software em comunicação com a nuvem cívica.</p>



# 9. Qualidade

<p align="justify">A arquitetura utilizada no sistema tem efeito direto em sua consistência, pois propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e tornam o código fácil de compreender e manter. Seguindo os padrões utilizados na arquitetura MTV (necessária devido à utilização do framework Django) e na arquitetura MVC (necessária devido à utilização do framework AngularJS), teremos um sistema mais confiável. Por esta ser uma arquitetura com uma grande comunidade por trás; torna-se, de certa forma, mais fácil a manutenção da aplicação. O software garantirá a segurança dos dados informados pelo usuário, de modo que esses dados sejam guardados de forma segura e confiável, por meio de padrões de segurança que proporcionarão ao usuário sua devida privacidade. Além de disponibilizar ferramentas simples, funcionais e intuitivas ao usuário.</p>
