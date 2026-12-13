**Utilizador (Aluno, Docente, Funcionário)**

**Nome: Pesquisar espaços**
* Ator principal: Utilizador
* Comportamento normal:
1. O utilizador seleciona a opção Pesquisar espaços.
2. O sistema pede o dia, a hora de início e a hora de fim.
3. O utilizador pode filtrar por edifício, tipo de espaço, lotação mínima e equipamento existente.
4. O sistema mostra os espaços disponíveis no período pedido.
* Extensões:
> 4a. Não há espaços disponíveis: o sistema informa o utilizador e sugere alterar o período ou os filtros.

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
> 4a. Existe reserva aprovada sobreposta: o sistema recusa o pedido e mostra o conflito.
> 4b. O período coincide com uma atividade letiva no mesmo espaço: o sistema recusa o pedido, porque a atividade letiva tem prioridade.
> 5a. O utilizador é aluno e o espaço não é reservável por alunos: o sistema recusa o pedido.
> 5b. O utilizador é aluno e as horas da semana civil, contando reservas Pendentes e Aprovadas, ultrapassam 6 horas: o sistema recusa o pedido.
> 5c. O espaço é uma sala de reuniões pedida por docente ou funcionário: segue-se Reservar sala de reuniões.

Nome: Reservar sala de reuniões (extensão de Pedir reserva de espaço)

Ator principal: Docente ou Funcionário
Comportamento normal:
O utilizador escolhe uma sala de reuniões e indica o período, a finalidade e o número de participantes.
O sistema verifica que a sala está disponível no período.
O sistema aprova a reserva automaticamente e regista a decisão.
O sistema notifica o utilizador de que a reserva foi aprovada.
Extensões:
2a. A sala não está disponível: o sistema recusa o pedido e informa o utilizador.

Nome: Pedir reserva recorrente (extensão de Pedir reserva de espaço)

Ator principal: Utilizador
Comportamento normal:
O utilizador escolhe um espaço e a periodicidade (por exemplo, semanal).
O utilizador indica o dia, a hora e a data final.
O sistema gera uma reserva por cada ocorrência até à data final.
O sistema valida cada ocorrência como um pedido de reserva.
O sistema informa o utilizador das ocorrências criadas.
Extensões:
4a. Uma ocorrência está em conflito: o sistema não a cria, regista o conflito e informa o utilizador.

Nome: Requisitar equipamento

Ator principal: Utilizador
Comportamento normal:
O utilizador escolhe o tipo de equipamento e a quantidade.
O sistema verifica que a quantidade está disponível no período.
O sistema verifica que o utilizador não tem equipamento em atraso.
O sistema cria a requisição com estado Ativa.
Extensões:
2a. O equipamento está indisponível ou não há quantidade suficiente: o sistema recusa o pedido.
3a. O utilizador tem equipamento em atraso: o sistema recusa o pedido até à devolução.
Especializações:
Requisitar equipamento isolado: a requisição não está ligada a nenhuma reserva.
Requisitar equipamento associado a reserva de espaço: a requisição é feita durante o pedido de reserva (extensão de Pedir reserva de espaço). Se a reserva for cancelada ou rejeitada, a requisição é cancelada.

Nome: Consultar reservas

Ator principal: Utilizador
Comportamento normal:
O utilizador seleciona a opção Consultar reservas.
O sistema mostra as reservas do utilizador, com o espaço, o período e o estado de cada uma.

Nome: Cancelar reserva

Ator principal: Utilizador
Inclui: Consultar reservas
Comportamento normal:
O utilizador seleciona a reserva a cancelar, através de Consultar reservas.
O sistema verifica que faltam mais de 24 horas para o início da reserva.
O sistema altera o estado da reserva para Cancelada e regista o cancelamento.
O sistema cancela as requisições de equipamento associadas.
O sistema notifica o utilizador.
Extensões:
2a. Faltam menos de 24 horas: o sistema recusa o cancelamento.

Nome: Consultar notificações

Ator principal: Utilizador
Comportamento normal:
O utilizador abre a secção Notificações.
O sistema mostra as notificações, por ordem cronológica, com o estado lida ou não lida.
O utilizador marca uma notificação como lida ou não lida.

Nome: Confirmar utilização de espaço

Ator principal: Utilizador
Comportamento normal:
O utilizador seleciona a reserva aprovada do espaço que está a utilizar.
O sistema verifica que a confirmação ocorre entre o início da reserva e os 15 minutos seguintes.
O sistema regista a confirmação com a data e a hora.
Extensões:
2a. Os 15 minutos já passaram: o sistema recusa a confirmação, e a reserva passa a Não comparência.

Nome: Registar levantamento de equipamento

Ator principal: Funcionário
Comportamento normal:
O funcionário seleciona a requisição ativa do utilizador.
O funcionário regista o levantamento com a data.
O sistema calcula a data prevista de devolução, com base no prazo definido para o equipamento.

Nome: Registar devolução de equipamento

Ator principal: Funcionário
Comportamento normal:
O funcionário seleciona a requisição a devolver.
O funcionário regista a data da devolução.
O funcionário regista o estado do equipamento (segue-se Registar estado do equipamento).
O sistema altera o estado da requisição para Devolvida e desbloqueia novas requisições do utilizador.
Extensões:
2a. A devolução é posterior à data prevista: a requisição já está EmAtraso. O sistema regista a devolução fora de prazo.

