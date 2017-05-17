# TRABALHO INTEGRADO: Título do trabalho

Trabalho desenvolvido durante as disciplinas de:
- Banco de Dados 2, 
- Engenharia de Software, 
- Programação Orientada a Objetos 2,
- Projeto de Sistemas


**INTEGRANTES DO GRUPO:** 
- Edson Simões Boldrini
- Pedro Henrique Costa<br>

        
# Sumário


# Gerência de Requisitos

## 1	Motivação e Propósito do Sistema 
Este documento contém a especificação do projeto do banco de dados "Controle de acesso por RFID" que tem como motivação oferecer uma maior segurança aos alunos do IFES Campus Serra.<br>

## 2	Personas
O diretor de ensino quer ter um controle maior sobre os alunos do ensino médio que estão no campus e assim, poder avisar aos seus respectivos responsáveis, como estes estão frequentando o Campus.<br>

## 3	Minimundo
<p align="justify">
O IFES (Instituto Federal do Espírito Santo) campus Serra está inserindo alunos do ensino médio em suas dependências disponibilizando cursos técnicos integrados ao ensino médio para adolescentes interessados em aprenderem algo a mais do que o ensino médio normal.
<br>
Esses adolescentes são, em boa parte, menores de idade, e/ou ainda moram e/ou tem alguma dependência com seus respectivos pais ou responsáveis. Com isso, deseja-se construir um sistema para controle de entrada e saída dos alunos do ensino médio do ifes campus serra.
<br>
No portão de entrada principal será instalado um leitor de RFID e todo acesso de entrada e saída ficará registado em um log. O controle de acesso de cada aluno será baseado no horário da sua turma, cada turma possui seus horários de entradas e saídas da parte da manhã e tarde, conforme os horários dos alunos pode não haver registro de logs de entrada ou saída.
<br>
Cada curso oferecido pode haver várias turmas conforme o passar dos anos. Para o curso deseja armazenar (nome e código), já para turmas deseja armazenar (nome e código) e de qual curso ela pertence. Os registro dos horários de entrada e saída de cada turma pode ser diferente conforme o dia da semana e no mesmo dia pode haver diferentes horários de entradas e saída.
<br>
Dos alunos deseja armazenar (nome, codigo, endereço, matrícula), quais turmas eles está matriculado e já foi matriculado. Os mesmo  podem ter vários responsáveis que precisa armazenar (nome, endereço, vários contatos e se deseja receber notificação caso houver atraso), e, como base de um sistema automático, será disponibilizado aos responsáveis todos os logs de acesso (data, hora) para que, eles possam fazer o acompanhamento do acesso do aluno a instituição.
<br>
A situação do aluno no log poderia indicar, se o aluno está na instituição ou não, se ele tem faltado muitas aulas e até mesmo se o aluno se encontra em educação física ou visita técnica.
<br>
Pode haver alguns eventos atípicos como visita técnica, aulas extras, palestras que também deve ser registrado de log dos alunos. Dos eventos deseja armazenar (nome, tipo do evento, data, horários conforme a turma). 
<br></p>


## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)
<!--
| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | EU, COMO  **QUEM**, QUERO/GOSTARIA/DEVO/POSSO **O QUE**, PARA QUE/DE/PARA **PORQUE/RESULTADO**. | Must | 2 |
| RF02 | EU, COMO cliente, POSSO acessar o acerto da locadora PARA QUE consiga ver os filmes disponíveis antes de sair de casa. | Should | 3 |
-->

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Eu como Diretor, quero que o sistema realize cadastro de aluno. | Must | 1 |
| RF02 | Eu como Diretor, quero que o sistema realize cadastro de responsável. | Must | 1 |
| RF03 | Eu como Diretor, quero que o sistema realize cadastro curso. | Must | 1 |
| RF04 | Eu como Diretor, quero que o sistema realize cadastro de turma. | Must | 1 |
| RF05 | Eu como Diretor, quero que o sistema realize matrícula do aluno na turma. | Must | 1 |
| RF06 | Eu como Diretor, quero que o sistema realize cadastro de eventos(palestras,aulas extras, visitas técnicas etc) visando horários atípicos de entrada/saída | Would | 2 |
| RF07 | Eu como Diretor, quero que o sistema gere relatórios de atraso de alunos. | Should | 2 |
| RF08 | Eu como Diretor, quero que o sistema gere relatórios de entrada e saída de alunos. | Should | 2 |
| RF09 | Eu como Responsável, quero que o sistema disponibilize para mim todo histórico de entrada/saída dos alunos. | Should | 2 |
| RF10 | Eu como Responsável, quero que o sistema envie notificação com horário de entrada/saída do aluno. | Must | 1 |
| RF11 | Eu como Aluno, quero que o sistema me informe quantos dias eu cheguei atrasado. | Could | 1 |
| RF12 | Eu como Aluno, quero que o sistema me informe cada vez que meu responsável for notificado. | Could | 1 |
| RF13 | Eu como Aluno, quero que o sistema me notifique para não chegar mais atrasado(estourar limite). | Should | 1 |
| RF14 | Eu como Aluno, quero que o sistema me envie um lembrete para não me atrasar mais em dias que eu sempre me atraso(recorrência). | Would | 1 |
| RF15 | Eu como Administrador, quero que o sistema possa ser usado em qualquer escola. | Would | 1 |

### 4.2	Requisitos Não Funcionais
<!--
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | A entrada de dados de efetuar locação pelo atendente deverá ser realizada em no máximo 30 segundos | Must | 2 | Facilidade de Operação | Funcionalidade |
| RNF02 | O tempo de resposta de efetuar locação dever ser de no máximo 2 segundos a partir da entrada correta de dados | Should | 3 | Eficincia de Tempo | Funcionalidade |
-->

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | O sistema deve ler log disponibilizado pelos leitores de RFID. | Must | 2 | Usabilidade |
| RNF02 | O sistema deve ser acessado de forma web para responsáveis do aluno. | Must | 2 | Portabilidade |
| RNF03 | O sistema precisa de um login para manter a segurança das informações. | Must | 2 | Segurança |
| RNF04 | O sistema deve ser capaz de exportar relatórios em formatos pdf e xls. | Should | 2 | Funcionalidade |
| RNF05 | O sistema deve ser capaz de enviar e-mail/mensagem com horário de entrada/saída do aluno. | Should | 1 | Funcionalidade |
| RNF06 | O sistema deve enviar notificação caso escolhido pelo responsável caso x minutos de atraso. | Could | 2 | Funcionalidade |

### 4.3	Regras de Negócio
<!--
| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente. | Must |
| RN02 | Clientes em atraso não podem efetuar nem locações nem reservas. | Should |
-->

| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Caso aluno chegar 3 vezes atrasado mais de 15 minutos será punido e o responsável será notificado (punição a definir). | Should |
| RN02 | Qualquer saída do aluno da instituição com período muito grande (2h) deve enviar notificação. | Could |
