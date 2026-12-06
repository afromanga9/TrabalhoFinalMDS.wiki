# Autenticação e controlo de acesso
* O sistema deve reconhecer o tipo de conta de cada utilizador (aluno, docente, funcionário, gestor ou administrador) e permitir o acesso apenas às funções correspondentes.
* O sistema deve restringir as funções de gestão de cada espaço ao departamento ou serviço responsável.
***
# Validação de reservas
* O sistema deve impedir a aprovação de reservas que se sobreponham a outra reserva aprovada para o mesmo espaço.
* O sistema deve dar prioridade às atividades letivas: em caso de pedidos sobrepostos, escolhe a reserva associada a uma atividade letiva, e cancela automaticamente as reservas aprovadas que coincidam com uma atividade letiva, notificando os utilizadores afetados.
* O sistema deve recusar os pedidos de alunos que ultrapassem o limite de 6 horas de reserva por semana civil (segunda a domingo), contando as reservas aprovadas e pendentes e excluindo as canceladas e rejeitadas.
* O sistema deve verificar que o número de participantes não excede a lotação máxima do espaço definida pelo gestor do espaço.
***
# Aprovação e encaminhamento
* O sistema deve aprovar automaticamente os pedidos de reserva de salas de reuniões feitas por docentes e funcionários, desde que o espaço esteja disponível.
* O sistema deve encaminhar os restantes pedidos para o gestor responsável pelo espaço.
* O sistema deve enviar um alerta ao gestor quando um pedido fica pendente há 24 horas.
* O sistema deve aprovar automaticamente um pedido pendente que o gestor não tenha decidido após o alerta, desde que o espaço esteja disponível.
***
# Cancelamento
* O sistema deve permitir o cancelamento de uma reserva apenas até 24 horas antes do seu início, e impedi-lo depois desse prazo.
***
# Confirmação e não comparência
* O sistema deve permitir a confirmação da utilização de uma reserva durante uma janela de 15 minutos, a contar do início da reserva.
* O sistema deve libertar automaticamente as reservas não confirmadas no fim da janela, registando-as como não comparência.
* O sistema deve contar as não comparências de cada utilizador e bloqueá-lo para novas reservas durante 30 dias ao atingir três.
* O sistema deve permitir que o gestor responsável pelo espaço levante o bloqueio antes do fim do prazo, e levantá-lo automaticamente após 30 dias.
***
# Equipamento
* O sistema deve cancelar a requisição de equipamento associada a uma reserva que seja cancelada ou rejeitada.
* O sistema deve registar o levantamento e a devolução de cada equipamento, com a data.
* O sistema deve permitir que o gestor do espaço defina o prazo de devolução do equipamento, que é de 48 horas.
* O sistema deve assinalar como em atraso o equipamento não devolvido dentro desse prazo, e bloquear novas requisições ao utilizador enquanto o equipamento não for devolvido.
* O sistema deve impedir que equipamento marcado como indisponível seja incluído em novas requisições.
***
# Consulta e relatórios
* O sistema deve mostrar a cada utilizador as suas reservas e o respetivo estado.
* O sistema deve mostrar ao gestor todas as reservas dos espaços que gere.
* O sistema deve apresentar apenas ao gestor do espaço o histórico de pedidos.
* O sistema deve calcular, mensalmente, a taxa de ocupação de cada espaço como o tempo ocupado a dividir pelo tempo disponível no horário de utilização, em percentagem, considerando apenas as reservas confirmadas.
***
# Notificações
* O sistema deve enviar um email ao utilizador sempre que uma reserva ou requisição é aprovada, rejeitada, cancelada, afetada por uma indisponibilidade ou cancelada por uma atividade letiva.
* O email deve identificar o evento, o espaço ou equipamento, a data e a hora e, quando aplicável, o motivo.
* O motivo do email deve ser genérico, mas corresponder ao que aconteceu. Por exemplo, em caso de indisponibilidade: "o espaço ficou indisponível para manutenção no período da sua reserva".
* O sistema deve guardar cada notificação numa secção própria do sistema ("Notificações"), onde o utilizador a consulta.
* O sistema deve assinalar cada notificação como lida ou não lida.
***
# Indisponibilidade
* O sistema deve permitir marcar um espaço ou equipamento como indisponível durante um período.
* O sistema deve impedir novas reservas ou requisições do espaço ou equipamento durante esse período.
* O sistema deve cancelar automaticamente as reservas já existentes nesse período e notificar os utilizadores afetados.
***
# Controlo de acesso
* O sistema deve restringir as funções de gestão de cada espaço ao departamento ou serviço responsável.
* O sistema deve permitir apenas aos administradores registar gestores e associá-los a um departamento ou serviço.



