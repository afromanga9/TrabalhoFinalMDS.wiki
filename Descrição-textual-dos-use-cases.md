**Utilizador (Aluno, Docente, Funcionário)**

**Nome: Pesquisar espaços**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador seleciona a opção Pesquisar espaços.
2. O sistema pede o dia, a hora de início e a hora de fim.
3. O utilizador pode filtrar por edifício, tipo de espaço, lotação mínima e equipamento existente.
4. O sistema mostra os espaços disponíveis no período pedido.
* Extensões:
> 4a. Não há espaços disponíveis: o sistema informa o utilizador.

***

**Nome: Pedir reserva de espaço**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador escolhe um espaço da pesquisa.
2. O utilizador indica a data, a hora de início e de fim, a finalidade e o número previsto de participantes.
3. O sistema verifica que o número de participantes não excede a lotação máxima.
4. O sistema verifica que não existe reserva aprovada sobreposta nem atividade letiva no mesmo período.
5. O Sistema cria a reserva com estado Pendente.
6. O sistema informa o utilizador de que o pedido foi submetido.
* Extensões:
> 3a. O número de participantes excede a lotação máxima: o sistema recusa o pedido e pede um número válido.
> 4a. Existe reserva aprovada sobreposta: o sistema recusa o pedido.
> 4b. O período coincide com uma atividade letiva no mesmo espaço: o sistema recusa o pedido, porque a atividade letiva tem prioridade.
> 5a. O utilizador é aluno e o espaço não é reservável por alunos: o sistema recusa o pedido.
> 5b. O utilizador é aluno e as reservas Pendentes e Aprovadas, ultrapassam 6 horas: o sistema recusa o pedido.
> 5c. O espaço é uma sala de reuniões pedida por docente ou funcionário: segue-se Reservar sala de reuniões.

***

**Nome: Reservar sala de reuniões**
* Ator principal: Docente ou Funcionário
* Comportamento normal:
1. O utilizador escolhe uma sala de reuniões e indica o período, a finalidade e o número de participantes.
2. O sistema verifica que a sala está disponível no período.
3. O sistema aprova a reserva automaticamente e regista a decisão.
4. O sistema notifica o utilizador de que a reserva foi aprovada.
* Extensões:
> 2a. A sala não está disponível: o sistema recusa o pedido e informa o utilizador.

***

**Nome: Pedir reserva recorrente**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador escolhe um espaço e a periodicidade.
2. O utilizador indica o dia, a hora e a data final.
3. O sistema gera uma reserva por cada ocorrência até à data final.
4. O sistema valida cada ocorrência como um pedido de reserva.
5. O sistema informa o utilizador das ocorrências criadas.
* Extensões:
> 4a. Uma ocorrência está em conflito: o sistema não a cria, regista o conflito e informa o utilizador.

***

**Nome: Requisitar equipamento**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador escolhe o tipo de equipamento e a quantidade.
2. O sistema verifica que a quantidade está disponível no período.
3. O sistema verifica que o utilizador não tem equipamento em atraso.
4. O sistema cria a requisição com estado Ativa.
* Extensões:
> 2a. O equipamento está indisponível ou não há quantidade suficiente: o sistema recusa o pedido.
> 3a. O utilizador tem equipamento em atraso: o sistema recusa o pedido até à devolução.

***

**Nome: Requisitar equipamento isolado**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador seleciona a opção Requisitar equipamento isolado.
2. O utilizador escolhe o tipo de equipamento, a quantidade e a data de levantamento.
3. O sistema verifica que o equipamento não está indisponível e que existe quantidade suficiente nessa data.
4. O sistema verifica que o utilizador não tem equipamento em atraso.
5. O sistema cria a requisição com estado Ativa, sem ligação a nenhuma reserva.
6. O sistema confirma o pedido ao utilizador.
* Extensões:
> 3a. Equipamento indisponível ou quantidade insuficiente: o sistema recusa o pedido.
> 4a. O utilizador tem equipamento em atraso: o sistema recusa o pedido até à devolução.

***

