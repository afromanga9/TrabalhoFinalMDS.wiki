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

## 2. Objetivo
O objetivo deste projeto é desenvolver um sistema centralizado de gestão e reserva de espaços e equipamentos, que permita consultar disponibilidades, efetuar e gerir reservas, controlar a requisição de equipamentos e evitar conflitos de utilização.
O sistema pretende substituir os atuais processos manuais, baseados em emails e folhas de cálculo, por uma solução automatizada, organizada e eficiente, garantindo uma gestão transparente dos recursos, o cumprimento das regras de reserva, o controlo de utilização e a responsabilização dos utilizadores.
Deverá ainda disponibilizar ferramentas de acompanhamento, consulta de históricos e análise das taxas de ocupação, assegurando que cada departamento ou serviço gere os seus recursos de forma adequada.

## 3. Metodologia de trabalho
O trabalho decorreu em iterações:
1. Levantamento dos requisitos de utilizador e de sistema, documentados na wiki do repositório.
2. Elaboração de esboços do diagrama de casos de uso e do diagrama de classes no Visual Paradigm.
3. Revisão de cada versão contra o enunciado e as regras de negócio, com correção das inconsistências encontradas.
4. Descrição textual de cada caso de uso, no formato da disciplina: nome, ator principal, comportamento normal numerado e extensões. 

## 4. Resolução de inconsistências e ambiguidades
Face às inconsistências e ambiguidades propositadamente introduzidas no enunciado, defini os seguintes pressupostos de negócio:
1. Cancelamento de reservas: Estabeleceu-se um prazo-limite de 24 horas de antecedência para o cancelamento das reservas efetuadas no sistema.
2. Confirmação de comparência: Definiu-se uma janela temporal de 15 minutos antes do início de cada reserva, período durante o qual o utilizador deve confirmar a sua presença.
3. Bloqueio por não comparência: Determinou-se que o sistema deve impedir um utilizador de efetuar novas reservas após registar três não comparências consecutivas (nota: confirmar se são consecutivas ou acumuladas).
4. Duração do bloqueio: Fixou-se um período de suspensão de 30 dias seguidos (de calendário).
5. Levantamento do bloqueio: A reativação da conta apenas pode ser executada por um gestor, ficando sujeita à sua avaliação e critério.
6. Limite semanal de reservas: Estipulou-se um teto máximo de 6 horas por semana civil para os alunos, contabilizando-se tanto as reservas aprovadas como as pendentes.
7. Prazo de devolução de equipamento: O período máximo permitido para a restituição do material é de 48 horas.
8. Cálculo da taxa de ocupação: A métrica é apurada mensalmente, correspondendo ao rácio entre o tempo efetivamente ocupado e o tempo total disponível, considerando-se exclusivamente as reservas confirmadas.
9. Canais de notificação: Na ausência de especificação no enunciado, defini que as notificações são enviadas por correio eletrónico (e-mail) e disponibilizadas numa secção dedicada dentro da própria plataforma.
10. Estado da requisição associada: Sempre que uma reserva seja cancelada ou rejeitada, a respetiva requisição transita automaticamente para o estado "Cancelada".

## 5. Requisitos
Cada requisito tem um identificador: **RU** para requisitos de utilizador e **RS** para requisitos de sistema.









