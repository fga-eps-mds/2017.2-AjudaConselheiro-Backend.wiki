# **1. UC01 - Manter Conselheiro**

## 1.1 Breve Descrição
<p align="justify">Esta funcionalidade define as operações de Cadastrar, Visualizar, Atualizar, Deletar de algum usuário no sistema.</p>

## 1.2 Ator(es)
Administrador, Conselheiro

# 2. Fluxo de Eventos
## 2.1 Fluxo Principal
Tal fluxo se inicia quando algum usuário do sistema vai se cadastrar.
* 1 - O usuário clica na opção "Criar uma Conta" para se cadastrar.
* 2 - Na página de cadastro é necessário o preenchimento dos campos:
   * Nome **[FE01]**
   * Email **[FE02]**
   * Telefone **[FE03]**
   * Segmento **[FE04]**
   * CPF **[FE05]**
* 3 - O usuário preenche os campos. 
* 4 - O sistema valida os campos.
* 5 - O cadastro é finalizado. 
* 6 - Os seguintes campos ficarão disponíveis:
   * Editar **[FA01]**
   * Excluir **[FA02]**

## 2.2 Fluxos Alternativos
**[FA01] Esse Fluxo é iniciado quando o conselheiro pretende alterar suas informações**
* 1 -  O usuário vai em "Meu Perfil".
* 2 - Na página, o usuário selecionará a opção "Editar" e será redirecionado para a página de cadastro.
* 3 - O usuário alterará as informações nos campos desejados.
* 4 - O sistema valida as alterações.
* 5 - O cadastro é atualizado com sucesso.

**[FA02] Esse Fluxo se inicia quando o usuário pretende excluir o cadastro de um usuário.**
* 1 - O administrador pesquisa o usuário.
* 2 - Selecionado o usuário, o administrador seleciona a opção "Excluir".
* 3 - O administrador confirma a exclusão.
* 4 - O cadastro do usuário é excluído com sucesso.

## 2.3 Fluxo de Exceção
**[FE01] Validação de Nome.**
<p align="justify">No passo 3 do fluxo principal, o usuário deixa de preencher o campo do nome. O sistema automaticamente exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE02] Validação de Email.**
<p align="justify">No passo 3 do fluxo principal, o usuário preenche o campo de email de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE03] Validação de Telefone.**
<p align="justify">No passo 3 do fluxo principal, o usuário preenche o campo de telefone de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE04] Validação de Segmento.**
<p align="justify">No passo 3 do fluxo principal, o usuário preenche o campo de segmento de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE05] Validação de CPF.**
<p align="justify">No passo 3 do fluxo principal, o usuário preenche o campo de CPF de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

# 3. Condições Prévias
## 3.1 Logar
Ter internet e acesso ao site.

# 4. Condições Posteriores
Ao final do caso de uso:
* Um conselheiro será cadastrado no sistema.
* Os dados de um usuário existente serão alterados.
* Dados de um usuário existente serão deletados.

# 5. Regras de Negócio
## 5.1 Criar Suplente/Titular
|Campo|Formato|Obrigatoriedade|
|-----|-------|---------------|
|Nome Completo|String de 40 caracteres|Sim|
|Email|nome@nome.com|Sim|
|Telefone|Inteiro de 9 caracteres|Sim|
|Segmento|String de até 20 caracteres|Sim|
|CPF|Inteiro de 11 caracteres|Sim|