**Nome: Requisitar equipamento associado a reserva de espaço**
* Ator principal: Utilizador
* Comportamento normal:
1. Ao pedir uma reserva de espaço, o utilizador seleciona a opção de adicionar equipamento (segue-se Pedir reserva de espaço).
2. O utilizador escolhe o tipo de equipamento e a quantidade.
3. O sistema verifica que o equipamento está disponível no período da reserva.
4. O sistema verifica que o utilizador não tem equipamento em atraso.
5. O sistema cria a requisição associada à reserva, com estado Ativa.
6. O sistema informa o utilizador de que a reserva e a requisição foram submetidas.
* Extensões:
> 3a. Equipamento indisponível ou quantidade insuficiente: o sistema recusa o equipamento e o utilizador pode submeter a reserva sem equipamento ou cancelar o pedido.
> 4a. O utilizador tem equipamento em atraso: o sistema recusa o equipamento até à devolução.
> 6a. A reserva é cancelada ou rejeitada: o sistema cancela a requisição associada.

***

**Nome: Consultar reservas**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador seleciona a opção Consultar reservas.
2. O sistema mostra as reservas do utilizador, com o espaço, o período e o estado de cada uma.

***

**Nome: Cancelar reserva**
* Ator principal: Utilizador
* Inclui: Consultar reservas
* Comportamento normal:
1. O utilizador seleciona a reserva a cancelar, através de Consultar reservas.
2. O sistema verifica que faltam mais de 24 horas para o início da reserva.
3. O sistema altera o estado da reserva para Cancelada e regista o cancelamento.
4. O sistema cancela as requisições de equipamento associadas.
5. O sistema notifica o utilizador.
**Extensões:**
> 2a. Faltam menos de 24 horas: o sistema recusa o cancelamento.

***

**Nome: Consultar notificações**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador abre a secção Notificações.
2. O sistema mostra as notificações, por ordem cronológica, com o estado lida ou não lida.
3. O utilizador marca uma notificação como lida ou não lida.

***

**Nome: Confirmar utilização de espaço**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador seleciona a reserva aprovada do espaço que está a utilizar.
2. O sistema verifica que a confirmação ocorre entre o início da reserva e os 15 minutos seguintes.
3. O sistema regista a confirmação com a data e a hora.
**Extensões:**
> 2a. Os 15 minutos já passaram: o sistema recusa a confirmação.

***

**Nome: Registar levantamento de equipamento**
* Ator principal: Utilizador e Gestor
* Comportamento normal:
1. O utilizador e gestor seleciona a requisição ativa do utilizador.
2. O utilizador e gestor regista o levantamento com a data.
3. O sistema calcula a data prevista de devolução, com base no prazo definido para o equipamento.

***

**Nome: Registar devolução de equipamento**
* Ator principal: Gestor
* Comportamento normal:
1. O Gestor seleciona a requisição a devolver.
2. O Gestor regista a data da devolução.
3. O Gestor regista o estado do equipamento (segue-se Registar estado do equipamento).
4. O sistema altera o estado da requisição para Devolvida e desbloqueia novas requisições do utilizador.
* Extensões:
> 2a. A devolução é posterior à data prevista: a requisição já está em atraso. O sistema regista a devolução fora de prazo.

***

**Nome: Registar estado do equipamento**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor indica o estado do equipamento.
2. Se houver danos, o gestor descreve os danos.
3. O sistema guarda o estado e os danos na devolução.

***

**Nome: Ver reservas dos espaços**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um espaço do seu departamento.
2. O sistema mostra todas as reservas desse espaço, com o utilizador, o período e o estado.

***

**Nome: Aprovar ou rejeitar pedido de reserva**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um pedido Pendente de um espaço do seu departamento.
2. O gestor escolhe aprovar.
3. O sistema altera o estado da reserva para Aprovada e regista a decisão.
4. O sistema notifica o utilizador.
* Extensões:
> 2a. O gestor escolhe rejeitar: o sistema pede o motivo, altera o estado para Rejeitada e cancela as requisições associadas.
> 2b. O pedido está pendente há 24 horas: o sistema envia ao gestor um alerta (AlertaGestor).
> 2c. O gestor não decide até ao prazo de decisão: o sistema aprova a reserva automaticamente, se o espaço estiver disponível.

***

