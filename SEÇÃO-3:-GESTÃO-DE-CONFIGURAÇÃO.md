#Objetivo

   A gerência de configuração de Software tem como objetivo manter a integridade de todo o código e documentação do projeto, assim como disponibilizá-los a equipe. Sob essa perspectiva, na gerência de configuração é necessário três sistemas: Controle de alterações, controle de versionamento e controle de gerenciamento do desenvolvimento. Abordaremos esses três sistemas nos próximos tópicos.
  Segundo as especificações do padrão MPS.br, se espera obter os seguintes resultados com a adoção de suas iniciativas:
* **GCO 1**. Um Sistema de Gerência de Configuração é estabelecido e mantido;
* **GCO 2.** Os itens de configuração são identificados com base em critérios estabelecidos;
* **GCO 3**. Os itens de configuração sujeitos a um controle formal são colocados sob baseline;
* **GCO 4**. A situação dos itens de configuração e das baselines é registrada ao longo do tempo e disponibilizada;
* **GCO 5**. Modificações em itens de configuração são controladas;
* **GCO 6**. O armazenamento, o manuseio e a liberação de itens de configuração e baselines são controlados;
* **GCO 7**. Auditorias de configuração são realizadas objetivamente para assegurar que as baselines e os itens de configuração estejam íntegros, completos e consistentes

##Controle de Versionamento
   O controle de versão nos permite distribuir o código de maneira concorrente e padronizada, gerando um histórico de atualizações sobre o código, evitando assim perdas ou sobreposições durante o desenvolvimento do código.

###GitHub
   O sistema de versionamento adotado foi o GitHub, nele temos diversas informações sobre o projeto, além de é claro o código fonte. O gitHub pode ser considerado uma rede social dos desenvolvedores, onde podemos ter contato com outros desenvolvedores, armazenar código fonte, compartilhar este código fonte e convidar amigos para editarem seus repositórios, além de outras funcionalidades como gráfico de edições, Wiki para documentação, criação de um projeto com um quadro no estilo Kanban, definições de tarefas.
    Em nosso caso tentamos utilizar ao máximo possível  todas as funcionalidades do GitHub, a seguir listo as funcionalidades adotadas.
* Controle de versão utilizando as Branches para o desenvolvimento de cada funcionalidade;
* Criação de um arquivo Readme onde está descrito o objetivo do nosso sistema;
* Criação de uma Wiki como opção para documentar e explicar os nossos objetivos e como faremos nosso sistema;
* Desenvolvimento de um quadro no estilo Kanban para exibir o progresso no desenvolvimento de das funcionalidades (Está na aba “Projects”);
* Histórico de commits padronizados;
* Integração com outras ferramentas (Será abordado mais à frente);
* Criação de um arquivo de licença;

##Política de Versionamento
A nossa política de versionamento é baseada nas seguintes branches:


- Master: 
Branch principal, onde é encontrada a versão mais estável do código.

- Master->LES e Master->WEB:
Branch onde é encontrada a versão para entrega da matéria de Laboratório de Engenharia de Software e da matéria de Desenvolvimento WEB.

- Master->LES->Amanda e Master->LES->Henrique:
Branch onde é encontrada a versão preliminar de cada um dos desenvolvedores, nessa branch, após os testes e a aprovação será feita um pull request com a branch LES.

- Master->WEB->Amanda e Master->WEB->Henrique:
Branch onde é encontrada a versão preliminar de cada um dos desenvolvedores, nessa branch, após os testes e a aprovação será feita um pull request com a branch WEB.

##Controle de gerenciamento do desenvolvimento 
   Envolve procedimentos necessários para a construção de um conjunto inteiro ou subconjunto de uma versão de um produto ou software de acordo com os requisitos. O registro dessas informações facilitam o acompanhamento de etapas do projeto e as versões já desenvolvidas.
###Taiga
   Utilizamos o taiga para gerenciar o desenvolvimento do nosso projeto, nele podemos criar e acompanhar as nossas sprints, backlog, tarefas, bugs e tudo isso parecendo um quadro Kanban, preenchendo essas informações ainda é possível visualizar um gráfico de Burndown contendo diversas informações sobre o projeto, podendo assim acompanhar a sua evolução de maneira visual. 
   Criamos nossas histórias de usuários e de maneira intuitiva adicionamos as tarefas em nossas sprints, o próprio Taiga já gera estimativas do que vai caber ou não em nossas Sprints baseado no que foi definido em cada história de usuário.

