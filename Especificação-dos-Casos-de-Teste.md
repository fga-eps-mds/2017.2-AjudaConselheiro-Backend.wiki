Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
19/09/2017|0.2|Inserção dos primeiros casos de teste|Filipe Dias|

## Sumário
UC 01 - Manter Conselheiro
* 1.1. TC 01 - Cadastrar um conselheiro
* 1.2. TC 02 - Falha ao cadastrar um conselheiro
* 1.3. TC 03 - Editar o cadastro de um conselheiro
* 1.4. TC 04 - Falha na alteração do cadastro de um conselheiro
* 1.5. TC 05 - Deletar cadastro de um conselheiro
* 1.6. TC 06 - Falha ao deletar o cadastro de um conselheiro

# UC 01 - Manter Conselheiro

## TC 01 - Cadastrar um conselheiro 

<p align="justify">

* Descrição:
Caso de teste que tem o objetivo de verificar se um conselheiro foi cadastrado com sucesso no sistema.

* Pré-Condições:
O usuário deve conexão à internet e acesso ao site. Tal deve clicar na opção de se cadastrar e preencher os campos requeridos de forma válida.

* Pós-Condições:
O usuário terá acesso aos botões de deletar o cadastro, atualizar cadastro, ver cadastro. Somente o administrador poderá criar, atualizar e deletar um cadastro qualquer.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.
 
## TC 02 - Falha ao cadastrar um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha no cadastro do conselheiro.

* Pré-Condições:
O usuário deve conexão à internet e acesso ao site. Tal deve clicar na opção de se cadastrar e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 03 - Editar o cadastro de um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se a alteração dos dados de um conselheiro foi realizada com sucesso.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar perfil e preencher os campos requeridos de forma válida.

* Pós-Condições:
O cadastro do conselheiro é atualizado e o próprio será redirecionado para a o seu perfil.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 04 - Falha na alteração do cadastro de um conselheiro 
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na alteração de dados de um cadastro de um conselheiro.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar perfil e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 05 - Deletar cadastro de um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se a exclusão de um cadastro foi feita com sucesso.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta.  Tal deve clicar na opção de editar perfil e em seguida na opção de excluí-la. Caso o usuário seja um administrador, basta que busque o nome do usuário.

* Pós-Condições:
O sistema informará que o cadastro foi deletado com sucesso e redirecionará o usuário para a página inicial.

* Dados Necessários:
Nome Completo.

## TC 06 - Falha ao deletar cadastro do aluno
 * Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na exclusão de um cadastro.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta.  Tal deve clicar na opção de editar perfil e em seguida na opção de excluí-la e haver uma falha no processo de exclusão.

* Pós-Condições:
O sistema informará que não foi possível deletar o cadastro do conselheiro redirecionará o usuário para a página de perfil.

* Dados Necessários:
Nome.
</p>