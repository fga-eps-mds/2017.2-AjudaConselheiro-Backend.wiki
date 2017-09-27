Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
26/08/2017|1.0|Versão Inicial do Google Drive|Gabriel Viana|
27/08/2017|1.1|Finalização|Gabriel Viana|

# Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Plano-de-Gerenciamento-de-Configuração#1-introdução)
2. [Gerenciamento de Configuração de Software](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Plano-de-Gerenciamento-de-Configuração#2-gerenciamento-de-configuração-de-software)
   * 2.1 [Organização e Responsabilidades]() 
   * 2.2 [Ferramentas]()
     * 2.2.1 [Travis CI]()
     * 2.2.2 [Cobertura]()
   * 2.3 [Ambiente]()
     * 2.3.1 [Docker]()
     * 2.3.2 [Atom]()

3. [GitHub]()
   * 3.1 [Branches]()
   * 3.2 [Política de Commits]()
   * 3.3 [Revisões e Pull Requests]()

<a name="Introdução"></a>
# 1. Introdução

Este documento tem como objetivo específicar a gerencia de configuração do desenvolvimento da aplicação AjudaConselheiro. Serão documentados aqui as ferramentas, ambiente de desenvolvimento e políticas do repositório. 

<a name="Gerenciamento de Configuração de Software"></a>
# 2. Gerenciamento de Configuração de Software

<a name="Organização e Responsabilidades"></a>
## 2.1. Organização, Responsabilidades 

A equipe de gerenciamento estará responsável por garantir que as ferramentas de gerenciamento de configuração serão aplicadas e que estão funcionando corretamente.

<a name="Ferramentas"></a>
## 2.2 Ferramentas

<a name="Travis CI"></a>
### 2.2.1 Travis CI

<div align="center"><img src ="https://travis-ci.org/images/logos/TravisCI-Mascot-1.png" /></div>

Com o objetivo de assegurar que a construção do aplicativo está se dando de forma correta, optamos pela integração contínua do Travis, que analisa, após cada submissão ao repositório, a situação da aplicação como se a mesma estivesse em produção, indicando que a aplicação está sendo construída corretamente ou não.
Travis é a integração contínua ideal à nossa aplicação, pois tem suporte ao Angular 4, está integrado ao Git e manda e-mails automáticos caso a construção do aplicativo sofra alguma alteração.

<a name="Ambiente"></a>
## 2.3 Ambiente 

<a name="Docker"></a>
### 2.3.1 Docker

<p align="center"><img src ="https://www.docker.com/sites/default/files/horizontal_large.png" /></p>

Para que todos os membros da equipe de desenvolvimento possuíssem as mesmas configurações e versões de tecnologias, foi configurado o Docker para o Angular 4, onde ele instala previamente todas as versões indicadas, cria um container e roda esse container com as configurações indicadas.
Para a utilização do Docker em nossa aplicação:

### Build
```
$ docker build -t ajudaconselheiro .
```
### Rodando o container criado

```
$ docker run -d -p 8080:80 ajudaconselheiro

```

<a name="Atom"></a>
### 2.3.2 Atom

<p align="center"><img src ="http://nextflow.in.th/wp-content/uploads/Atom-Editor-IO-Banner.png" /></p>

Para manter um padrão no que diz respeito ao desenvolvimento de código, a opção escolhida foi o Atom, pois este possui integração com o Git no sentido de indicar o que foi adicionado, removido ou alterado do código, dando uma noção ao desenvolvedor o status do seu trabalho.
Além disso, o Atom possui integração com o TSLint e ESLint, que auxiliam durante a produção do código em TypeScript, indicando possíveis funções e classes a serem utilizadas.

### Instalando TSLint e ESLint
```
$ apm install linter-eslint
```
### Utilizando os Plug-ins
```
$ npm i -g eslint [eslint-plugins]

```

<a name="GitHub"></a>
# 3. GitHub

<a name="Política de Branches"></a>
## 3.1. Política de Branches
A branch principal, onde o trabalho será direcionado à ela através de _Pull Requests_, será a _development_.
Cada caso de uso será dividido em suas branches subsequêntes, tendo cada parte da equipe trabalhando em um desses subprodutos, cada branch será nomeada de acordo com o nome da funcionalidade principal que está sendo trabalhada. Os nomes das branches devem ser na lingua inglesa.

Exemplo: A branch _**Schedule**_ irá trabalhar com tudo relacionado ao **_agendamento_**

<a name="Política de Commits"></a>
## 3.2. Política de Commits
Os commits deveram possuir mensagem em língua inglesa, devendo informar a grandeza do trabalho executado antes do nome do commit.

Exemplo. **Minor: Validating user entrys.**

<a name="Pull Requests"></a>
## 3.2. Pull Requests
A cada funcionalidade finalizada pela equipe de desenvolvimento, será executado um _Pull Request_. Para a revisão técnica, será utilizada a metodologia do CSI- Colaborative Software Inspection (Inspeção Colaborativa de Software em tradução livre), desenvolvida por Mashayekhi, na Universidade de Minessota em 1993. Por se tratar de uma metodologia antiga, porém muito adaptável ao Pull Request do GitHub, ela será utilizada para formalizar nossas revisões sobre do código.
O CSI define quatro etapas principais:
* Iniciar inspeção: Onde o Pull Request será solicitado
* Preparar a inspeção: Aqui, alguém da gerência definirá os papeis dos revisores e responsáveis pelo trabalho a ser inspecionado
* Conduzir a inspeção: O código será analisado
* Pós inspeção: O resultado será informado no Pull Request, sendo este aprovado ou não. Caso não aprovado, serão comentadas as solicitações de mudança no código.

Também como critério de aprovação, o Travis CI irá informar se a construção do aplicativo está normal, ou se existe algum problema. Apenas construções bem sucedidas serão aprovadas e então diluídas à branch _development_

# Referências
MASHAYEKHI V., DRAKE J.M., TSAl W., RIEDL J. Distributed, collaborative software inspection. University of Minnesota at Minneapolis.