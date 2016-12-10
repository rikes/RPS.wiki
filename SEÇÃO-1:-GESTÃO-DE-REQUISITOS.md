#Gestão de Requisitos:
Os requisitos foram levantados com cozinheiros amadores e alunos do ensino superior, o público alvo de nosso sistema.
Nosso projeto nasceu da necessidade de cozinhar com poucos ingredientes disponíveis, e o Google nao atinge esse objetivo. O projeto conseguirá auxiliar aqueles que tem fome e não conseguem cozinhar pela pouca variedade de ingredientes. Utilizando o Value Proposition temos a ideia a seguir:

#Caso de Uso
- As histórias de usuários se encontram no https://tree.taiga.io/project/amandapersampa-recipes-for-singles/backlog

[![UseCase Diagram0.png](https://s26.postimg.org/53jko01jt/Use_Case_Diagram0.png)](https://postimg.org/image/jmqppeuol/)

#Especificação de Requisitos
|Requisitos Funcionais   |   |   |
| -------------- |-----------------------------------------------------------------|:-----------:| ------------------------:|
|Identificador   |Descrição                                                        |Prioridade   |Requisitos Relacionados   |
| RF01           |O usuário poderá fazer de cadastro de usuário                    |Alta         |                          | 
| RF02           |O usuário poderá fazer de cadastro de login de usuário           |Alta         |                          |
| RF03           |O usuário poderá fazer de cadastro de das receitas               |Alta         |                          |
| RF04           |O usuário poderá fazer de atualização das receitas               |Média        |                          |
| RF05           |O usuário poderá acessar das receitas                            |Alta         |                          |
| RF06           |O usuário poderá fazer de atualização do cadastro                |Alta         |                          |
| RF07           |O usuário poderá excluir as suas receitas                        |Média        |                          |
| RF08           |O usuário poderá pesquisar receitas de acordo com os ingredientes|Alta         |                          |
| RF09           |O sistema recomendará receitas                                   |Média        |                          |
| RF10           |O sistema fornecerá as receitas mais acessadas/destaque          |Média        |                          |

|Requisitos não Funcionais   |   |   |
|:-------------- |-----------------------------------------------------------------|:-----------:| ------------------------:|
|Identificador   |Descrição                                                        |Prioridade   |Requisitos Relacionados   |
| RNF01          |A interface do sistema será intuitiva                            |Baixa        |                          | 
| RNF02          |O sistema não sobrecarregará a rede                              |Baixa        |                          |
| RNF03          |O usuário terá indicativo de login                               |Baixa        |                          |
| RNF04          |O sistema poderá ser acessado por navegadores de celular         |Média        |                          |

#Matriz de Rastreabilidade
|Requisitos      | Classes do Projeto   |
|:-------------- |:----------- |
|Identificador   |             |
| RF01           | Tela de cadastro, Classe de cadastro, Tabela no banco do usuário            |                       
| RF02           | Classe de validação, Classe de cadastro, Tabela no banco com os Usuários            |                     
| RF03           | Tela de receita, Classe de receita, Tabela no banco com as Receitas            |                     
| RF04           | Atualização da classe de receita e da tabela no banco de dados            |                     
| RF05           | Tela de acesso as receitas cadastradas no banco de dados de acordo com seu perfil            |                       
| RF06           | Tela para acessar suas informações cadastradas no sistema            |                       
| RF07           | Tela para o usuário acessar suas receitas e poder exclui-las           |                       
| RF08           | Classe que possibilitem  a busca de receitas cadastradas no banco            |                       
| RF09           |             |                       
| RF10           |             |                       
| RNF01          |             |                       
| RNF02          |             |                       
| RNF03          |             |                       
| RNF04          |             |                       


#Plano de Mudanças no Projeto:

O projeto está sendo gerenciado com utilizando metodologia ágil, e para as decisões de mudança nos focaremos nos requisitos iniciais. Caso algum requisito pré determinado precisar ser modificado, vamos acompanhar a mudança de acordo com os commits feitos pelo github em nossa wiki.