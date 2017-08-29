# **1. UC01 - Manter Conselheiro**

## 1.1 Breve Descrição
<p align="justify">Esta funcionalidade define as operações de Create, Read, Update, Delete (Cadastrar, Visualizar, Atualizar, Deletar) de algum Conselheiro no sistema.

## 1.2 Ator principal
Administrador

# 2. Fluxo de Eventos
## 2.1 Fluxo Básico
Tal fluxo se inicia quando algum usuário do sistema se cadastra.
* 1 - O usuário se cadastra na opção "Criar uma Conta".
* 2 - O usuário seleciona a opção de cadastro: Suplente ou Titular
* 3 - Na página de cadastro é necessário o preenchimento dos campos: Nome, Email, Telefone, Segmento, CPF. 
[FA01][FA02][FE01][FE02][FE03][FE04][FE05]
* 4 - O usuário preenche os campos.
* 5 - O sistema valida os campos.
* 6 - Os campos preenchidos são enviados ao administrador para aprovação.
* 5 - O cadastro é finalizado.

## 2.2 Fluxos Alternativos
**[FA01] Esse Fluxo é iniciado quando o conselheiro pretende alterar suas informações**
* 1 -  O usuário vai em "Meu Perfil".
* 2 - Na página, o usuário selecionará a opção "Editar" e será redirecionado para a página de cadastro.
* 3 - O usuário alterará as informações nos campos desejados.
* 4 - O sistema valida as alterações.
* 5 - As modificações serão enviados ao administrador para aprovação.
* 6 - O cadastro é atualizado com sucesso.

**[FA02] Esse Fluxo se inicia quando o administrador pretende excluir o cadastro de um usuário.**
* 1 - O administrador pesquisa o aluno.
* 2 - Selecionado o usuário, o administrador seleciona a opção "Excluir".
* 3 - O diretor confirma a exclusão.
* 4 - O cadastro do usuário é excluído com sucesso.

## 2.3 Fluxo de Exceção
**[FE01] Validação de Nome.**
<p align="justify">No passo 3 do fluxo básico, o usuário deixa de preencher o campo do nome. O sistema automaticamente exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE02] Validação de Email.**
<p align="justify">No passo 3 do fluxo básico o diretor preenche o campo de nome de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE03] Validação de Telefone.**
<p align="justify">No passo 3 do fluxo básico o diretor preenche o campo de telefone de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE04] Validação de Segmento.**
<p align="justify">No passo 3 do fluxo básico o diretor preenche o campo de endereço de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

**[FE05] Validação de CPF.**
<p align="justify">No passo 3 do fluxo básico o diretor preenche o campo de data de nascimento de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.</p>

# 3. Condições Prévias
## 3.1 Logar
Estar logado no sistema como Administrador ou Presidente ou Conselheiro

# 4. Condições Posteriores
Ao final do caso de uso:
* Um conselheiro será cadastrado no sistema.
* Os dados de um usuário existente serão alterados.
* Dados de um usuário existente serão deletados.

# 5. Regras de Negócio
## 5.1 Criar aluno
|Campo|Formato|Obrigatoriedade|
|-----|-------|---------------|
|Nome Completo|String de 40 caracteres|Sim|
|Email|nome@nome.com|Sim|
|Telefone|Inteiro de 9 caracteres|Sim|
|Segmento||Sim|
|CPF|Inteiro de 11 caracteres|Sim|