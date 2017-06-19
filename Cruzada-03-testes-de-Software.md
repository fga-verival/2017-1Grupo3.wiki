<h1>Plano de Teste de Software</h1>

## 1. Introdução

<p align="justify">Uma atividade essencial no desenvolvimento de software é o planejamento, um planejamento funciona como um “mapa”, onde os passos de realização das atividades são definidos em ordem de execução, e seus objetivos e metas a serem alcançados.</p>
 
<p align="justify">Este trabalho tem por objetivo criar um plano de testes para o software Pokémon Rainbow de uma funcionalidade do mesmo estabelecendo as diretrizes necessárias para averiguar a conformidade da funcionalidade escolhida de acordo com a especificação do caso de uso.</p>

## 2. Contexto do Software

<p align="justify">O Software Pokémon Rainbow se baseia na criação de Satoshi Tajiri, criador da ideologia do Pokémon. O contexto se desenvolve em um mundo paralelo onde as pessoas se tornam treinadores de pokémon e lutam entre si para determinar quem é o melhor treinador.</p>

<p align="justify">O Pokémon Rainbow é um sistema interativo, que possibilita a jogabilidade entre usuários. Ele é um jogo de estratégia online e seu objetivo são as batalhas entre os pokémons dos jogadores.</p>

<p align="justify">O site disponibiliza opções de cadastro para o pokédex, pokémons e skills dos pokémons, de forma que é possível customizá-los de acordo com o gosto do usuário. Após o cadastro do mesmos é possível criar batalhas entre os pokémons existentes, para assim determina-se quem vence ou não a batalha, existe três modos de batalha disponíveis, e estes são o modo Manual Battle, onde dois jogadores podem jogar entre si, o modo Player vs All, onde o jogador joga contra o computador, e o modo Auto Battle, onde a computador joga a partida inteira para os jogadores.</p>

### 2.1 Área de negócio tratada pelo software

<p align="justify">O Software Pokémon Rainbow é voltado para a área do entretenimento, visando por sua maioria o público jovem, mas se adaptando a todos os interessados. Ele é disponibilizado     em uma plataforma web, podendo ser acessado de qualquer dispositivo que possua acesso à internet.</p>

### 2.2 Módulos do Pokémon Rainbow

<p align="justify">Os principais módulos que o Software do Pokémon Rainbow possui são:</p>
 
<p align="justify"><b>Pokédex:</b> Local destinado para a criação da espécie do pokémon, neste módulo estará visível todas as espécies criadas e o usuário poderá excluir, editar e mostrar uma espécie disponível.</p>

<p align="justify"><b>Batalhas (Battle):</b> Local destinado para a criação de batalha entre dois pokémons existentes, o módulo disponibiliza funções de criar, excluir e mostrar uma batalha. No momento da criação existe três modos de batalhas, o modo Manual Battle, o modo Player vs All e o modo Auto Battle. Após a criação de uma batalha no modo Manual Battle ou modo Player vs All, existe opções de selecionar uma skill, atacar e render-se.</p>

<p align="justify">Poderes (Skills): São os tipos de ataques que um pokémon pode ter, as skills estão disponíveis para o usuário excluir e ou adicionar ao seu pokémon, sendo possível o adicionamento de no máximo 4 skills por pokémon.</p>

<p align="justify">Pokémons: Módulo destinado para a criação de um pokémon, sendo possível também curar pokémons já existentes e mostrar detalhes de um determinado pokémon, depois que os detalhes do pokémon estiver visível aparece a experiência do pokémon e opções de editar e excluir o pokémon selecionado.</p>

<p align="justify">Treinadores (Trainer’s): Este módulo é reservado para a criação dos treinadores responsáveis por treinar os Pokémons, eles podem ser mostrados, atualizados e excluídos. Além disso, é possível ver os pokémons de determinado treinador e estatísticas sobre eles.</p>

### 2.3 Funcionalidade Escolhida

<p align="justify">A funcionalidade escolhida para o desenvolvimento dos teste foi a de Manter Pokémon, podendo ser chamada também por Módulo Pokémon. Essa funcionalidade realiza as seguintes tarefas:</p>

* <p><b>Criar Pokémon</b></p>
* <p><b>Mostrar Pokémon</b></p>
* <p><b>Editar Pokémon</b></p>
* <p><b>Excluir Pokémon</b></p>
* <p><b>Curar Pokémon</b></p>
* <p><b>Calcular Experiência do Pokémon</b></p>

