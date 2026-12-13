# Trabalho Final de Metodologias e Desenvolvimento de Software
## 1ª parte: Especificação

* **Aluno:** Afonso Romanga - Nº 58790
* **Unidade curricular:** Metodologias e Desenvolvimento de Software 
* **Docente:** Pedro Salgueiro
* **Instituição:** Universidade de Évora
* **Data:** 13 de dezembro de 2026

***

## 1. Introdução
Este relatório descreve a especificação do sistema reservas@UÉvora, para a gestão de reservas de espaços e equipamentos da Universidade de Évora. A especificação inclui os requisitos de utilizador e de sistema, o modelo de casos de uso (diagrama e descrições textuais) e o modelo de classes.

***

## 2. Objetivo
O objetivo deste projeto é desenvolver um sistema centralizado de gestão e reserva de espaços e equipamentos, que permita consultar disponibilidades, efetuar e gerir reservas, controlar a requisição de equipamentos e evitar conflitos de utilização.
O sistema pretende substituir os atuais processos manuais, baseados em emails e folhas de cálculo, por uma solução automatizada, organizada e eficiente, garantindo uma gestão transparente dos recursos, o cumprimento das regras de reserva, o controlo de utilização e a responsabilização dos utilizadores.
Deverá ainda disponibilizar ferramentas de acompanhamento, consulta de históricos e análise das taxas de ocupação, assegurando que cada departamento ou serviço gere os seus recursos de forma adequada.

***

## 3. Metodologia de trabalho
O trabalho decorreu em iterações:
1. Levantamento dos requisitos de utilizador e de sistema, documentados na wiki do repositório.
2. Elaboração de esboços do diagrama de casos de uso e do diagrama de classes no Visual Paradigm.
3. Revisão de cada versão contra o enunciado e as regras de negócio, com correção das inconsistências encontradas.
4. Descrição textual de cada caso de uso, no formato da disciplina: nome, ator principal, comportamento normal numerado e extensões. 

***

## 4. Resolução de inconsistências e ambiguidades
Face às inconsistências e ambiguidades propositadamente introduzidas no enunciado, defini os seguintes pressupostos de negócio:
1. Cancelamento de reservas: estabeleceu-se um prazo-limite de 24 horas de antecedência para o cancelamento das reservas efetuadas no sistema.
2. Confirmação de comparência: definiu-se uma janela de 15 minutos a contar do início de cada reserva, durante a qual o utilizador deve confirmar a sua presença.
3. Bloqueio por não comparência: o sistema deve impedir um utilizador de efetuar novas reservas após acumular três não comparências, não necessariamente consecutivas.
4. Duração do bloqueio: fixou-se um período de suspensão de 30 dias seguidos.
5. Levantamento do bloqueio: o gestor responsável pelo espaço pode levantar o bloqueio antes do fim do prazo. Na ausência de levantamento, o bloqueio termina automaticamente ao fim de 30 dias.
6. Limite semanal de reservas: estipulou-se um teto máximo de 6 horas por semana civil para os alunos, contabilizando-se tanto as reservas aprovadas como as pendentes.
7. Prazo de devolução de equipamento: o período máximo permitido para a restituição do material é de 48 horas.
8. Cálculo da taxa de ocupação: a métrica é apurada mensalmente, correspondendo ao rácio entre o tempo efetivamente ocupado e o tempo total disponível, considerando-se exclusivamente as reservas confirmadas.
9. Canais de notificação: na ausência de especificação no enunciado, definiu-se que as notificações são enviadas por correio eletrónico (email) e disponibilizadas numa secção dedicada dentro da própria plataforma.
10. Requisição associada: sempre que uma reserva seja cancelada ou rejeitada, a requisição associada é cancelada automaticamente e o utilizador é notificado.
11. Aprovação automática após alerta: um pedido pendente há 24 horas gera um alerta ao gestor. Se o gestor não decidir nas 24 horas seguintes ao alerta, o sistema aprova a reserva automaticamente, desde que o espaço esteja disponível. Este pressuposto contraria a regra do enunciado segundo a qual as reservas são aprovadas pelo gestor.

***

## 5. Requisitos
Cada requisito tem um identificador: RU para requisitos de utilizador e RS para requisitos de sistema.

