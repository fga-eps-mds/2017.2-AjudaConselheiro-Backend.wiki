Data|Versão|Descrição|Autor
-----|------|---------|-------
06/09/2017|0.1|Criação do documento|[Matheus Oliveira](https://github.com/MFire30)
08/09/2017|0.2|Introdução; Estratégias para riscos negativos e positivos|[Matheus Oliveira](https://github.com/MFire30)
09/09/2017|0.3|Planejamento de respostas|[Matheus Oliveira](https://github.com/MFire30)
12/09/2017|0.4.0|Atualização de registro de riscos|[Matheus Oliveira](https://github.com/MFire30)
12/09/2017|0.4.1|Atualização de registro de riscos|[Matheus Oliveira](https://github.com/MFire30)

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
### Técnico
ID do risco|Planejamento de resposta
:----------|:----------------------:
RN1.1|Mitigar - Validar os requisitos com o cliente novamente e levantar novos requisitos
RN1.2|Mitigar - Refinar e validar os novos requisitos com o cliente
RN1.3|Mitigar - Verificar o documento que especifica os requisitos e caso necessário, corrigi-lo
RN1.4|Prevenir - Manter a equipe atualizada com treinamentos e recursos de aprendizagem
RN1.5|Mitigar - Buscar uma tecnologia mais adequada para resolver o problema e utilizá-la
RN1.6|Mitigar - Validar novamente o _Docker_ criado e utilizá-lo
RN1.7|Mitigar - Manter a equipe nivelada em relação aos conhecimentos das tecnologias
RN1.8|Transferir - A responsabilidade da API não é da equipe
RN1.9|Transferir - A responsabilidade da API não é da equipe. Em último caso, implementar uma solução local temporária.
RN1.10|Mitigar - Manter a equipe nivelada em relação aos conhecimentos das tecnologias
RN1.11|Mitigar - Realizar testes de desempenho e corrigir _gaps_ apresentados
RN1.12|Mitigar - Realizar testes de desempenho de acesso e otimizar o sistema
RN1.13|Mitigar - Realizar testes unitários e de integração para garantir o bom funcionamento do sistema. Caso apresente falhas, realizar a correção.
RN1.14|Mitigar - Validar o sistema com o cliente em busca de melhorias que podem ser aplicadas
RN1.15|Prevenir - Realizar mais testes unitários e de integração

### Externo
ID do risco|Planejamento de resposta
:----------|:----------------------:
RN2.1|Mitigar - Verificar a estabilidade constantemente ao gerar a _build_ do projeto e caso ocorra, mudar o serviço de hospedagem para o plano gratuito do _Heroku_
RN2.2|Mitigar - Validar o sistema com o cliente em busca de melhorias
RN2.3|Mitigar - Tentar manter contato com o cliente por meios que possam ser respondidos posteriormente
RN2.4|Mitigar - Validar o sistema com o cliente e buscar a maior satisfação possível
RN2.5|Mitigar - Tentar negociar com o cliente alterações no escopo
RN2.6|Aceitar - Mudanças na disciplina exigem que a equipe se adaptem rapidamente. Logo, mudanças no escopo e no cronograma e planos devem ser feitas
RN2.7|Aceitar - A equipe deve verificar se o projeto deve continuar ou parar durante a greve
RN2.8|Aceitar - Tentar negociar com o cliente a continuação do projeto ou parar

### Gerenciamento do projeto
ID do risco|Planejamento de resposta
:----------|:----------------------:
RN3.1|Mitigar - Tentar corrigir o equipamento o mais rápido possível
RN3.2|Mitigar - Tentar otimizar os planos para o número de membros das equipes
RN3.3|Prevenir - Realizar eventos não relacionados ao projeto; Tentar esclarecer dúvidas dos membros
RN3.4|Prevenir - Garantir que os membros estão seguindo os planos e os cronogramas
RN3.5|Aceitar - As equipes não podem fazer muita coisa caso um membro desista. É interessante tentar impedir que isso aconteça
RN3.6|Aceitar - Substituir o serviço de hospedagem para o gratuito da _Heroku_
RN3.7|Mitigar - Evitar desenvolver o projeto em locais onde a conexão com a Internet é instável
RN3.8|Mitigar - Verificar se os membros estão seguindo o cronograma e se as tarefas estão bem distribuídas
RN3.9|Mitigar - Refinar as funcionalidades de forma que não gerem dependências
RN3.10|Mitigar - Refinar os requisitos de forma que não gerem dependências
RN3.11|Mitigar - Garantir o bem-estar dos membros da equipe no ambiente de trabalho; Realizar eventos não relacionados ao projeto

### Organizacional
ID do risco|Planejamento de resposta
:----------|:----------------------:
RN4.1|Prevenir - Verificar e validar as estimativas de tempo com os dados obtidos
RN4.2|Prevenir - Verificar constantemente e obedecer o cronograma, caso ele esteja correto
RN4.3|Mitigar - Verificar os planos e aplicá-los
RN4.4|Mitigar - Obedecer os planos e verificá-los se estão adequados para o projeto
RN4.5|Mitigar - Verificar se os meios de comunicação estão sendo eficazes e buscar formas de comunicação mais eficientes
RN4.6|Mitigar - Tentar contato com outros que possuem contato com o cliente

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
### Técnico
ID do risco|Planejamento de resposta
:----------|:----------------------:
RP1.1|Melhorar - Buscar melhorar mais ainda o protótipo com o _feedback_ gerado pelo cliente

### Externo
ID do risco|Planejamento de resposta
:----------|:----------------------:
RP2.1|Explorar - Aproveitar ao máximo o contato com o cliente
RP2.2|Melhorar - Buscar ao máximo a aprovação do cliente e manter o nível de progresso do projeto
RP2.3|Explorar - Aproveitar a promoção e adquirir um plano com melhor desempenho
RP2.4|Aceitar - Não há nada que as equipes possam fazer, a não ser manter o nível de qualidade do sistema
RP2.5|Explorar - Aproveitar dias sem aula para remover atrasos do projeto

### Gerenciamento do projeto
ID do risco|Planejamento de resposta
:----------|:----------------------:
RP3.1|Melhorar - Buscar ao máximo que as equipes estejam dedicadas e aproveitar o melhor desempenho
RP3.2|Melhorar - Buscar ao máximo que as equipes estejam motivadas e aproveitar o melhor desempenho

### Organizacional
ID do risco|Planejamento de resposta
:----------|:----------------------:
RP4.1|Explorar - Aproveitar as folgas no cronograma para adiantar outras partes do projeto
RP4.2|Melhorar - Aproveitar que os planos estão corretos e realizar bom controle e monitoramento
RP4.3|Melhorar - Buscar formas de melhorar ainda mais os meios de comunicação atuais

# Monitoramento e controle
<a name="monitoramento"></a><a name="5."></a>

## 11/09/2017
ID do risco|Status|Descrição|Lições de gerenciamento de risco
:----------|:----------:|:----------:|:----------:
RN1.15|Ocorreu|Após reunião com os responsáveis da API da nuvem cívica, a dúvida de postagem de dados genéricos foi sanada. Assim, foi descoberto que algumas das tecnologias foram escolhidas de forma errada.|A definição das tecnologias deve ser feita com uma boa análise dos recursos tecnológicos já disponíveis. No caso, a dúvida não foi sanada na reunião inicial com o cliente, já que os responsáveis pela API tiveram que se retirar.

* Correção - RN1.15: No mesmo dia, foi feita uma reunião entre MDS e GPP via Discord, onde todos estavam presentes. Nessa reunião, foram apresentados as desvantagens e vantagens de se trocar a tecnologia usada. No final, foi decidido realizar a alteração. As tecnologias envolvidas foram de Django, Python e Angular 4 para apenas Angular 4. Como consequência, os documentos já feitos até agora, principalmente o de arquitetura, deverão ser revisados.

## 15/09/2017
ID do risco|Status|Descrição|Lições de gerenciamento de risco
:----------|:----------:|:----------:|:----------:
RN1.9|Ocorreu|Ao iniciar a configuração inicial com a API da Nuvem Cívica,os membros de MDS encontraram problemas para criar a conta de desenvolvedor para gerar uma chave para utilizar a Nuvem. Ao tentar enviar as informações de cadastro, o servidor respondia com o status 400 (_Bad Request_).|A criação da chave deveria ter sido feita mais cedo, para que o erro fosse descoberto mais cedo.
RN3.1|Ocorreu|Um dos membros teve problema com um dos equipamentos e teve que ficar 1 dia sem produzir conteúdo.|O problema foi uma surpresa, porém o projeto não teve maiores impactos de atrasos.

* Transferir - RN1.9: A equipe técnica da Nuvem Cívica foi informada e uma resposta está sendo esperada. Para não atrasar mais ainda o desenvolvimento do sistema, os membros de MDS foram instruídos a buscar realizar ao máximo as partes que não necessitam da API. No momento, estamos esperando a correção da API.
* Correção - RN3.1: O membro conseguiu corrigir o equipamento e continuou a desenvolver artefatos do projeto.