### 2.4 Descrição da funcionalidade escolhida
<p align="justify">A funcionalidade manter pokémon é uma das várias funcionalidades contidas no software, mas a sua realização é de grande importância, pois o Módulo Batalhas só poderá ser realizado se o sistema tiver pokémons cadastrados. A funcionalidade escolhida realiza o CRUD de um pokémon, além de curar um pokémon e calcular a experiência obtida na batalha ganha. A opção de criação é realizada através do preenchimento de dois campos, sendo eles o nome e o um dos valores cadastrados no Módulo Pokédex. A exclusão, edição e cura de um pokémon só poderá ser acionada se um usuário mostrar os detalhes do pokémon escolhido, sendo assim impraticável de outra forma. O cálculo da experiência do pokémon é acionada após o término de uma batalha, esse cálculo só poderá calcular a experiência do pokémon ganhador, ele é realizado calculando um valor aleatório e multiplicando pelo valor do level do oponente, após esse cálculo realizado o valor resultante é acrescido a experiência existente. Na conclusão de qualquer tarefa citada acima é sempre emitido um aviso informando a sua realização ao usuário.</p>
 
* <p><i><b>UC01 - Manter Pokémon</b></i></p>
 
<p><b>A.  Descrição</b></p>

<p align="justify">O Caso de Uso Manter Pokémon tem como finalidade descrever funcionalidade relacionadas aos Pokemons do Pokémon Rainbow. Nesse caso de uso será possível criar, atualizar, excluir, mostrar, curar e calcular experiência do Pokémon.</p>
 
* <p>B. Atores</p>
Jogador
 
* <p>C. Pré-Condições</p>
C.1. Pokédex Cadastradas com tipo do Pokémon
O Jogador deve ter uma Pokédex cadastrada.
 
* <p>D. Fluxo de Eventos</p>
D.1. Fluxo manter pokémon
É iniciado quando o jogador clica em Pokémons
O sistema exibe os Pokémons cadastrados
O jogador seleciona uma opção [F1][F2][F5]
O Caso de Uso é encerrado
 
* <p>D.2 Fluxos Alternativos</p>
    <p>[F1] Criar Pokémon</p>
O usuário clica na opção “New Pokémon”
O jogador insere o nome do Pokémon
O jogador seleciona o tipo do Pokémon cadastrado na Pokédex
O jogador clica em criar
O sistema informa que o Pokémon foi criado
 
[F2] Mostrar Pokémon
O jogador clica em “Show”
O sistema mostra informações do Pokémon
O sistema mostra opções do pokémon [F3][F4][F5]
 
[F3] Excluir Pokémon
O jogador seleciona de “Destroy” de um Pokémon
O jogador confirma a exclusão [F6]
O sistema informa que foi excluída o Pokémon
 
[F4] Editar Pokémon
O jogador clica em “Edit” do Pokémon
O jogador edita o nome do Pokémon
O jogador salva as alterações
O sistema informa que o pokémon foi atualizado com sucesso
 
[F5] Curar Pokémon
O jogador seleciona a opção “Heal” em um Pokémon
O sistema restaura o valor padrão da vida do pokémon
O sistema informa que o Pokémon foi curado
 
[F6] Cancelar Exclusão do Pokémon
O jogador cancela a exclusão do Pokémon
O sistema retorna ao passo [F2]
 
 
[F7]Calcular Experiência após a Batalha
Após a batalha finalizada o cálculo de experiência para o pokémon ganhador é ativado
O sistema verifica qual pokémon que ganhou
O sistema verifica o level do pokémon que perdeu
O sistema calcula um ranger entre os numero 20 e 150
O sistema multiplica esse ranger pelo level do pokémon que perdeu
O sistema adiciona esse valor a experiência do pokémon ganhador
 
D.3. Fluxos de Exceção
[FE1]  Campos Obrigatórios na Criação de Pokémon Em F1

O sistema verifica que os campos Nome ou Pokédex não estão preenchidos
O sistema informa que um dos campos não foi preenchido
O caso de uso retorna para F1
 
[FE2] Campos Obrigatórios na Edição de Pokémon Em F4

O sistema verifica que os campos que não estão preenchidos
O sistema informa que um ou mais campos não foram preenchidos
O caso de uso retorna para F4
 
2.4.2  Requisitos não-funcionais
 
RN1 - Uso de design responsivo
Categoria: Usabilidade
 
A interface do software deve se comportar de acordo com a tela que será utilizada para o acesso do software, se adequando principalmente a celulares, tablets e computadores.
 
RN2 - Proteção ao Erro de Usuário
Categoria: Usabilidade
 
O jogador deve inserir valores válidos em campos de cadastro ou edição de Pokémons, o sistema deve informar ao usuário se os valores inseridos são válidos no formulário.


## 3. Regras de Negócio

