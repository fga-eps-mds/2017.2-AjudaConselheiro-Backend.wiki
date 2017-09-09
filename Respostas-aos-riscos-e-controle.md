Data|Versão|Descrição|Autor
-----|------|---------|-------
06/09/2017|0.1|Criação do documento|[Matheus Oliveira](https://github.com/MFire30)
08/09/2017|0.2|Introdução; Estratégias para riscos negativos e positivos|[Matheus Oliveira](https://github.com/MFire30)

# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
1. [Introdução](#intro)
1. [Riscos negativos](#riscos-negativos)
1. [Riscos positivos](#riscos-positivos)
1. [Monitoramento e controle](#monitoramento)

# Introdução
<a name="intro"></a><a name="2."></a>
Este documento define a quinta etapa da metodologia descrita no [Plano de gerenciamento dos riscos](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Plano-de-Gerenciamento-de-Riscos). Os riscos foram identificados previamente e estão disponíveis no [Registro de riscos](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Registro-de-riscos).

De acordo com o PMBoK (5ª Edição), existem algumas estratégias que podem ser tomadas em respostas a riscos negativos e positivos. São essas:
* Para riscos negativos ou ameaças:
  * **Prevenir:** As equipes agem para eliminar o risco ou proteger o projeto de seu impacto. Atitudes como extensão do cronograma, redução do escopo e suspensão do projeto podem ser encaixadas nessa categoria.
  * **Transferir:** As equipes do projeto transferem o impacto do risco e a devida resposta para terceiros. Isso não elimina a ameaça, apenas a transfere para outra parte.
  * **Mitigar:** As equipes do projeto agem para reduzir a probabilidade que o risco ocorra, ou reduzir o impacto do risco. Por exemplo, ações dessa categoria incluem realizar mais testes no sistema, escolher processos menos complexos, desenvolver protótipos, dentre outros.
  * **Aceitar:** As equipes reconhecem a existência do risco e seu impacto mas não agem. Essa estratégia é utilizada quando não é possível adotar alguma medida de resposta adequada ao risco.
* Para riscos positivos ou oportunidades:
  * **Explorar:** Essa estratégia é utilizada quando as equipes querem garantir que esse risco ocorra, buscando eliminar a incerteza. Por exemplo, uma nova tecnologia que facilite o trabalho das equipes pode ser explorada para melhorar partes do projeto.
  * **Melhorar:** Aumentar a probabilidade de ocorrência do risco. Por exemplo, aumentar os recursos de uma atividade para que essa seja concluída mais cedo.
  * **Compartilhar:** Envolve em alocar integralmente ou parcialmente a responsabilidade do risco e seu impacto para outra parte que consiga explorar o risco melhor, em benefício ao projeto. É semelhante ao "transferir" de riscos negativos.
  * **Aceitar:** Aproveitar o risco caso ocorra, mas não ficar em busca que ele aconteça.

Por meio dessas estratégias e classificação de estratégias definidas no plano de gerenciamento de riscos, a seguir estão as respostas aos riscos identificadas e discutidas até o momento.

> Importante notar que esse documento irá sofrer alterações durante o ciclo de vida do projeto.

# Riscos negativos
<a name="riscos-negativos"></a><a name="3."></a>

### Técnico
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RN1.1|Falha no levantamento de requisitos|Escopo e características do sistema inconsistentes|-|Cliente; GPP|Contingência|Mitigar
RN1.2|Cliente possui novos requisitos ou requisitos revisados|Escopo e características do sistema maiores ou diferentes|-|Cliente; MDS; GPP|Contingência|Mitigar
RN1.3|As equipes não entendem os requisitos|Projeto com inconsistências em funcionalidades e características|-|GPP; MDS|Contingência|Mitigar
RN1.4|Equipes com pouco conhecimento da tecnologia usada|Sistema inconsistente|-|GPP; MDS|Prevenção|Previnir
RN1.5|As equipes escolheram a tecnologia errada para a solução|Complexidade desnecessária ou falta de funcionalidades do sistema|-|GPP; MDS|Correção|Mitigar
RN1.6|Membros da equipe com ambiente de desenvolvimento diferentes|Desenvolvimento inconsistente entre membros da equipe|-|GPP; MDS|Correção|Mitigar
RN1.7|Tecnologias de difícil integração|Dificuldades e atrasos no desenvolvimento|-|GPP; MDS|Correção|Mitigar
RN1.8|API externa exausta devido aos inúmeros acessos|Sistema limitado; Dificuldades e atrasos no desenvolvimento|-|GPP; MDS; Cliente|Contingência|Transferir
RN1.9|API externa apresenta problemas|Dificuldades e atrasos no desenvolvimento do sistema|-|Cliente; GPP; MDS|Contingência|Transferir
RN1.10|Sistema com problemas de comunicação entre suas interfaces internas|Dificuldades e atrasos no desenvolvimento do sistema; Queda da qualidade do sistema|-|GPP; MDS|Correção|Mitigar
RN1.11|Sistema com desempenho abaixo do esperado|Queda da qualidade do sistema; Baixa utilização do sistema|-|GPP; MDS|Contingência|Mitigar
RN1.12|Sistema com limite de carga de acessos|Queda da qualidade do sistema; Baixa utilização do sistema|-|GPP; MDS|Contingência|Mitigar
RN1.13|Sistema não consegue gerenciar os dados que possui|Queda da qualidade do sistema; Baixa utilização; Atrasos no desenvolvimento|-|GPP; MDS|Contingência|Mitigar
RN1.14|Sistema com qualidade de uso baixa|Queda da qualidade; Baixa utilização; Cliente não satisfeito|-|GPP; MDS|Correção|Mitigar
RN1.15|Sistema com cobertura de testes abaixo do esperado|Queda da qualidade; Cliente insatisfeito; Baixa aprovação nas disciplinas|-|GPP; MDS|Prevenção|Previnir

### Externo
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RN2.1|Serviço de hospedagem apresenta instabilidades|Queda na qualidade do sistema|-|Hospedagem|Correção|Mitigar
RN2.2|Cliente está insatisfeito|Cliente insatisfeito; Projeto instável|-|Cliente; GPP; MDS|Contingência|Mitigar
RN2.3|Cliente não está disponível|Escopo instável; Atrasos no projeto|-|Cliente; GPP; MDS|Contingência|Mitigar
RN2.4|Existe um sistema da concorrência que é melhor|Queda na motivação das equipes; Cliente insatisfeito; Projeto instável|-|GPP; MDS|Contingência|Mitigar
RN2.5|Cliente deseja um prazo menor|Planejamentos comprometidos; Projeto instável|-|Cliente; GPP; MDS|Contingência|Mitigar
RN2.6|Mudança no cronograma das disciplinas|Planejamentos comprometidos; Projeto instável; Queda na motivação da equipe|-|GPP; MDS|Prevenção|Aceitar
RN2.7|Greve na UnB|Paralisação do projeto|-|GPP; MDS|Prevenção|Aceitar
RN2.8|Cliente desistiu do projeto|Paralisação do projeto|-|Cliente; GPP; MDS|Contingência|Mitigar

### Gerenciamento do projeto
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RN3.1|Algum equipamento das equipes apresenta problemas|Atrasos no desenvolvimento|-|GPP; MDS|Correção|Mitigar
RN3.2|Grande número de integrantes da equipe|Dificuldade de controlar e monitorar equipes; Planejamentos comprometidos|-|GPP; MDS|Contingência|Mitigar
RN3.3|Membros da equipe estão desmotivados com o projeto|Queda na qualidade do sistema; Atrasos|-|GPP; MDS|Prevenção|Prevenir
RN3.4|Membros da equipe estão trabalhando demais|Queda na qualidade do sistema; Atrasos|-|GPP; MDS|Prevenção|Prevenir
RN3.5|Membro da equipe desistiu da matéria|Atrasos|-|GPP; MDS|Correção|Aceitar
RN3.6|Não há recursos financeiros para manter o serviço de hospedagem|Queda na qualidade do sistema|-|GPP; MDS|Correção|Aceitar
RN3.7|Não há acesso à Internet para os membros das equipes|Atrasos|-|GPP; MDS|Contingência|Mitigar
RN3.8|Membro da equipe não está trabalhando como deveria|Queda na qualidade do sistema; Atrasos; Planejamentos comprometidos|-|GPP; MDS|Contingência|Mitigar
RN3.9|Funcionalidades com dependências foram escolhidas para desenvolvimento|Atrasos; Queda na qualidade do sistema|-|GPP; MDS|Contingência|Mitigar
RN3.10|Requisitos foram priorizados incorretamente|Atrasos; Queda na qualidade do sistema|-|GPP; MDS|Contingência|Mitigar
RN3.11|Membros da equipe estão em conflitos|Atrasos; Queda na integração da equipe; Queda na motivação da equipe|-|GPP; MDS|Contingência|Mitigar

### Organizacional
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RN4.1|Os tempos estimados não são suficientes|Atrasos; Queda no desempenho das disciplinas|-|GPP|Prevenção|Prevenir
RN4.2|O projeto está atrasado em relação ao cronograma|Atrasos; Queda no desempenho das disciplinas|-|GPP; MDS|Prevenção|Prevenir
RN4.3|Os planos não estão sendo seguidos corretamente|Atrasos; Queda no desempenho das disciplinas; Queda na qualidade do sistema|-|GPP; MDS|Contingência|Mitigar
RN4.4|As atividades de controle e monitoramento não estão sendo feitas corretamente|Falhas na obtenção dos dados; Atrasos; Queda na qualidade do sistema; Queda no desempenho das disciplinas|-|GPP|Contingência|Mitigar
RN4.5|As equipes não estão se comunicando corretamente|Atrasos; Cronograma não obedecido|-|GPP; MDS|Correção|Mitigar
RN4.6|O cliente não está disponível para contato|Atrasos; Queda na qualidade do sistema|-|Cliente; GPP; MDS|Contingência|Mitigar

## Planejamento de respostas
ID do risco|Planejamento de resposta
:----------|:----------------------:
-|-

# Riscos positivos
<a name="riscos-positivos"></a><a name="4."></a>

### Técnico
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RP1.1|Protótipo bem construído e de acordo com as expectativas do cliente|Cliente satisfeito; Equipe motivada|-|Cliente; GPP; MDS|Contingência|Melhorar

### Externo
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RP2.1|Cliente dando _feedback_ constante|Aumento na qualidade do sistema|-|Cliente; GPP; MDS|Contingência|Melhorar
RP2.2|O Cliente está satisfeito com o atual estado do projeto|Aumento na motivação da equipe; Maior utilização do sistema; Cliente satisfeito|-|Cliente; GPP; MDS|Contingência|Melhorar
RP2.3|Existe uma promoção no serviço de hospedagem|Aumento no desempenho do sistema|-|GPP; MDS|Contingência|Explorar
RP2.4|O sistema está sendo utilizado em larga escala|Aumento na motivação da equipe|-|GPP; MDS|Contingência|Aceitar
RP2.5|Dia sem aula|Maior tempo para desenvolver o projeto; Aumento na motivação da equipe|-|GPP; MDS|Esperado|Explorar

### Gerenciamento do projeto
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RP3.1|Equipe envolvida e dedicada ao projeto|Aumento na motivação da equipe; Aumento na qualidade do sistema; Cronograma obedecido|-|GPP; MDS|Contingência|Melhorar
RP3.2|Equipe motivada com o projeto|Aumento na motivação da equipe; Aumento na qualidade da equipe|-|GPP; MDS|Contingência|Melhorar

### Organizacional
ID do risco|Causa|Resultado|Responsável|Envolvidos|Tipo de resposta|Resposta
:----------|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:
RP4.1|Os prazos estão sendo cumpridos além das expectativas|Cronograma obedecido|-|GPP; MDS|Contingência|Explorar
RP4.2|Os planos de controle e monitoramento estão adequados|Cronograma obedecido; Aumento na qualidade do sistema|-|GPP; MDS|Contingência|Melhorar
RP4.3|Os times estão mantendo uma boa comunicação|Cronograma obedecido; Aumento na qualidade do sistema; Aumento na motivação da equipe|-|GPP; MDS|Contingência|Melhorar

## Planejamento de respostas
ID do risco|Planejamento de resposta
:----------|:----------------------:
-|-

# Monitoramento e controle
<a name="monitoramento"></a><a name="5."></a>

ID do risco|Status|Descrição|Lições de gerenciamento de risco
:----------|:----------:|:----------:|:----------:
-|-|-|-