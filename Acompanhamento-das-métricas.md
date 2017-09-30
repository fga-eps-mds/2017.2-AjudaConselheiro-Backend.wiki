Data|Versão|Descrição|Autor
-----|------|---------|-------
08/09/2017|0.1|Criação do documento|Stefânia Bezerra|
29/09/2017|0.2|Finalização do documento|Matheus Oliveira; Stefânia Bezerra|

# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Introdução](#intro)
3. [Acompanhamento das métricas do objetivo 1](#o1)
4. [Acompanhamento das métricas do objetivo 2](#o2)

<a name="intro"></a><a name="2."></a>
# Introdução

Neste documento, são executadas das duas últimas atividades descritas no [Plano de Gerenciamento da Qualidade](https://github.com/fga-gpp-mds/2017.2-AjudaConselheiro-Backend/wiki/Plano-de-Gerenciamento-de-Qualidade). Aqui, estão os valores iniciais obtidos das métricas definidas até a R1 pelo plano, assim como sua análise e a sua recomendação.

<a name="o1"></a><a name="2."></a>
# Acompanhamento das métricas do objetivo 1

Nesta seção, estão as métricas que estão relacionadas ao Objetivo 1 (Qualidade de código). Essas métricas foram escolhidas com base nas ferramentas utilizadas, que estão descritas no plano. Todas elas, podem ser facilmente visualizadas na ferramenta [CODEBEAT](https://codebeat.co/projects/github-com-fga-gpp-mds-2017-2-ajudaconselheiro-frontend-development).

## Métrica M.1.1.1 - Casos de teste

A configuração da integração das ferramentas de teste com o CODEBEAT foi uma das dificuldades encontradas pela equipe de GPP. Essa integração é feita utilizando o Travis CI, onde durante o processo de build gera um arquivo do formato “lcovonly” e esse é enviado ao CODEBEAT. A mensagem que o arquivo foi enviado para o CODEBEAT é de sucesso, mas a cobertura só apareceu uma vez em um dos pull requests feito pela equipe de MDS.

![](https://imgur.com/cmDkk34.png)

Para a R2, será feita uma nova configuração para a integração entre as ferramentas.

Porém, é possível obter a cobertura de teste ao rodar o comando “ng test --watch=false --code-coverage”, onde será gerada uma pasta no diretório do projeto com um arquivo HTML com a cobertura de código.

![](https://imgur.com/eGAMLy4.png)

### Resultado
70,26%
### Análise
O resultado obtido, está acima da tolerância definida para a R1, que é de 30% ou mais. Porém, o resultado ainda está longe da meta, que é 100%.
Outro detalhe importante é que a cobertura de testes não está representando a realidade dos testes, que são apenas os testes gerados pelo Angular CLI e foram ajustados para serem capazes de utilizar os componentes que estão representando.
### Resposta
Para a R2, a necessidade de que ambas as equipes de MDS e GPP realizem os testes surgiu. Além disso, não será possível mais enviar código em que os testes não estejam passando ou código em que a cobertura de testes caiu, graças à configuração do CODEBEAT. 


## Métrica M.1.2.1 - Complexidade

A ferramenta CODEBEAT possui suporte nativo à linguagem que foi utilizada, Typescript, diferentemente de outras ferramentas como o Code Climate que possui um plugin não oficial. A vantagem dessa escolha é que a equipe de desenvolvimento do CODEBEAT conseguiu integrar algumas métricas próprias para a linguagem, o que não está disponível em outras ferramentas. E no caso, uma dessas métricas é a complexidade.

![](https://imgur.com/9msBdxC.png)

### Maior resultado medido
20 (No arquivo user.service.ts)
### Análise
A análise é feita por arquivo do projeto, que por meio do CODEBEAT é fácil obter essa classificação por ordem decrescente.
De acordo com a tolerância definida no plano, nenhum dos arquivos merece atenção especial pois todos estão abaixo do limite da tolerância, menor que 60, e também estão dentro da meta da métrica.
### Resposta
É necessário manter esse resultado dentro da tolerância, e por isso, uma boa prática que vai ser mais utilizada na R2 é utilizar o comando “ng lint” e a ferramenta TSLint, que vai apresentar erros de adequação do código com o guia de estilo do Typescript e provavelmente, induzir as equipes a fazer refatorações no código, caso necessário.

## Métrica M1.3.1 - _Issues_

A ferramenta CODEBEAT realiza uma série de avaliações em cada um dos arquivos do projeto e então retorna os resultados em formatos de “issues”. Ao escolher o arquivo, é possível então verificar os resultados em detalhes dos problemas que o arquivo apresenta.

![](https://imgur.com/9EOPnWF.png)

### Maior resultado medido
1 issue / 9 linhas = 0,11 (user.ts) 
### Análise
O arquivo com a maior proporção de issues ainda se encontra na tolerância definida pelo plano, porém, a meta de 0 ainda não foi atendida. Logo, é possível aplicar refatorações e boas práticas nos arquivos com o índice de proporção maior que 0.
### Resposta
Para a R2, será reforçado o uso das ferramentas de linter, como o TSLint e o comando “ng lint”.

<a name="o2"></a><a name="2."></a>
# Acompanhamento das métricas do objetivo 2

Nesta seção, estão as métricas que estão relacionadas ao Objetivo 2, que fazem referência os objetivos 2 - Dedicação, produtividade e conhecimento da equipe;

## Métrica M.2.1.1 - Horas de dedicação

![](https://imgur.com/UkdtaJA.png)

### Resultado medido: 724:05:00 / 7 = 4,310019841 

### Análise: 
- A soma das horas dedicada foi realizada usando o 	‘Total de horas’ dividido pela quantidade de membros de MDS.
- De acordo com o Plano de Qualidade, produtividade abaixo de 6, merece uma atenção especial, para que a produtividade do projeto melhore no decorrer do projeto, tendo em vista que a meta era >= 12 horas trabalhadas.

### Resposta: 

- A equipe de gerência irá realizar atividades para incentivar a produtividade dos membros no projeto.

## Métrica M.2.2.1 - Alinhamento de conhecimento

![](https://imgur.com/L882wm4.png)

### Resultado medido: 
```
Git - 2,5
Angular 4 - 1
HTML/CSS - 1
Estilo: TSLint - 0
Testes: Karma - 0
Testes: Jasmine - 1
```

### Análise: 
Os resultado foi obtido somando o todos os campo da tecnologia avaliada e dividindo pela quantidade de integrantes da equipe.

De acordo com o Plano de Qualidade, a meta a ser alcançada por tecnologia é < 4. Nota-se que na maior parte das tecnologias analisadas possui média entre 2 e 0.

### Resposta: 

A equipe irá dedicar mais tempo para os estudos da tecnologia.


## Métrica M.2.3.1 -  Nível de motivação

Resultado medido: N/A

Análise: 
A análise não pode ser feita pois não há dados os suficientes para uma medição confiável.

Resposta: N/A
