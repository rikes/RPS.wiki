Apresentar a metodologia seguida para garantir a qualidade dos artefatos do projeto
Apresentar os testes utilizando BDD e TDD

GQA 1. A aderência dos produtos de trabalho aos padrões, procedimentos e requisitos aplicáveis é avaliada objetivamente, antes dos produtos serem entregues e em marcos predefinidos ao longo do ciclo de vida do projeto;

GQA 2. A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente;	

GQA 3. Os problemas e as não-conformidades são identificados, registrados e comunicados;	"

GQA 4. Ações corretivas para as não-conformidades são estabelecidas e acompanhadas até as suas efetivas conclusões. Quando necessário, o escalamento das ações corretivas para níveis superiores é realizado, de forma a garantir sua solução;

## BDD e TDD


Embora não tenhamos contato direto com os usuários nesta etapa inicial do desenvolvimento do projeto, podemos simular histórias e cenários que o usuário iria esperar de uma funcionalidade específica ou página. Adotaremos a linguagem nativa PT-BR para nossos cenários para que possa ser facilmente compreendido por nosso público (que são brasileiros) além de nós, equipe de desenvolvimento. 


**Cenário** 1: Tentativa de Login (Certo)


**Given** - Usuário navega até a página de autenticação
**When** - O usuário efetua login usando as credenciais de teste no sistema: Usuário: “teste01@rps.com.br”, Senha: “teste01”.
**Then** - Autenticação realizada com sucesso.


Cenário 1: Funcionalidade de Login (Errada)


**Given** - Usuário navega até a página de autenticação
**When** - O usuário efetua login usando as credenciais de teste no sistema: Usuário: “teste1@rps.com.br”, Senha: “teste1”.
**Then** - Falha na autenticação


Vendo este cenário os membros da equipe assim como os usuários, serão capazes de compreender a intenção por trás da funcionalidade. Assim fornecemos informações sobre o que desejamos da funcionalidade e abrangemos regras de alto nível do negócio.


Para configuração do projeto, será necessário adicionar as dependências do JUnit e Cucumber. Devemos criar, caso não exista, pastas e pacotes responsáveis por armazenar os testes e as features. Features descrevem os cenários contendo exemplos concretos baseando-se nas histórias de usuário.




		<!-- JUnit -->
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
		</dependency>
		<!-- Cucumber Java -->
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>cucumber-java</artifactId>
			<version>1.2.5</version>
			<scope>test</scope>
		</dependency>
		<!-- cucumber-junit -->
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>cucumber-junit</artifactId>
			<version>1.2.5</version>
		</dependency>
		<!--gherkin -->
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>gherkin</artifactId>
			<version>2.12.2</version>
		</dependency>



As features assim como classes de testes podem ser escritas na linguagem desejada, de modo a ficar mais claro para o usuário e equipe foi utilizado a língua portuguesa (pt-br). No arquivo **.feature** deve se adicionar sua anotação, pois o teste fará a chama para a execução deste mediante a esta anotação. Exemplo “**@LoginTeste**”.


Importante notar que para utilizarmos a linguagem PT-BR é necessário adicionar a dependência do Gherkin do Cucumber, ele trará várias línguas para seu projeto. Desta forma também podemos usar as anotações **@Dado**, **@Quando**, **@E** e **@Entao**, que estarão no nosso arquivo **.feature**. 


A parte **Given** (Dado) descreve uma pré-condição existente do estado de software antes de começar o comportamento está sendo especificado. A seção **When** (Quando) é o próprio comportamento. O **Then** (Então) descreve o resultado esperado do comportamento.
Nossa implementação da **feature** ficou da seguinte maneira:

` Feature: Autenticação de usuário
  	Como um cozinheiro aventureiro
  	Eu quero me logar no Receitas para Solteiros
  	Para cadastrar minhas receitas e receber recomendações
  	
  	
  	Scenario Outline: Testar Login do usuario 		
  		
  		Given Eu ( "<usuario>" ) como um usuario desejo me autenticar no sistema
  			
  		When Eu como usuario devo inserir meu email "<email>" e minha senha "<senha>"
  			  
  		Then O sistema enviará para mim uma mensagem de autenticacao: "<resultado_login>"		  
  		
  		Examples:  		
  		| usuario   | email              | senha   | resultado_login |
  		| Teste     | teste01@rps.com.br | teste01 | Login efetuado com sucesso | 
  		| Henrique  | henrique@gmail.com | 12345   | Email e/ou senha incorreto | 
  		| Teste     | teste01@rps.com.br | TESTE11 | Email e/ou senha incorreto | `
  		
## Sonar 

Sonar é um sistema open source para avaliação da qualidade através de monitoramento contínuo do código de seu projeto, acompanhando a sua evolução com métricas pré estabelecidas. Você pode analisar códigos duplicados, sugestões de melhoria, analise dos testes unitários, complexidade do código, entre outros.
Toda essa análise se faz necessária para que se possa manter a qualidade do software que está sendo construído, garantindo um esforço e custo menor em futuras alterações e manutenções.
Nosso projeto foi integrado com o _travis_ e _GitHub_, permitindo assim um monitoramento contínuo de nossas informações, criamos um painel para que fosse exibido de maneira clara e objetiva as principais métricas do sistema, tudo isso em uma plataforma web, podendo ser acessada por qualquer pessoa.

[![SonarAntesPainel.png](https://s5.postimg.org/4vctgv4kn/Sonar_Antes_Painel.png)](https://postimg.org/image/ic9rzqew3/)
`Painel de analise do código - Sonarqube`





Conclui-se que é muito importante escrever testes unitários automatizados e o monitoramento da qualidade do software para que se possa elevar o valor de negócio de nossa aplicação, em casos onde o usuário ou _stakeholders_ dão seu Feedback sobre a aplicação após a mesma ter sido implementada e caso haja problemas, com toda a certeza levará muito mais tempo para corrigir o código. Testes unitários construídos antes de construir o software trazem sim valor e tempo para a equipe desenvolvimento. **Cumcumber** traz um maior valor ainda para os seus testes porque descreve em uma linguagem natural o motivo de implementar uma determinada funcionalidade assim como os cenários desta funcionalidade.
