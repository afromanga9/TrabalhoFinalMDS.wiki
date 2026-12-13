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
10. Estado da requisição associada: sempre que uma reserva seja cancelada ou rejeitada, a requisição associada é cancelada e passa ao estado "Cancelada".
11. Aprovação automática após alerta: um pedido pendente há 24 horas gera um alerta ao gestor. Se o gestor não decidir nas 24 horas seguintes ao alerta, o sistema aprova a reserva automaticamente, desde que o espaço esteja disponível. Este pressuposto contraria a regra do enunciado segundo a qual as reservas são aprovadas pelo gestor.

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






