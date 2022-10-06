## Histórico de Revisões

| Data       | Versão | Descrição              | Ator            |
|------------|--------|------------------------|-----------------|
| 09/08/2022 | 0.1  | Sprint 1: Planejamento | Anderson Araújo |
| 22/08/2022 | 0.2  | Sprint 1: Review| Anderson Araújo |
| 29/08/2022 | 0.3  | Sprint 1: Retrospective| Anderson Araújo |
| 31/08/2022 | 0.4  | Sprint 2: Planejamento | Rubem Eslley |
| 14/09/2022 | 0.5  | Sprint 2: Review | Rubem Eslley |
| 26/09/2022 | 0.6  | Sprint 2: Retrospective | Rubem Eslley |
| 26/09/2022 | 0.7  | Sprint 3: Planejamento| Eluvya Piauilino |

## 1ª Iteração

#### Informações da Sprint
| Descrição       | Valor              |
|-----------------|--------------------|
| Data de início  | 09/08/2022         |
| Data de término | 23/08/2022         |
| Total de pontos | 46                 |
| Duração         | 14 dias            |
| Líder           | Anderson Guimarães |


#### Papéis
| Papel                              | Nome               |
|------------------------------------|--------------------|
| Pessoa Desenvolvedora e Avaliadora | Anderson Araújo    |
| Pessoa Desenvolvedora e Avaliadora | Eluvya Piauilino   |
| Pessoa Desenvolvedora e Avaliadora | Jhoisnáyra Vitória |
| Pessoa Desenvolvedora e Avaliadora | Rubem Eslley       |


#### História Planejada do Sprint