Nome: Registar estado do equipamento (extensão de Registar devolução de equipamento)

Ator principal: Funcionário
Comportamento normal:
O funcionário indica o estado do equipamento.
Se houver danos, o funcionário descreve os danos.
O sistema guarda o estado e os danos na devolução.
Gestor

Nome: Ver reservas dos espaços

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um espaço do seu departamento.
O sistema mostra todas as reservas desse espaço, com o utilizador, o período e o estado.

Nome: Aprovar ou rejeitar pedido de reserva

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um pedido Pendente de um espaço do seu departamento.
O gestor escolhe aprovar.
O sistema altera o estado da reserva para Aprovada e regista a decisão.
O sistema notifica o utilizador.
Extensões:
2a. O gestor escolhe rejeitar: o sistema pede o motivo, altera o estado para Rejeitada e cancela as requisições associadas.
2b. O pedido está pendente há 24 horas: o sistema envia ao gestor um alerta (AlertaGestor).
2c. O gestor não decide até ao prazo de decisão: o sistema aprova a reserva automaticamente, se o espaço estiver disponível.

Nome: Registar atividade letiva

Ator principal: Gestor
Inclui: Cancelar reservas coincidentes
Comportamento normal:
O gestor seleciona a opção Registar atividade letiva.
O gestor indica o espaço, o nome, a data e a hora de início e de fim da atividade.
O sistema guarda a atividade letiva.
O sistema cancela as reservas aprovadas que coincidem com a atividade (segue-se Cancelar reservas coincidentes).
O sistema confirma o registo.
Extensões:
2a. O espaço não pertence ao departamento do gestor: o sistema recusa o registo.

Nome: Criar espaço

Ator principal: Gestor
Comportamento normal:
O gestor seleciona a opção Criar espaço.
O gestor indica o nome, o edifício, o tipo de espaço, a lotação máxima, o equipamento fixo, o horário de utilização e se o espaço é reservável por alunos.
O sistema associa o espaço ao departamento do gestor.
O sistema confirma a criação.
Extensões:
2a. Falta um dado obrigatório: o sistema pede o dado em falta.

Nome: Editar espaço

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um espaço do seu departamento.
O gestor altera os dados do espaço.
O sistema guarda as alterações e confirma.
Extensões:
1a. O espaço não pertence ao departamento do gestor: o sistema recusa a alteração.

Nome: Remover espaço

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um espaço do seu departamento.
O gestor confirma a remoção.
O sistema remove o espaço e confirma.
Extensões:
2a. O espaço tem reservas aprovadas futuras: o sistema avisa o gestor e pede que trate primeiro dessas reservas.

Nome: Marcar espaço como indisponível

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um espaço ou equipamento do seu departamento.
O gestor indica o período e o motivo (por exemplo, manutenção).
O sistema bloqueia novas reservas ou requisições desse recurso no período.
O sistema cancela as reservas já existentes no período.
O sistema notifica os utilizadores afetados.
Extensões:
2a. O período indicado já passou: o sistema recusa a operação.

Nome: Gerir equipamento requisitável

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um equipamento do seu departamento.
O gestor define a quantidade existente e o prazo de devolução.
O sistema guarda as alterações e confirma.
Extensões:
2a. O gestor quer tornar o equipamento indisponível: segue-se Marcar espaço como indisponível.

Nome: Levantar bloqueio por não comparências

Ator principal: Gestor
Comportamento normal:
O gestor seleciona um utilizador bloqueado num dos seus espaços.
O gestor levanta o bloqueio antes do fim do prazo de 30 dias.
O sistema regista o levantamento e permite novas reservas ao utilizador.

Nome: Consultar histórico

Ator principal: Gestor
Inclui: Consultar taxa de ocupação
Comportamento normal:
O gestor seleciona um espaço do seu departamento.
O sistema mostra o histórico de pedidos do espaço.
O gestor pode consultar a taxa de ocupação do espaço.

Nome: Consultar taxa de ocupação

Ator principal: Gestor (incluído em Consultar histórico)
Comportamento normal:
O sistema calcula, para o mês escolhido, o tempo ocupado a dividir pelo tempo disponível no horário do espaço.
O sistema considera apenas as reservas confirmadas.
O sistema apresenta a percentagem.
Administrador

Nome: Registar gestor

Ator principal: Administrador
Inclui: Associar gestor a departamento
Comportamento normal:
O administrador indica o nome e o email institucional do gestor.
O sistema cria a conta do gestor.
O sistema associa o gestor a um departamento (segue-se Associar gestor a departamento).
Extensões:
2a. O email já está registado: o sistema recusa o registo.

Nome: Associar gestor a departamento

Ator principal: Administrador (incluído em Registar gestor)
Comportamento normal:
O administrador seleciona um gestor e um departamento.
O sistema cria a associação entre o gestor e o departamento.
O sistema confirma a associação.
Sistema (incluído)

Nome: Cancelar reservas coincidentes

Ator principal: Sistema (incluído em Registar atividade letiva)
Comportamento normal:
O sistema identifica as reservas aprovadas do espaço cujo período coincide com a atividade letiva.
O sistema altera o estado dessas reservas para Cancelada e regista o cancelamento.
O sistema cancela as requisições de equipamento associadas a essas reservas.
O sistema notifica os utilizadores afetados, com o tipo AtividadeLetiva.