### 5.1 Requisitos de utilizador
* Autenticação
> RU-01 Deve ser possível entrar no sistema com a conta institucional da Universidade de Évora.
* Espaços
> RU-02 O sistema deve permitir criar, editar e remover espaços dos departamentos que gere.
> RU-03 Deve ser possível registar, para cada espaço, o edifício, o tipo de espaço, a lotação máxima, o equipamento fixo e o horário de utilização.
> RU-04 O sistema deve permitir marcar um espaço como indisponível.
* Equipamento
> RU-05 O sistema deve permitir definir os tipos de equipamento requisitável e a quantidade existente de cada um.
> RU-06 O sistema deve permitir registar o levantamento de equipamento.
> RU-07 O sistema deve permitir registar a devolução de equipamento, o seu estado e eventuais danos.
> RU-08 O sistema deve permitir marcar equipamento como indisponível durante um período.
> RU-09 Deve ser possível consultar o equipamento disponível num determinado período, com a quantidade de cada tipo.
> RU-10 O sistema deve permitir requisitar equipamento de forma isolada ou associado à reserva de um espaço.
> RU-11 O sistema deve registar e marcar o equipamento devolvido em atraso.
* Pesquisa e pedido de reserva
> RU-12 O sistema deve permitir pesquisar espaços disponíveis num determinado dia e hora.
> RU-13 O sistema deve permitir filtrar a pesquisa por edifício, tipo de espaço, lotação mínima e equipamento existente.
> RU-14 O sistema deve permitir pedir a reserva de um espaço, indicando a data, a hora de início e de fim, a finalidade e o número previsto de participantes.
> RU-15 O sistema deve permitir fazer reservas recorrentes, por exemplo semanais, até uma data indicada.
> RU-16 O sistema deve verificar as permissões de reserva por tipo de conta.
> RU-17 Ao pedir uma reserva, deve ser possível saber se não pode ser feita por sobreposição com outra reserva aprovada ou com uma atividade letiva.
> RU-18 Os gestores devem conseguir consultar o histórico de pedidos e a taxa de ocupação dos espaços.
* Aprovação
> RU-19 Deve ser possível saber de imediato se uma reserva de sala de reuniões, feita por docente ou funcionário, ficou aprovada.
> RU-20 Os utilizadores devem poder cancelar as suas reservas.
* Confirmação e cancelamento
> RU-21 O sistema deve permitir confirmar a utilização do espaço no início da reserva.
> RU-22 O sistema deve permitir cancelar uma reserva antes do início da mesma.
* Consulta
> RU-23 O utilizador deve conseguir consultar as próprias reservas e o respetivo estado a qualquer momento.
> RU-24 Deve ser possível ao gestor listar todas as reservas dos seus espaços.
> RU-25 Deve ser possível ao gestor consultar o histórico de cada espaço.
* Notificações
> RU-26 Os utilizadores devem ser notificados em relação ao estado ou à confirmação da reserva.