###Matriz de rastreabilidade
   Para rastrearmos nossas alterações desenvolvemos um tabela em forma de matriz onde dizemos nela quais requisitos existem no projeto e se existe alguma relação com outro requisito. Colocamos os requisitos que seriam rastreados nos eixos da tabela.


##Controle de Alterações
   O controle de alterações visa armazenar todas as informações geradas durante o andamento do desenvolvimento do projeto e relata essas informações para um grupo de participantes interessados e autorizados. O objetivo dessa tarefa é relatar a todas as pessoas envolvidas no desenvolvimento do projeto as seguintes informações: O que aconteceu, Quem o fez e Quando ocorreu.

###Slack
   O slack é uma ferramenta de comunicação entre equipes com suporte a canais de comunicação e integração com serviços externos.
   Utilizamos o Slack como forma de troca de informações a cerca do projeto com a nossa equipe, focando sempre no objetivo. Um outro bom motivo que nos fez usar o Slack foi a integração com diversas ferramentas de desenvolvimento que usamos em nosso projeto, quaisquer alterações em nosso projeto no GitHub é lançado uma notificação à todos os membros informando que tipo de alteração foi realizada em nosso projeto. O gitHub é só um exemplo, mas utilizamos outras ferramentas no decorrer do desenvolvimento do nosso código.

##Outras ferramentas de integração
   Além das ferramentas citadas anteriormente utilizamos outras ferramentas para integrar com o nosso projeto.

###Travis
   O travis é uma plataforma de integração contínua que monta e testa seus projetos hospedados em sistemas de versionamento de código, ele se responsabiliza por testar nosso projeto a cada alteração no repositório caso ocorra algum erro uma mensagem é enviada aos responsáveis do projeto, no nosso caso essa mensagem é enviado ao Slack.
Para saber a situação atual do projeto podemos acessar a página do Travis e através do Login obtemos informações sobre todos os Deploys já realizados. Para mostrar a situação atual do projeto de maneira pública criamos um marcador em nosso readme que informa a atual situação do projeto.
![Building](https://camo.githubusercontent.com/44f32f8c9cd8fd6c17350549b2c61ecb7cb33053/68747470733a2f2f7061756c6f726f6d616e6f2e66696c65732e776f726470726573732e636f6d2f323031352f31322f70617373696e672e706e673f773d363630)

###Planrockr
   Com o intuito de melhorar a integração entre as ferramentas foi desenvolvido o Planrockr, que tem como objetivo integrar ferramentas populares no gerenciamento de projetos e de qualidade de software, gerando informações relevantes e fornecendo análises das métricas em tempo real para toda essa equipe em um painel. 
Utilizamos ele para fazer todo o acompanhamento do projeto de forma visual, a ferramenta apesar de ter opções pagas é na versão gratuita que temos o necessário, que é a integração do GitHub, o Planrockr veio para nós como um ótimo complemento do Slack.

[![Planrockr](https://s5.postimg.org/wdh18xrl3/Captura_de_tela_de_2016_10_03_00_50_32.png)](https://postimg.org/image/cvmdszun7/)

###Codacy
   Essa última ferramenta que irei mostrar também tem integração com o GitHub, o Codacy é parte responsável por validar a qualidade do nosso código, com ela conseguimos nos policiar melhor sobre técnicas de Clean Code e a perfomance do no nosso projeto. Não apenas isso, são diversos itens verificados, os mesmos serão exibidos como forma de um quadro, permitindo assim visualizar de maneira rápida possíveis dicas e até mesmo problemas no código.
    Além disso, o Codacy gera um selo de qualidade do seu software, levando uma maior credibilidade ao seu sistema, a ferramenta também conta com integração do Slack.

[![Codacy](https://s5.postimg.org/lf5rqr2zr/Captura_de_tela_de_2016_10_03_01_00_27.png)](https://postimg.org/image/l2edkkkpv/)
