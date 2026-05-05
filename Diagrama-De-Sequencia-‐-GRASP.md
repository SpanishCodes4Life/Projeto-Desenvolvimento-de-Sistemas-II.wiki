## Diagrama de Sequencia 
### Feito por Giulianna Copa
<img width="651" height="712" alt="DiagramaDeSequencia" src="https://github.com/user-attachments/assets/9bd2abf8-8c6f-4974-9d09-8581667af8ac" />

# Descrição

* No meu diagrama, eu apliquei o padrão Controller (Controlador) colocando o Sistema do Hospital como responsável por receber e coordenar as ações principais do sistema. Depois que o Aplicativo do SUS envia os dados do QR Code, é o sistema que passa a controlar o fluxo, decidindo o que fazer em cada etapa, como identificar o posto, inserir o paciente na fila e calcular o tempo de espera. Eu fiz isso para evitar que o aplicativo tivesse muita lógica, deixando ele mais focado só na interação com o usuário.

* Também utilizei o padrão Information Expert (Especialista da Informação) ao atribuir responsabilidades ao Banco de Dados. Por exemplo, nas operações de identificar o posto, inserir o paciente na fila e calcular o tempo de espera, eu considerei que quem realmente tem essas informações é o banco, então faz sentido ele ser responsável por essas ações. Assim, cada parte do sistema fica responsável por aquilo que realmente conhece.

* Além disso, eu busquei aplicar os princípios de Low Coupling (Baixo Acoplamento) e High Cohesion (Alta Coesão). O Paciente interage apenas com o Aplicativo do SUS, que por sua vez se comunica com o Sistema do Hospital, sem acessar diretamente o banco de dados. Com isso, eu reduzo o acoplamento entre os componentes. Também organizei o sistema para que cada parte tenha uma função bem definida: o aplicativo cuida da interface e captura de dados, o sistema trata as regras de negócio, e o banco cuida da persistência. Isso deixa o sistema mais organizado e fácil de manter.