### 5.2 Requisitos de sistema
* Autenticação e controlo de acesso
> RS-01 O sistema deve reconhecer o tipo de conta de cada utilizador (aluno, docente, funcionário, gestor ou administrador) e permitir o acesso apenas às funções correspondentes.
* Validação de reservas
> RS-03 O sistema deve impedir a aprovação de reservas que se sobreponham a outra reserva aprovada para o mesmo espaço.
> RS-04 O sistema deve dar prioridade às atividades letivas: em caso de pedidos sobrepostos, escolhe a reserva associada a uma atividade letiva, e cancela automaticamente as reservas aprovadas que coincidam com uma atividade letiva, notificando os utilizadores afetados.
> RS-05 O sistema deve recusar os pedidos de alunos que ultrapassem o limite de 6 horas de reserva por semana civil (de segunda a domingo), contando as reservas aprovadas e pendentes e excluindo as canceladas e rejeitadas.
> RS-06 O sistema deve verificar que o número de participantes não excede a lotação máxima do espaço definida pelo gestor.
> Aprovação e encaminhamento
> RS-07 O sistema deve aprovar automaticamente os pedidos de reserva de salas de reuniões feitos por docentes e funcionários, desde que o espaço esteja disponível.
> RS-08 O sistema deve encaminhar os restantes pedidos para o gestor responsável pelo espaço.
> RS-09 O sistema deve enviar um alerta ao gestor quando um pedido fica pendente há 24 horas.
> RS-10 O sistema deve aprovar automaticamente um pedido pendente que o gestor não tenha decidido nas 24 horas seguintes ao alerta, desde que o espaço esteja disponível.
* Cancelamento
> RS-11 O sistema deve permitir o cancelamento de uma reserva apenas até 24 horas antes do seu início, e impedi-lo depois desse prazo.
> Confirmação e não comparência
> RS-12 O sistema deve permitir a confirmação da utilização de uma reserva durante uma janela de 15 minutos, a contar do início da reserva.
> RS-13 O sistema deve libertar automaticamente as reservas não confirmadas no fim da janela, registando-as como não comparência.
> RS-14 O sistema deve contar as não comparências de cada utilizador e bloqueá-lo para novas reservas durante 30 dias ao atingir três.
> RS-15 O sistema deve permitir que o gestor responsável pelo espaço levante o bloqueio antes do fim do prazo, e levantá-lo automaticamente após 30 dias.
* Equipamento
> RS-16 O sistema deve cancelar a requisição de equipamento associada a uma reserva que seja cancelada ou rejeitada.
> RS-17 O sistema deve registar o levantamento e a devolução de cada equipamento, com a data.
> RS-18 O sistema deve permitir que o gestor do espaço defina o prazo de devolução do equipamento, que é de 48 horas por defeito.
> RS-19 O sistema deve assinalar como em atraso o equipamento não devolvido dentro desse prazo, e bloquear novas requisições ao utilizador enquanto o equipamento não for devolvido.
> RS-20 O sistema deve impedir que equipamento marcado como indisponível seja incluído em novas requisições.
* Consulta e relatórios
> RS-21 O sistema deve mostrar a cada utilizador as suas reservas e o respetivo estado.
> RS-22 O sistema deve mostrar ao gestor todas as reservas dos espaços que gere.
> RS-23 O sistema deve apresentar apenas ao gestor do espaço o histórico de pedidos.
> RS-24 O sistema deve calcular, mensalmente, a taxa de ocupação de cada espaço como o tempo ocupado a dividir pelo tempo disponível no horário de utilização, em percentagem, considerando apenas as reservas confirmadas.
* Notificações
> RS-25 O sistema deve enviar um email ao utilizador sempre que uma reserva ou requisição é aprovada, rejeitada, cancelada, afetada por uma indisponibilidade ou cancelada por uma atividade letiva.
> RS-26 O email deve identificar o evento, o espaço ou equipamento, a data e a hora e, quando aplicável, o motivo.
> RS-27 O motivo do email deve ser genérico, mas corresponder ao que aconteceu (por exemplo, "o espaço ficou indisponível para manutenção no período da sua reserva").
> RS-28 O sistema deve guardar cada notificação numa secção própria ("Notificações"), onde o utilizador a consulta.
> RS-29 O sistema deve assinalar cada notificação como lida ou não lida.
* Indisponibilidade
> RS-30 O sistema deve permitir marcar um espaço ou equipamento como indisponível durante um período.
> RS-31 O sistema deve impedir novas reservas ou requisições do espaço ou equipamento durante esse período.
> RS-32 O sistema deve cancelar automaticamente as reservas já existentes nesse período e notificar os utilizadores afetados.
* Controlo de acesso
> RS-34 O sistema deve permitir apenas aos administradores registar gestores e associá-los a um departamento ou serviço.

***