|           Backlog Item          |                                      Atividade                                      | Issues | Pontos |             Responsável             | Finalizada |
|:-------------------------------:|:-----------------------------------------------------------------------------------:|:------:|:------:|:-----------------------------------:|:----------:|
| 1 - Solicitação de Entrega      | Prototipação de telas                                                               |   [#1](https://github.com/ES2-UFPI/ChegaJa/issues/1)     |    8   | Jhoisnáyra Vitória Eluvya Piauilino |      ok      |
| 1 - Solicitação de Entrega      | Criar classes iniciais (backend)                                                    |   [#2](https://github.com/ES2-UFPI/ChegaJa/issues/2)     |    5   | Anderson Araújo                     |      ok      |
| 1 - Solicitação de Entrega      | Criar classes iniciais (frontend)                                                   |     [#3](https://github.com/ES2-UFPI/ChegaJa/issues/3)   |    5   | Jhoisnáyra Vitória                  |     ok       |
| 1 - Solicitação de Entrega      | Criar método para procurar entregador mais próximo (frontend)                       |     [#4](https://github.com/ES2-UFPI/ChegaJa/issues/4)   |   13   | Jhoisnáyra Vitória Rubem Eslley     |            |
| 2 - Cadastro de pacotes         | CRUD de pacotes (backend)                                                           |  [#5](https://github.com/ES2-UFPI/ChegaJa/issues/5)      |    2   | Anderson Araújo                     |      ok      |
| 2 - Cadastro de pacotes         | Telas de pacotes (frontend)                                                          |   [#6](https://github.com/ES2-UFPI/ChegaJa/issues/6)     |    8   | Eluvya Piauilino Jhoisnáyra Vitória |      ok      |
| 3 - Cálculo do valor da entrega | Criar cálculo do valor da entrega com base na distância e peso (frontend e backend) |    [#7](https://github.com/ES2-UFPI/ChegaJa/issues/7)    |    5   | Rubem Eslley                        |     ok       |

## Avaliação de desempenho

|       Membro       |                    Desempenho                   | Avaliação |
|:------------------:|:-----------------------------------------------:|-----------|
| Anderson Araújo    | Todas as atividades possíveis foram concluídas. | 1.0       |
| Eluvya Piaulino    | Todas as atividades possíveis foram concluídas. | 1.0       |
| Jhoisnáyra Vitória | Todas as atividades possíveis foram concluídas. | 1.0       |
| Rubem Eslley       | Todas as atividades possíveis foram concluídas. | 1.0       |

## Sprint Review

### Planejado
- Prototipação de telas
- Criar entidades iniciais (backend) 
- Criar models iniciais (frontend)
- Criar método para procurar entregador mais próximo (frontend)
- Métodos GET e POST (backend)
- Telas de CRUD de pacotes e lista de entregas (frontend)
- Criar cálculo do valor da entrega com base na distância e peso (frontend e backend)

### Implementado
Tudo exceto foi implementado, com exceção do método para procurar entregador mais próximo.

## Sprint Retrospective

### Problemas
* Tarefas passaram muito tempo com impedimentos.
* Não foi observado os requistos de cada tarefa.
* Houve dificuldade de gerencia no versionamento entre back e front ao realizar o deploy do backend.
* Dificuldade na adaptação com as novas tecnologias.
* Comunicação entre a equipe demorou para se tornar efetiva.
### Ações
* Relatar impedimentos o quanto antes e criar novas tarefas se necessário para resolver o problema.
* Analisar à fundo no momento de criação das tarefas
* Criar uma branch direcionada somente ao deploy do backend
* Pair programing(programação em par) para acelerar a adaptação.
* Relatar problemas e dúvidas em momentos além da daily.

## 2ª Iteração

#### Informações da Sprint
| Descrição       | Valor              |
|-----------------|--------------------|
| Data de início  | 01/09/2022         |
| Data de término | 15/09/2022         |
| Total de pontos | 105                |
| Duração         | 15 dias            |
| Líder           | Rubem Eslley       |


#### Papéis
| Papel                              | Nome               |
|------------------------------------|--------------------|
| Pessoa Desenvolvedora e Avaliadora | Anderson Araújo    |
| Pessoa Desenvolvedora e Avaliadora | Eluvya Piauilino   |
| Pessoa Desenvolvedora e Avaliadora | Jhoisnáyra Vitória |
| Pessoa Desenvolvedora e Avaliadora | Rubem Eslley       |


#### História Planejada do Sprint

|           Backlog Item          |                                      Atividade                                      | Pontos | Responsáveis |             Issues             | Finalizada |
|:-------------------------------:|:-----------------------------------------------------------------------------------:|:------:|:------:|:-----------------------------------:|:----------:|
| 1 - Solicitação de entrega                                                               |    Criar método que capturar geolocalização do entregador quando ele estiver disponível(frontend)  |    8   | Jhoisnáyra Vitória Eluvya Piauilino | [#14](https://github.com/ES2-UFPI/ChegaJa/issues/14) | OK
| 1 - Solicitação de entrega                                                               |    Rota para atualizar geolocalização do entregador(backend)  |    2   | Anderson Araújo |     [#15](https://github.com/ES2-UFPI/ChegaJa/issues/15)       | OK
| 1 - Solicitação de entrega                                                               |    Criar rota para filtrar conjunto de entregadores no raio da empresa(backend)  |    13   | Anderson Araújo |   [#16](https://github.com/ES2-UFPI/ChegaJa/issues/16)         |
| 1 - Solicitação de entrega                                                               |    Enviar notificação de solicitação de entrega para o entregador mais próximo(frontend)  |    13   | Rubem Eslley |     [#19](https://github.com/ES2-UFPI/ChegaJa/issues/19)      |
| 1 - Solicitação de entrega                                                               |  Criar rota para enviar notificação de solicitação de entrega para o entregador mais próximo(backend)  |    15   | Rubem Eslley |     [#20](https://github.com/ES2-UFPI/ChegaJa/issues/20)      |
| 1 - Solicitação de entrega                                                               |    Consumir a API do backend   |    8   | Jhoisnáyra Vitória Eluvya Piauilino |   [#21](https://github.com/ES2-UFPI/ChegaJa/issues/21)         | OK
| 5 - Confirmar Aceite de pedido de entrega                                                               |    Integrar com a API de Push Notifications(frontend)|    15   | Jhoisnáyra Vitória Eluvya Piauilino |   [#22](https://github.com/ES2-UFPI/ChegaJa/issues/22)         | 
| 5 - Confirmar Aceite de pedido de entrega                                                               |    Integrar com a API de Push Notifications(backend)|    13   | Anderson Araújo |     [#18](https://github.com/ES2-UFPI/ChegaJa/issues/18)      | OK
| 5 - Confirmar Aceite de pedido de entrega                                                               |    Exibir página para o entregador aceitar ou rejeitar a entrega|    8   | Rubem Eslley |      [#17](https://github.com/ES2-UFPI/ChegaJa/issues/17)     |
|                                                            |    Criar telas do entregador|    5   | Jhoisnáyra Vitória Eluvya Piauilino |      [#28](https://github.com/ES2-UFPI/ChegaJa/issues/28)     | OK
|                                                            |    Refatorar métodos post: cliente, endereço e pacote [front-end]|    5   | Jhoisnáyra Vitória Eluvya Piauilino |      [#25](https://github.com/ES2-UFPI/ChegaJa/issues/25)     | OK

## Avaliação de desempenho

|       Membro       |                    Desempenho                   | Avaliação |
|:------------------:|:-----------------------------------------------:|-----------|
| Anderson Araújo    | Todas as atividades possíveis foram concluídas. | 1.0       |
| Eluvya Piaulino    | Todas as atividades possíveis foram concluídas. | 1.1       |
| Jhoisnáyra Vitória | Todas as atividades possíveis foram concluídas. | 1.1       |
| Rubem Eslley       | Todas as atividades possíveis foram concluídas. | 0.8       |

## Sprint Review

### Planejado
- Implementar integração contínua para realizar testes do flutter
- Corrigir retorno do método de calcular preço da entrega
- *Criar telas do entregador 
- *Refatorar metodos post: cliente, endereço e pacote [front-end]
- *Alterar post de pacotes para incluir cliente e endereco
- Consumir a API do backend
- Integrar com a API de Push Notifications(backend)
- Rota para atualizar geolocalização do entregador(backend)
- Criar método captura geolocalização do entregador quando ele estiver disponível(frontend)

### Não implementado
- Integrar com a API de Push Notifications(frontend)
- Criar rota para enviar notificação de solicitação de entrega para o entregador mais próximo(backend)
- Enviar notificação de solicitação de entrega para o entregador mais próximo(frontend)
- Exibir página para o entregador aceitar ou rejeitar a entrega
- Criar rota para filtrar conjunto de entregadores no raio da empresa(backend)
- Criar método para procurar entregador mais próximo

## Sprint Retrospective

### Problemas
* Algumas tarefas passaram certo tempo com impedimento.
* Não foram implementados testes unitários.
* Foram planejadas muitas tarefas além do que a equipe conseguia implementar.

### Ações
* Relatar impedimentos o quanto antes e criar novas tarefas se necessário para resolver o problema.
* Inserir a implementação de testes antes da conclusão das issues.
* Planejar menos atividades por sprint.

## 3ª Iteração

#### Informações da Sprint
| Descrição       | Valor              |
|-----------------|--------------------|
| Data de início  | 27/09/2022         |
| Data de término | 04/10/2022         |
| Total de pontos | 69                 |
| Duração         | 10 dias            |
| Líder           | Eluvya Piauilino |


#### Papéis
| Papel                              | Nome               |
|------------------------------------|--------------------|
| Pessoa Desenvolvedora e Avaliadora | Anderson Araújo    |
| Pessoa Desenvolvedora e Avaliadora | Eluvya Piauilino   |
| Pessoa Desenvolvedora e Avaliadora | Jhoisnáyra Vitória |
| Pessoa Desenvolvedora e Avaliadora | Rubem Eslley       |


#### História Planejada do Sprint

|           Backlog Item          |                                      Atividade                                      | Pontos | Responsáveis |             Issues             | Finalizada |
|:-------------------------------:|:-----------------------------------------------------------------------------------:|:------:|:------:|:-----------------------------------:|:----------:|
| 1 - Solicitação de entrega                                                               |    Criar rota para filtrar conjunto de entregadores no raio da empresa(backend)  |    13   | Anderson Araújo |   [#16](https://github.com/ES2-UFPI/ChegaJa/issues/16)         | OK
| 1 - Solicitação de entrega                                                               |    Enviar notificação de solicitação de entrega para o entregador mais próximo(frontend)  |    13   | Jhoisnáyra Vitória Eluvya Piauilino |     [#19](https://github.com/ES2-UFPI/ChegaJa/issues/19)      |
| 1 - Solicitação de entrega                                                               |  Criar rota para enviar notificação de solicitação de entrega para o entregador mais próximo(backend)  |    15   | Rubem Eslley |     [#20](https://github.com/ES2-UFPI/ChegaJa/issues/20)      | OK
| 5 - Confirmar Aceite de pedido de entrega                                                               |    Integrar com a API de Push Notifications(frontend)|    15   | Jhoisnáyra Vitória Eluvya Piauilino |   [#22](https://github.com/ES2-UFPI/ChegaJa/issues/22)         | OK
| 5 - Confirmar Aceite de pedido de entrega                                                               |    Exibir página para o entregador aceitar ou rejeitar a entrega|    8   | Rubem Eslley |      [#17](https://github.com/ES2-UFPI/ChegaJa/issues/17)     |
| 7 - Confirmação de recolhimento na empresa      |    Criar rota para alterar status da entrega para 'recolhida' (backend)|    1   | Anderson Araújo |      [#38](https://github.com/ES2-UFPI/ChegaJa/issues/38)| OK
| 8 - Tela Principal      |    Criar tela de navegação entre empresa e entregador|    4   | Jhoisnáyra Vitória Eluvya Piauilino |      [#39](https://github.com/ES2-UFPI/ChegaJa/tree/%2339_tela_principal) | OK

## Avaliação de desempenho

|       Membro       |                    Desempenho                   | Avaliação |
|:------------------:|:-----------------------------------------------:|-----------|
| Anderson Araújo    | Todas as atividades possíveis foram concluídas. | 1.0       |
| Eluvya Piaulino    | Todas as atividades possíveis foram concluídas. | 1.0       |
| Jhoisnáyra Vitória | Todas as atividades possíveis foram concluídas. | 1.0       |
| Rubem Eslley       | Todas as atividades possíveis foram concluídas. | 1.0       |

## Atividade de Refatoração

|       Membro       |                    Link | 
|:------------------:|:-----------------------------------------------:|
| Anderson Araújo    | https://github.com/ES2-UFPI/ChegaJa/commit/5580a3446fd4c5daa2a452c834cb288d3ee96a7c | 
| Eluvya Piaulino    | https://github.com/ES2-UFPI/ChegaJa/commit/55d0e940e439e058a61d67292121eedd6f9a5510 | 
| Jhoisnáyra Vitória | https://github.com/ES2-UFPI/ChegaJa/commit/923924cf54a66ef6b1aee315fedfdc0de5e81e63 | 
| Rubem Eslley       |   | 

## Sprint Review

### Planejado
- Criar tela de navegação entre empresa e entregador
- Criar rota para filtrar conjunto de entregadores no raio da empresa(backend)
- Enviar notificação de solicitação de entrega para o entregador mais próximo(frontend)
- Criar rota para enviar notificação de solicitação de entrega para o entregador mais próximo(backend)
- Integrar com a API de Push Notifications(frontend)
- Criar rota para alterar status da entrega para 'recolhida' (backend)
- Exibir página para o entregador aceitar ou rejeitar a entrega

### Implementado
- Criar tela de navegação entre empresa e entregador
- Criar rota para filtrar conjunto de entregadores no raio da empresa(backend)
- Criar rota para enviar notificação de solicitação de entrega para o entregador mais próximo(backend)
- Integrar com a API de Push Notifications(frontend)
- Criar rota para alterar status da entrega para 'recolhida' (backend)

## Sprint Retrospective

### Problemas
* Sprint muito curta
* Algumas implementações se 'perderam' devido a não realização do merge corretamente
* As estimativas das tarefas foram imprecisas, surgiram muitas que não estavam planejadas

### Ações
* Mensurar melhor as tarefas
* Mais cuidado nos pull requests
* Sprint com mais tempo
