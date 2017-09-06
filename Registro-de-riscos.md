Data|Versão|Descrição|Autor
-----|------|---------|-------
30/08/2017|0.1|Criação do documento|[Matheus Oliveira](https://github.com/MFire30)
30/08/2017|0.2|Análise SWOT; Riscos negativos|[Matheus Oliveira](https://github.com/MFire30)
06/09/2017|0.3|Novos riscos negativos identificados; Riscos positivos|[Matheus Oliveira](https://github.com/MFire30)

<a name="sumario"></a><a name="1."></a>
# Sumário
1. [Sumário](#sumario)
1. [Introdução](#intro)
1. [Análise SWOT](#swot)
1. [Riscos negativos](#riscos-negativos)
1. [Riscos positivos](#riscos-positivos)
1. [Referências bibliográficas](#referencias)

<a name="intro"></a><a name="1."></a>
# Introdução
De acordo com o PMBoK 5ª Edição, identificar riscos é o processo de determinação dos riscos que de alguma forma podem afetar o projeto, seus artefatos e características. Assim, é extremamente necessário manter um bom controle desses riscos de forma que as equipes envolvidas com o projeto possam antecipar os eventos de risco.

Este documento representa a segunda etapa da metodologia descrita no [Plano de Gerenciamento de Riscos](https://github.com/fga-gpp-mds/2017.2-Grupo1/wiki/Plano-de-Gerenciamento-de-Riscos), e aqui estarão os riscos identificados e descritos brevemente. Suas eventuais análises e respostas estarão descritos em outros documentos, para melhor organização.

Vale lembrar que o processo de identificar riscos é interativo, ou seja, novos riscos podem surgir ou riscos podem deixar de existir. Assim, existem processos de controle e monitoramento para que o registro de riscos seja atualizado constantemente e o documento seja relevante e consistente.

<a name="swot"></a><a name="2."></a>
# Análise SWOT
A análise SWOT (forças, fraquezas, oportunidades e ameaças) permite uma melhor visualização para a identificação dos riscos envolvidos no projeto, incluindo os riscos gerados internamente. Ou seja, com a técnica, é possível ter uma visão geral dos riscos que estão envolvidos no processo.

> Um diagrama irá substituir os tópicos abaixo em breve!

## Forças - Fator interno
* Equipe de desenvolvimento grande
* Integração entre as equipes de GPP e MDS
* Boa comunicação entre as equipes
* Equipe de desenvolvimento motivada e esforçada
* Alguns membros possuem conhecimento de desenvolvimento Web
* Alguns membros possuem conhecimento de desenvolvimento de UI

## Fraquezas - Fator interno
* Equipes com pouca experiência com as tecnologias
* Equipe de GPP com pouca experiência de gerência
* Equipe de GPP sem experiência de gerência de um grupo grande

## Oportunidades - Fator externo
* Cliente muito interessado no projeto
* Os grupos envolvidos no projeto podem se ajudar
* Futura visibilidade do projeto
* Futura utilização do sistema
* _Coach_ de GPP sempre verificando o andamento do projeto

## Ameaças - Fator externo
* Três grupos envolvidos com o mesmo projeto
* Concorrência de outros grupos
* A equipe de MDS não possui um _coach_ específico
* Cronograma da disciplina instável
* Atrasos no cronograma do projeto
* Indisponibilidade do cliente
* Produto não atender as expectativas do cliente
* Alterações no escopo do projeto
* Integração entre interfaces de comunicação do sistema
* APIs do TCU

<a name="riscos-negativos"></a><a name="3."></a>
# Riscos negativos

## Técnico

ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN1.1|Falha no levantamento de requisitos|Os requisitos não foram levantados corretamente, não atendendo algum parâmetro|Requisitos|Elaboração|Baixa
RN1.2|Novos requisitos|O cliente especificou a necessidade de novos requisitos|Requisitos|Elaboração - Desenvolvimento|Média
RN1.3|Requisito não entendido pelas equipes|As equipes possuem dúvidas sobre algum requisito|Requisitos|Elaboração - Desenvolvimento|Média
RN1.4|Tecnologia desconhecida|As equipes possuem dúvidas sobre a tecnologia|Tecnologia|Desenvolvimento|Alta
RN1.5|Tecnologia não adequada|As equipes consideram que a tecnologia não foi bem escolhida|Tecnologia|Elaboração - Desenvolvimento|Baixa
RN1.6|Ambiente de desenvolvimento instável|As equipes estão usando ambientes diferentes|Tecnologia|Desenvolvimento|Baixa
RN1.7|Integração entre tecnologias instável|A complexidade entre as tecnologias é alta|Complexidade|Desenvolvimento|Baixa
RN1.8|API externa não suporta a demanda de acesso|API não suporta o estresse|Interface/Serviços|Desenvolvimento - Testes|Baixa
RN1.9|API externa instável|API apresenta falhas|Interface/Serviços|Desenvolvimento - Testes|Baixa
RN1.10|Sistema com problemas de comunicação entre suas interfaces|As interfaces não estão se comunicando corretamente|Interfaces/Serviços|Desenvolvimento - Testes|Baixa
RN1.11|Sistema com desempenho duvidoso|Sistema se encontra lento demais para uso|Qualidade|Desenvolvimento - Testes|Baixa
RN1.12|Sistema não suporta quantidade de acessos|Sistema não suporta estresse de acesso|Qualidade|Testes|Média
RN1.13|Sistema não possui consistência de dados|Os dados no sistema não são manipulados corretamente|Qualidade|Desenvolvimento - Testes|Média
RN1.14|Sistema não é agradável de usar|O sistema possui interface falha de baixa usabilidade|Qualidade|Desenvolvimento - Testes|Média
RN1.15|Sistema não testado|O sistema não possui a cobertura de testes necessária na disciplina|Qualidade|Desenvolvimento - Testes|Alta

## Externo
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN2.1|Serviço de hospedagem instável|O serviço que hospeda o sistema apresenta problemas|Hospedagem|Desenvolvimento - Testes|Média
RN2.2|Cliente não satisfeito|O cliente não está satisfeito com o sistema no estado atual|Cliente|Elaboração - Testes|Média
RN2.3|Cliente não disponível|O cliente não está disponível para discutir o projeto|Cliente|Todas|Alta
RN2.4|Concorrência apresentar um sistema melhor|O cliente encontrou um sistema que mais o satisfaz|Mercado|Elaboração - Testes|Alta
RN2.5|Clientes necessitarem de um prazo menor|O sistema deverá ser entregue mais cedo por motivos de mercado|Mercado|Todas|Baixa
RN2.6|Cronograma da disciplina instável|Alguma mudança crítica no calendário, necessitando mudanças no cronograma do projeto|UnB|Todas|Alta
RN2.7|Greve geral da UnB|UnB e seus servidores estão em greve|UnB|Todas|Baixa
RN2.8|Cliente perder interesse|O cliente simplesmente não deseja mais o projeto|Cliente|Todas|Baixa

## Gerenciamento do projeto
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN3.1|Equipamentos de desenvolvimento defeituosos|Algum equipamento defeituoso, que impede o desenvolvimento|Dependências do projeto|Desenvolvimento - Testes|Média
RN3.2|Tamanho da equipe|A equipe possui muitos membros|Recursos|Todas|Média
RN3.3|Equipe desmotivada|A equipe está com a motivação muito baixa|Recursos|Todas|Alta
RN3.4|Equipe sobrecarregada|A equipe está sobrecarregada com tarefas|Recursos|Todas|Alta
RN3.5|Membro da equipe desistir|Um membro da equipe abandonou a disciplina|Recursos|Todas|Baixa
RN3.6|Orçamento limitado para hospedagem|Não há orçamento para hospedagem|Recursos|Desenvolvimento - Testes|Média
RN3.7|Serviço de internet indisponível|Não há internet para os membros|Recursos|Todas|Alta
RN3.8|Membro ocioso|Algum membro não está sendo produtivo como deveria|Recursos|Todas|Alta
RN3.9|Funcionalidades mal priorizadas|Houve falha na priorização das funcionalidades|Priorização|Desenvolvimento|Média
RN3.10|Requisitos mal priorizados|Os requisitos foram priorizados incorretamente|Priorização|Elaboração - Desenvolvimento|Baixa
RN3.11|Desentendimento entre membros da equipe|Alguns membros da equipe entrarem em conflito|Recursos|Todas|Baixa

## Organizacional
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN4.1|Tempo mal estimado|O tempo para uma atividade não foi suficiente para sua finalização|Estimativa|Todas|Alta
RN4.2|Cronograma atrasado|O projeto está atrasado no cronograma|Estimativa|Todas|Alta
RN4.3|Planos não seguidos|Os planos não estão sendo seguidos como deveriam|Planejamento|Todas|Médio
RN4.4|Controle e monitoramento inconsistentes|O controle e monitoramento do projeto estão atrasados ou não são constantes|Controle|Todos|Média
RN4.5|Equipe desinformada|Falha na comunicação e membros desatualizados|Comunicação|Todas|Baixa
RN4.6|Cliente inalcançável|O contato foi feito com o cliente mas não há resposta|Comunicação|Todas|Média

<a name="riscos-positivos"></a><a name="4."></a>
# Riscos positivos

## Técnico
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP1.1|Cliente aprovar o protótipo|O cliente gostou do protótipo apresentado|Requisitos|Desenvolvimento|Baixa

## Externo
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP2.1|Cliente envolvido no projeto (_feedback_)|O cliente está se comunicando bem com os times|Cliente|Todas|Média
RP2.2|Cliente satisfeito|O cliente está satisfeito com o projeto|Cliente|Todas|Média
RP2.3|Serviço de hospedagem com preço promocional|Mais desempenho por um menor preço|Hospedagem|Desenvolvimento - Testes|Baixo
RP2.4|Adesão em larga escala do sistema|O sistema está sendo bem aceito pelo cliente|Mercado|Desenvolvimento - Testes|Média
RP2.5|Dia sem aula|Por algum motivo, não há aula em algum dia|UnB|Todas|Média

## Gerenciamento do projeto
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP3.1|Membros dos times bem envolvidos no projeto|Os times estão focados no projeto|Recursos|Todas|Média
RP3.2|Membros dos times motivados|Os times estão motivados com o projeto|Recursos|Todas|Média

## Organizacional
ID do risco|Nome|Descrição|EAR|Fase esperada|Frequência esperada
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP4.1|Projeto adiantado com os prazos|O andamento do projeto está superando as expectativas|Estimativa|Todas|Baixa
RP4.2|Os planos de controle e monitoramento estão adequados|O controle e monitoramento do projeto está eficaz|Controle|Todas|Média
RP4.3|Times comunicativos|Os times estão se comunicando bem|Comunicação|Todas|Média

<a name="referencias"></a><a name="5."></a>
# Referências bibliográficas
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.