# Especificação de Requisitos (com base nos comentários na aba "Issues") - 07.05.2025:
[Especificação de Requisitos.pdf](https://github.com/user-attachments/files/20087819/Especificacao.de.Requisitos.pdf)

***

# Parte realizada antes dos comentários na aba "Issues":

## Requisitos do sistema

1. O sistema deve permitir o cadastro de novos hospitais, laboratórios e usuários.
2. O sistema deve permitir que hospitais e laboratórios cadastrados manipulem sua agenda e exames disponíveis.
3. O sistema deve exibir ao usuário apenas as datas e horários disponíveis para o exame desejado.
4. O sistema deve ser capaz de mostrar ao usuário todos os hospitais e laboratórios disponíveis para o exame pesquisado na aba “Buscar exame”.
5. O sistema deve priorizar a exibição dos hospitais e laboratórios mais próximos ao local do usuário.
6. O sistema deve permitir que o usuário acesse sua agenda de exames marcados, incluindo prazos para o resultado.
7. O sistema deve permitir que o usuário anexe pedidos médicos para confirmar o agendamento do exame.
8. Os pedidos médicos anexados devem ser validados por profissionais da saúde antes da confirmação do exame.
9. Após a validação do pedido médico, o usuário deve receber um e-mail automático com a data e hora do exame agendado.
10. O sistema só poderá enviar os resultados ao paciente quando um profissional validar seu resultado.
11. O sistema deve ser capaz de lidar com cancelamentos repentinos de exames.


***


## Requisitos funcionais baseados no caso de uso
[Requeisitos Funcionais - Caso de Uso.pdf](https://github.com/user-attachments/files/19523515/Requeisitos.Funcionais.-.Caso.de.Uso.pdf)

***

## Requisitos não funcionais

1. O sistema deve estar em conformidade com a LGPD, incluindo:
   1.1. Coleta de dados com consentimento;
   1.2. Política de privacidade clara e visível;
   1.3. Segurança dos dados (criptografia, controle de acesso);
   1.4. Registro de consentimento, mantendo um log interno com evidência da autorização do usuário.
2. O sistema deve possuir alta disponibilidade.
3. A interface do sistema deve ser simples, intuitiva e responsiva para diferentes dispositivos (smartphones, computadores, tablets).
4. O sistema deve seguir diretrizes de acessibilidade para atender todo o público, incluindo pessoas com baixa visão, cegueira total, surdez e deficiências cognitivas.
5. O tempo de resposta do sistema não deve ultrapassar 4 segundos.
6. O retorno da busca nos campos de pesquisa não pode demorar mais que 2 segundos.

***

## Regras do negócio

1. Cadastro e Acesso
*  Apenas hospitais, laboratórios e usuários autenticados podem acessar o sistema.
*  O cadastro de hospitais e laboratórios deve ser aprovado por um administrador antes da ativação.

2. Agendamentos
* O usuário só pode agendar exames se houver disponibilidade na agenda do hospital ou laboratório.
* Um mesmo usuário pode agendar múltiplos exames, desde que não haja sobreposição de horários.
* O usuário pode remarcar ou cancelar um exame com até 24 horas de antecedência sem penalização.

3. Pedidos Médicos
*   Alguns exames exigem anexação de pedido médico para a validação do agendamento.
*   Os pedidos médicos serão avaliados por profissionais da saúde dentro de um prazo de até 48 horas.
*   Caso o pedido seja recusado, o usuário receberá uma notificação com a justificativa.

4. Resultados dos Exames
*  O usuário só poderá acessar o resultado do exame após validação por um profissional da saúde.
*  Os resultados serão enviados por meio seguro e criptografado, acessíveis apenas pelo paciente e profissionais autorizados.

5. Localização e Disponibilidade
*   O sistema utilizará a localização do usuário para sugerir hospitais e laboratórios mais próximos.
*   A disponibilidade dos exames será atualizada em tempo real para evitar conflitos de agendamento.

6. Cancelamentos e Reembolsos
* Caso um hospital ou laboratório cancele um exame, o usuário será notificado imediatamente e poderá reagendar sem custos.
* Se o cancelamento ocorrer por parte do usuário dentro do prazo permitido, ele poderá reagendar ou solicitar reembolso, caso aplicável.

7. Segurança e Privacidade
*  Todos os dados dos usuários serão protegidos conforme a LGPD, garantindo consentimento explícito antes da coleta.
*  O histórico de exames do usuário será mantido de forma segura e acessível apenas mediante autenticação.

***

