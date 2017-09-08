Data|Versão|Descrição|Autor
-----|------|---------|-------
06/09/2017|0.1|Criação do documento|[Matheus Oliveira](https://github.com/MFire30)
08/09/2017|0.2|Análise inicial dos riscos negativos e positivos|[Matheus Oliveira](https://github.com/MFire30)

# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
1. [Introdução](#intro)
1. [Riscos negativos](#riscos-negativos)
1. [Riscos positivos](#riscos-positivos)

# Introdução
<a name="intro"></a><a name="2."></a>
Este documento possui a funcionalidade de executar a terceira etapa da metodologia descrita no [Plano de gerenciamento dos riscos](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Plano-de-Gerenciamento-de-Riscos). Os riscos foram identificados previamente e estão disponíveis no [Registro de riscos](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Registro-de-riscos).

É possível que este documento sofra alterações de acordo com as atividade de monitoramento e controle dos riscos.

# Riscos negativos
<a name="riscos-negativos"></a><a name="3."></a>

## Técnico
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN1.1|Baixa (2)|Alto (5)|Amarelo (10)|Requisitos mal levantados podem afetar o escopo e a qualidade do sistema|Média
RN1.2|Média (3)|Médio (3)|Amarelo (9)|Novos requisitos podem afetar todas as áreas do projeto|Média
RN1.3|Média (3)|Médio (3)|Amarelo (9)|Requisitos que não foram entendidos podem afetar todas as áreas do projeto|Média
RN1.4|Alta (5)|Alto (5)|Vermelho (25)|Desconhecer a tecnologia pode gerar um sistema instável|Alta
RN1.5|Baixa (2)|Médio (3)|Verde (6)|Uma tecnologia escolhida de forma errada pode dificultar o desenvolvimento|Baixa
RN1.6|Baixa (2)|Baixo (2)|Verde (4)|Ambientes diferentes podem ocasionar problemas entre os desenvolvedores|Baixa
RN1.7|Baixa (2)|Médio (3)|Verde (6)|A dificuldade de integração das tecnologias pode atrasar o desenvolvimento|Baixa
RN1.8|Baixa (2)|Alto (5)|Amarelo (10)|O sistema não é adequado caso não suporte a demanda de uso|Média
RN1.9|Baixa (2)|Alto (5)|Amarelo (10)|O sistema pode ficar inutilizável caso a API externa esteja com problemas|Média
RN1.10|Baixa (2)|Médio (3)|Verde (6)|Os problemas de comunicação entre as interfaces podem reduzir a qualidade do sistema e atrasar o desenvolvimento|Baixa
RN1.11|Baixa (2)|Alto (5)|Amarelo (10)|O mal desempenho do sistema pode dificultar a adoção dele pelos usuários|Média
RN1.12|Média (3)|Alto (5)|Amarelo (15)|O sistema não é utilizável se não for possível adotar em larga escala|Média
RN1.13|Média (3)|Alto (5)|Amarelo (15)|É extremamente necessário que os dados estejam consistentes entre as partes do sistema|Média
RN1.14|Média (3)|Médio (3)|Verde (6)|O sistema com má usabilidade pode ser desagradável ao usuário|Baixa
RN1.15|Alta (5)|Alto (5)|Vermelho (25)|O sistema não testado causará dúvidas ao cliente e prejudicará o desempenho nas disciplinas de GPP e MDS|Alto

## Externo
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN2.1|Média (3)|Baixo (2)|Verde (6)|O serviço de hospedagem com instabilidade pode causar problemas de acesso ao sistema|Baixa
RN2.2|Média (3)|Alto (5)|Amarelo (15)|Com o cliente não satisfeito, é possível que ele não invista mais no sistema|Média
RN2.3|Alta (5)|Médio (3)|Amarelo (15)|Caso o cliente não esteja disponível, partes do projeto podem se tornar "suposições"|Média
RN2.4|Alta (5)|Médio (3)|Amarelo (15)|Caso outra equipe apresente um sistema melhor, o cliente pode preferir o outro sistema. Além disso, pode afetar as equipes.|Média
RN2.5|Baixa (2)|Alto (5)|Amarelo (10)|Um espaço de tempo menor pode levar às equipes a cortarem partes do projeto|Média
RN2.6|Provável (8)|Alto (5)|Vermelho (40)|Um cronograma instável pode afetar diretamente todas as áreas do projeto, drasticamente|Alta
RN2.7|Improvável (1)|Grande (8)|Verde (8)|Uma greve iria paralisar o projeto|Baixa
RN2.8|Baixa (2)|Grande (8)|Amarelo (16)|Caso o cliente desista, o projeto irá parar|Média

## Gerenciamento do projeto
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN3.1|Média (3)|Baixo (2)|Verde (6)|Equipamentos defeituosos podem atrasar o desenvolvimento|Baixa
RN3.2|Média (3)|Médio (3)|Amarelo (9)|Uma equipe muito grande pode ser difícil de controlar e monitorar|Média
RN3.3|Alta (5)|Alto (5)|Vermelho (25)|Uma equipe desmotivada pode afetar negativamente todas as áreas do projeto|Alta
RN3.4|Alta (5)|Alto (5)|Vermelho (25)|Uma equipe sobrecarregada pode afetar negativamente todas as áreas do projeto|Alta
RN3.5|Improvável (1)|Médio (3)|Verde (3)|Um membro a menos não causará tanto impacto em uma equipe grande|Baixa
RN3.6|Média (3)|Baixo (2)|Verde (6)|O orçamento pode afetar diretamente na escolha do serviço de hospedagem|Baixa
RN3.7|Alta (5)|Baixo (2)|Amarelo (10)|A falta de internet pode atrasar algumas áreas do projeto|Média
RN3.8|Alta (5)|Baixo (2)|Amarelo (10)|Um membro ocioso pode afetar algumas áreas do projeto|Média
RN3.9|Média (3)|Média (3)|Amarelo (9)|Funcionalidades com dependências podem atrasar o desenvolvimento do sistema|Média
RN3.10|Baixa (2)|Alto (5)|Amarelo (10)|Requisitos dependentes podem atrasar diversas áreas do projeto|Média
RN3.11|Baixa (2)|Médio (3)|Amarelo (9)|Conflitos entre membros podem afetar as equipes|Média

## Organizacional
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RN4.1|Alta (5)|Alta (5)|Vermelho (25)|Tempos mal estimados podem levar a atrasos nas entregas|Alta
RN4.2|Alta (5)|Alta (5)|Vermelho (25)|O projeto atrasado pode afetar a relação com o cliente e o desempenho do projeto nas disciplinas de GPP e MDS|Alta
RN4.3|Média (3)|Alta (5)|Amarelo (15)|O não acompanhamento dos planos desenvolvidos podem afetar a qualidade do projeto e o desempenho nas disciplinas de GPP e MDS|Média
RN4.4|Média (3)|Média (3)|Amarelo (9)|Falhas de controle e monitoramento podem ser prejudiciais ao projeto|Média
RN4.5|Baixa (2)|Alto (5)|Amarelo (10)|Falhas de comunicação entre as equipes podem afetar diretamente o andamento do projeto e o desempenho nas disciplinas de GPP e MDS|Média
RN4.6|Média (3)|Alto (5)|Amarelo (15)|Caso o cliente não responda aos contatos feitos, algumas áreas do projeto podem ser prejudicadas|Média

<br></br>
# Riscos positivos
<a name="riscos-positivos"></a><a name="4."></a>

## Técnico
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP1.1|Baixa (2)|Alto (5)|Amarelo (10)|Um protótipo aprovado pode indicar que o projeto está bem encaminhado|Média

## Externo
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP2.1|Média (3)|Alto (5)|Amarelo (15)|Caso o cliente esteja bem envolvido, o projeto poderá ter sua qualidade melhorada|Média
RP2.2|Média (3)|Alto (5)|Amarelo (15)|Um cliente satisfeito indica que o projeto está bem encaminhado e de acordo com as expectativas do cliente|Média
RP2.3|Baixo (2)|Médio (3)|Verde (6)|Será possível obter mais desempenho para o sistema|Baixa
RP2.4|Média (3)|Alto (5)|Amarelo (15)|Indica que o sistema possui qualidade e motiva a equipe a se esforçar mais|Média
RP2.5|Média (3)|Alto (5)|Amarelo (15)|Um dia livre permite as equipes se ajustarem ou adiantarem o cronograma|Média


## Gerenciamento do projeto
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP3.1|Média (3)|Alto (5)|Amarelo (15)|Equipes mais envolvidas permitem que o projeto siga o cronograma e as expectativas|Média
RP3.2|Média (3)|Alto (5)|Amarelo (15)|Equipes motivadas permitem que o projeto prossiga com um melhor desempenho e qualidade|Média

## Organizacional
ID do risco|Probabilidade|Impacto|Valor na matriz|Descrição do impacto|Priorização
:----------|:----------:|:----------:|:----------:|:----------:|:----------:
RP4.1|Baixa (2)|Médio (3)|Verde (6)|Indica que o projeto está dentro ou superando as expectativas|Baixa
RP4.2|Média (3)|Médio (3)|Amarelo (9)|Pode garantir um bom desempenho nas disciplinas de GPP e MDS além de indicar possível maior qualidade do projeto|Média
RP4.3|Média (3)|Alto (5)|Amarelo (15)|Indica que as equipes estão cientes das atividades em relação ao projeto|Média