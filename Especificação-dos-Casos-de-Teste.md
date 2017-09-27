Data|Versão|Descrição|Autor
-----|------|---------|-------
17/08/2017|0.1|Criação do documento|Stefania Bezerra|
19/09/2017|0.2|Inserção dos primeiros casos de teste|Filipe Dias|
19/09/2017|1.0|Finalização dos casos de teste|Filipe Dias|
27/09/2017|1.1|Edição dos casos de teste de Manter Agendamento|Caio Azevedo|

## Sumário
* [UC 01 - Manter Conselheiro](#uc-01---manter-conselheiro)
* [UC 02 - Manter Agendamento](#uc-02---manter-agendamento)
* [UC 03 - Manter Checklist](#uc-03---manter-checklist)

# UC 01 - Manter Conselheiro

## TC 01 - Cadastrar um conselheiro 

<p align="justify">

* Descrição:
Caso de teste que tem o objetivo de verificar se um conselheiro foi cadastrado com sucesso no sistema.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site. Tal deve clicar na opção de se cadastrar e preencher os campos requeridos de forma válida.

* Pós-Condições:
O usuário terá acesso aos botões de deletar o cadastro, atualizar cadastro, ver cadastro. Somente o administrador poderá criar, atualizar e deletar um cadastro qualquer.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.
 
## TC 02 - Falha ao cadastrar um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha no cadastro do conselheiro.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site. Tal deve clicar na opção de se cadastrar e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 03 - Editar o cadastro de um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se a alteração dos dados de um conselheiro foi realizada com sucesso.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar perfil e preencher os campos requeridos de forma válida.

* Pós-Condições:
O cadastro do conselheiro é atualizado e o próprio será redirecionado para o seu perfil.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 04 - Falha na alteração do cadastro de um conselheiro 
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na alteração de dados de um cadastro de um conselheiro.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar perfil e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nome completo, email, telefone, segmento, cpf.

## TC 05 - Deletar cadastro de um conselheiro
* Descrição:
Esse caso de teste tem como objetivo averiguar se a exclusão de um cadastro foi feita com sucesso.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta.  Tal deve clicar na opção de editar perfil e em seguida na opção de excluí-la. Caso o usuário seja um administrador, basta que busque o nome do usuário.

* Pós-Condições:
O sistema informará que o cadastro foi deletado com sucesso e redirecionará o usuário para a página inicial.

* Dados Necessários:
Nome Completo.

## TC 06 - Falha ao deletar cadastro do aluno
 * Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na exclusão de um cadastro.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta.  Tal clicará na opção de editar perfil e em seguida na opção de excluí-la e haverá uma falha no processo de exclusão.

* Pós-Condições:
O sistema informará que não foi possível deletar o cadastro do conselheiro redirecionará o usuário para a página de perfil.

* Dados Necessários:
Nome.

# UC 02 - Manter Agendamento

## TC 01 - Realizar um agendamento
* Descrição:
Esse caso de teste tem o objetivo de verificar se a marcação de um agendamento foi realizado com sucesso no sistema.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site, além de ter efetuado o login no sistema. Para realizar um agendamento deve-se clicar na opção de Criar Agendamento e preencher os campos requeridos de forma válida.

* Pós-Condições:
O usuário terá acesso a uma tabela do agendamento criado anteriormente, juntamente com os botões de editar e deletar.

* Dados Necessários:
Data, hora, participantes, local.

## TC 02 - Falha ao registrar um agendamento
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na marcação de um agendamento no sistema.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site, além de ter efetuado o login no sistema. Ele deve clicar na opção de Agendamento e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página até que a correção do erro seja efetuada.

* Dados Necessários:
Data, hora, participantes, local.

## TC 03 - Alterar o agendamento
* Descrição:
Esse caso de teste tem como objetivo verificar se a alteração dos dados de um agendamento foi realizada com sucesso.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site, além de ter efetuado o login no sistema. O mesmo deve clicar na opção de editar agendamento e preencher os campos requeridos de forma válida.

* Pós-Condições:
Os dados de um agendamento são atualizados e o usuário será redirecionado para a página de consulta de agendamentos.

* Dados Necessários:
Data, hora, participantes, local.

## TC 04 - Falha na alteração do agendamento
Descrição:
Esse caso de teste tem como objetivo verificar se ocorreu alguma falha na alteração de dados de um agendamento no sistema.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta. Feito isto ele deve clicar na opção de editar agendamento e preencher os campos requeridos de forma inválida ou deixar de preencher algum dos campos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página até que a correção do erro seja efetuada.

* Dados Necessários:
Data, hora, participantes, local.

## TC 05 - Deletar agendamento
* Descrição:
Esse caso de teste tem como objetivo verificar se a exclusão de um agendamento foi efetuada com sucesso.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta. O mesmo deve clicar na opção de excluí-lo na página de conulta de agendamento. 

* Pós-Condições:
O sistema informará que o agendamento foi deletado com sucesso e redirecionará o usuário para a página de consulta de agendamentos.

* Dados Necessários:
Nenhum dado é necessário para a exclusão do agendamento.

## TC 06 - Falha ao deletar agendamento
Descrição:
Esse caso de teste tem como objetivo fazer a verificação de possível falha na exclusão de um agendamento.

* Pré-Condições:
O usuário deve ter conexão à internet, acesso ao site e estar logado em sua conta. Ele deve clicar na opção de excluí-lo na página de conulta de agendamento e haverá uma falha no processo de exclusão.

* Pós-Condições:
O sistema informará que não foi possível deletar o agendamento redirecionará o usuário para a página de dados do agendamento.

* Dados Necessários:
Nenhum dado é necessário para a exclusão do agendamento.

# UC 03 - Manter Checklist
## TC 01 - Preencher Checklist
* Descrição:
Esse caso de teste tem o objetivo de verificar se o preenchimento do checklist foi feito da maneira correta.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site. Tal deve clicar na opção de Preencher Checklist e preencher os campos requeridos de forma válida.
 
* Pós-Condições: 
O usuário terá acesso aos botões de editar o checklist preenchido, deletá-lo e consultá-lo.

* Dados Necessários:
Nomes Completos dos Conselheiros, Estado, Município, Nome da Escola, CNPJ, Endereço da Escola, Data de Visita, Telefone.

## TC 02 - Falha ao preencher Checklist
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha no preenchimento de um checklist.

* Pré-Condições:
O usuário deve ter conexão à internet e acesso ao site. Tal deve clicar na opção de Preencher Checklist e deixar de preencher campos requeridos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nomes Completos dos Conselheiros, Estado, Município, Nome da Escola, CNPJ, Endereço da Escola, Data de Visita, Telefone.

# TC 03 - Alterar Checklist
* Descrição:
Esse caso de teste tem como objetivo averiguar se a alteração dos dados de um checklist foi realizada com sucesso.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar checklist e preencher os campos requeridos de forma válida.

* Pós-Condições:
Os dados de um checklist serão atualizados e o usuário será redirecionado para o seu perfil.

* Dados Necessários:
Nomes Completos dos Conselheiros, Estado, Município, Nome da Escola, CNPJ, Endereço da Escola, Data de Visita, Telefone.

## TC 04 - Falha na alteração do Checklist
Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na alteração de dados de um checklist.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta. Tal deve clicar na opção de editar checklist e deixar de preencher campos requeridos.

* Pós-Condições:
O sistema indicará qual(is) campo(s) inválido(s) devem ser corrigidos, mantendo o usuário na mesma página.

* Dados Necessários:
Nomes Completos dos Conselheiros, Estado, Município, Nome da Escola, CNPJ, Endereço da Escola, Data de Visita, Telefone.

## TC 05 - Deletar checklist
Descrição:
Esse caso de teste tem como objetivo averiguar se a exclusão de um checklist foi feita com sucesso.
* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta.  Tal deve clicar na opção de editar checklist e em seguida na opção de excluí-lo. 

* Pós-Condições:
O sistema informará que o checklist foi deletado com sucesso e redirecionará o usuário para a página inicial.

* Dados Necessários:
Nome do Checklist, Local

## TC 06 - Falha ao deletar checklist
* Descrição:
Esse caso de teste tem como objetivo averiguar se houve falha na exclusão de um checklist.

* Pré-Condições:
O usuário deve conexão à internet, acesso ao site e estar logado em sua conta.  Tal clicará na opção de editar checklist e em seguida na opção de excluí-lo e haverá uma falha no processo de exclusão.

* Pós-Condições:
O sistema informará que não foi possível deletar o checklist redirecionará o usuário para a página de dados do agendamento.

* Dados Necessários:
Nome do Checklist
</p>