**Nome: Registar atividade letiva**
* Ator principal: Gestor
* Inclui: Cancelar reservas coincidentes
* Comportamento normal:
1. O gestor seleciona a opção Registar atividade letiva.
2. O gestor indica o espaço, o nome, a data e a hora de início e de fim da atividade.
3. O sistema guarda a atividade letiva.
4. O sistema cancela as reservas aprovadas que coincidem com a atividade (segue-se Cancelar reservas coincidentes).
5. O sistema confirma o registo.
* Extensões:
> 2a. O espaço não pertence ao departamento do gestor: o sistema recusa o registo.

***

**Nome: Criar espaço**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona a opção Criar espaço.
2. O gestor indica o nome, o edifício, o tipo de espaço, a lotação máxima, o equipamento fixo, o horário de utilização e se o espaço é reservável por alunos.
3. O sistema associa o espaço ao departamento do gestor.
4. O sistema confirma a criação.

***

**Nome: Editar espaço**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um espaço do seu departamento.
2. O gestor altera os dados do espaço.
3. O sistema guarda as alterações e confirma.
* Extensões:
> 1a. O espaço não pertence ao departamento do gestor: o sistema recusa a alteração.

***

**Nome: Remover espaço**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um espaço do seu departamento.
2. O gestor confirma a remoção.
3. O sistema remove o espaço e confirma.
* Extensões:
> 2a. O espaço tem reservas aprovadas futuras: o sistema avisa o gestor e pede que trate primeiro dessas reservas.

***

**Nome: Marcar espaço como indisponível**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um espaço ou equipamento do seu departamento.
2. O gestor indica o período e o motivo (por exemplo, manutenção).
3. O sistema bloqueia novas reservas ou requisições desse recurso no período.
4. O sistema cancela as reservas já existentes no período.
5. O sistema notifica os utilizadores afetados.
* Extensões:
> 2a. O período indicado já passou: o sistema recusa a operação.

***

**Nome: Gerir equipamento requisitável**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um equipamento do seu departamento.
2. O gestor define a quantidade existente e o prazo de devolução.
3. O sistema guarda as alterações e confirma.
* Extensões:
> 2a. O gestor quer tornar o equipamento indisponível: segue-se Marcar espaço como indisponível.

***

**Nome: Levantar bloqueio por não comparências**
* Ator principal: Gestor
* Comportamento normal:
1. O gestor seleciona um utilizador bloqueado num dos seus espaços.
2. O gestor levanta o bloqueio antes do fim do prazo de 30 dias.
3. O sistema regista o levantamento e permite novas reservas ao utilizador.

***

**Nome: Consultar histórico**
* Ator principal: Gestor
* Inclui: Taxa de ocupação
* Comportamento normal:
1. O gestor seleciona um espaço do seu departamento.
2. O sistema mostra o histórico de pedidos do espaço.
3. O gestor pode consultar a taxa de ocupação do espaço.

***

**Nome: Taxa de ocupação**
* Ator principal: Gestor 
* Comportamento normal:
1. O sistema calcula, para o mês escolhido, o tempo ocupado a dividir pelo tempo disponível no horário do espaço.
2. O sistema considera apenas as reservas confirmadas.
3. O sistema apresenta a percentagem.

***

**Nome: Registar gestor**
* Ator principal: Administrador
* Inclui: Associar gestor a departamento
* Comportamento normal:
1. O administrador indica o nome e o email institucional do gestor.
2. O sistema cria a conta do gestor.
3. O sistema associa o gestor a um departamento (segue-se Associar gestor a departamento).
* Extensões:
> 2a. O email já está registado: o sistema recusa o registo.

***

**Nome: Associar gestor a departamento**
* Ator principal: Administrador 
* Comportamento normal:
1. O administrador seleciona um gestor e um departamento.
2. O sistema cria a associação entre o gestor e o departamento.
3. O sistema confirma a associação.

***

**Nome: Cancelar reservas coincidentes**
Ator principal: Sistema
Comportamento normal:
1. O sistema identifica as reservas aprovadas do espaço cujo período coincide com a atividade letiva.
2. O sistema altera o estado dessas reservas para Cancelada e regista o cancelamento.
3. O sistema cancela as requisições de equipamento associadas a essas reservas.
4. O sistema notifica os utilizadores afetados, com o tipo AtividadeLetiva.

