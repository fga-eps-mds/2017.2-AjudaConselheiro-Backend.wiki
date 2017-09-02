Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
28/08/2017|0.2|Estruturação do documento|Filipe Dias|
31/08/2017|0.3|Criação Tópicos 10 e 11|Caio Azevedo|
31/08/2017|0.4|Criação Tópicos 7 e 1.5|Thiago Ferreira|
31/08/2017|0.5|Criação Tópicos 1.1, 1.2, 1.3 e 3|Gustavo Carvalho e Gabriel Ziegler|
01/09/2017|0.6|Criação Tópicos 4, 4.1|João Carlos|
01/09/2017|0.7|Criação Tópico 5.1.1|Filipe Dias, João Carlos|
01/09/2017|0.8|Alteração Tópicos 1.5 e 7|Thiago Ferreira e Caio Azevedo|
01/09/2017|0.9|Criação tópico 7.1; Desenvolvimento do tópico 2|Caio Azevedo; Amanda Pires|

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
7. [Visão de Implantação](#7-visão-de-implantação)
8. [Visão de Implementação](#8-visão-de-implementação)
    * 8.1 [Visão Geral](#81-visão-geral)
    * 8.2 [Camadas](#82-camadas)
9. [Visão de Dados (opcional)](#9-visão-de-dados-opcional)
10. [Tamanho e Desempenho](#10-tamanho-e-desempenho)
11. [Qualidade](#11-qualidade)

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

* 1. [Template do Documento](https://github.com/DroidFoundry/DroidMetronome/wiki/Documento-de-Arquitetura-de-Software-(DAS))
* 2. <https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django>
* 3. <https://docs.djangoproject.com/en/1.11/faq/general/>
* 4. <https://docs.djangoproject.com/en/1.11/topics/db/models/>
* 5. <https://docs.djangoproject.com/en/1.11/topics/templates/>


## 1.5 Visão Geral

<p align = "justify">O documento visa aprofundar e clarificar os escopos do projeto, trazendo maior detalhes a respeito dos requisitos do mesmo e sua arquitetura. Este abordará na respectiva sequência, a arquitetura do projeto, as metas estabelecidas para o mesmo assim como as restrições para a arquitetura, os casos de uso, a visão lógica geral e de design, de processos, de implementação, essa abordando as camadas e a visão geral do projeto, o tamanho e desempenho do software e sua qualidade.</p>

# 2. Representação da Arquitetura

<p align="justify">O modelo arquitetural utilizado no desenvolvimento da aplicação é o MTV (model-template-view), que é padrão do framework Django. Esse modelo quebra a aplicação em três partes, são elas: o modelo, o template e a visão.</p>
<p align="justify">O MTV tem o objetivo de mapear as entradas, o processamento e as saídas de um programa. É bastante similar ao MVC (model-view-controller) , utilizado no Ruby on Rails, mudando apenas as definições view por template e controller por view.</p>
<p align="justify">A camada de visão recebe os inputs de entrada do usuário e mapeia essas ações que são enviadas ao modelo. Ela também pode fazer manipulações de dados vindos do modelo. O modelo  lida diretamente com os dados da aplicação, é ele que irá fazer alguma alteração no estado de uma informação. O template é a camada que conversa com o usuário, por onde há entrada e saída de informação.</p>
<p align="justify">Para o armazenamento, consulta e alteração de dados da aplicação, será usada a Nuvem Cívica e o MongoDB 3.4 como banco de dados local. A Nuvem cívica é uma API que disponibiliza uma conjunto de serviços REST para servir qualquer aplicativo de cunho social. Foi criada para facilitar o acesso a dados abertos do governo. </p>
<p align="justify">Para exemplificar os conceitos abordados acima, tomemos como base o cadastro de um conselheiro. O template receberá os dados básicos do usuário para cadastro e enviará a camada de visão. Nessa camada, serão mapeadas as ações necessárias para o cadastro e os dados serão enviados ao modelo, que fará o insert nas tabelas corretas da base de dados local (MongoDB). Após isso, na camada de modelo ainda, esses mesmos dados inseridos serão selecionados e enviados na forma de JSON, por meio de um serviço, para a Nuvem Cívica. A camada de modelo manda a resposta a view para ser tratada e enviada ao template, e ser exibida ao usuário.</p>
<p align="justify">A Nuvem Cívica funciona como na imagem, em que o cliente (aplicação) envia uma URL (endpoint) para acessar os serviços da API (nuvem cívica), e tem como retorno um objeto na forma de um JSON.</p>

![](https://conselhotcu.files.wordpress.com/2017/09/yyygt.png)

[Fonte da imagem](https://pt.stackoverflow.com/questions/86399/qual-a-diferen%C3%A7a-entre-endpoint-e-api)


<p align="justify">Na imagem abaixo, está ilustrada a comunicação entre as camadas do modelo MTV.</p>

![](https://conselhotcu.files.wordpress.com/2017/09/si8ly3rgt026cdy3wwbf_mtv1.png)

[Fonte da imagem](https://pt.stackoverflow.com/questions/86399/qual-a-diferen%C3%A7a-entre-endpoint-e-api)

# 3. Metas e Restrições de Arquitetura

<p align = "justify">A aplicação do modelo MTV arquitetural no projeto terá como metas e restrições as seguintes:  

* Modularidade: o sistema deve seguir o padrão de arquitetura MTV (model, template, view), em que as interações internas são bem definidas pelos módulos.
* Reusabilidade: o modelo deve possibilitar o reuso de código, o que favorece diretamente na qualidade do software
* Manutenibilidade: a decisão arquitetural em módulos traz maior facilidade na manutenção do software. 
* Utilização do framework Django, versão 1.11.4, associado com python3.
* Utilização do banco de dados MongoDB 3.4.
</p>

# 4. Visão de Casos de Uso

![](https://conselhotcu.files.wordpress.com/2017/09/captura-de-tela-2017-09-01-acc80s-14-10-25.png)

## 4.1 Atores de Casos de Uso

| **Ator** | **Descrição** |
| --- | --- |
| **Administrador** | O administrador irá consultar cadastro e pode excluir ou não |
| **Conselheiro** | O conselheiro poderá, cadastrar, agendar visitas, fazer o checklist das visitas nas escolas|
| **Presidente** | Mesmas funções de um conselheiro (exceto cadastrar) e validação de cadastros dos mesmos|

# 5. Visão Lógica
## 5.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
* 5.1.1 Classe

![](https://conselhotcu.files.wordpress.com/2017/09/2017-09-01-15-03-59.jpg?w=840)

* 5.1.2 Pastas

![](https://conselhotcu.files.wordpress.com/2017/09/2017-09-01-15-37-00.jpg?w=768)

# 6. Visão de Processos

*[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]*

# 7. Visão de Implementação
<p align = "justify>Neste projeto será adotado um sistema de arquitetura em camadas, especificamente o MTV (Model, Template, View), própria do framework Django, que é, basicamente, uma variação do sistema MVC (Model, View, Controller). De acordo como o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. Essa separação por camadas tem por objetivo tornar cada camada independente logicamente uma das outras, tendo em vista que cada uma possa ser modificada sem proporcionar uma alteração no funcionamento da outra.</p>
<p align="justify">No pacote de Templates, serão armazenados todos os arquivos que correspondem a parte visual, sendo estes representados por arquivos de HTML, CSS e Javascript. Neste pacote também será feita a integração do Back-End com o Front-End do projeto, que será feito com a plataforma Angular4.</p>
<p align="justify">Nas pacote das Views,  acontecerá a administração de requisições dentro do software, manipulando informações e arquivos, enviando-os para os locais adequados para o processamento da informação e  redirecionando-o de acordo com a informação ou função solicitada dentro do site.</p>
<p align="justify">Com relação ao pacote de Models, este faz a comunicação entre os objetos e o banco de dados, sendo responsável pela manipulação e o comportamento das informações que circulam dentro do software.</p>

# 7.1. Visão Geral

* Camada de Apresentação da aplicação: <p align="justify">Té a página principal, onde tem a opção do usuário se cadastrar ou efetuar login, solicitar um agendamento e acessar o checklist.</p>

* Camada de cadastro: <p align="justify">Onde o usuário coloca algumas informações pedidas pelo sistema para efetuar a criação da sua conta.</p>

* Camada de login: <p align="justify">Onde o usuário coloca seu username e password para entrar na conta.</p>

* Camada de autenticação de usuário: <p align="justify">Onde os dados são verificados, e validados para assim poder ser possível executar as ações que o sistema proporciona, em caso de erro na autenticação a exceção é acionada.</p>

* Camada de perfil do usuário: <p align="justify">Ali o usuário terá um página para funções de editar perfil as informações do seu perfil ou excluí-las.</p>

* Camada de Agendamento: <p align="justify">Nessa camada o usuário poderá fazer agendamentos, preenchendo os campos necessários para executar tal ação.</p>

* Camada de edição de Agendamento: <p align="justify">Aqui pode ser editado informações do agendamento e de sua possível exclusão, caso o usuário deseje.</p>

* Camada de Checklist: <p align="justify">Nesta camada o usuário preenche os dados necessários para concluir o Checklist, é validado e confirmado o preenchimento pelo sistema.</p>

* Camada do banco de dados do usuário: <p align="justify">Esta camada é onde ficará armazenada os dados do usuário.</p>

* Camada do banco de dados dos projetos: <p align="justify">Onde ficará armazenada os dados dos projetos.</p>

* Camada de autenticação: <p align="justify">A camada fará todo o tratamento referente a validação dos dados correspondentes ao preenchimento por conta do usuário.</p>

# 8. Tamanho e Desempenho

<p align="justify">No Brasil existem cerca de 7 conselheiros por município, totalizando aproximadamente 80 mil conselheiros, tendo em vista que todos os conselheiros serão cadastrados no sistema e além disso será proporcionado agendamentos disponíveis a cada município. Está prevista uma grande quantidade de acessos e processamento de um grande volume de dados  por parte do nosso software.O desempenho pode ser definido, pela conexão à internet, mas também pela qualidade do código, que seguirá padrões de programação visando uma maior facilidade de manutenção do mesmo.</p>

# 9. Qualidade

<p align="justify">A arquitetura utilizada no sistema tem efeito direto em sua consistência, pois propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código com uma maior facilidade de compreensão e manutenção, seguindo os padrões utilizados na arquitetura MTV (necessária devido à utilização do framework Django), teremos um sistema mais confiável. Além desta ser uma arquitetura com uma grande comunidade por trás torna-se, de certa forma, mais fácil de ocorrer a manutenção da aplicação. O software garantirá a segurança dos dados informados pelo usuário, de modo que esses dados sejam guardados de forma segura e confiável, por meio de padrões de segurança que proporcionará ao usuário sua devida privacidade. Além de disponibilizar ferramentas simples, funcionais e intuitivas ao usuário.</p>
