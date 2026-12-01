# Validação de reservas
* O sistema deve impedir a aprovação de reservas que se sobreponham a outra reserva aprovada para o mesmo espaço.
* O sistema deve dar prioridade às atividades letivas sobre as restantes reservas, ou seja, caso haja dois pedidos de reserva sobrepostos o sistema vai escolher a reserva associada a uma atividade letiva.
* O sistema deve cancelar automaticamente as reservas que coincidam com uma atividade letiva e notificar os utilizadores afetados.
* O sistema deve verificar as permissões de reserva por tipo de conta, incluindo a restrição de salas de reuniões para alunos(alunos não têm acesso a salas de reuniões).
* O sistema deve verificar o limite semanal de horas dos alunos, contando as reservas aprovadas e pendentes da semana civil (segunda a domingo) e excluindo as canceladas e rejeitadas.
* O sistema deve verificar que o número de participantes não excede a lotação máxima do espaço definida pelo gestor do espaço.
* O sistema deve calcular a taxa de ocupação.
***
# Aprovação e encaminhamento
* O sistema deve aprovar automaticamente os pedidos de reserva de salas de reuniões feitas por docentes e funcionários, desde que o espaço esteja disponível.
* O sistema deve encaminhar os restantes pedidos para o gestor responsável pelo espaço.
* O sistema deve enviar um alerta ao gestor quando um pedido fica pendente durante um prazo definido. [A definir: prazo do alerta.]
* O sistema deve aplicar a regra definida quando o gestor não decide dentro do prazo. [A definir: aprovar, rejeitar ou escalar.] 
***
# Cancelamento
* O sistema deve permitir o cancelamento de uma reserva apenas até 24 horas antes do seu início.
* O sistema deve impedir o cancelamento de reservas com menos de 24 horas para o início.
***
# Confirmação e não comparência
* O sistema deve permitir a confirmação da utilização de uma reserva numa janela de 15 minutos. 
* O sistema deve contar as não comparências de cada utilizador
* O sistema deve libertar automaticamente as reservas não confirmadas no início, registando-as como não comparência.
* O sistema deve bloquear novas reservas a utilizadores com 3 não comparências, durante um período de 30 dias.
* O sistema deve bloquear novas requisições a utilizadores com equipamento em atraso.
* O sistema deve permitir que um gestor levante o bloqueio antes do fim do prazo.
***
# Equipamento
* O sistema deve permitir a requisição de equipamento de forma isolada ou associado a uma reserva de espaço.
* O sistema deve cancelar a requisição de equipamento associada a uma reserva de espaço que seja cancelada ou rejeitada.
* O sistema deve registar o levantamento e a devolução de cada equipamento, com a data.
* O sistema deve bloquear novas requisições de equipamento a utilizadores com equipamento em atraso.
* O sistema deve impedir que equipamento marcado como indisponível seja incluído em novas requisições.
***
# Consulta e relatórios
* O sistema deve mostrar a cada utilizador as suas reservas e o respetivo estado.
* O sistema deve mostrar ao gestor todas as reservas dos espaços que gere.
***
# Notificações
* O sistema deve enviar um email ao utilizador em cada evento de notificação, associado à respetiva reserva ou requisição.
* O sistema deve guardar cada notificação numa secção própria do sistema ("Notificações"), onde o utilizador a consulta.
* O corpo da mensagem da notificação deve conter [...]
* O sistema deve assinalar as notificações como lidas ou não lidas.
***
# Controlo de acesso
* O sistema deve restringir as funções de gestão de cada espaço ao departamento ou serviço responsável.
*O sistema deve permitir apenas aos administradores registar gestores e associá-los a um departamento ou serviço.
***


