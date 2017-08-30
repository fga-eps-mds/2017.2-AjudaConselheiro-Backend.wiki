# **1. UC03 - Manter Checklist**

## 1.1 Breve Descrição
<p align="justify">O checklist tem como finalidade proporcionar um roteiro de passos a ser seguido pelo conselheiro durante suas visitas nas instituições de ensino.</p>

## 1.2 Ator(es)
Conselheiro.

# 2. Fluxo de Eventos
## 2.1 Fluxo Principal
Este caso tem início a partir da seleção “checklist” por parte do usuário. 
* 1 - O usuário opta por "Checklist".
* 2 - Passo 1: O conselheiro preenche um formulário sobre as condições higiênicas da escola:
   * Nome completo dos conselheiros que visitaram a escola **[FE01]**
   * Estado **[FE02]**
   * Município **[FE03]**
   * Nome da escola **[FE04]**
   * CNPJ **[FE05]**
   * Endereço da Escola **[FE06]**
   * Data de Visita **[FE07]**
* 3 - O sistema valida todas as informações dos campos da parte 2. 
* 4 - Passo 2: Uma lista de checagem das condições higiênicas-sanitárias das escolas atendidas pelo PNAE é apresentada ao usuário para verificação, com um pequeno cabeçalho de identificação da escola logo acima da mesma.
   * Nome da Escola **[FE04]**
   * CNPJ **[FE05]**
   * Endereço da Escola. **[FE06]**
   * Município. **[FE03]**
   * Estado **[FE02]**
   * Telefone **[FE08]**
* 5 - O sistema valida todas as informações dos campos da parte 3.
* 6 - Passo 3: Um quadro informativo sobre adequação higiênica-sanitária baseada em legislação específica é exibida.
* 7 - O checklist é completado com sucesso.

## 2.2 Fluxo de Exceção
**[FE01] Validação dos Nomes dos Conselheiros.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de preencher o campo dos conselheiros que compareceram a visita. O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE02] Validação de Estado.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de selecionar o estado. O sistema exibe uma mensagem de erro e retorna à parte 3.</p>

**[FE03] Validação do Município.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de preencher o campo referente ao município . O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE04] Validação do Nome da Escola.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de preencher o campo referente ao nome da escola . O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE05] Validação do CNPJ.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de preencher o campo referente ao CNPJ ou preenche de forma inadequada . O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE06] Validação do Endereço da Escola.**
<p align="justify">Na parte 2 do fluxo principal, o usuário não seleciona o campo referente ao endereço da escola . O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE07] Validação da Data de Visita.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de selecionar a opção referente a data. O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

**[FE08] Validação do Telefone.**
<p align="justify">Na parte 2 do fluxo principal, o usuário deixa de preencher o campo referente ao telefone. O sistema exibe uma mensagem de erro e retorna a parte 2.</p>

# 3. Condições Prévias
## 3.1 Logar
O usuário precisa ter um cadastro no sistema para acessar o checklist.

# 4. Condições Posteriores
Ao final do caso de uso:
* As informações fornecidas serão adicionadas ao banco de dados.

# 5. Regras de Negócio
## 5.1 Criar Suplente/Titular
|Campo|Formato|Obrigatoriedade|
|-----|-------|---------------|
|Nomes Completos do Conselheiros|String de 150 caracteres.|Sim|
|Estado|Opção dentre uma lista prévia. Tipo string(Composição 2 caracteres).|Sim|
|Município|String de 20 caracteres.|Sim|
|Nome da Escola|String de 60 caracteres.|Sim|
|CNPJ|Inteiro de 14 caracteres.|Sim|
|Endereço da Escola|String de 200 caracteres.|Sim|
|Data de Visita|Opção dentre uma lista prévia. Tipo inteiro(Composição de 8  caracteres).|Sim|
|Telefone|Inteiro de 9 caracteres|Sim|