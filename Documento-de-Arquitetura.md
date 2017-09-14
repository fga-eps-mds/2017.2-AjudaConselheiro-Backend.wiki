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
14/09/2017|1.3|Revisão|Caio Azevedo, João Carlos Porto|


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


* HTML- Hypertext Markup Language (Linguagem de marcação de hipertexto).
* SPA- Single Page Application (Aplicação de Página Única).
* DOM- Document Object Model(Modelo de Objeto de Documento).


## 1.4 Referências

*  [Template do Documento](https://github.com/DroidFoundry/DroidMetronome/wiki/Documento-de-Arquitetura-de-Software-(DAS))
*  [Arquitetura do Django](https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django)
*  [General](https://docs.djangoproject.com/en/1.11/faq/general/)
*  [Models](https://docs.djangoproject.com/en/1.11/topics/db/models/)
*  [Templates](https://docs.djangoproject.com/en/1.11/topics/templates/)


## 1.5 Visão Geral

<p align = "justify">O documento visa aprofundar e clarificar os escopos do projeto, trazendo maior detalhes a respeito dos requisitos do mesmo e sua arquitetura. Este abordará na respectiva sequência, a arquitetura do projeto, as metas estabelecidas para o mesmo assim como as restrições para a arquitetura, os casos de uso, a visão lógica geral e de design, de processos, de implementação, essa abordando as camadas e a visão geral do projeto, o tamanho e desempenho do software e sua qualidade.</p>

# 2. Representação da Arquitetura


* Component:
<p align = "justify">Esses Components são uma parte crucial na construção da aplicação, tendo em vista que o Angular é “orientado a Componets”, o programa é subdividido nessas estruturas, cada bloco de funcionalidade será um Component diferente. O Component Raíz (Root) que terá tudo o que contém na aplicação. Uma vantagem nessa divisão da aplicação em pequenas partes, se dá na execução de testes, pois fica mais fácil para testar um pequeno agrupamento do que um maior e mais complexo. Encapsula o Template, data e o comportamento de uma view.</p>

* Data Binding:
<p align = "justify">O Data Binding torna possível a comunicação dos Components com os Tamplates através da associação dos dados provenientes dos Components com os componentes em HTML vindo dos Templates para indicar a Angular como conectar ambos os lados.</p>

* Router:
<p align = "justify">O Angular é caracterizado como um SPA, uma aplicação de uma página, porém isso não impede a aplicação de possuir várias telas, por meio de um processo de roteamento denominado Router torna-se possível a navegação nessas páginas possibilitando a troca de páginas sem ferir a essência SPA.</p>

# 3. Metas e Restrições de Arquitetura

<p align = "justify">O sistema deve suportar os navegadores mais populares pelos usuários como, Mozilla Firefox, Safari, Opera, Microsoft Edge, Internet Explorer(Por ser pré instalado nas versões mais antigas como o windows 8 e anteriores) e por último e o mais desejável ao uso, o Google Chrome por ser desenvolvido pela mesma empresa que fornece o Angular, assim trazendo uma maior eficiência e garantindo total suporte para as aplicações.</p>
<p align = "justify">O sistema deve suportar os navegadores mais populares pelos usuários como, Mozilla Firefox, Safari, Opera, Microsoft Edge, Internet Explorer(Por ser pré instalado nas versões mais antigas como o windows 8 e anteriores) e por último e o mais desejável ao uso, o Google Chrome por ser desenvolvido pela mesma empresa que fornece o Angular, assim trazendo uma maior eficiência e garantindo total suporte para as aplicações.</p>
<p align = "justify">Os poderosos recursos e capacidades do Angular permite criar aplicativos web complexos, personalizáveis, modernos, sensíveis e amigáveis. </p>
<p align = "justify">Angular 4 simplesmente é a versão mais recente do framework Angular e simplesmente uma atualização para Angular 2.</p>
<p align = "justify">Angular oferece uma abordagem de desenvolvimento muito mais flexível e modular, garantindo assim uma boa manutenção de um código de fácil entendimento.
Para o funcionamento da aplicação web, é necessário conexão com a internet e garantindo o total funcionamento para 80 mil usuários usufruindo do sistema instantaneamente.</p>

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

<p align="justify">A arquitetura utilizada no sistema tem efeito direto em sua consistência, pois propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código com uma maior facilidade de compreensão e manutenção, seguindo os padrões utilizados na arquitetura  de Angular (como citado acima), teremos um sistema mais confiável. Além desta ser uma arquitetura com uma grande comunidade, é o framework adequado para as necessidades do projeto, tendo em vista o foco no desenvolvimento do Front-end para criar aplicativos em HTML, além de possuir uma linguagem como TypeScript que compila JavaScript. O software garantirá a segurança dos dados informados pelo usuário, de modo que esses dados sejam guardados de forma segura e confiável, por meio de padrões de segurança que proporcionará ao usuário sua devida privacidade. Além de disponibilizar ferramentas simples, funcionais e intuitivas ao usuário.</p>