| Fluxo      | nome do Campo | tipo de Dado | Regras do Campo| Obrigatorio  |
|------------|---------------|--------------|----------------|--------------|
| [FE1][FE2] | Nome    | IAlfanuméricos | O campo deve aceitar qualquer tipo de caractere menos a declaração de somente caracteres em branco.| X |
| [FE1] | Pokédex |  Menu Dropdown| O campo deve mostrar no menu todos os cadastros realizados no Módulo Pokédex.| X |
## 4.  Estratégia de Teste
### 4.1  Níveis de teste
#### 4.1.1 Teste De Unidade
<p align="justify">Também conhecida como teste unitário ou teste de módulo, é a fase em que se testam as menores unidades de software desenvolvidas (pequenas partes ou unidades do sistema). O universo alvo desse tipo de teste são as sub rotinas, métodos, classes ou mesmo pequenos trechos de código. Assim, o objetivo é o de encontrar falhas de funcionamento dentro de uma pequena parte do sistema funcionando independentemente do todo.</p>
 
#### 4.1.2 Teste de Aceitação
<p align="justify">Geralmente, os testes de aceitação são realizados por um grupo restrito de usuários finais do sistema, que simulam operações de rotina do sistema de modo a verificar se seu comportamento está de acordo com o solicitado. Teste formal conduzido para determinar se um sistema satisfaz ou não seus critérios de aceitação e para permitir ao cliente determinar se aceita ou não o sistema. Validação de um software pelo comprador, pelo usuário ou por terceira parte, com o uso de dados ou cenários especificados ou reais. Pode incluir testes funcionais, de configuração, de recuperação de falhas, de segurança e de desempenho.</p>

### 4.2 Tipos de Teste

#### 4.2.1
#### 4.2.2

### 4.3 Técnicas Usadas
<p align="justify">Sobre os testes unitários, utilizaremos a técnica Black-box garantem o atendimento aos requisitos, ou seja, que os requisitos estão corretamente codificados. Eles objetivam garantir que os requisitos e as especificações do sistema tenham sido atendidos, o foco dos testes é justamente a comparação do que foi planejado com o que foi produzido.
Sobre os casos de teste, elaboraremos os casos não somente para demonstrar  que os requisitos foram satisfeitos, mas também para avaliar o quão satisfeitos eles foram, (ex: o desempenho, a segurança, a portabilidade, etc).</p>     

### 4.4 Ferramentas Usadas
<p align="justify">Testes funcionais são aqueles que procuram testar as funcionalidades de sua aplicação, verificando a integração entre as diversas partes que a compõe. A idéia é simular a interação de um usuário real com o sistema, sem se preocupar com os detalhes de implementação da funcionalidade. Uma boa ferramenta para esse tipo de função é o <b>Cucumber</b>. De acordo com o site do Cubumber no GitHub: "O Cucumber é uma ferramenta que pode executar documentação de funcionalidades escrita em texto puro."</p>
<p align="justify">O Cucumber é ideal para testes mais robustos e maior grau de abstração com funcionalidades, para testes com maior granularidade, mais a nível de código, o ideal é usarmos o <b>RSpec</b> para especificar como os elementos que formam sua aplicação devem interagir e como deve ser o comportamento de cada um destes elementos.</p>>

### 4.5 Ambiente de testes
<p align="justify">As ferramentas para teste do software deverão ser padronizadas, para que não ocorram incompatibilidades na hora dos testes, tampouco a obtenção de resultados incorretos devido à particularidades do ambiente de testes. A ferramenta de virtualização Vagrant será utilizada para padronizar o ambiente de testes, assim os testes serão feitos nas condições pré-definidas para o funcionamento do software.</p>
<p align="justify">Sobre o Vagrant, essa ferramenta permite a criação de máquinas virtuais consumindo pouquíssimos recursos computacionais, comparado a ferramentas tradicionais, além de ter fácil instalação e uso.</p>
<p align="justify">A versão do Ubuntu a ser utilizada através do Vagrant será a 16.04 LTS, atendendo assim às necessidades do software para que os testes sejam feitos da forma esperada.</p>

### 4.6 Roteiro dos testes

 
| ID                                            | CT001UC01                                                                                                                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição                                     | Criar Pokémon com todos os campos preenchidos.                                                                                     |
| Objetivo                                      | Esse caso de teste tem por objetivo testar se o software cria um Pokémon Rainbow.                                                                         | 
| Requisito                                     |UC01                                            |
| Foco de Qualidade                             | Funcionalidade                                 |
| Nível                                         | Teste Funcional                                |
| Técnica                                       | Caixa Preta - Teste Automatizado               |
| Ambiente                                      | Ambiente de Testes                             |
| Papéis Responsáveis                           | Testador                                       |
| Pré-Condições                                 | Ao menos uma pokédex deve estar cadastrada.    |
| Pós-Condições                                 |                                                |
| Status                                        | Não Realizado                                  |
| Descrição do Defeito ou Falha                 |                                                |
| Ponto no Ciclo de Vida que deve ser executado | Testes e Integração                            |


