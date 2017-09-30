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
14/09/2017|1.3|Revisão|Caio Azevedo, João Carlos Porto, Gabriel Ziegler, Amanda Pires|
15/09/2017|1.3|Revisão|João Carlos Porto|
26/09/2017|1.4|Refatoração do Diagrama de Classes|Filipe Dias|
26/09/2017|1.5|Refatoração da Visão de processos|Amanda Pires|
27/09/2017|1.6|Criação Diagrama de Pastas no Tópico 5.1.2|Thiago Ferreira|
30/09/2017|1.7|Revisão|João Carlos Porto|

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
*  [Documentação Angular](https://angular.io/guide/architecture)
*  [Single Page Applications](https://imasters.com.br/desenvolvimento/single-page-applications-e-outras-maravilhas-da-web-moderna/?trace=1519021197)
*  [Arquitetura Angular](http://kazale.com/curso-angular-2-aula-2-arquitetura/)
*  [Repositório da API Nuvem Cívica](https://github.com/AppCivicoPlataforma/AppCivico)

## 1.5 Visão Geral

<p align = "justify">O documento visa aprofundar e clarificar os escopos do projeto, trazendo maior detalhes a respeito dos requisitos do mesmo e sua arquitetura. Este abordará na respectiva sequência, a arquitetura do projeto, as metas estabelecidas para o mesmo assim como as restrições para a arquitetura, os casos de uso, a visão lógica geral e de design, de processos, de implementação, essa abordando as camadas e a visão geral do projeto, o tamanho e desempenho do software e sua qualidade.</p>

#  2. Representação da Arquitetura
	
<p align = "justify">O framework utilizado para a implementação do front-end do website é o Angular que possui sua própria arquitetura composta por 9 entidades. Antes de entender como a arquitetura foi aplicada, é preciso comentar alguns conceitos abordados no Angular:  
</p>    

* Module:
<p align = "justify">No angular, o módulo é um mecanismo para agrupar componentes, diretivas, pipes e serviços que são relacionados de tal forma que podem ser combinados para criar uma aplicação.
</p>
  
* Component:
<p align = "justify">Esses Components são uma parte crucial na construção da aplicação, tendo em vista que o Angular é “orientado a Components”, o programa é subdividido nessas estruturas, cada bloco de funcionalidade será um Component diferente. O Component Raíz (Root) que terá tudo o que contém na aplicação. Uma vantagem nessa divisão da aplicação em pequenas partes, se dá na execução de testes, pois fica mais fácil para testar um pequeno agrupamento do que um maior e mais complexo. Encapsula o Template, data e o comportamento de uma view.
</p>
  
* Template:
<p align = "justify">Templates são definidos para gerar uma view que possibilita o usuário visualizar dados dos components. O template é composto por HTML que diz ao Angular como renderizar os components.
</p>  

* Metadata:
<p align = "justify">Metadados dizem ao Angular como processar a classe. Por criarmos uma classe em Typescript, precisamos usar metadados através de decorators para que o Angular receba a funcionalidade da classe.
</p>  

* Data Binding:
<p align = "justify">O Data Binding torna possível a comunicação dos Components com os Tamplates através da associação dos dados provenientes dos Components com os componentes em HTML vindo dos Templates para indicar a Angular como conectar ambos os lados.
</p>  

* Directives: 
<p align = "justify">Os templates do angular são dinâmicos, quando o angular os renderiza, transforma o DOM de acordo com as instruções dadas pelos diretivos  
</p>  

* Services:
<p align = "justify">Service  é uma classe que encapsula algum tipo de funcionalidade e a fornece para o restante da aplicação.
</p>  

* Dependency Injection:
<p align = "justify">Dependency injection é uma forma de suprir uma instância de uma classe com as dependências formadas que ela precisa. A maior parte das dependências são serviços.  O angular usa Dependecy Injection para prover novos Components com os serviços que eles necessitam.
</p>  

* Router:
<p align = "justify">O Angular é caracterizado como um SPA, uma aplicação de uma página, porém isso não impede a aplicação de possuir várias telas, por meio de um processo de roteamento denominado Router torna-se possível a navegação nessas páginas possibilitando a troca de páginas sem ferir a essência SPA.
</p>  



<p align = "justify">O Angular será responsável pelo front-end, que é a camada que conversa com o usuário, por onde há entrada e saída de informação.  
	<p align = "justify">Para o armazenamento, consulta e alteração de dados da aplicação, será usada uma API que disponibiliza uma conjunto de serviços REST para servir qualquer aplicativo de cunho social, a Nuvem Cívica, uma API desenvolvida pelo TCU para facilitar o acesso à dados abertos do governo.  
Para exemplificar os conceitos abordados acima, tomemos como base o cadastro de um conselheiro. O front-end receberá os dados básicos do usuário para cadastro, os modelara para formato JSON e os enviará para a Nuvem Cívica pela API. Para receber dados, o Angular se comunicará com a API da Nuvem Cívica por meio de endpoints para receber objetos no formato JSON e os apresentar na tela para o usuário de forma clara e coesa nas Templates.  


![](https://conselhotcu.files.wordpress.com/2017/09/angular.png)
  
<p align = "justify">O Angular será responsável pelo front-end, que é a camada que conversa com o usuário, por onde há entrada e saída de informação.  
	<p align = "justify">Para o armazenamento, consulta e alteração de dados da aplicação, será usada uma API que disponibiliza uma conjunto de serviços REST para servir qualquer aplicativo de cunho social, a Nuvem Cívica, uma API desenvolvida pelo TCU para facilitar o acesso à dados abertos do governo.  
Para exemplificar os conceitos abordados acima, tomemos como base o cadastro de um conselheiro. O front-end receberá os dados básicos do usuário para cadastro, os modelara para formato JSON e os enviará para a Nuvem Cívica pela API. Para receber dados, o Angular se comunicará com a API da Nuvem Cívica por meio de endpoints para receber objetos no formato JSON e os apresentar na tela para o usuário de forma clara e coesa nas Templates.  
</p>

![](https://conselhotcu.files.wordpress.com/2017/09/yyygt.png)

<p align = "justify">A Nuvem Cívica funciona como na imagem, em que o cliente (aplicação) envia uma URL (endpoint) para acessar os serviços da API (nuvem cívica), e tem como retorno um objeto na forma e um JSON.

</p>  
  
# 3. Metas e Restrições de Arquitetura

<p align = "justify">O sistema deve suportar os navegadores mais populares pelos usuários como, Mozilla Firefox, Safari, Opera, Microsoft Edge, Internet Explorer(Por ser pré instalado nas versões mais antigas como o windows 8 e anteriores) e por último e o mais desejável ao uso, o Google Chrome por ser desenvolvido pela mesma empresa que fornece o Angular, assim trazendo uma maior eficiência e garantindo total suporte para as aplicações.</p>
<p align = "justify">Os poderosos recursos e capacidades do Angular permite criar aplicativos web complexos, personalizáveis, modernos, sensíveis e amigáveis. </p>
<p align = "justify">Angular 4 é a versão mais recente do framework Angular e uma atualização direta do Angular 2.</p>
<p align = "justify">Angular oferece uma abordagem de desenvolvimento muito mais flexível e modular, garantindo assim uma boa manutenção de um código de fácil entendimento.
Para o funcionamento da aplicação web, é necessário conexão com a internet e garantindo o total funcionamento para 40 mil acessos diários.</p>

# 4. Visão de Casos de Uso

![](https://conselhotcu.files.wordpress.com/2017/09/casodeuso2.png)

## 4.1 Atores de Casos de Uso

| **Ator** | **Descrição** |
| --- | --- |
| **Administrador** | O administrador irá consultar cadastro e poderá gerenciar qualquer informação contida no sistema|
| **Conselheiro** | O conselheiro poderá, cadastrar, agendar visitas, fazer o checklist das visitas nas escolas|
| **Presidente** | Mesmas funções de um conselheiro (exceto cadastrar) e validação de cadastros dos mesmos|

# 5. Visão Lógica
## 5.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
* 5.1.1 Classe

![](https://conselhotcu.files.wordpress.com/2017/09/class.png?w=840)

* 5.1.2 Diagrama de Pastas

![](https://i.imgur.com/UfxPGhq.png) 


# 6. Visão de Processos

![](https://conselhotcu.files.wordpress.com/2017/09/untitled-diagram.png)

# 7. Visão de Implementação
<p align="justify">O Angular usa o conceito de Single Pages Applications (SPA) o qual, diferente das aplicações antigas que uma nova requisição ao servidor era feita sempre que uma página era solicitada, no SPA as aplicações ficam inteiramente contidas no browser que não precisam fazer requisições de novas páginas no servidor.</p>
<p align="justify">Aplicações feitas com esse framework são estruturadas em quatro subsistemas gerais, são eles: componentes, diretivas, serviços e rotas. Cada subsistema possui uma característica diferente que, integrando-se, formam o Software final.</p>

## 7.1 Visão Geral
<p align="justify">A estrutura geral do software terá as seguintes camadas:</p>
<ul>
    <li>Componentes: um componente é formado, basicamente, por uma classe em Typescript e um template escrito em HTML que são responsáveis por uma parte da tela. </li>
   <p align="justify">A funcionalidade cadastrar funcionário terá uma classe em Typescript, e terá a injeção de serviços para que os dados do usuário sejam mandados por meio de um método POST para a Nuvem Cívica. Cada funcionalidade pode ter vários serviços. Esta funcionalidade terá também um template por onde o usuário se comunicará com a aplicação.</p>
  <li>Diretivas: são usadas para alterar o DOM, estendendo as funcionalidades de um elemento. É uma classe e é aplicada a um elemento informando o nome da diretiva no HTML do elemento que vai contê-la.</li>
   <p align="justify"> Na prática, podemos ter como exemplo o agendamento de uma visita. No    campo para preencher a escola, antes de clicar em cima do mesmo, tem apenas um input de texto. Após clicar, esse input poderá aumentar de tamanho e mostrar uma lupa para buscar escolas. Essa alteração no estado do input é uma diretiva.</p>
 <li>Diretivas Estruturais: alteram o layout através da adição, remoção ou substituição de elementos na tela.</li>
 <li>Diretivas de Atributo: alteram o comportamento ou aparência apenas do elemento no qual ela foi declarada.</li>
 <li>Serviços: encapsula toda a lógica que pode não estar diretamente envolvida com a parte visual das telas. Por exemplo, o acesso a API Nuvem cívica. </li>
 <p align="justify">Para armazenamento, alteração, busca e exclusão de informações referentes a usuário, agendamento e check list serão usados serviços (métodos anotados)  para a comunicação com a nuvem cívica.</p>
 <li>Rotas: responsável pela navegação entre views de uma aplicação. Quando o usuário digitar o endereço do site no navegador, são as rotas que definirão quais views serão exibidas. São basicamente os caminhos de acessos às páginas, onde o nome da página pode estar o não (camuflada) na URL de acesso.</li>
</ul>


# 8. Tamanho e Desempenho

<p align="justify">No Brasil existem cerca de 7 conselheiros por município, totalizando aproximadamente 80 mil conselheiros. Tendo em vista que todos os conselheiros serão cadastrados no sistema, será possível agendar reuniões e visitas específicas a cada município. </p>
<p align="justify">Está prevista uma grande quantidade de acessos ao sistema e um grande processamento de  volume de dados por parte do nosso software. Volume este, referente aos dados pessoais de todos os 80 mil possíveis usuários cadastrados no sistema, além dos dados relacionados às funcionalidades de agendamento e checklist.</p>
<p align="justify">O desempenho pode ser definido, com base em análises referentes ao tempo de execução de determinadas ações, como a conexão à internet para o carregamento da página, estruturas desenvolvidas especificamente para a funcionalidade de salvar informações. Além da capacidade de segurança de informação referentes ao banco de dados do software em comunicação com a nuvem cívica.</p>



# 9. Qualidade

<p align="justify">A arquitetura utilizada no sistema tem efeito direto em sua consistência, pois propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código com uma maior facilidade de compreensão e manutenção, seguindo os padrões utilizados na arquitetura  de Angular (como citado acima), teremos um sistema mais confiável. Além desta ser uma arquitetura com uma grande comunidade, é o framework adequado para as necessidades do projeto, tendo em vista o foco no desenvolvimento do Front-end para criar aplicativos em HTML, além de possuir uma linguagem como TypeScript que compila JavaScript. O software garantirá a segurança dos dados informados pelo usuário, de modo que esses dados sejam guardados de forma segura e confiável, por meio de padrões de segurança que proporcionará ao usuário sua devida privacidade. Além de disponibilizar ferramentas simples, funcionais e intuitivas ao usuário.</p>
