Data|Versão|Descrição|Autor
-----|------|---------|-------
08/08/2017|0.1|Criação do documento|Stefania Bezerra|
11/09/2017|0.1|Tópicos, introdução, abreviações|Stefania Bezerra|
17/09/2017|1.0|Preenchimento do documento|Stefania Bezerra|

# Sumário
1. [Introdução]()
1. [Abreviações]()
1. [Definição do Problema]()
1. [Identificar Necessidades]()
1. [Requisitos Funcionais]()
1. [Casos de Uso]()

<a name = "Introdução" ></a>
# 1. Introdução

O foco da Rastreabilidade dos requisitos é deixar nítido a dependência que existe entre eles.
 
Ao rastrear os requisitos estamos nitidamente delineando questões relacionadas à qualidade do processo. Por exemplo: caso ocorra alguma mudança em um determinado requisito, a rastreabilidade irá permitir identificar o impacto que ele irá gerar nos artefatos produzidos.

<a name = "Abreviações" ></a>
# 2. Abreviações
* PR - Problema
* NE - Necessidade
* RF - Requisito Funcional
* UC - Use Case (Caso de Uso)

<a name = "Definição do problema" ></a>
# 3. Definição do Problema

ID|O problema|Afeta|Cujo impacto|Cujo a solução seria
-----|------|---------|-------|-------
PR01|Falta de controle sobre as avaliações dos CAE’s|O PNAE/TCU, pois os mesmos não têm acesso fácil aos dados gerados durantes as visitas dos conselheiros|Não se tem uma padronização de como esses dados devem ser obtidos|Automatização das avaliações realizadas pelos conselheiros|
PR02|O banco de dados não armazena os dados relacionados às atividades dos conselheiros|O TCU que quando quer averiguar os dados e não os têm com fácil acesso|Dificuldade em checar os dados obtidos|Enviar para a nuvem cívica os dados obtidos |

<a name = "Necessidades" ></a>
# 4. Identificar Necessidades

ID|Necessidade|Solução atual|Solução proposta
-----|------|---------|-------
NE01|Cadastrar conselheiro e presidente|Não possui|Construir um sistema que faça o cadastro desses usuários|
NE02|Os Conselheiros devem ser confirmados pelo Presidente|Não possui|O presidente terá que confirmar se o conselheiro faz parte ou não do seu município|
NE03|Controlar o acesso ao sistema|Não possui|Os usuários necessitam da aprovação do presidente para ter total acesso ao sistema|
NE04|Disponibilizar checklist|As checklist são feitas manualmente|O conselheiro poderá utilizar a checklist via web, para facilitar o seu trabalho e será enviado para a nuvem cívica|
NE05|Disponibilizar cartilhas|As cartilhas são disponibilizadas de forma impressa é também se encontram no site do PNAE|O conselheiro poderá ter acesso de forma facilitada através da aplicação|
NE06|Realização de agendamento|Os agendamentos são realizados manualmente|O conselheiro poderá agendar sua visita e visualizar a agenda do seu município|
NE07|Link para contato com a vigilância sanitária|Não possui|O conselheiro poderá selecionar um campo que gera mensagem automática para a vigilância sanitária|
NE08|Armazenamento de dados na nuvem cívica|Não possui|Os dados gerados serão enviados diretamente para a nuvem cívica|
NE09|Armazenamento de fotos|Não possui|Para enriquecer o relatório do conselheiro, poderá ser anexado ao seu relatório alguma imagem do local|
NE10|Controlar as escolas que já foram visitadas|Não possui|Para evitar que uma escola seja visitada mais de uma vez, deverá ter um controle sobre as escolas que já foram visitadas|
NE11|Mostrar a localização através do Google Maps|Não possui|Quando for agendado uma visita, mostrará a localização da escola a ser visitada|
NE12|Geração de relatório|Não possui|Quando o conselheiro terminar o seu relatório, terá a possibilidade da geração de um PDF com os detalhes deste relatório|

<a name = "Requisitos Funcionais" ></a>
# 5. Requisitos Funcionais

ID|Requisito Funcional|
-----|------
RF01|O sistema deverá permitir o cadastro de um conselheiro|
RF02|O sistema deverá pré-cadastrar o presidente|
RF03|O sistema deverá permitir que o presidente confirme o cadastro de um conselheiro| 
RF04|O sistema deverá barrar o conselheiro que não receber autenticação do presidente|
RF05|O sistema deverá permitir que o conselheiro comece uma checklist|
RF06|O sistema deverá permitir que o conselheiro continue uma checklist que começou no aplicativo|
RF07|O sistema deverá permitir que o conselheiro visualize as cartilhas|
RF08|O sistema deverá permitir que o conselheiro visualize a cartilha|
RF09|O sistema deverá permitir que o conselheiro realize um agendamento|
RF10|O sistema deverá permitir que o conselheiro visualize toda a agenda do seu município|
RF11|O sistema deverá permitir que o conselheiro consiga mandar e-mail para a vigilância sanitária|
RF12|O sistema deverá permitir que os dados gerados sejam mandados para a nuvem cívica|
RF13|O sistema deverá permitir que o conselheiro anexe fotos ao sistema|
RF14|O sistema deverá permitir o conselheiro agende de uma reunião|
RF15|O sistema deverá permitir que o conselheiro agende uma visita|
RF16|O sistema deverá encaminhar um email para a vigilância sanitária avisando sobre a visita|
RF17|O sistema deverá mandar os dados coletados para a nuvem cívica|
RF18|O sistema deverá permitir o anexo de fotos|
RF19|O sistema deverá mostrar as escolas visitadas|
RF20|O sistema deverá mostrar as escolas não visitadas|
RF21|O sistema poderá mandar a localização da escola|
RF22|O sistema deverá fazer a geração de um PDF do relatório|

<a name = "Casos de Uso" ></a>
# 6. Casos de Uso

ID|Casos de Uso|
-----|------
UC01|Manter Conselheiro|
UC02|Manter Agendamento|
UC03|Manter Checklist|
