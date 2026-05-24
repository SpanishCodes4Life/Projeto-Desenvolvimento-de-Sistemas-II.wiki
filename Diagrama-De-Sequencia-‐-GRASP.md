## Diagrama de Sequencia 
### Feito por Giulianna Copa & Joel Adair Q.
<img width="661" height="612" alt="GRASP-sus drawio" src="https://github.com/user-attachments/assets/12838daa-bf98-45ad-a490-adb0259a8e3a" />



# **Descrição**

* No diagrama de sequência desenvolvido, foi aplicado o padrão **GRASP Controller** por meio do componente AtendimentoController, responsável por centralizar o fluxo principal do caso de uso de entrada do paciente na fila de atendimento. O controller recebe as ações realizadas na ViewApp, processa as solicitações e coordena a comunicação com os demais objetos do sistema. Dessa forma, a interface não possui regras de negócio, mantendo apenas a responsabilidade de interação com o usuário.

* O padrão **Low Coupling (baixo acoplamento)** também foi aplicado no diagrama, pois cada objeto possui responsabilidades específicas e se comunica apenas com os elementos necessários. O paciente interage exclusivamente com a ViewApp, enquanto a view se comunica apenas com o controller. Já o controller realiza as operações necessárias utilizando os objetos FilaDAO e PostoDAO, evitando dependências diretas entre interface e persistência de dados. Isso facilita futuras alterações e manutenção do sistema.

* Além disso, o diagrama demonstra o uso do princípio de **High Cohesion (alta coesão)**, já que cada componente executa funções relacionadas ao seu propósito. A ViewApp é responsável pela interface gráfica e captura das ações do usuário, o AtendimentoController gerencia a lógica do fluxo de atendimento, o PostoDAO realiza a identificação do posto por meio do QR Code e o FilaDAO manipula as informações da fila, como inserção do paciente, posição e cálculo do tempo de espera. Essa separação torna o sistema mais organizado e compreensível.

* Por fim, o meu diagrama representa de forma clara um único caso de uso crítico do sistema: a entrada do paciente na fila através do QR Code. O fluxo mostra desde a interação inicial do paciente até a atualização da tela com as informações da fila. Essa modelagem segue boas práticas de orientação a objetos e GRASP, pois distribui corretamente as responsabilidades entre view, controller e objetos de acesso a dados, tornando o sistema mais modular, reutilizável e escalável.
