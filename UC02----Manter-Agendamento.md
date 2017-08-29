# **1. UC02 - Manter Agendamento**

## 1.1 Breve Descrição
<p align="justify">Esta funcionalidade define as operações de Create, Read, Update, Delete (Cadastrar, Visualizar, Atualizar, Deletar) de alguma Reunião no sistema</p>

## 1.2 Ator principal
Presidente, Conselheiro, Administrador

# 2. Fluxo de Eventos
## 2.1 Fluxo Básico
Tal fluxo se inicia quando algum usuário do sistema cadastra um novo agendamento de visitas.
* 1 - O usuário clicará em "Agendamento".
* 2 - Na página de agendamento é necessário o preenchimento dos campos: Data, Hora, Participantes, Local. [FA01][FA02]
* 3 - O usuário preenche os campos.
[FA01][FA02]
* 4 - O sistema valida os campos.
* 5 - O agendamento é feito.


## 2.2 Fluxos Alternativos
**[FA01] Esse Fluxo é iniciado quando o usuário pretende alterar informações do agendamento**
* 1 -  O usuário vai em "Agendamento".
* 2 - Na página, o usuário selecionará o agendamento específico, e clicará na opção "Editar". Automaticamente, será redirecionado para a página de edição.
* 3 - O usuário alterará as informações nos campos desejados.
* 4 - O sistema valida as alterações.
* 5 - O agendamento é atualizado com sucesso.

**[FA02] Esse Fluxo se inicia quando o usuário pretende excluir algum agendamento.**
* 1 - O usuário selecionará o agendamento.
* 2 - Após selecionado, o usuário seleciona a opção "Excluir".
* 3 - 3- A exclusão é confirmada.
* 4 - O cadastro do usuário é excluído com sucesso.

## 2.3 Fluxo de Exceção

# 3. Condições Prévias
## 3.1 Logar
Estar logado no sistema como Administrador ou Presidente ou Conselheiro

# 4. Condições Posteriores
Ao final do caso de uso:
* Um agendamento será cadastrado no sistema.
* As informações de um agendamento existente serão alterados.
* Informações de um agendamento existente serão deletados.

# 5. Regras de Negócio
## 5.1 Criar agendamento
|Campo|Formato|Obrigatoriedade|
|-----|-------|---------------|
|Data|String do formato Date|Sim|
|Hora|Hora:Minuto|Sim|
|Participantes|String de até 1000 caracteres|Sim|
|Local|String de até 1000 caracteres|Sim|