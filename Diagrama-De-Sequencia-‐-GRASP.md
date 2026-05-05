## Diagrama de Sequencia 
### Feito por Giulianna Copa
<img width="651" height="712" alt="DiagramaDeSequencia" src="https://github.com/user-attachments/assets/9bd2abf8-8c6f-4974-9d09-8581667af8ac" />

# **Descrição**

* No meu diagrama, eu apliquei o padrão Controller (GRASP) no “Sistema do Hospital”, porque ele é o responsável por receber as requisições que vêm do “Aplicativo do SUS” e controlar o fluxo do processo. Dessa forma, eu evitei colocar regras de negócio dentro da interface, deixando o aplicativo apenas como meio de interação com o usuário, enquanto o sistema centraliza a lógica principal.

* Também utilizei o padrão Information Expert, pois atribuí as responsabilidades para quem realmente possui as informações necessárias. Por exemplo, o “Sistema do Hospital” consulta o “Banco de Dados” para identificar o posto, inserir o paciente na fila e calcular o tempo de espera, já que o banco é quem armazena esses dados. Isso ajuda a manter a lógica organizada e evita espalhar responsabilidades de forma incorreta.

* Além disso, considerei o princípio de Low Coupling (baixo acoplamento), porque cada parte do sistema se comunica apenas com o necessário. O paciente interage somente com o aplicativo, o aplicativo conversa com o sistema do hospital, e o sistema acessa o banco de dados. Isso reduz dependências diretas entre os componentes, facilitando manutenção e possíveis mudanças futuras.

* Por fim, apliquei High Cohesion (alta coesão) ao separar bem as responsabilidades de cada elemento. O aplicativo cuida da interface e da leitura do QR Code, o sistema do hospital gerencia as regras de negócio, e o banco de dados é responsável pelo armazenamento. Com isso, o sistema fica mais organizado, fácil de entender e mais simples de evoluir ou testar.