| ID                                            |  CT002UC01.
                                                                                                                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição                                     | Criar Pokémon sem nenhuma Pokédex cadastrada.
 preenchidos.                                                                                    |
| Objetivo                                      |  Esse caso de teste tem por objetivo testar se o software cria Criar Pokémon sem nenhuma Pokédex cadastrada.
                                                                         | 
| Requisito                                     | UC01.
                                            |
| Foco de Qualidade                             | Funcionalidade                                 |
| Nível                                         | Teste Funcional                                |
| Técnica                                       | Caixa Preta - Teste Automatizado               |
| Ambiente                                      | Ambiente de Testes                             |
| Papéis Responsáveis                           | Testador                                       |
| Pré-Condições                                 | Nenhuma pokedex cadastrada    |
| Pós-Condições                                 | <p>Sistema não cadastrada um novo pokémon.</p>
<p>Sistema apresenta mensagem de erro, informando que é necessário cadastrar pelo menos uma pokédex</p>
                                                                                                 |
| Status                                        | Não Realizado                                  |
| Descrição do Defeito ou Falha                 |                                                |
| Ponto no Ciclo de Vida que deve ser executado | Testes e Integração                            |


| ID                                            | CT003UC01                                                                                                                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição                                     | Criar Pokémon sem preencher o campo Nome.      |
| Objetivo                                      | Esse caso de teste tem por objetivo testar se o software cria um Pokémon sem preencher o campo nome.                                                      | 
| Requisito                                     |UC01                                            |
| Foco de Qualidade                             | Funcionalidade                                 |
| Nível                                         | Teste Funcional                                |
| Técnica                                       | Caixa Preta - Teste Automatizado               |
| Ambiente                                      | Ambiente de Testes                             |
| Papéis Responsáveis                           | Testador                                       |
| Pré-Condições                                 | Ao menos uma pokédex deve estar cadastrada.    |
| Pós-Condições                                 | <p>Novo pokémon não é criado.</p>
<p>Sistema apresenta mensagem de erro, informando que o campo nome não pode ser deixado em branco.</p>
                                               |
| Status                                        | Não Realizado                                  |
| Descrição do Defeito ou Falha                 |                                                |
| Ponto no Ciclo de Vida que deve ser executado | Testes e Integração                            |


| ID                                            | CT004UC01                                                                                                                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição                                     | Criar Pokémon sem selecionar um pokédex.       |
| Objetivo                                      | Esse caso de teste tem por objetivo testar se é o sistema permite criar um pokémon sem associá-lo à uma pokédex previamente cadastrada.            | 
| Requisito                                     |UC01                                            |
| Foco de Qualidade                             | Funcionalidade                                 |
| Nível                                         | Teste Funcional                                |
| Técnica                                       | Caixa Preta - Teste Automatizado               |
| Ambiente                                      | Ambiente de Testes                             |
| Papéis Responsáveis                           | Testador                                       |
| Pré-Condições                                 | Ao menos uma pokédex deve estar cadastrada.    |
| Pós-Condições                                 | <p>Sistema não cadastrada um novo pokémon.</p>
<p>Sistema apresenta mensagem de erro, informando que o campo pokédex não deve ser deixado sem preenchimento.</p>                                                                               |
| Status                                        | Não Realizado                                  |
| Descrição do Defeito ou Falha                 |                                                |
| Ponto no Ciclo de Vida que deve ser executado | Testes e Integração                            |


| ID                                            | CT005UC01                                                                                                                                                        |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição                                     | UC01 - F2 - Mostrar Pokemon              |
| Objetivo                                      | Este teste tem como objetivo testar se os itens cadastrados são os mesmos que estão sendo  mostrados na tela do perfil do pokemon                | 
| Requisito                                     |UC01 Manter Pokémon - F2 - Mostrar Pokémon      |
| Foco de Qualidade                             | Funcionalidade                                 |
| Nível                                         | Teste Funcional                                |
| Técnica                                       | Caixa Preta - Teste Automatizado               |
| Ambiente                                      | Ambiente de Testes                             |
| Papéis Responsáveis                           | Testador                                       |
| Pré-Condições                                 | <p>Ao menos uma pokédex deve estar cadastrada;</p>
<p>Ao menos um pokémon deve estar cadastrado na pokédex previamente;</p>                         |
| Pós-Condições                                 | As informações de um pokémon cadastrado foram corretamente salvas na pokédex.                                                                  |
| Status                                        | Não Realizado                                  |
| Descrição do Defeito ou Falha                 |                                                |
| Ponto no Ciclo de Vida que deve ser executado | Testes e Integração                            |

