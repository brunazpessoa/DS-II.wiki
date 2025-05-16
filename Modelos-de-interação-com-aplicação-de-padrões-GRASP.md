Dividimos essa atividade da seguinte forma:
* a) entender qual o principal caso de uso do nosso sistema, identificando os atores, objetos e métodos
* b) criação do diagrama de sequência, com base no item "a"
* c) mapear quais padrões GRASP foram utilizados

Para o item "a", montamos um documento com os atores, objetos e métodos identificados para o caso de uso "Agendar Exames".
[Especificação do sistema.pdf](https://github.com/user-attachments/files/20196874/Especificacao.do.sistema.pdf)


A seguir, temos o item "b", com o diagrama de sequência.
[DiagramaDeSequencia.drawio.pdf](https://github.com/user-attachments/files/20196881/DiagramaDeSequencia.drawio.pdf)


Por fim, mapeamos os padrões GRASP que foram utilizados:

1. Criador:
> - Identificação: Laboratorio cria Exame. 
> - Justificativa: O Laboratorio invoca criarExame(), sendo responsável pela criação do objeto Exame. Isso segue o princípio do Criador, onde a classe que possui ou usa fortemente a instância é quem a cria.

2. Especialista da informação: 
> - Identificação: Agenda fornece horários e laboratório fornece exames.
> - Justificativa: A Agenda é quem conhece e fornece os horários disponíveis, usando o método solicitaHorariosDisponiveis() e o laboratório fornece a lista de exames disponíveis, com o método solicitaExames(). Ambos possuem ou acessam suas respectivas informações necessárias para realizar essa tarefa, representando o uso do especialista da informação

3. Acoplamento Baixo:
> - Identificação: Distribuição das responsabilidades
> - Justificativa: As classes têm responsabilidades bem definidas e não há dependência excessiva entre elas. Por exemplo, a Interface apenas solicita ao Laboratorio, que coordena a comunicação sem expor detalhes das outras entidades.

4. Controlador:
> - Identificação: Laboratório.
> - Justificativa: A classe Laboratorio é responsável por receber as solicitações vindas da :Interface (que representa a camada de apresentação). Ela controla as chamadas para outras classes, como Agenda e Exame, centralizando a lógica de controle do caso de uso.

5. Alta Coesão
> - Identificação: Cada classe tem uma responsabilidade clara e possui alta coesão, pois lidão apenas com responsabildiaades que estão diretamente relacionadas. 
> - Justificativa: Cada participante do diagrama realiza tarefas específicas:
> - Interface: solicita serviços.
> - Laboratorio: coordena o processo.
> - Agenda: fornece horários.
> - Exame: representa o exame criado.


