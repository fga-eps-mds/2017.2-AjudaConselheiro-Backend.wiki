# **1. UC02 - Manter Agendamento**

## 1.1 Breve Descrição
<p align="justify">Esta funcionalidade define as operações de Cadastrar, Visualizar, Atualizar, Deletar de alguma Reunião no sistema</p>

## 1.2 Ator(es)
Presidente, Conselheiro, Administrador.

# 2. Fluxo de Eventos
## 2.1 Fluxo Principal
Tal fluxo se inicia quando algum usuário do sistema cadastra um novo agendamento de visitas.
* 1 - O usuário clicará em "Agendamento".
* 2 - Na página de agendamento é necessário o preenchimento dos campos: 
   * Data **[FE01]**
   * Hora **[FE02]** 
   * Participantes **[FE03]**
   * Local **[FE04]**
* 3 - O usuário preenche os campos.
* 4 - O sistema valida os campos.
* 5 - O agendamento é feito
* 6 - Os seguintes campos ficarão disponíveis ao usuário:
   * Editar **[FA01]**
   * Excluir **[FA02]**

## 2.2 Fluxos Alternativos
**[FA01] Esse Fluxo é iniciado quando o usuário pretende alterar informações do agendamento**
* 1 - O usuário vai em "Agendamento".
* 2 - Na página, o usuário selecionará o agendamento específico, e clicará na opção "Editar". Automaticamente, será redirecionado para a página de edição.
* 3 - O usuário alterará as informações nos campos desejados.
* 4 - O sistema valida as alterações.
* 5 - O agendamento é atualizado com sucesso.

**[FA02] Esse Fluxo se inicia quando o usuário pretende excluir algum agendamento.**
* 1 - O usuário selecionará a opção "Agendamento".
* 2 - Após selecionado o agendamento específico, o usuário selecionará a opção "Excluir".
* 3 - O usuário confirma a exclusão.
* 4 - A exclusão é feita com sucesso.

## 2.3 Fluxo de Exceção

**[FE01] Validação de Data**
<p align="justify">No passo 3 do fluxo principal, o usuário deixa de preencher o campo de data. O sistema automaticamente exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE02] Validação de Hora.**
<p align="justify">No passo 3 do fluxo principal, o usuário deixa de preencher o campo de hora. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE03] Validação de Participantes.**
<p align="justify">No passo 3 do fluxo principal, o usuário deixa de preencher o campo de participantes. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE04] Validação de Local.**
<p align="justify">No passo 3 do fluxo principal, o usuário não preenche o local da reunião. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

# 3. Condições Prévias
## 3.1 Logar
Ter acesso à internet e ao site e o usuário precisa ter um cadastro no sistema para acessar o agendamento.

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