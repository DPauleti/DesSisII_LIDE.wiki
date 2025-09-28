•	Reserva de salas por usuários (selecionar data, horário e sala).

•	Cancelamento de reservas.

•	Visualização dos agendamentos ativos.

•	Bloqueio de salas pelo administrador.

•	Geração de relatórios e estatísticas de utilização.

•	Notificação ao usuário sobre confirmação ou erro.


1.	O sistema deve permitir que usuários realizem login para acessar as funcionalidades.
2.	O sistema deve permitir que o usuário reserve uma sala escolhendo data, horário e sala disponível.
3.	O sistema deve permitir que o usuário acesse a disponibilidade das salas num determinado período
4.	O sistema deve disponibilizar ao usuário a opção de visualizar suas reservas.
5.	O sistema deve permitir que o usuário cancele ou altere uma reserva.
6.	O administrador deve conseguir bloquear salas em determinados períodos.
7.	O sistema deve permitir que o administrador gere relatórios de uso das salas
8.	O sistema deve permitir que o administrador configure bloqueios automáticos ou recorrentes

1.	Segurança
•	Toda utilização requer autenticação de usuário com login da faculdade
•	Autenticação em dois fatores para administradores.
•	Apenas administradores podem visualizar as áreas de relatórios e bloquear salas
•	Alunos não podem acessar a identidade de outro aluno que fez uma reserva

2.	Usabilidade
•	Interface simples, intuitiva e visível a um metro de distância.
•	Evitar cores que causem confusão para daltônicos.
•	Alertas de confirmação e cancelamento são acompanhadas por sons
•	Ao fim da criação, alteração, ou cancelamento de uma reserva, o sistema abrirá uma janela de pop-up para o usuário confirmar a ação, evitando ações acidentais

3.	Confiabilidade
•	Em caso de falha de serviços externos (como autorização), o sistema deve salvar os dados localmente e prosseguir
•	O aluno será notificado caso sua reserva seja cancelada por bloqueio, e terá prioridade para criar uma nova reserva

4.	Desempenho
•	Operações de reserva devem ser concluídas em menos de 10 segundos em 90% das vezes.
•	A consulta de reserva do aluno deve ser acessada em menos de 10 segundos
•	O sistema deve gerar os relatórios em menos de 1 minuto
•	
5.	Regras de Negócio
•	Uma sala só pode ser reservada se estiver livre no horário selecionado.
•	Reservas devem respeitar os horários de funcionamento da instituição.
•	Reservas devem respeitar o horário de outras reservas e bloqueios
•	Reservas não podem durar mais que 2 horas ou menos que 30 minutos
•	Cancelamentos só podem ser feitos até 2 horas antes do uso.
•	O bloqueio de sala pelo administrador tem prioridade sobre qualquer reserva.
•	Cada usuário pode reservar no máximo uma sala por vez.