## 6. Modelo de casos de uso
### 6.1 Atores
* Utilizador: papel comum a alunos, docentes e funcionários, que especializam o ator Utilizador. Todos os casos de uso pressupõem que o utilizador está autenticado com a conta institucional (pré-condição comum, RU-01).
* Gestor: gere os espaços e equipamentos do seu departamento, decide as reservas e levanta bloqueios.
* Administrador: regista os gestores e associa-os aos departamentos.
### 6.2 Objetivo
O modelo de casos de uso mostra o que o sistema faz para cada tipo de utilizador, sem descrever como é implementado. Serve para validar que as funcionalidades cobrem os requisitos de utilizador (RU) e que cada uma dá um resultado observável a um ator.
* Os requisitos de utilizador (RU-01 a RU-26) definem o que cada ator deve conseguir fazer.
* Os requisitos de sistema (RS) e os pressupostos da secção 4 definem as condições e os prazos de cada funcionalidade.
### 6.3 Decisões e respetivas razões
* Utilizador como ator generalizado. Alunos, docentes e funcionários especializam o ator Utilizador, porque partilham as funcionalidades de reserva e consulta e diferem apenas nas permissões.
* Gestor e Administrador como atores separados. O gestor gere os espaços do seu departamento e o administrador regista gestores, por isso são responsabilidades distintas.
* Autenticação como pré-condição. A autenticação institucional condiciona todos os casos de uso e não produz um resultado para o ator, por isso não aparece no diagrama.
* Pedir reserva como ponto de entrada. As reservas de salas de reuniões, as reservas recorrentes e as requisições associadas são extensões desse caso de uso, o que mantém o fluxo normal simples.
* Requisição isolada e associada como especializações. Ambas servem o mesmo objetivo, obter equipamento, e diferem apenas na ligação a uma reserva.
* Atividade letiva registada pelo gestor. O registo inclui o cancelamento automático das reservas coincidentes, que é um comportamento do sistema e não uma ação do gestor.
* Consulta de histórico com taxa de ocupação. A taxa de ocupação faz parte da análise do histórico do espaço e é incluída nessa consulta.
* Registo de gestores com associação ao departamento. O administrador não conclui o registo sem associar o gestor a um departamento, por isso as duas ações formam um só caso de uso.

***

## 7. Modelo de classes
### 7.1 Objetivo
O modelo de classes traduz as entidades do enunciado e as regras de negócio em estrutura de dados e comportamento, e serve de base para a implementação.
### 7.2 Base
* O enunciado define as entidades principais: espaço, equipamento, reserva, utilizador, departamento, edifício, indisponibilidade e notificação.
* Os requisitos de sistema e os pressupostos da secção 4 definem os valores, os prazos e as regras.
### 7.3 Principais decisões
* Utilizador com tipo e especializações. O atributo tipo identifica o papel, e Gestor, DocenteFuncionario e Administrador são especializações. Os alunos são utilizadores com tipo = Aluno, sem especialização própria, porque as suas regras são limites e restrições.
* Docente e Funcionário na mesma classe. Ambos reservam espaços da mesma forma. A diferença de papel, que é o levantamento e a devolução de equipamento, fica como restrição, o que mantém o modelo simples.
* Salas de reuniões como especialização de Espaço. A aprovação automática de reservas por docentes e funcionários fica numa operação própria desta classe, em vez de uma regra espalhada pelo modelo.
* Eventos com data como classes de registo. Aprovação, Confirmação, Cancelamento, Levantamento e Devolução guardam a data e o motivo de cada ação, o que mantém o histórico exigido pelo gestor sem repetir atributos.
* Reserva recorrente como composição de reservas. Cada ocorrência é uma reserva, validada e cancelável de forma individual. A série apenas organiza essas reservas.
* Requisição de equipamento com duas especializações. A requisição isolada e a associada a reserva partilham a validação e o atraso, e a associada cancela-se com a reserva.
* Indisponibilidade de um espaço ou de um equipamento. Cada indisponibilidade afeta um recurso, e as reservas e requisições existentes no período são canceladas e notificadas.
* Bloqueio ligado ao utilizador. Ao atingir três não comparências, o utilizador fica com um bloqueio de 30 dias, que o gestor pode levantar antes do fim.
* Atividade letiva como classe própria. Liga-se ao espaço, e o seu registo cancela as reservas aprovadas que coincidem.
* Limite semanal de 6 horas no utilizador. Regra de negócio aplicada aos alunos, e não um valor configurável por utilizador.
* Prazos calculados a partir dos dados. Os limites de confirmação, cancelamento e decisão são derivados do início da reserva ou da data do pedido, para não guardar valores duplicados.
* Regras junto da classe que as aplica. Cada restrição fica numa nota ligada à classe, para que quem lê o diagrama encontre a regra onde ela atua.
* Autenticação fora do modelo de classes. Como no modelo de casos de uso, é uma pré-condição e não uma responsabilidade de uma classe.

***

### 8. Conclusão
O modelo de casos de uso define o que cada ator faz no sistema, e o modelo de classes traduz essas funcionalidades em dados e regras. As decisões acima assentam no enunciado, nos requisitos e nos pressupostos da secção 4, o que dá a base necessária para a implementação real do sistema.















