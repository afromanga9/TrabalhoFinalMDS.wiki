# Use Case: Pedir a reserva de um espaço
* Atores principais: Docente, funcionário ou aluno
* Pré-condição: O utilizador está autenticado e não tem bloqueio por não comparências
1. O utilizador indica data, hora de início e de fim, finalidade e número previsto de participantes.
2. O sistema verifica se o espaço está livre no período e se não há atividade letiva.
3. O sistema verifica as permissões do tipo de conta e o limite semanal de horas (no caso dos alunos).
4. Se o pedido é para uma sala de reuniões feita por docente ou funcionário, o sistema aprova-o de imediato.
5. Nos restantes casos, o sistema regista o pedido como pendente e encaminha-o para o gestor.
6. O sistema informa o utilizador do resultado.
* Exceções
1. 2a) Espaço ocupado: o sistema recusa o pedido e indica o motivo.
2. 3a) Aluno tenta reservar sala de reuniões: o sistema recusa o pedido.
3. 3b) Número de participantes acima da lotação: o sistema recusa o pedido.
***