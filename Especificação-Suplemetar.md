Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
29/08/2017|0.2|Estruturação do Documento e criação dos tópicos 1.1, 1.2, 2.3, 2.4, 3.1, 3.2, 3.3, 6.1 |Caio Azevedo|
29/08/2017|0.3|Estruturação e feitas seções 1.3, 2.2, 4, 6.3|Gabriel Ziegler|
29/08/2017|0.4|Desenvolvimento das seções 1.5, 2.1, 2.5|Amanda Pires|
29/08/2017|0.5|Desenvolvimento da seção 6.2|Filipe Dias|
29/08/2017|0.6|Desenvolvimento da seção 1.4, 5.1|João Carlos Porto|
29/08/2017|0.7|Desenvolvimento da seção 7 |Thiago Ferreira|
01/11/2017|1.1|Alterações na secção 7 |Thiago Ferreira|

<h1> 1. Introdução </h1>	

<h2> 1.1 Finalidade </h2>
<p align="justify">Este documento tem por finalidade apresentar especificações suplementares relacionados ao projeto Ajuda Conselheiro, desenvolvidos por alunos das disciplinas de de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, para o auxiliar os conselheiros do CAE no acompanhamento e na fiscalização dos recursos.</p>

<h2> 1.2 Escopo </h2>
<p align="justify">Este documento visa apontar requisitos não funcionais, desempenhados pelo sistema, de modo a apresentar assuntos que abrangem funcionalidades referentes a questão de qualidade e desempenho garantidas pelo software. </p>

<h2> 1.3 Definições, Acrônimos e Abreviações </h2>

Alguns dos acrônimos, definições e abreviações usados neste documento são:

* TCU: Tribunal de Contas da União
* CGU: Controladoria Geral da União
* CAE: Conselho de Alimentação Escolar
* PNAE: Programa Nacional de Alimentação Escolar
* DF: Distrito Federal.
* MDS: disciplina Métodos de Desenvolvimento de Software.
* GPP: disciplina Gestão de Portfólios e Projetos de Software.
* UX: User Experience, refere-se à experiência do usuário ao usar a aplicação.

<h2> 1.4 Referências </h2>

[Documento de visão](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Documento-de-Vis%C3%A3o)


<h2> 1.5 Visão Geral </h2>
<p align="justify">O documento está organizado da seguinte maneira:</p>
<ul>
    <li> Seção 1: Faz uma breve introdução do documento, expondo sua finalidade (para que serve), escopo (conteúdo), abreviações das siglas que serão usadas no documento e referências; </li>
   <li>Seção 2: Explica cada requisito não funcional de usabilidade da aplicação;</li>
   <li>Seção 3: Explica cada requisito não funcional de confiabilidade da aplicação;</li>
   <li>Seção 4:Explica o requisito não funcional de suportabilidade (ou portabilidade) da aplicação;</li>
   <li>Seção 5: Desenvolve as restrições de design;</li>
   <li>Seção 6: Expõe as interfaces do sistema;</li>
   <li>Seção 7: Expõe informações legais e de direitos autorais.</li>
</ul>

<h1> 2. Usabilidade </h1>

<h2> 2.1 Termos Técnicos </h2>
<p align="justify"> O sistema não deve conter termos técnicos para não dificultar a aprendizagem do usuário. A linguagem será formal, no entanto acessível a qualquer um dos tipos de usuários que o sistema deverá ter.</p>
<h2> 2.2 Facilidade de Uso </h2>
<p align="justify">O sistema terá uma forma simples e intuitiva de utilização, sem haver necessidade de algum tipo de treinamento prévio. O uso de interfaces amigáveis em conjunto com design bem trabalhado providenciarão maior entendimento e uma melhor UX.</p>
<h2> 2.3 Relevância de usabilidade </h2>
<p align="justify">O sistema contém apenas soluções e ferramentas realmente relevantes e efetivas ao sistema, de forma simples e funcional, consideradas úteis para toda e qualquer atividade que o usuário decida exercer.</p>

<h2> 2.4 Eficácia </h2>
<p align="justify">O sistema visa ao máximo disponibilizar ferramentas simples, reduzidas e intuitivas ao usuário, mas ao mesmo tempo funcionais e diretas, de modo a tornar a relação do mesmo com o sistema eficaz, visando assim o melhor aproveitamento de seu tempo, evitando ,na medida do possível, operações desnecessárias no sistema.</p>

<h2> 2.5 Tratamento de erros </h2>
<p align="justify">O sistema deve prever e tratar erros. No caso de requisições iguais realizadas em menos de 3 segundos (ao dar F5 enquanto uma requisição está sendo executada, por exemplo), deve-se considerar apenas a primeira, para não gerar múltiplas ações iguais e não comprometer a eficiência do sistema;</p>

<h1> 3. Confiabilidade </h1>

<h2> 3.1 Garantia de funcionamento em tempo integral </h2>
<p align="justify">O nosso software deve funcionar em tempo integral, 24 horas por dia, mesmo com um volume intenso de dados, suportando os possíveis 80 mil usuários que podem utilizar o sistema, sem qualquer tipo de dano ou queda do mesmo, desde que a conexão à internet esteja estabelecida. </p>

<h2> 3.2 Garantia de armazenamento de dados </h2>
<p align="justify">O nosso software deve se comprometer em armazenar de forma correta todos os dados referentes ao usuário, de forma a não apresentar possíveis erros de armazenamento, para que desse modo não ocorra a necessidade de recadastramento do usuário no sistema. </p>

<h2> 3.3 Garantia de segurança no armazenamento de dados </h2>
<p align="justify">O nosso software deve se comprometer em garantir a segurança dos dados informados pelo usuário no momento de seu cadastramento no sistema, de modo que esses dados sejam guardados de forma segura e confiável, não sendo possível o acesso de outros usuários sem a devida permissão.</p>	

<h1> 4. Suportabilidade </h1>
<p align="justify">O website será suportado em todos os navegadores e em qualquer sistema operacional (Windows, Mac e Linux). A performance da aplicação pode variar de um sistema para outro e também entre navegadores. É sugerido o uso da aplicação na versão mais atualizada do navegador Google Chrome para melhor UX.</p>
<h1> 5. Restrições de Design </h1>

<h2> 5.1 Interface Responsiva </h2>

<p align="justify">Os inúmeros dispositivos que são usados hoje para acessar a internet possuem diferentes tamanhos de tela, assim como diferentes resoluções e a  interface do sistema deverá se adequar a qualquer tamanho de tela.</p>

<h1> 6. Interfaces </h1>

<h2> 6.1 Interfaces de Usuário </h2>

* Tela de login
* Tela de perfil: Conselheiro
* Tela de cadastro
* Tela de alteração de cadastro
* Tela de agendamento

<h2> 6.2 Interfaces de Hardware </h2>

* Notebooks
* Computadores de Mesa

<h2> 6.3 Interfaces de Software </h2>

* Todos os sistemas operacionais que possuem suporte a navegadores e acesso a internet.
* Todos navegadores web.

<h1> 7. Observações Legais, Direitos Autorais </h1>
<p align="justify">The WebApp AjudaConselheiro exists to help the counselours of CAE on executing their tasks at a greater ease.</p>
<p align="justify">Copyright (C) 2017 Universidade de Brasília.</p>
<p align="justify">This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.</p>
<p align= "justify">This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.</p>
<p align="justify">You should have received a copy of the GNU General Public License along with this program.  If not, see https://www.gnu.org/licenses.</p>